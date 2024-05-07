For any developer resources specific to installing QNX development tools, please see [qnx-guide][qnx-guide].

For developer resources regarding formatting, documentation generation and configuring your editor for C and QNX
development, please see the [qnx-stack wiki][qnx-stack-wiki].

# Radio Packet Specification

CUInSpace has its own specification written for the format of radio packets. These packets are both sent over radio and
stored on an SD card (the latter introduces some additional specifications).

**Specification Documents**

- [Radio packet](https://github.com/CarletonURocketry/telemetry-format/blob/gh-pages/radio_packet_format.pdf)
- [Data logging](https://github.com/CarletonURocketry/telemetry-format/blob/gh-pages/data_logging_format.pdf)

# Workflows

Packager testing can be run locally using `make -f test.mk test`. All tests are expected to pass before a PR can be merged.

<!--- Links --->

[qnx-guide]: https://github.com/CarletonURocketry/qnx-guide
[qnx-stack-wiki]: https://github.com/CarletonURocketry/qnx-stack/wiki
