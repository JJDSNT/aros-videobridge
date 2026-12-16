# Development guidance

Respect the project's existing documentation and scope; follow the [AROS SDK workflow](https://github.com/JJDSNT/aros-sdk/blob/main/WORKFLOW.md) when using shared workspaces.

## Endianness independence (required)

Follow the [shared endianness policy](https://github.com/JJDSNT/aros-sdk/blob/main/POLICY.md#7-endianness-independence). Design portable code for both little-endian and big-endian targets; never implicitly depend on host byte order. Use explicit format/protocol conversions at binary boundaries, preserving existing native ABI semantics. Do not infer big-endian runtime qualification from cross-compilation or host tests.

Design/research audit: record findings against existing design and proposed dependencies before implementation selection; leave retrospective code audit pending until relevant implementation exists. This is not implementation authorization.

Audit focus: media format descriptors, pixel/component and sample order, compressed payloads, network serialization and adapter boundaries. Record exact revisions, configurations, findings, corrective actions, byte-vector/interoperability tests and actual LE/BE qualification or blockers. Preserve approved priorities and Express scope.
