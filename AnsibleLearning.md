# Изучение Ansible

## Sprint 1

### Установка Ansible на своей машине
Для работы Ansible нужно установить на управляющем и управляемых хостах ssh и python. Сам Ansible нужно установить только на управляющем сервере.

### Команды для macOS:

Установка Ansible:

`brew install ansible`

Проверить версию:

`ansible --version`

<img width="964" height="568" alt="install" src="https://github.com/user-attachments/assets/855525a5-99d9-4fa9-9f2a-e9a93e21e314" />


### Ansible Galaxy
Ansible Galaxy – это инструмент Ansible, который еще больше упрощает использование этого инструмента. Основная черта Ansible Galaxy – использование ролей. Например, мы говорим, что на определенной группе хостов нужно установить стэк LAMP. И все – все остальные заботы берет на себя Ansible Galaxy.

Команда`ansible-galaxy role init <имя_роли>` создает каталог с именем <имя_роли> в текущем рабочем каталоге, заполненный стандартной структурой ролей, включая:
- README.md
- defaults/main.yml
- files/
- handlers/main.yml
- meta/main.yml
- tasks/main.yml
- templates/
- tests/inventory
- tests/test.yml
- vars/main.yml

<img width="662" height="357" alt="roleinit" src="https://github.com/user-attachments/assets/10f0e0cb-ee24-4eab-8f1d-7e68cacddb49" />
<img width="660" height="419" alt="fg" src="https://github.com/user-attachments/assets/3c482bb6-3dac-4507-8f2d-6866b4a176d5" />



### Отправка изменений на удаленный репозиторий

Выполните следующие команды:

- `cd /путь/к/вашему/проекту` (для перехода в папку вашего проекта).

- `git init` (для инициализации Git).

- `git add .` (для добавления всех файлов в область индексации).

- `git commit -m "Initial commit"` (для сохранения изменений с комментарием).

- `git remote add origin <URL_вашего_репозитория>` (для связи удаленного репозитория с локальным).

- `git push -u origin main` (для отправки файлов в удаленный репозиторий).



## Sprint 2

### Настроить подключение к одному коммутатору

Чтобы подключиться к коммутатору через Ansible, нужно настроить inventory-файл с IP-адресами коммутаторов и учетными данными, а затем использовать специализированные модули (например, ios_command, ios_config) и переменные (например, для перехода в привилегированный режим с помощью enable).

<img width="935" height="581" alt="Снимок экрана 2026-01-14 в 12 45 50 AM" src="https://github.com/user-attachments/assets/93f84449-7307-469e-ba31-dfcf21d8bf59" />


### Плейбук, который собирает и выводит базовую информацию с устройств.

Плейбук, который использует модуль `ios_command` для выполнения команды `show version` на устройствах. Он парсит вывод и извлекает ключевую информацию: серийный номер, версию IOS, IP коммутатора и время его работы.

<img width="773" height="567" alt="Снимок экрана 2026-01-14 в 8 04 28 PM" src="https://github.com/user-attachments/assets/a019d9a7-5e89-40de-b65d-182a6d833cf9" />

Результат:
<img width="935" height="581" alt="Снимок экрана 2026-01-14 в 6 46 04 PM" src="https://github.com/user-attachments/assets/7bb09a8c-2dc4-4190-982d-8c3e1469062a" />


### Плейбук, который выполняет резервное копирование конфигурации и сохраняет ее в папку

Плейбук для автоматического бэкапа конфигурации коммутаторов. Он подключается к каждому устройству, получает текущую конфигурацию `running-config`, затем сохраняет их в локальную папку `backups/`. Для каждого коммутатора создается файл: с running-конфигурацией. Папка backups создается автоматически при первом запуске.

<img width="773" height="558" alt="Снимок экрана 2026-01-14 в 8 09 13 PM" src="https://github.com/user-attachments/assets/b1138c7f-e19c-4f70-964c-c39dfd63ce3a" />

Результат:
<img width="935" height="581" alt="Снимок экрана 2026-01-14 в 7 38 44 PM" src="https://github.com/user-attachments/assets/d19085ed-952e-44cc-96a1-9ea02e4f59d6" />
<img width="963" height="434" alt="Снимок экрана 2026-01-14 в 7 40 15 PM" src="https://github.com/user-attachments/assets/6d70c1aa-7ed4-45d6-83fc-199597a37695" />
