# Отчет по лабораторной работе №7

**Тема:** Layer 2 Security  
**Выполнили:** Боброва,Зернова,Сковпень гр. 439  
**Специальность:** 09.02.06 «Сетевое и системное администрирование»

## Топология сети

![topologyl7.jpg](srin7/topologyl7.jpg)

### Таблица топологии (по фото)

| Устройство | Модель | Интерфейс | Подключено к | Интерфейс соседа | Назначение |
|---|---|---|---|---|---|
| MSW1 | 3650-24PS | Gi1/0/24 | MSW2 | Gi1/0/24 | Магистральный канал (trunk) |
| MSW2 | 3650-24PS | Gi1/0/24 | MSW1 | Gi1/0/24 | Магистральный канал (trunk) |
| MSW2 | 3650-24PS | Gi1/0/1 | IP Phone0 | телефонный порт | Голосовой VLAN 20 + данные VLAN 10 |
| MSW2 | 3650-24PS | Gi1/0/2 | PC2 | Fa0 | Access VLAN 10 |
| MSW2 | 3650-24PS | Gi1/0/3 | PC1 | Fa0 | Access VLAN 10 |
| IP Phone0 | 7960 | порт PC | PC0 | Fa0 | Данные PC0 через телефон |

## Краткое описание выполненных настроек

В ходе лабораторной работы была настроена защита канального уровня:

- защита магистральных портов от VLAN Hopping: отключение DTP (`switchport nonegotiate`), Native VLAN 99, ограничение разрешённых VLAN (`10,20`);
- изоляция неиспользуемых портов в VLAN 999 (BlackHole) с административным отключением;
- Port Security с привязкой MAC-адресов и режимом нарушения `restrict`;
- DHCP Snooping для защиты от поддельных DHCP-серверов;
- PortFast, BPDU Guard и Root Guard для защиты топологии STP.

*для того чтобы отчёт не занимал десятки страниц однотипным текстом, листинг портов сокращён. Все порты с Gi1/0/4 по Gi1/0/23 (и Gi1/1/1–4 на MSW2) имеют идентичную конфигурацию: изоляция в VLAN 999, отключение DTP и административное выключение. В листингах ниже показана настройка одного из таких портов в качестве примера.*

## Таблица VLAN и назначения портов

| Коммутатор | Порт | Режим | VLAN | Native VLAN | Разрешённые VLAN | Примечание |
|---|---|---|---|---|---|---|
| MSW1 | Gi1/0/24 | trunk | — | 99 | 10,20 | Магистраль к MSW2 |
| MSW2 | Gi1/0/24 | trunk | — | 99 | 10,20 | Магистраль к MSW1 |
| MSW2 | Gi1/0/1 | access + voice | 10 | — | — | IP Phone0, voice VLAN 20 |
| MSW2 | Gi1/0/2 | access | 10 | — | — | PC2 |
| MSW2 | Gi1/0/3 | access | 10 | — | — | PC1 |
| MSW1 | Gi1/0/1–23 | access | 999 | — | — | Неиспользуемые порты, shutdown |
| MSW2 | Gi1/0/4–23 | access | 999 | — | — | Неиспользуемые порты, shutdown |

## Таблица Port Security на MSW2

| Порт | VLAN доступа | Voice VLAN | Maximum | MAC-адрес | Violation | Защита STP | DHCP Snooping limit |
|---|---|---|---|---|---|---|---|
| Gi1/0/1 | 10 | 20 | 3 | `0050.0F33.3812` | restrict | PortFast, BPDU Guard | 4 |
| Gi1/0/2 | 10 | — | 1 | sticky | restrict | PortFast, BPDU Guard | 4 |
| Gi1/0/3 | 10 | — | 1 | sticky | restrict | PortFast, BPDU Guard | 4 |

## Таблица DHCP Snooping

| Устройство | Команда / порт | Значение |
|---|---|---|
| MSW1 | `ip dhcp snooping vlan 10,20` | DHCP Snooping включён для VLAN 10 и 20 |
| MSW1 | `ip dhcp snooping` | Глобальное включение |
| MSW1 | Gi1/0/24 | `ip dhcp snooping trust` |
| MSW2 | `ip dhcp snooping vlan 10,20` | DHCP Snooping включён для VLAN 10 и 20 |
| MSW2 | `ip dhcp snooping` | Глобальное включение |
| MSW2 | Gi1/0/24 | `ip dhcp snooping trust` |
| MSW2 | Gi1/0/1–3 | `ip dhcp snooping limit rate 4` |

