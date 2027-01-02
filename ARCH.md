# Plugin architecture

VERIFIED: The formae agent discovers the `hcloud` binary in a versioned
directory. The SDK reads the manifest and Pkl schemas beside the executable
before it registers the `HETZNER` namespace. Keeping these files together
lets the agent load the schema shipped with each installed version.

VERIFIED: The plugin dispatches resource operations to handlers in `pkg/`.
The shared client resolves the target token first and falls back to
`HCLOUD_TOKEN` for an empty configuration. Malformed JSON stops the operation
so a typo cannot select a different project. Requests send the token to
Hetzner Cloud and use a ten-second timeout with one retry.

VERIFIED: Load balancer handlers translate service and target settings into
SDK options. An omitted optional field stays nil. A supplied value gets its
own pointer, so the API can distinguish an explicit false from an omission.
The SDK defines its former read-only token error as an alias of `forbidden`.
One mapping covers both and reports `AccessDenied`.

VERIFIED: `make verify` runs lint, tests, coverage and an isolated installation.
The startup check runs the installed binary without cloud credentials or an
agent address. The SDK reports the missing address after schema loading.
This checks installation paths that compiling the binary alone cannot verify.
