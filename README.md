# Task 4: Repeatable Server Configuration with Ansible

Installs and configures nginx on two EC2 hosts (Amazon Linux) using one role.

## Structure
- `hosts` - inventory (group `webservers`, per-host `site_message`)
- `group_vars/webservers.yml` - shared connection settings
- `site.yml` - playbook
- `roles/nginx` - tasks, handlers, templates, defaults
- `outputs/` - sanitized run output (run1, run2, run3_drift)

## Run
    ansible-playbook site.yml

## Idempotency
An operation is idempotent if running it once or many times gives the
same final state. Ansible tasks describe a desired state ("nginx is
present", "service is started") rather than commands. If the host already
matches, the task reports `ok` and changes nothing. Run 1 reported
changes; run 2 reported `changed=0` and no handler restart.

## Configuration drift
Drift is when a server's real state diverges from its declared state,
usually through manual edits. I simulated it by overwriting `index.html`
and stopping nginx on agent1. Re-running the playbook detected both
differences and restored them, while agent2 stayed unchanged.

## Security
No credentials are stored in the repo. The SSH key lives outside the
project (`~/.ssh`), and `.gitignore` blocks keys. `host_key_checking`
is disabled for this disposable lab only; enable it in production.
The inventory is static: public IPs change after EC2 stop/start and
must be updated manually.

## Bonus
The same role runs on agent2 with a different `site_message`.