## Таблица защиты STP

| Устройство | Порт | Настройка | Назначение |
|---|---|---|---|
| MSW1 | глобально | `spanning-tree mode pvst` | Режим PVST |
| MSW1 | глобально | `spanning-tree vlan 1-4094 priority 24576` | MSW1 — корневой мост |
| MSW1 | Gi1/0/24 | `spanning-tree guard root` | Защита от появления нового корня на магистрали |
| MSW2 | Gi1/0/1–3 | `spanning-tree portfast` | Быстрый переход access-портов в forwarding |
| MSW2 | Gi1/0/1–3 | `spanning-tree bpduguard enable` | Блокировка порта при получении BPDU от оконечного устройства |

## Конфигурация MSW1

```text
hostname MSW1
!
ip dhcp snooping vlan 10,20
ip dhcp snooping
!
no ip domain-lookup
!
spanning-tree mode pvst
spanning-tree vlan 1-4094 priority 24576
!
! Пример настройки неиспользуемого порта
! (порты Gi1/0/1 - Gi1/0/23 и Gi1/1/1 - Gi1/1/4 настроены аналогично)
interface GigabitEthernet1/0/1
 switchport access vlan 999
 switchport mode access
 switchport nonegotiate
 shutdown
!
interface GigabitEthernet1/0/24
 ip dhcp snooping trust
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20
 switchport mode trunk
 switchport nonegotiate
 spanning-tree guard root
!
interface Vlan1
 no ip address
 shutdown
!
ip classless
!
line con 0
 logging synchronous
!
line aux 0
!
line vty 0 4
 login
!
end
```

## Конфигурация MSW2

```text
hostname MSW2
!
ip dhcp snooping vlan 10,20
ip dhcp snooping
!
no ip domain-lookup
!
spanning-tree mode pvst
!
interface GigabitEthernet1/0/1
 ip dhcp snooping limit rate 4
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
 switchport port-security
 switchport port-security maximum 3
 switchport port-security violation restrict
 switchport port-security mac-address 0050.0F33.3812
 switchport protected
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface GigabitEthernet1/0/2
 ip dhcp snooping limit rate 4
 switchport access vlan 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 switchport protected
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface GigabitEthernet1/0/3
 ip dhcp snooping limit rate 4
 switchport access vlan 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 switchport protected
 spanning-tree portfast
 spanning-tree bpduguard enable
!
! Пример настройки неиспользуемого порта
! (порты Gi1/0/4 - Gi1/0/23 и Gi1/1/1 - Gi1/1/4 настроены аналогично)
interface GigabitEthernet1/0/4
 switchport access vlan 999
 switchport mode access
 switchport nonegotiate
 shutdown
!
interface GigabitEthernet1/0/24
 ip dhcp snooping trust
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20
 switchport mode trunk
 switchport nonegotiate
!
interface Vlan1
 no ip address
 shutdown
!
ip classless
!
line con 0
 logging synchronous
!
line aux 0
!
line vty 0 4
 login
!
end
```

## Итоговая таблица проверки

| Механизм | Где настроен | Результат |
|---|---|---|
| Отключение DTP | MSW1, MSW2, магистральные и неиспользуемые порты | `switchport nonegotiate` |
| Native VLAN 99 | MSW1 Gi1/0/24, MSW2 Gi1/0/24 | Трафик native VLAN отделён от пользовательских VLAN |
| Ограничение VLAN на trunk | MSW1 Gi1/0/24, MSW2 Gi1/0/24 | Разрешены только VLAN 10,20 |
| Изоляция неиспользуемых портов | VLAN 999 + `shutdown` | Порты административно отключены |
| Port Security | MSW2 Gi1/0/1–3 | Привязка MAC, violation restrict |
| DHCP Snooping | MSW1, MSW2 | Доверенный порт — Gi1/0/24 |
| Root Guard | MSW1 Gi1/0/24 | Защита корневого моста |
| PortFast + BPDU Guard | MSW2 Gi1/0/1–3 | Защита оконечных портов |