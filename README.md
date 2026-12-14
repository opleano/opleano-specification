![GitHub](https://img.shields.io/github/license/opleano/opleano-specification)

# Opleano Specification

Opleano is an open source project of the [Open Mainframe Project](https://openmainframeproject.org) that brings OpenTelemetry-aligned APIs to mainframe-native languages: HLASM, COBOL, PL/I, Metal C, and C. Developers instrument their programs directly in source code and emit traces, metrics, and logs using the OpenTelemetry Protocol (OTLP), so mainframe and cloud workloads can be observed together with existing tools.

This repository holds the Opleano specification: the requirements, the API and record definitions, and the decisions behind them.

## Scope of the specification

The requirements in this repository cover the z/OS-specific aspects of Opleano:

- **Execution model, runtime and storage:** a synchronous, allocation-free hot path with sub-microsecond design latency; unprivileged execution (no APF authorization, no reserved SMF record types); 64-bit above-the-bar buffers; non-LE execution via Metal C and HLASM; SRB-mode callability.
- **API and language bindings:** caller-allocated structures (DSECTs, copybooks, PL/I structures, C headers); standard OS linkage; a stable binary ABI; no-op bindings; stable status codes.
- **Data representation:** EBCDIC to UTF-8, HFP to IEEE 754, and packed and zoned decimal conversions, kept off the hot path.
- **Export architecture and transport:** an asynchronous export pipeline decoupled from collector availability; OTLP over HTTP and gRPC; TLS; zIIP eligibility; W3C trace context.
- **Configuration, operations and diagnostics:** `OTEL_*` environment variables and z/OS-native configuration; health, counters and operator messages.
- **Packaging, build and verification:** PDS/PDSE and SMP/E delivery, an installation verification procedure, reproducible builds with an SBOM, and a multi-environment test matrix.

## Status

This repository was created from the Open Mainframe Project project template and is being initialized. The requirements are drafted and are being moved into the specification. Requirements and feedback from mainframe developers are welcome.

## Install

Not applicable. This repository contains specification material, not installable software.

## Build

Not applicable. This repository contains specification material, not buildable software.

## Discussion

You can connect with the community in a variety of ways...

- The #otel-mainframe channel on CNCF Slack
- The [Open Mainframe Project Slack](https://slack.openmainframeproject.org)
- The [Open Mainframe Project Community Forums](https://community.openmainframeproject.org/)

Opleano is related to the OpenTelemetry on Mainframe SIG, which aligns semantic conventions for mainframe telemetry.

## Contributing

Anyone can contribute to the Opleano project - learn more at [CONTRIBUTING.md](CONTRIBUTING.md)

## Governance

Opleano is a project hosted by the [Open Mainframe Project](https://openmainframeproject.org). This project has established its own processes for managing day-to-day processes in the project at [GOVERNANCE.md](GOVERNANCE.md). The Technical Steering Committee members are listed in [tsc/README.md](tsc/README.md).

## License

Opleano is licensed under the [Apache License 2.0](LICENSE).

## Reporting Issues

To report a problem, you can open an [issue](https://github.com/opleano/opleano-specification/issues) in this repository. If the issue is sensitive in nature or security related, do not report it in the issue tracker; follow [SECURITY.md](SECURITY.md).
