# Дополнительный модуль. Настройка сетей и файрвола

## Цель
Научиться настраивать сетевые интерфейсы и подключения в Linux, понимать базовые сценарии настройки файрвола и NAT, а также использовать инструменты диагностики и мониторинга сети.

## Что изучить
- управление сетью через `nmcli`;
- конфигурацию сети через `netplan`;
- подключение к Wi-Fi через `wpa_supplicant`;
- примеры сетевых конфигов и работу через консоль;
- основы `iptables`;
- основы `nftables`;
- таблицы `filter`, `nat`, `mangle`;
- `SNAT`, `DNAT`, `MASQUERADE`;
- базовую маршрутизацию и форвардинг;
- `ss`, `ip route`, `ip rule`, `ip neigh`;
- `bridge`, `bond`, `vlan`;
- `dnsmasq` для локального DHCP и DNS;
- инструменты диагностики: `iperf3`, `tcpdump`, `netstat`, `iptraf-ng`.

## Важные замечания
- во многих современных дистрибутивах поверх `iptables` уже используется `nftables`, но знание `iptables` по-прежнему полезно для сопровождения существующих систем;
- перед изменением сетевых настроек на удалённом хосте нужен аварийный план доступа;
- правила NAT и файрвола лучше сначала проверять на тестовом стенде или в консоли с возможностью быстрого отката.

## Настройка сети через `nmcli`

`nmcli` полезен на рабочих станциях и серверах, где используется `NetworkManager`.

### Посмотреть устройства и подключения
```bash
nmcli device status
nmcli connection show
```

### Подключить интерфейс по DHCP
```bash
nmcli connection add type ethernet ifname eth0 con-name lan-dhcp
nmcli connection up lan-dhcp
```

### Настроить статический адрес
```bash
nmcli connection add type ethernet ifname eth0 con-name lan-static \
  ipv4.method manual ipv4.addresses 192.168.10.20/24 \
  ipv4.gateway 192.168.10.1 ipv4.dns "1.1.1.1 8.8.8.8"
nmcli connection up lan-static
```

### Изменить существующее подключение
```bash
nmcli connection modify lan-static ipv4.addresses 192.168.10.30/24
nmcli connection modify lan-static ipv4.gateway 192.168.10.1
nmcli connection up lan-static
```

### Подключение к Wi-Fi из консоли
```bash
nmcli device wifi list
nmcli device wifi connect "OfficeWiFi" password "StrongPass123"
```

## Настройка сети через `netplan`

`netplan` чаще используется на Ubuntu Server и других системах, где сеть описывается YAML-конфигом.

### Пример DHCP-конфига
Файл `/etc/netplan/01-lan.yaml`:
```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
```

### Пример статической настройки
Файл `/etc/netplan/01-lan.yaml`:
```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.10.20/24
      routes:
        - to: default
          via: 192.168.10.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```

### Применение конфигурации
```bash
sudo netplan try
sudo netplan apply
```

Почему `netplan try` полезен:
- если конфигурация неверна, систему можно откатить;
- это особенно важно при работе по SSH.

## Настройка Wi-Fi через `wpa_supplicant`

`wpa_supplicant` полезен там, где нет `NetworkManager` или нужна ручная настройка беспроводной сети.

### Сгенерировать фрагмент конфигурации
```bash
wpa_passphrase "OfficeWiFi" "StrongPass123"
```

### Пример конфига
Файл `/etc/wpa_supplicant/wpa_supplicant.conf`:
```text
ctrl_interface=/run/wpa_supplicant
update_config=1
country=RU

network={
    ssid="OfficeWiFi"
    psk=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
}
```

### Подключение через консоль
```bash
sudo wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
sudo dhclient wlan0
```

### Проверка
```bash
ip addr show wlan0
ip route
ping -c 3 8.8.8.8
```

## Введение в `iptables`

`iptables` управляет правилами обработки пакетов в ядре Linux.

Основные таблицы:
- `filter` - фильтрация трафика;
- `nat` - преобразование адресов;
- `mangle` - изменение полей пакета и маркировка.

### Посмотреть текущие правила
```bash
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
sudo iptables -t mangle -L -n -v
```

## Базовые правила фильтрации

### Разрешить уже установленные соединения
```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

### Разрешить SSH
```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

### Разрешить ICMP
```bash
sudo iptables -A INPUT -p icmp -j ACCEPT
```

### Установить политику по умолчанию
```bash
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
```

## NAT и `MASQUERADE`

### Включить IP-форвардинг
```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Для постоянной настройки:
```text
net.ipv4.ip_forward = 1
```

### Пример `MASQUERADE` для выхода локальной сети в интернет
Предположим:
- `eth0` смотрит во внешнюю сеть;
- `eth1` подключён к внутренней сети `192.168.50.0/24`.

```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o eth1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

