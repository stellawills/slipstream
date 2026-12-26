# Fork maintenance

The default branch is a maintenance candidate, not a supported Android release.
The repository owner coordinates advisory triage and assigns a backup reviewer.
Confirm both contacts, private reporting and Renovate installation in GitHub settings.
Check the Actions tab after enabling workflows on a fork. Confirm the weekly run
and a real dependency dashboard or update PR; configuration alone is not evidence.

Review Cargo advisories weekly and before tagging. Review upstream picoquic,
picotls and OpenSSL advisories separately, including transitive C dependencies.
Update native revision checks in the same reviewed change as the source pins.
The inventory identifies the runner OpenSSL, not the libraries in a release binary.
Review actual linked versions, hashes, license texts and notices per artifact.

Keep publishing manual. Require branch review and protect the release environment.
Never approve a release on the basis of cross-compilation alone. Android is excluded
from the desktop release matrix. Before adding it require reproducible supported
OpenSSL builds from verified source (no legacy QA binaries), both full client ABIs,
16 KiB ELF and package checks, 16 KiB hardware, missing/invalid/expired/mismatched
certificate denial, cancellation and clean shutdown under load, and measured
resource use. Attach evidence to the reviewed revision. Do not upload signing keys,
device logs or unrelated application code.
