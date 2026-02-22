# Playbook extended

## Цель
Закрепить продвинутые конструкции Ansible на одном плейбуке: обработчики (`handlers`), обработка ошибок (`block/rescue`), циклы (`loop`), выполнение по батчам (`serial`) и делегирование задач (`delegate_to`).

## Что уже есть в проекте
- `inventory/hosts.yml`:
  - группа `debian` (контейнеры с подключением `ansible_connection: podman`);
  - группа `prod` (локальные хосты с `ansible_connection: local`).
- `group_vars/all.yml` и `host_vars/container_1.yml` для демонстрации приоритетов переменных (`fail_me`).
- `site.yml` c примерами:
  - `handler` и вызов `notify`;
  - `block/rescue` с принудительной ошибкой;
  - пакетные запуски через `serial`;
  - `delegate_to` на конкретный хост;
  - цикл `loop` и регистрация результата команды.

## Полезные ссылки
https://hub.docker.com/_/python
https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/apt_module.html
https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/unarchive_module.html
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_loops.html
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html
https://docs.ansible.com/projects/ansible/latest/collections/containers/podman/podman_container_module.html
https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_container_module.html

## Полезные команды
```bash
    ansible-playbook - i ./inventory/hosts.yml site.yml
    ansible-playbook - i ./inventory/hosts.yml site.yml --check
    ansible-playbook - i ./inventory/hosts.yml site.yml --diff
```

## Задание
Задание максимально простое - написать плейбук, который установит и настроит nginx в докер контейнере с именем nginx на основе образа python так, чтобы вы могли зайти на http://localhost:9120 и у вас открылась страница с html "It worked" (Стандартный пример для запуска nginx). Плейбук должен содержать хотя бы один handler и таску для установки nginx.

## Самопроверка
1. Запустить свой плейбук из раздела `Задание` (свои пути к inventory и playbook):
   `ansible-playbook -i <your_inventory> <your_playbook>.yml`
2. Проверить, что контейнер `nginx` поднят и доступен порт `9120`:
   `docker ps --filter "name=nginx"`
3. Проверить страницу:
   `curl http://localhost:9120`
   В ответе должен быть текст `It worked`.
4. Убедиться, что в плейбуке есть:
   - задача установки `nginx`;
   - минимум один `handler` (например, перезапуск сервиса после изменения конфига).
5. Проверить идемпотентность:
   - повторно запустить тот же плейбук;
   - убедиться, что повторный запуск не вносит лишних изменений там, где состояние уже достигнуто.
