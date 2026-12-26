# Architecture Decision

## Tailcat-to-HTTPS spike (2026-12-26)

**Status: provisional design, not an end-to-end proof or authorization to deploy.**
The phone, gateway, Tailcat path, expiry, and revocation tests below have **not
been run**. Issue #2 remains blocked on that evidence and security review.
Do not use the existing launcher or bridge for a public demonstration and do
not use personal documents.

### Evidence and current boundary

- The current launcher starts `bridge/server.mjs` and publishes it with ngrok
  (`painreader-skill/scripts/painreader-launch.mjs`). It does not use Tailcat.
- The bridge binds `0.0.0.0`, accepts unauthenticated `/upload` and `/callback`
  requests, and permits cross-origin requests. Its upload accepts a client
  filename, buffers the request, and writes locally. It is not a safe public
  endpoint, even if a tunnel encrypts traffic.
- `src/components/CameraCapture.tsx` offers an image file input and sends an
  upload and callback, but also accepts a bridge URL from a query parameter or
  local storage. A protected gateway cannot safely assume this existing client
  enforces its origin or session policy.
- [Tailcat's documentation](https://github.com/tailscale/tailcat/blob/99a157626aa205966c71d416d581069b551a178e/README.md)
  describes `serve` for selected local ports and `forward` for a loopback TCP
  listener, with encrypted peer-to-peer traffic and a DERP relay fallback. A
  Tailcat address is not a public HTTPS URL; `browse` requires Tailcat on the
  browsing machine. The experimental browser/WASM demo uses DERP and is not
  evidence that this application's browser flow works.
- Upstream describes Tailcat as experimental and warns about its threat model
  for [mutually hostile peers](https://github.com/tailscale/tailcat/blob/99a157626aa205966c71d416d581069b551a178e/SECURITY.md).
  Pin and review the chosen version; peer restrictions and a separate
  application authorization boundary remain necessary.

### Provisional decision

Use a dedicated public HTTPS gateway on a small always-on VM or container host
with a domain and certificate. The gateway serves a purpose-built same-origin
capture page and accepts only its narrow upload API. On the local machine, a
**separate isolated test sink**, not the existing bridge, receives synthetic
images. A Tailcat server exposes only that sink's loopback port; a Tailcat
client on the gateway forwards only that port to a gateway loopback listener.
The gateway sends the validated upload to that fixed listener:

```
phone browser -- HTTPS --> gateway -- loopback --> Tailcat client
                                      == Tailcat direct or DERP ==>
local Tailcat server -- loopback --> isolated synthetic-image sink
```

The gateway terminates TLS and can see image content and browser credentials;
it is trusted with both. Tailcat protects only the gateway-to-local hop, not
the public browser-to-gateway hop. TLS certificate issuance/renewal, host
patching, firewalling, process supervision, clock synchronization, resource
limits, log redaction, and incident response are operator responsibilities.
TLS must be valid for the public hostname. The public listener exposes only
HTTPS; neither Tailcat's forwarded port nor the sink is publicly bound.

The proposed gateway has a fixed upstream and exact method/path allowlist; it
must reject arbitrary URLs, hostnames, ports, `CONNECT`, and generic proxying.
Serve no Tailcat `all`, exit-node, shell, file service, or unrelated port. Use
a fresh Tailcat server identity per test, convey its address to the gateway
over an authenticated private channel, and restrict peers to the gateway's
pinned client key using Tailcat's peer allowlist. Verify key persistence and
the exact CLI semantics against the selected Tailcat release before testing.
Treat the address and keys as secrets and destroy them on teardown. The local
sink must authenticate the gateway independently; a Tailcat address or a
loopback bind alone is not application authorization. Never forward the
existing bridge, including through a supposedly protected proxy.

### Access and data handling requirements

- An operator creates a high-entropy, short-lived, revocable invitation.
  The HTTPS link is the credential: anyone possessing it can use it until
  revoked or expired; there is no separate phone account or client install.
  A URL fragment can carry the invitation without sending it in the initial
  HTTP request; first-party script exchanges it over HTTPS for a secure,
  HttpOnly, SameSite session cookie, then removes the fragment from history.
  No third-party scripts, analytics, redirects, or external resources may
  receive it. Set `Referrer-Policy: no-referrer` and prevent caching.
- Store only a verifier for the invitation, enforce a server-side absolute
  expiry and revocation for the invitation **and** derived sessions, and check
  authorization on every upload. Validate same-origin requests and protect
  state-changing requests against CSRF. Rate-limit redemption and uploads;
  limit body size, image type, and time; generate server-side filenames. Never
  log tokens, cookies, request bodies, image bytes, or local file paths.
- Before accepting or forwarding an upload, check the session again. On
  revocation, expiry, or disconnect, fail closed and abort in-flight work;
  the isolated sink must not commit an upload unless its authorization remains
  valid at commit time. The authorization authority must serialize revocation
  and expiry decisions with the sink's commit; a separate check immediately
  before commit alone leaves a race. If the authority is unavailable, fail
  closed. A commit ordered before revocation is not retroactively undone.
  This requires an authenticated, fail-closed protocol and explicit race
  tests; it is a design requirement, not an implemented guarantee. Return success
  only after the sink confirms durable receipt. Avoid retries that silently
  duplicate a committed upload; use scoped idempotency keys and test them.
- Retain synthetic test images only for the test, restrict filesystem access,
  and delete data, sessions, keys, and logs on teardown. Production retention,
  encryption at rest, quotas, and incident procedures need separate approval.

### Alternatives, operations, and failures

| Option | Assessment |
| --- | --- |
| Dedicated HTTPS gateway plus Tailcat | Preferred hypothesis: ordinary browser and explicit Tailcat hop; gateway becomes a trusted, operated security boundary. Not yet validated. |
| Managed HTTPS ingress/tunnel plus Tailcat-connected gateway | Viable if it routes only to the same protected gateway and preserves Tailcat for the local hop. Adds a vendor and another failure/trust boundary; do not route it to the existing bridge. |
| Existing ngrok directly to bridge | Does not satisfy the Tailcat requirement and exposes an unauthenticated service; reject for this spike. |
| Tailcat `browse`/`forward` on the phone | Requires a local client, so fails the ordinary-browser requirement. Browser/WASM is experimental and needs separate validation and a secure HTTPS origin. |

Costs depend on provider and traffic: budget for VM/container uptime, domain,
DNS, egress, storage and monitoring, plus any managed ingress and relay costs.
Public DERP relays are documented as free but rate-limited; a self-hosted DERP
adds hosting, bandwidth and maintenance. Upstream states its public relays
have no uptime SLA and its API and wire format have no stability guarantee.
No provider, price, capacity or service-level commitment has been verified for
this deployment.

The gateway and both Tailcat processes must be running; DNS, certificate
renewal, connectivity, a direct UDP path or reachable DERP relay, and the
local sink must work. Monitor only sanitized health and failure counts.
Gateway failure makes the link unavailable; tunnel, relay, or sink failure
returns a bounded error without accepting a false success or bypassing Tailcat.
Do not fall back to ngrok, expose a local port, or queue unprotected uploads.
If the outcome is uncertain after a disconnect, report it as unknown and
resolve by idempotency status rather than claiming delivery. Revoke sessions,
stop both Tailcat ends and the gateway, and delete test data on teardown;
exercise this and restore procedures before production.

### Proof plan and results

Prerequisites: provision the isolated protected sink and gateway described
above; confirm that neither can route to the existing bridge or other local
services. Use a generated image containing no personal information. Record
gateway and Tailcat versions, configuration excluding secrets, date, device
model, OS/browser versions, network, and sanitized correlation IDs.

1. On each real phone, open the public HTTPS invitation in the ordinary browser
   with no installed Tailcat client. Capture a synthetic image with the camera
   and separately select a synthetic image; submit and verify a matching
   content digest and correlation ID at the isolated local sink. Verify from
   Tailcat connection evidence and a tunnel-stop negative test that the
   submission actually crossed Tailcat, not a bypass. Do not record the link,
   tokens, image content, or personal data in evidence.
2. Try an expired invitation and an explicitly revoked invitation, including
   an already redeemed session; each must reject both new and subsequent
   uploads. Test revocation/expiry during upload, replay, unauthorized peers,
   other paths and ports, gateway restart, tunnel stop and sink failure. Verify
   no image is committed after revocation/expiry and no success is reported on
   failure; resolve ambiguous results through the idempotency status.
3. Stop the test, revoke remaining invitations, delete synthetic data and keys,
   and record cleanup and any unexpected persistence. Do not mark the
   acceptance criterion complete until the evidence is reviewed.

| Environment | Capture/select and Tailcat delivery | Expiry/revocation | Result |
| --- | --- | --- | --- |
| iOS Safari on a physical phone | Not run | Not run | Blocked: no device or deployed protected gateway available in this environment. |
| Android Chrome on a physical phone | Not run | Not run | Blocked: no device or deployed protected gateway available in this environment. |
| Gateway and isolated local sink | Not deployed or tested | Not tested | Architecture and security controls are proposed, not implemented. |

Mobile camera/file-picker behavior varies by OS and browser; the `capture`
attribute is a hint, not proof that a camera opens. An HTTPS secure context,
permissions, image size, mobile network changes, and backgrounding must be
checked on each device. The existing synthetic browser hook is not a phone
camera test or evidence of Tailcat delivery.

**Release gate:** obtain the device and gateway evidence above, resolve the
security review, and complete ingress/document protections in #3 before any
real document or current bridge is exposed. Subsequent backlog implementation
must not start until this spike has the required review.

## Previous decision (historical; not a Tailcat design)

- frontend PWA handles capture and preprocessing
- local bridge handles upload intake and callback emission
- Codex thread handoff happens through `codex queue`

## Decision

- chosen frontend stack: Vite + React + TypeScript + PWA plugin
- chosen preprocessing stack: client-side canvas pipeline with document extraction via jscanify, then grayscale + thresholding
- chosen bridge/deploy path: public Vercel-hosted frontend plus temporary local bridge exposed through ngrok when running in `/painreader` mode
- chosen thread handoff: `codex queue` with image filepath + event metadata

## Constraint decision

- direct callback into the currently open thread with raw image upload: no
- exact fallback bridge:
  - upload endpoint writes a success event payload
  - callback endpoint acknowledges receipt
  - local bridge preserves the uploaded image on disk
  - local bridge queues the image filepath plus event metadata into the target Codex thread
  - downstream OCR is done in-thread by Codex, not by the bridge
