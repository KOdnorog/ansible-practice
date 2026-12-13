# Ansible — Практические работы №8

## Окружение

- Control Node: macOS
- Managed Nodes: Ubuntu Server 24.04.5 LTS
- VMware Fusion
- Ansible Core 2.22.1
- SSH authentication

## Практическая работа 1. Inventory

Настроены два Linux-сервера:

| Host | IP | Group |
|---|---|---|
| web1 | 172.16.192.132 | staging |
| web2 | 172.16.192.131 | production |

Группы staging и production объединены
в родительскую группу webservers.

Добавлен localhost с локальным подключением.

### Команды проверки

ansible-inventory -i inventory.ini --graph

ansible webservers -i inventory.ini -m ping

ansible staging -i inventory.ini -m ping

ansible webservers -i inventory.ini -m ping --limit web2

ansible localhost -i inventory.ini -m ping

Все проверки подключения прошли успешно.

## Практическая работа 2. Playbook

Созданы три плейбука:

- playbook.yml — установка и запуск Nginx
- install-git.yml — установка Git
- remove-git.yml — удаление Git

Плейбуки выполняются на сервере web2
из группы production.

### Команды запуска

ansible-playbook -i inventory.ini playbook.yml -K

ansible-playbook -i inventory.ini install-git.yml -K

ansible-playbook -i inventory.ini remove-git.yml -K

## Результаты тестирования

- Nginx работает: active
- Версия Nginx: 1.24.0
- Версия Git: 2.43.0
- Установка Git: PASS
- Удаление Git: PASS
- Проверка отсутствия Git: PASS
- Работа Nginx после удаления Git: PASS
- Проверка идемпотентности: PASS

Повторный запуск playbook.yml:
ok=3 changed=0 unreachable=0 failed=0

Повторный запуск remove-git.yml:
ok=2 changed=0 unreachable=0 failed=0

## Безопасность

Пароли и приватные SSH-ключи не хранятся
в репозитории.

Пароль sudo запрашивается через параметр -K.

IP-адреса получены через DHCP и могут изменяться.
Для запуска в другом окружении необходимо
обновить inventory.ini и путь к ключу в ansible.cfg.
