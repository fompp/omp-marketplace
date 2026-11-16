# omp-marketplace

[omp](https://github.com/can1357/oh-my-pi) marketplace `frapetti-dev`: extensions and skills from `github.com/frapetti-dev`.

| Name | Kind | Description |
|------|------|-------------|
| pi-secret | extension | Ask the user for a secret through a masked prompt and hand the agent only a file path |
| usage-bar | extension | Subscription usage widget |
| pi-ssh | extension | Safe SSH connect, remote commands and file transfer (**private repo**: needs GitHub access to `frapetti-dev/pi-ssh`) |
| pi-ponytail | extension + skills | Ponytail minimal-code mode |
| ansible-vaults | extension | `ansible_vault` tool for Ansible Vault files |
| pi-verdict | extension | Permission gate that allows, asks or blocks tool calls |
| tern-ui | skill | Agent skill for building native Tern terminal UI |

## Usage

```
omp plugin marketplace add frapetti-dev/omp-marketplace
omp plugin install <name>@frapetti-dev
```
