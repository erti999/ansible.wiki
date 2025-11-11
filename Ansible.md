![](https://habrastorage.org/r/w1560/webt/w8/kg/5z/w8kg5z-9n6uy-eva2x5ofgeiuig.jpeg)

## Что такое Ansible
**Ansible** — это инструмент управления конфигурацией и автоматизации, который позволяет централизованно управлять серверами и сетевыми устройствами.
Он используется для автоматизации задач, таких как настройка оборудования, развертывание приложений и обновление систем.

Основная идея Ansible — выполнение команд без установки дополнительных агентов на управляемых устройствах. Для связи используется SSH (в Linux) или WinRM (в Windows).
Конфигурации описываются в виде простых YAML-файлов, что делает их понятными и легко читаемыми.

## Преимущества Ansible
- Не требует установки агентов на устройствах
- Простота и читаемость YAML-синтаксиса
- Возможность многократного использования кода через роли
- Легкость интеграции с сетевыми устройствами (Cisco, Juniper и др.)
- Масштабируемость и централизованное управление инфраструктурой

## Структура проекта Ansible
```bash
ansible_project/
├── inventory/
│   ├── hosts.yml
│   └── dev.yml
├── group_vars/
│   ├── all.yml
│   ├── web.yml
│   └── db.yml
├── host_vars/
│   ├── ubuntu1.yml
│   ├── ubuntu2.yml
│   └── ubuntu3.yml
├── playbooks/
│   ├── deploy.yml
│   ├── install_nginx.yml
│   └── users.yml
├── roles/
│   ├── nginx/
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── templates/
│   │   │   └── nginx.conf.j2
│   │   ├── files/
│   │   ├── vars/
│   │   │   └── main.yml
│   │   └── meta/
│   │       └── main.yml
│   └── users/
│       └── tasks/
│           └── main.yml
├── ansible.cfg
└── README.md
```

### inventory/
Это список серверов, с которыми работает Ansible.

`Пример inventory/hosts.yml:`
```bash
web:
  hosts:
    ubuntu1:
      ansible_host: 192.168.56.101
    ubuntu2:
      ansible_host: 192.168.56.102
db:
  hosts:
    ubuntu3:
      ansible_host: 192.168.56.103
```

### group_vars/

Содержит файлы с переменными, общими для всей группы хостов. Файлы именуются по названию группы, указанной в инвентаре. Используется для хранения настроек, применимых ко всем серверам определённого типа — например, конфигурации веб-серверов или баз данных.

`Пример group_vars/web.yml:`
```bash
nginx_port: 80
app_env: production
```

### host_vars/

Каталог для переменных, специфичных для конкретных хостов. Каждый файл именуется в соответствии с именем хоста, определённым в инвентаре. Применяется для хранения индивидуальных параметров (например, уникальных портов, путей, паролей или IP-адресов).

`Пример host_vars/ubuntu1.yml:`
```bash
hostname: ubuntu1
nginx_port: 8080
```

### playbooks/

Содержит один или несколько плейбуков — YAML-файлов, описывающих, какие действия необходимо выполнить на целевых хостах. В каждом плейбуке указываются группы хостов, список задач (tasks), роли, переменные и параметры выполнения.

`Пример playbooks/install_nginx.yml:`
```bash
- name: Установка и запуск Nginx
  hosts: web
  become: yes
  roles:
    - nginx
```

### roles/

Основной механизм повторного использования кода в Ansible. Роли позволяют структурировать задачи, шаблоны, файлы и переменные в независимые, легко подключаемые компоненты.

`Пример для роли nginx:`
```bash
roles/nginx/
├── tasks/main.yml
├── templates/nginx.conf.j2
└── vars/main.yml
```
`roles/nginx/tasks/main.yml:`
```bash
- name: install nginx
  apt:
    name: nginx
    state: present
    update_cache: yes

- name: start nginx
  service:
    name: nginx
    state: started
    enabled: yes
```


## Пример плейбука Ansible
```yaml
---
- name: Настройка сетевого коммутатора
  hosts: switches
  gather_facts: no

  tasks:
    - name: Настроить интерфейсы
      ios_config:
        lines:
          - interface GigabitEthernet0/1
          - description Uplink to Core
          - switchport mode trunk
          - no shutdown
```
В этом примере Ansible подключается к устройствам группы switches
и применяет конфигурацию интерфейса через модуль ios_config.