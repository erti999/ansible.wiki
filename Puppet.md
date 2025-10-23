![](https://habrastorage.org/r/w1560/webt/iz/-3/ac/iz-3acdxp8hdgg-lxxk_lp8oilq.jpeg)

## Что такое Puppet
**Puppet** — это система управления конфигурациями, которая позволяет автоматизировать настройку и поддержку серверов и сетевых устройств.
Она работает по принципу “Infrastructure as Code” — то есть вся инфраструктура описывается в виде кода, который Puppet затем применяет автоматически.

Puppet использует модель клиент–сервер:
- центральный сервер (Puppet Master) хранит конфигурации,
- управляемые узлы (Puppet Agent) периодически подключаются и получают инструкции.

## Принцип работы Puppet
 1. Puppet Master хранит все манифесты и модули.
 2. Puppet Agent подключается к серверу и получает нужные конфигурации.
 3. Агент применяет настройки и сообщает о результате обратно мастеру.

## Преимущества Puppet
- Централизованное управление инфраструктурой
- Высокая масштабируемость
- Поддержка как Linux, так и Windows
- Проверка и восстановление желаемого состояния системы
- Расширяемость через собственные модули и шаблоны

## Структура проекта Puppet 
```
puppet_project/
├── manifests/
│   └── site.pp
├── modules/
│   └── switch_config/
│       ├── manifests/
│       │   └── init.pp
│       └── templates/
│           └── interface.erb
└── hiera.yml
```

## Пример кода Puppet
```puppet
class switch_config {
  file { '/etc/network/interfaces':
    ensure  => file,
    content => template('switch_config/interface.erb'),
  }

  exec { 'apply network changes':
    command => '/sbin/ifreload -a',
    path    => ['/usr/bin', '/usr/sbin'],
  }
}

include switch_config
```
Здесь класс switch_config управляет сетевыми настройками:
он копирует шаблон конфигурации и применяет изменения.