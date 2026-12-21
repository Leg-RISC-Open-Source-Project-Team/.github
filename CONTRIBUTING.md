# Contributing to Leg RISC

Use a small reproducer and describe the first observable difference. Include the
tool versions, test command and affected revisions. Keep builds, credentials,
personal paths and third-party checkouts out of the patch.

For RTL changes, compare committed state and final memory with QEMU. For speed
changes, keep the binary and memory model fixed and report cycles, retired
instructions and CRCs. Mark simulation, synthesis and board results separately.

Review the [Developer Certificate of Origin](https://developercertificate.org/).
When you can certify your contribution, use `git commit -s` to add your own
sign-off. Human contributors remain responsible for AI-assisted changes.
Repository-specific guidelines also apply.