Когда использовать `MASQUERADE`:
- если внешний адрес меняется динамически;
- если хост выполняет роль простого шлюза.

### Пример `SNAT`
```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to-source 203.0.113.10
```

Это полезно, когда внешний IP статический.

### Пример `DNAT`
```bash
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 8080 -j DNAT --to-destination 192.168.50.10:80
```

Это перенаправляет внешний трафик на внутренний сервер.

## Таблица `mangle`

`mangle` используется для маркировки пакетов и изменения некоторых параметров трафика.

### Пример маркировки трафика
```bash
sudo iptables -t mangle -A PREROUTING -p tcp --dport 443 -j MARK --set-mark 10
```

Практические сценарии:
- policy routing;
- QoS и приоритизация;
- выделение нужного трафика для последующей обработки.

## Сохранение правил

На Debian/Ubuntu часто используют:
```bash
sudo apt install -y iptables-persistent
sudo netfilter-persistent save
```

Или сохраняют вручную:
```bash
sudo iptables-save > rules.v4
```

## Кратко про `nftables`

Во многих современных системах `nftables` постепенно заменяет `iptables`.

Почему это важно:
- это современный встроенный механизм фильтрации пакетов;
- он объединяет возможности старых таблиц в более цельную модель;
- на новых системах полезно понимать хотя бы базовый синтаксис.

### Посмотреть текущий ruleset
```bash
sudo nft list ruleset
```

### Простейший пример
```bash
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add rule inet filter input ct state established,related accept
sudo nft add rule inet filter input tcp dport 22 accept
```

Практический вывод:
- если в инфраструктуре уже есть `nftables`, лучше не смешивать без необходимости два разных подхода;
- для сопровождения старых стендов знание `iptables` всё равно остаётся полезным.

## Базовые средства маршрутизации и диагностики

### `ss`
`ss` часто удобнее и современнее, чем `netstat`.

Показать слушающие сокеты:
```bash
ss -tulpn
```

Показать активные TCP-соединения:
```bash
ss -tan
```

### `ip route`
Показать таблицу маршрутизации:
```bash
ip route
```

Добавить маршрут:
```bash
sudo ip route add 10.50.0.0/24 via 192.168.10.1 dev eth0
```

### `ip rule`
Показать policy routing rules:
```bash
ip rule show
```

Пример правила policy routing:
```bash
sudo ip rule add from 192.168.50.0/24 table 100
```

### `ip neigh`
Показать ARP или neighbour cache:
```bash
ip neigh show
```

Это полезно, когда нужно:
- понять, видит ли хост соседей по L2;
- проверить MAC-адрес шлюза;
- разобраться с проблемами ARP или ND.

## `bridge`, `bond`, `vlan`

### `bridge`
`bridge` нужен, когда несколько интерфейсов нужно объединить на уровне L2.

Пример в `netplan`:
```yaml
network:
  version: 2
  ethernets:
    eth0: {}
    eth1: {}
  bridges:
    br0:
      interfaces: [eth0, eth1]
      addresses:
        - 192.168.100.10/24
      routes:
        - to: default
          via: 192.168.100.1
```

### `bond`
`bond` используют для отказоустойчивости или агрегирования каналов.

Пример:
```yaml
network:
  version: 2
  ethernets:
    eno1: {}
    eno2: {}
  bonds:
    bond0:
      interfaces: [eno1, eno2]
      parameters:
        mode: active-backup
      addresses:
        - 192.168.200.10/24
```

### `vlan`
`vlan` позволяет работать с tagged-сетями.

Пример:
```yaml
network:
  version: 2
  ethernets:
    eth0: {}
  vlans:
    vlan100:
      id: 100
      link: eth0
      addresses:
        - 10.100.0.10/24
```

Практический смысл:
- `bridge` часто нужен для виртуализации и контейнеров;
- `bond` полезен для отказоустойчивых серверов;
- `vlan` нужен в сегментированных корпоративных сетях.

## `dnsmasq` для локального DHCP и DNS

`dnsmasq` удобен как лёгкий сервис для:
- локального DNS-кеша;
- небольшой DHCP-раздачи;
- тестовых стендов и лабораторий.

### Установка
```bash
sudo apt install -y dnsmasq
```

### Пример простого конфига
Файл `/etc/dnsmasq.d/lab.conf`:
```text
interface=eth1
bind-interfaces
dhcp-range=192.168.50.100,192.168.50.200,12h
dhcp-option=option:router,192.168.50.1
dhcp-option=option:dns-server,192.168.50.1
address=/lab.local/192.168.50.10
```

### Проверка и запуск
```bash
sudo dnsmasq --test
sudo systemctl restart dnsmasq
```

