# Playbook extended

## Goal
Practice advanced Ansible features in a single playbook: handlers, error handling (`block/rescue`), loops (`loop`), batched execution (`serial`), and task delegation (`delegate_to`).

## What is already in the project
- `inventory/hosts.yml`:
  - `debian` group (containers using `ansible_connection: podman`);
  - `prod` group (local hosts using `ansible_connection: local`).
- `group_vars/all.yml` and `host_vars/container_1.yml` to demonstrate variable precedence (`fail_me`).
- `site.yml` with examples of:
  - `handler` and `notify`;
  - `block/rescue` with an intentional failure;
  - batched execution via `serial`;
  - `delegate_to` for a specific host;
  - `loop` and command result registration.

## Useful links
https://hub.docker.com/_/python
https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/apt_module.html
https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/unarchive_module.html
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_loops.html
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html

## Useful commands
```bash
    ansible-playbook -i ./inventory/hosts.yml site.yml
    ansible-playbook -i ./inventory/hosts.yml site.yml --check
    ansible-playbook -i ./inventory/hosts.yml site.yml --diff
```

## Task
The task is very simple: write a playbook that installs and configures nginx in a Docker container named `nginx` based on the `python` image, so you can open `http://localhost:9120` and see a page with the HTML text `It worked` (the standard nginx example). The playbook must include at least one handler and a task that installs nginx.

## Self-check
1. Run your playbook from the `Task` section (use your own inventory and playbook paths):
   `ansible-playbook -i <your_inventory> <your_playbook>.yml`
2. Check that the `nginx` container is running and port `9120` is exposed:
   `docker ps --filter "name=nginx"`
3. Check the page:
   `curl http://localhost:9120`
   The response must contain `It worked`.
4. Verify that your playbook includes:
   - a task that installs `nginx`;
   - at least one `handler` (for example, restarting the service after config changes).
5. Verify idempotency:
   - run the same playbook again;
   - ensure the second run does not make unnecessary changes where the desired state is already reached.
