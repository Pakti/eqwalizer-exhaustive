# Synchronization with ELP 2026-11-30

The upstream `eqwalizer/` subtree maps to the root of this fork.
The previous commit `f299499f3e7eeef7b91be3f96e846076083d590f` (2026-11-20)
and target `6399010a0a40c62962828bb5d2c683c09dafc985` (2026-11-30)
both resolve to tree `bca61becd0e95e83ac9446375b566007c54d6323`.
The synchronization tool found an empty delta. The existing fork hooks,
build files and support specs remain unchanged.

Among the 72 upstream commits, the Rust checker now bounds BEAM decoding
to the declared chunk length and updates its query implementation. ELP also
changes Unicode handling in service diagnostics and adds OTP 29 parser fixtures.
These changes live outside the import. The Linux feature tests exercise the
normal CLI path but do not cover malformed BEAM input or OTP 29.

## Validation

With Java 21, the Linux x86_64 ELP release binary for this tag and OTP
27.3.4.1, all 64 Scala tests passed and the JAR assembled successfully.
All five IPC checks passed. ELP ran the fork's JAR on 53 Erlang examples
in ten modules and verified every execution probe. All nine runner tests
and eight synchronization tests passed. The full upstream ELP suite and
native-image packaging were outside this validation.
