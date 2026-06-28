# Dev Skills

[Chinese](README.zh-CN.md)

This repository contains AI Agent Skills for development and operations work, including remote server operations and cloud resource management.

## Usage

Configure the repository's `skills/` directory in an AI Agent tool that supports Skills. Each subdirectory is an independent skill, and each skill uses `SKILL.md` as its entry file.

## Safety Notes

This repository includes guidance for SSH access, cloud resource creation, and cloud resource destruction. Before executing commands, confirm the target host, region, instance ID, billing impact, and destruction scope.

Do not commit passwords, tokens, private keys, or local default configuration files.

Examples that use `StrictHostKeyChecking=no` in `ssh-remote` are only appropriate for one-off automation or controlled temporary environments. Production environments should prefer verified `known_hosts`, key-based authentication, and least-privilege accounts.

Image IDs, instance types, price examples, and regional availability in `tccli-cvm` are examples. Always query current availability and pricing with TCCLI or the Tencent Cloud console before creating real resources.

## Included Skills

| Skill | Description | Typical Triggers |
|---|---|---|
| [`ssh-remote`](skills/ssh-remote) | Connect to remote Linux servers and run commands through SSH in non-interactive AI terminal environments. | "Log in to the server and check logs", "Upload a file through SSH" |
| [`tccli-cvm`](skills/tccli-cvm) | Manage Tencent Cloud CVM instances with the TCCLI command-line tool. | "Create a Tencent Cloud CVM", "List my CVM instances" |

## Contributing

This repository is English-first. `SKILL.md` files are written in English, `README.md` is the primary English documentation, and `README.zh-CN.md` is the Chinese documentation. Update both README files when skill behavior or user-facing guidance changes. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Release Checklist

See [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md).

## License

MIT. See [LICENSE](LICENSE).
