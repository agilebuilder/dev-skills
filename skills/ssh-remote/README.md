# ssh-remote

[Chinese](README.zh-CN.md)

Connect to remote Linux servers and run commands through SSH in non-interactive AI terminal environments.

## Use Cases

- Log in to a remote server to inspect logs, deploy services, or troubleshoot issues.
- Upload or download remote files during an AI session.
- Use one workflow across Windows with Git Bash, macOS, and Linux.

## Triggers

Natural language examples:

- "Connect to 192.168.1.100 and check the Nginx logs."
- "Upload this local file to the server through SSH."
- "Run apt-get update remotely."

Some platforms may also support:

- `$ssh-remote`
- `/ssh-remote`

## Capabilities

1. **Zero-dependency connection**: prefer system OpenSSH and use `SSH_ASKPASS` for non-interactive password authentication.
2. **Key authentication**: generate SSH keys and upload public keys for long-term passwordless login.
3. **File transfer**: upload and download files with `scp`.
4. **Cross-platform support**: Windows with Git Bash, macOS, and Linux.

## Example: Run a Remote Command

```text
User: Connect to 192.168.1.100 and run df -h.

Agent:
cat > /tmp/ssh_pass.sh << 'SCRIPT'
#!/bin/bash
echo 'server-password'
SCRIPT
chmod 700 /tmp/ssh_pass.sh
SSH_ASKPASS=/tmp/ssh_pass.sh DISPLAY=dummy:0 \
ssh -o StrictHostKeyChecking=no root@192.168.1.100 "df -h"
rm -f /tmp/ssh_pass.sh
```

## Example: Upload a File

```bash
SSH_ASKPASS=/tmp/ssh_pass.sh DISPLAY=dummy:0 \
  scp -o StrictHostKeyChecking=no local-file.txt root@192.168.1.100:/tmp/
rm -f /tmp/ssh_pass.sh
```

## Prerequisites

- OpenSSH is installed locally.
- The remote server address, username, and either password or private key are known.

## Notes

- Temporary password scripts must be deleted immediately after use.
- Use SSH key authentication for long-term server access.
- Do not hard-code passwords in project files.
- `StrictHostKeyChecking=no` is only suitable for temporary automation or controlled environments. Production environments should verify host fingerprints and use `known_hosts`.
