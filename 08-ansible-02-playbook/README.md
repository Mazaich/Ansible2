# Домашнее задание к занятию 2 «Работа с Playbook»

# Деплой Clickhouse и Lighthouse с Ansible

Этот плейбук автоматически устанавливает и настраивает:
- **Clickhouse** на хостах из группы `clickhouse`
- **Lighthouse** (веб-интерфейс) на хостах из группы `lighthouse`

## Требования
- Управляющий хост с Ansible (версия 2.9+)
- Целевые хосты с CentOS 7
- Доступ по SSH с ключом (пользователь `roman`)

## Переменные
- `clickhouse_version` – версия Clickhouse (в `group_vars/clickhouse/vars.yml`)
- `clickhouse_packages` – список пакетов Clickhouse
- `lighthouse_url` – ссылка на архив Lighthouse (в `group_vars/lighthouse/vars.yml`)
- `lighthouse_dir` – директория установки Lighthouse
- `nginx_user` – пользователь nginx


## Запуск
cd 08-ansible-02-playbook/playbook
ansible-playbook -i inventory/prod.yml site.yml --diff

