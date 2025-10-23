![](https://habrastorage.org/r/w1560/webt/wi/kr/bd/wikrbdzapzntbjimi4ns5jw2bm0.jpeg)

## Что такое Chef
**Chef** — это мощная система управления конфигурациями, которая автоматизирует развертывание, настройку и сопровождение серверов.
Chef позволяет описывать инфраструктуру в виде кода на Ruby DSL (Domain Specific Language), что делает процесс гибким и читаемым.

Chef следует концепции “Infrastructure as Code” — всё, что требуется системе, записывается в виде рецептов, а серверы автоматически приводятся к нужному состоянию.

## Архитектура Chef
Chef состоит из трёх основных компонентов:
1. Chef Server — центральный узел, где хранятся все рецепты, роли и данные.
2. Chef Client — агент, установленный на управляемом узле; он получает инструкции с сервера и применяет их.
3. Chef Workstation — машина администратора, где создаются и тестируются рецепты и книги (cookbooks).

## Принцип работы Chef
1. Администратор создаёт cookbook и отправляет его на Chef Server.
2. Chef Client на каждом узле подключается к серверу и получает нужные рецепты.
3. Клиент выполняет инструкции и приводит систему к требуемому состоянию.
4. Все изменения отслеживаются и могут быть воспроизведены.

## Основные понятия
- Cookbook — набор рецептов и файлов для настройки конкретного приложения или сервиса.
- Recipe — инструкция (на Ruby DSL), описывающая, какие пакеты установить, файлы скопировать, службы запустить и т.д.
- Resource — базовый строительный блок рецепта (например, package, file, service).
- Role — описание набора задач для определённого типа серверов (например, web-server).

## Структура проекта Chef
```bash
chef_project/
├── cookbooks/
│   └── switch_config/
│       ├── recipes/
│       │   └── default.rb
│       ├── templates/
│       │   └── interface.erb
│       └── metadata.rb
└── roles/
    └── switch_role.json
```

## Пример кода Chef
```ruby
# cookbooks/switch_config/recipes/default.rb

template '/etc/network/interfaces' do
  source 'interface.erb'
  mode '0644'
end

execute 'apply network config' do
  command 'ifreload -a'
end

service 'networking' do
  action :restart
end
```
Здесь рецепт switch_config копирует шаблон конфигурации интерфейсов, применяет изменения и перезапускает сетевую службу.