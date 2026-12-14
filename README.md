# VPS Doctor

VPS Doctor is a command-line tool for investigating problems on a Linux server and preparing a support report. It gathers local evidence about service state, listening ports, disk and inode capacity, and resource usage. Reports link conclusions to observations and explain where evidence is missing.

## Quick start

Use a Linux system with Python 3.11 or later. From the repository root:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
vps-doctor --help
vps-doctor diagnose
```

Run diagnostics as an ordinary user. The core checks work offline after installation. See the [installation guide](docs/INSTALLATION.md) for Python setup.

## Investigate an incident

| Situation | Command |
| --- | --- |
| You know the symptom but lack service details | `vps-doctor troubleshoot` |
| A website or application is unavailable | `vps-doctor troubleshoot --scenario website-unavailable --service nginx --port 8080` |
| A service crashed or restarted | `vps-doctor troubleshoot --scenario service-crash --service app-worker --since 1h` |
| An application is having storage problems | `vps-doctor troubleshoot --scenario storage` |

Use the actual service name and port when you know them. In the interactive flow, choose **I'm not sure** to collect the evidence that is available without a selected service. The optional `--probe-http` sends one local HTTP request to a port you specify. Public DNS, TLS, and reachability remain outside that probe's scope.

## Export a report

```bash
vps-doctor troubleshoot --scenario storage --format markdown --output storage-report.md
vps-doctor report --format json --output support-report.json
```

Markdown gives a short assessment, evidence references, next steps, and an appendix. JSON provides versioned structured evidence for automation. Exports stay local, require a new path, and request owner-only permissions on POSIX. Raw journal messages and configuration contents are omitted. Review each export before sharing it. Use `--profile hosting` to include generic guidance on sharing with your hosting provider.

[View a synthetic website incident report](examples/demos/troubleshoot-website-unavailable.md) or [reproduce the examples](docs/DEMOS.md).

## Compatibility and development

VPS Doctor v0.3.0 is a beta for evaluation. Its Linux integration matrix targets Ubuntu 24.04, Debian 12, and Debian 13. The diagnostic coverage depends on platform support and permissions, especially for systemd and journald. See [compatibility and limits](docs/LIMITATIONS.md) and [test instructions](docs/TESTING.md).

- [Command reference](docs/COMMAND_REFERENCE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Security and privacy](docs/SECURITY_AND_PRIVACY.md)
- [Contributing](CONTRIBUTING.md)

## License

Available under the [MIT License](LICENSE).
