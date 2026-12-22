# Synchronization with ELP 2026-12-14

The upstream `eqwalizer/` subtree maps to the root of this fork.
The delta runs from `6399010a0a40c62962828bb5d2c683c09dafc985` (2026-11-30)
to `69426e4913240e0a5d473d09ff4d40122816845a` (2026-12-14),
tree `e6d1c6b255c7a4140f542074dd47992a09fed43a`.

Upstream removed the isolated-clause heuristic in `Occurrence` and the
`fullCoverage` parameter in `Elab`. When coverage checking is enabled,
an empty type now triggers `clause_not_covered` even for a final catch-all
that the old heuristic could exempt. Upstream updated its expected diagnostics
accordingly. This is separate from the fork's missing-case diagnostics.
The fork's private constructor checks in `Elab` remain in place.
The remaining changes add an `epp_dodger:quick_parse/3` override and license
headers in two sbt project files. There are no dependency changes.

ELP also changed Windows executable and relative-path handling and fixed
relative include directories in JSON projects. These changes remain outside
the import. Linux tests do not establish Windows compatibility or exercise
every include-directory layout.

## Validation

With Java 21, the Linux x86_64 ELP release binary for this tag and OTP
27.3.4.1, all 64 Scala tests passed and the JAR assembled successfully.
All five IPC checks passed. ELP ran the fork's JAR on 53 Erlang examples
in ten modules and verified every execution probe. All nine runner tests
and eight synchronization tests passed. The full upstream ELP suite and
native-image packaging were outside this validation.
