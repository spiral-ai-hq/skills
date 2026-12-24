---
name: ansible
description: Writes and reviews Ansible playbooks, roles and inventories - idempotent tasks with fully qualified module names, variable layout and precedence, handlers, Ansible Vault for secrets, check and diff mode dry runs, ansible-lint, and role testing with Molecule. Use when the user mentions Ansible, a playbook, a role, inventory, group_vars, ansible-vault, ansible-lint, Molecule, or wants to automate server configuration over SSH.
---

# Ansible

Write playbooks and roles that are safe to run twice, keep secrets encrypted, and can be dry-run and tested before they touch real hosts.

## When to use

- Writing or refactoring playbooks, roles, inventories, `group_vars` and `host_vars`.
- Making tasks idempotent or fixing ones that always report `changed`.
- Adding Vault-encrypted secrets, linting, or Molecule tests.

## When not to use

- Hosts the user does not own or is not authorized to manage.
- Provisioning cloud resources where Terraform or the provider's own tooling is already the source of truth.

## Before you start

- `ansible --version` (ansible-core version) and which collections are installed (`ansible-galaxy collection list`).
- Target OS families and how Ansible connects (SSH user, become method).
- The inventory: static file, or a dynamic inventory plugin.
- Where the vault password comes from (a file outside the repo, a prompt, or a script).

## Workflow

1. **Lay out the project.**
   ```
   inventories/prod/hosts.yml
   inventories/prod/group_vars/all.yml
   roles/web/{tasks,handlers,templates,defaults,vars,meta}/main.yml
   site.yml
   ```
   Put tunable values in `defaults/main.yml` (lowest precedence), fixed internals in `vars/main.yml`, environment values in `group_vars`.
2. **Write idempotent tasks with modules, not shell.** Use fully qualified collection names.
   ```yaml
   - name: Install nginx
     ansible.builtin.package:
       name: nginx
       state: present

   - name: Deploy config
     ansible.builtin.template:
       src: nginx.conf.j2
       dest: /etc/nginx/nginx.conf
       mode: "0644"
       validate: nginx -t -c %s
     notify: Reload nginx
   ```
   Handler in `handlers/main.yml`:
   ```yaml
   - name: Reload nginx
     ansible.builtin.service:
       name: nginx
       state: reloaded
   ```
3. **When you must use command or shell,** make it idempotent: `creates:` or `removes:` arguments, or `changed_when:` and `failed_when:` based on output.
   ```yaml
   - name: Initialize app database
     ansible.builtin.command: /opt/app/bin/init-db
     args:
       creates: /var/lib/app/.db-initialized
   ```
4. **Secrets with Vault.**
   ```bash
   ansible-vault create inventories/prod/group_vars/all/vault.yml
   ansible-vault edit inventories/prod/group_vars/all/vault.yml
   ansible-vault encrypt_string 'value' --name 'db_password'
   ansible-playbook site.yml --vault-password-file ~/.vault_pass
   ```
   Convention: keep `vault_db_password` in the vault file and reference it from a plain `db_password: "{{ vault_db_password }}"` so names stay searchable. Add `no_log: true` to tasks that handle secrets.
5. **Dry run before applying.**
   ```bash
   ansible-playbook -i inventories/prod site.yml --check --diff --limit web01
   ```
   Some modules cannot predict changes in check mode; command tasks are skipped unless `check_mode: false` is set. Treat check mode as a preview, not proof.
6. **Lint.**
   ```bash
   ansible-lint site.yml
   ```
7. **Test roles with Molecule.**
   ```bash
   cd roles/web
   molecule init scenario     # creates molecule/default/
   molecule test              # create, converge, idempotence, verify, destroy
   ```
   The idempotence step runs the role twice and fails if the second run reports changes. Check the Molecule docs for the driver plugin you use (for example Docker or Podman) since drivers ship separately.
8. **Roll out gradually:** `--limit` a canary host, then use `serial:` in the play for batches.

## Checks / Common mistakes

- A second run must report `changed=0`. If not, find the task and fix it.
- Variable precedence surprises: extra vars (`-e`) override everything; role `vars/` beats inventory vars. Run `ansible-inventory --host <name>` or a `debug` task to see the final value.
- Quote values that start with `{{`, and quote file modes (`"0644"`) so YAML does not read them as numbers.
- Do not commit the vault password file. Add it to `.gitignore`.
- `become: true` only where needed, not on the whole play by default.
- Use `ansible.builtin.template` with `validate:` for config files a bad edit could break.

## Output

The playbook, role files and inventory changes; the exact commands to dry-run, lint, test and apply; and a note on any task that cannot run in check mode.