Это полезно, когда нужно:
- быстро поднять тестовую сеть;
- раздать адреса внутренним клиентам;
- настроить локальные имена без полноценного DNS-сервера.

## `iperf3` для измерения пропускной способности

`iperf3` помогает измерить скорость между двумя узлами.

### Запустить сервер
```bash
iperf3 -s
```

### Запустить клиент
```bash
iperf3 -c 192.168.10.10
```

### Тест в несколько потоков
```bash
iperf3 -c 192.168.10.10 -P 4
```

### Обратное направление
```bash
iperf3 -c 192.168.10.10 -R
```

## `tcpdump` для захвата трафика

### Посмотреть трафик на интерфейсе
```bash
sudo tcpdump -i eth0
```

### Фильтр по порту
```bash
sudo tcpdump -i eth0 port 443
```

### Фильтр по хосту
```bash
sudo tcpdump -i eth0 host 192.168.10.50
```

### Сохранить дамп в файл
```bash
sudo tcpdump -i eth0 -w capture.pcap
```

Это полезно для:
- поиска сетевых проблем;
- проверки NAT и маршрутизации;
- анализа приложений в Wireshark.

## `netstat`

`netstat` считается устаревающим инструментом, но его всё ещё часто встречают на старых хостах и в инструкциях.

### Посмотреть открытые соединения
```bash
netstat -tunap
```

### Посмотреть таблицу маршрутизации
```bash
netstat -rn
```

Практически полезно знать, что в современных системах часто вместо него используют:
- `ss` для сокетов;
- `ip route` для маршрутов.

## `iptraf-ng`

`iptraf-ng` даёт интерактивную картину сетевой активности в терминале.

### Установка
```bash
sudo apt install -y iptraf-ng
```

### Запуск
```bash
sudo iptraf-ng
```

Что можно смотреть:
- загрузку интерфейсов;
- активные соединения;
- распределение трафика;
- статистику по хостам и портам.

## Практический сценарий
1. Настроить сетевой интерфейс через `nmcli` или `netplan`.
2. Подключить Wi-Fi через `wpa_supplicant` на тестовой машине.
3. Проверить адресацию, сокеты и маршруты через `ip`, `ss`, `netstat`.
4. Настроить базовый `iptables`-файрвол.
5. Включить NAT через `MASQUERADE`.
6. Добавить пример правила `mangle`.
7. Посмотреть текущий ruleset в `nftables`.
8. Подготовить пример `bridge`, `bond` или `vlan`-конфига.
9. Поднять тестовый `dnsmasq` для лабораторной сети.
10. Проверить доступность и маршрутизацию.
11. Замерить пропускную способность через `iperf3`.
12. Снять трафик через `tcpdump`.
13. Посмотреть активность в `iptraf-ng`.

## Типичные ошибки
- применять сетевую конфигурацию по SSH без возможности отката;
- перепутать внешний и внутренний интерфейсы в правилах NAT;
- включить `MASQUERADE`, но забыть про `ip_forward`;
- ставить политику `DROP` до разрешающих правил;
- одновременно путать `iptables` и `nftables` в одной схеме без понимания активного backend;
- настраивать `vlan`, `bridge` или `bond` без проверки поддержки со стороны коммутатора и сети;
- использовать `tcpdump` без фильтров и получать слишком много шума;
- считать `netstat` единственным актуальным инструментом, игнорируя `ss` и `ip`.

## Мини-практика
1. Настройте один интерфейс через `nmcli`.
2. Подготовьте пример `netplan`-конфига для DHCP и статического адреса.
3. Соберите `wpa_supplicant.conf` для тестовой Wi-Fi-сети.
4. Добавьте правила `iptables` для SSH и `ESTABLISHED,RELATED`.
5. Настройте `MASQUERADE` для внутренней сети.
6. Добавьте одно правило `mangle` с маркировкой пакетов.
7. Посмотрите таблицу маршрутов через `ip route`, правила через `ip rule`, соседей через `ip neigh`.
8. Проверьте сокеты через `ss`.
9. Подготовьте пример `vlan`, `bridge` или `bond`-конфига.
10. Настройте тестовый `dnsmasq`.
11. Проверьте канал через `iperf3`.
12. Снимите трафик через `tcpdump`.
13. Посмотрите соединения и маршруты через `netstat`.
14. Откройте `iptraf-ng` и определите самые активные соединения.

## Ожидаемый результат
После модуля сотрудник должен уметь настраивать сеть через `nmcli`, `netplan` и `wpa_supplicant`, понимать базовые правила `iptables` и `nftables`, разбираться в маршрутизации и сетевых интерфейсах, а также использовать типовые инструменты диагностики и мониторинга сетей.
