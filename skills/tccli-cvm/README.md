# tccli-cvm

[Chinese](README.zh-CN.md)

Manage Tencent Cloud CVM instances with the TCCLI command-line tool.

## Use Cases

- Create, query, start, stop, restart, or delete Tencent Cloud CVM instances from the command line.
- Manage launch templates, images, and security groups.
- Ask the agent to quote prices before instance creation and clean related resources before destruction.

## Triggers

Natural language examples:

- "Create a Tencent Cloud CVM."
- "List all running CVM instances in Guangzhou."
- "Delete this CVM and release the related EIP and data disks."

Some platforms may also support:

- `$tccli-cvm`
- `/tccli-cvm`

## Capabilities

1. **Instance lifecycle management**: create, query, start, stop, restart, modify, and terminate instances.
2. **Launch template management**: create, query, and delete launch templates.
3. **Related resource cleanup**: check and release EIPs and elastic data disks when destroying instances.
4. **Local defaults**: read and save `.claude/tccli-cvm-defaults.json` as workspace-local defaults.
5. **Pricing and risk reminders**: quote prices before creation and warn about spot instance reclamation risk.

## Example: Create an Instance

```text
User: Create a 2-core 4-GB Debian server in Guangzhou.

Agent:
1. Check whether .claude/tccli-cvm-defaults.json exists.
2. Confirm non-default parameters such as region and zone.
3. Run InquiryPriceRunInstances.
4. After user confirmation, run RunInstances.
5. Poll for the public IP address.
```

## Example: Save Defaults

```text
User: Use this configuration by default next time.

Agent:
1. Confirm the fields to save.
2. Write .claude/tccli-cvm-defaults.json.
3. Tell the user that the defaults will be reused next time.
```

## Prerequisites

- TCCLI is installed locally.
- `tccli configure` has been run with Tencent Cloud credentials.
- The sub-account has the required CVM, VPC, CBS, and billing permissions.

## Notes

- `.claude/tccli-cvm-defaults.json` is stored only in the local workspace and should be ignored by Git.
- Prefer environment variables or runtime user input for passwords instead of long-term plaintext storage.
- Before instance destruction, check and release EIPs and elastic data disks to avoid continuing charges.
- Image IDs, instance types, regional availability, and prices change. Query real-time data with TCCLI before creating resources.
