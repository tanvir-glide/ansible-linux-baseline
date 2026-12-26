# Contributing

Thanks for helping improve this project. Keep changes small, focused, and
tested on at least one Debian-family and one RedHat-family distro.

## Setup

Install Ansible and the collections this project needs, then the test
tooling:

```bash
ansible-galaxy collection install -r requirements.yml
pip install ansible-core molecule "molecule-plugins[podman]" ansible-lint
```

You need Podman for Molecule. Podman is not required to lint or syntax
check.

## Before you open a pull request

Run the same checks CI runs:

```bash
ansible-lint playbook.yml bootstrap.yml roles/ molecule/*/converge.yml molecule/*/verify.yml
ansible-playbook -i localhost, --syntax-check playbook.yml
ansible-playbook -i localhost, --syntax-check bootstrap.yml
molecule test -s ubuntu
molecule test -s ubuntu2404
molecule test -s debian
molecule test -s rocky
```

`molecule test` includes an idempotence step: it converges twice and
fails if the second run reports changes. So when you add or change a
task, the second run must be clean.

## Rules worth knowing

- Never modify sudoers on the target. Sudo keeps asking for a password;
  playbook runs use `-K` and Ansible caches the password in memory.
- Never break lockout safety. Tailscale must come up before the firewall
  enforces default deny, and SSH changes must validate (`sshd -t`) with a
  rollback path before the service restarts.
- Keep tasks idempotent. Prefer modules over `command`/`shell`; when a
  command is unavoidable, set `changed_when` honestly and use `argv` so
  values are never interpolated into shell source.
- Do not commit secrets, real hostnames, or a personal `hosts.ini` file.
  Use `examples/hosts.ini.example` for documented inventory settings.
- Use FQCN module names (`ansible.builtin.template`, not `template`) so
  ansible-lint stays clean.
- Avoid the em-dash character in docs, comments, and commit messages. Use
  plain hyphens or commas instead.
- Do not add yourself as a git co-author on commits made with an AI tool.

## Commit style

Short imperative subjects work best, optionally scoped, for example
`fix(firewalld): ...` or `docs(readme): ...`. Update `CHANGELOG.md` and
the README in the same change when behaviour or variable names change.

## Reporting bugs

Include the distro and version, the Ansible version, the exact command,
and the failing task output. Note whether the run used `--tags` or
`--skip-tags`, since some failures only happen on tag-limited runs.
