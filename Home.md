# TrevVM Wiki🖧

Welcome to the TrevVM documentation hub.

TrevVM packages a browser-accessible Linux desktop environment using the LinuxServer KasmVNC base image, Docker, and an interactive Textual installer.

## Quick links💾

- [Installation](Installation)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
- [Security and privacy](Security-and-Privacy)
- [Third-party software](Third-Party-Software)
- [Contributing](Contributing)

## Project scope📌

TrevVM builds a Docker image based on `ghcr.io/linuxserver/baseimage-kasmvnc:ubuntujammy`, exposes the KasmVNC web interface on port `3000`, and persists desktop state in `/config`. The installer can select a desktop environment and optional applications before the image is built.

## Support⚙️

Before opening an issue:

1. Read [Installation](Installation) and [Troubleshooting](Troubleshooting).
2. Check the repository's open issues and discussions.
3. Remove passwords, tokens, private URLs, and personal data from logs.
4. Include the host environment, Docker version, selected desktop, and the exact error.

Security vulnerabilities should be reported privately according to the repository's security policy rather than posted publicly.

###### (C) 2026-present <a href="https://github.com/TrevorTesch/TrevVM/">TrevVM</a> and its contributors. Always follow the rules and policies of the repo before making/create anything to/from the repo.