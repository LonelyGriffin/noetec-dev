# Testing and verification

How Noetec's automated and manual checks fit together. This page describes the
verification architecture; it does not duplicate test cases or declare capability
coverage.

## Layers

| Layer | Location in `repositories/noetec` | Responsibility |
|---|---|---|
| Unit and widget tests | `test/` | Domain rules, codecs, components, and widget behavior |
| Non-UI scenario tests | `test/lib/systems/` | Multi-component storage, merge, sync, and recovery behavior without native app launches |
| UI integration tests | `integration/` | Real app workflows with the integration harness and temporary filesystem |
| Residual manual cases | `docs/manual-testing/` | Only environmental boundaries and assertions not covered automatically |
| Capability coverage audit | [Development repository issue #5](https://github.com/LonelyGriffin/noetec-dev/issues/5) | Requirement-by-requirement implementation and verification traceability |

A green test run is evidence for the exercised behavior, not automatic proof that
an entire capability is implemented. Known limitations remain visible in GitHub
Issues and the manual catalog even when unrelated suites pass.

## Commands

Run from `repositories/noetec`:

```sh
dart run scripts/lint.dart
flutter test
dart run scripts/run_integration_tests.dart
dart run scripts/run_integration_tests.dart integration/<file>.dart
```

The integration runner starts one process per test file and defaults to
`--jobs 1`. Its WSLg rendering workaround and optional slow-motion HUD are
documented in the development repository's `noetec-integration-testing` skill.
Contributors can use the commands above without that agent skill.

## Integration boundary

The integration harness exercises real UI and filesystem behavior, but it is not
identical to an independent manual environment. In particular, app recreation in
the harness is not an operating-system process kill, native pickers and OS
clipboard channels may be replaced, and multiple harness profiles are not
necessarily independent OS users or machines.

The manual catalog records the current residual boundary and suite composition.
Do not copy ordinary automated assertions into manual cases unless they establish
a residual environmental check. Record manual results with the catalog's report
template and preserve known blockers rather than relabeling them as not
applicable.

## Conformance and capability status

Protocol conformance requirements identify test classes that must exist; the
coverage audit maps those classes and all other accepted requirements to concrete
implementation and test evidence. A capability remains `ACCEPTED` while
implementation is absent, partial, or unverified. It becomes `IMPLEMENTED` only
after every accepted requirement is implemented and verified.

After an accepted requirement changes, the capability returns to `ACCEPTED` until
the new behavior is verified. The
[coverage audit](https://github.com/LonelyGriffin/noetec-dev/issues/5) owns
the initial audit; individual GitHub Issues own specific known gaps.

## Documentation verification

For documentation-only changes, use the checks in the affected repository's
CONTRIBUTING guide. From the development root, validate specifications with:

```sh
openspec validate --all --strict
```

Check both Markdown link targets and heading fragments. A validator that checks
only requirement structure or file existence does not detect broken anchors,
stale status prose, or semantic contradictions.
