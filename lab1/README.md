# Таблица адресации

| Устройство | Интерфейс | IP-адрес / префикс |
| --- | --- | --- |
| S1  | VLAN 1 | 192.168.1.2 /24 |
| PC-A | NIC | 192.168.1.10 /24 |

# Часть 1

1. Подключен консольный кабель коммутатора к ПК

 Установлено консольное подключение кабелем

![console](img/sw-pc-console.png)

Вопрос: Почему нужно использовать консольное подключение для первоначальной настройки коммутатора? Почему нельзя подключиться к коммутатору через Telnet или SSH?

Ответ: Потому что изначально на устройстве нет настроенных сетевых интерфейсов, при помощи которых можно было бы установить соединение по протоколу TCP/IP
 
1. Вывод дефолтной конфигурации:
Switch#show running-config 
Building configuration...
````markdown
Current configuration : 1080 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
!
interface FastEthernet0/2

Switch#show running-config 
Building configuration...

Current configuration : 1080 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
!
interface FastEthernet0/2
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
````
Вопрос: Сколько интерфейсов FastEthernet имеется на коммутаторе 2960?

Ответ: 24

Вопрос: Сколько интерфейсов Gigabit Ethernet имеется на коммутаторе 2960?

Ответ: 2

Вопрос: Каков диапазон значений, отображаемых в vty-линиях?

Ответ: 0-15

1. Вывод startup-confing:
````
Switch#show startup-config 
startup-config is not present
````
Вопрос: Почему появляется это сообщение?

Ответ: Потому что для устройства нет сохранённого файла конфигурации.

1. Вывод конфигурации valn 1:
````
Switch#show interfaces vlan 1
Vlan1 is administratively down, line protocol is down
  Hardware is CPU Interface, address is 0001.c9bb.7112 (bia 0001.c9bb.7112)
  MTU 1500 bytes, BW 100000 Kbit, DLY 1000000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 21:40:21, output never, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     1682 packets input, 530955 bytes, 0 no buffer
     Received 0 broadcasts (0 IP multicast)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     563859 packets output, 0 bytes, 0 underruns
     0 output errors, 23 interface resets
     0 output buffer failures, 0 output buffers swapped out
````
Вопрос: Назначен ли IP-адрес сети VLAN 1?

Ответ: Нет

Вопрос: Какой MAC-адрес имеет SVI?

Ответ: 0001.c9bb.7112

Вопрос: Данный интерфейс включен?

Ответ: Нет

1. Вывод настроек ip vlan 1:
````
Switch#show ip interface vlan 1
Vlan1 is administratively down, line protocol is down
  Internet protocol processing disabled
````
Вопрос: Какие выходные данные вы видите?

Ответ: Интерфейс выключен, настроек ip нет.

1. Кабель подключен в порт fa0/6 и порт сетвой карты ПК

![fa0/6](img/sw-pc-fa06.png)

Вопрос: Какие выходные данные вы видите?

Ответ: Интерфейс выключен, протокол IP отключен.

Вопрос: Под управлением какой версии ОС Cisco IOS работает коммутатор?
````
Ответ: 15.0(2)SE4

Вопрос: Как называется файл образа системы?

Ответ: flash:c2960-lanbasek9-mz.150-2.SE4.bin

Вывод конфигурации порта fa0/6:
````
Switch#show interfaces fastEthernet 0/6
FastEthernet0/6 is up, line protocol is up (connected)
  Hardware is Lance, address is 0004.9a99.a006 (bia 0004.9a99.a006)
 BW 100000 Kbit, DLY 1000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s
  input flow-control is off, output flow-control is off
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     2357 packets output, 263570 bytes, 0 underruns

Вопрос: Интерфейс включен или выключен?

Ответ: Включен

Вопрос: Что нужно сделать, чтобы включить интерфейс?

Ответ: Перейти в режим глобальной конфигурации терминала (conf t), затем перейти в режим конфигурации интерфейса (int fa0/6), после чего ввести no shutdown

Вопрос: Какой MAC-адрес у интерфейса?

Ответ: 0004.9a99.a006

Вопрос: Какие настройки скорости и дуплекса заданы в интерфейсе?

Ответ: Full-duplex, 100Mb/s

1. 
Вопрос: Какое имя присвоено образу Cisco IOS?

Ответ: 2960-lanbasek9-mz.150-2.SE4.bin

# Часть 2

1. 
В режиме конфигурации выполнены команды:
````
no ip domain-lookup
hostname S1
service password-encryption
enable secret class
banner motd # Unauthorized access is strictly prohibited. #

Назначен ip адрес коммутатору s1:
````
s1(config)#interface vlan 1
s1(config-if)#ip a
s1(config-if)#ip address 192.168.1.2 255.255.255.0

Ограничиваю доступ через порт консоли с помощью пароля, использую пароль cisco в качестве пароля для входа в консоль в этом задании. Использую параметр logging synchronous, чтобы консольные сообщения не прерывали выполнение команд.
````
s1(config)#line console 0
s1(config-line)#pass line cisco
s1(config-line)#logging syn

Настраиваю каналы виртуального соединения для удалённого управления (vty), чтобы коммутатор разрешил подключение через telnet.
````
s1(config)#line vty 0 4
s1(config-line)#pass cisco
s1(config-line)#login

Вопрос: Для чего нужна команда login?

Ответ: Для настройки метода аутентификации.

1. Настроен ip адрес у ПК
![comp_ip](img/pc-ip.png)

Перевожу vlan1 в режим up
````
s1(config)#interface vlan 1
s1(config-if)#no shutdown 
s1(config-if)#
%LINK-5-CHANGED: Interface Vlan1, changed state to up
````
1. Проверка доступности коммутатора по ip
````
C:\>ping 192.168.1.2

Pinging 192.168.1.2 with 32 bytes of data:

Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
````
1. Подключение по telnet
![telnet](img/telten_cli.png)

Сохранение конфигурации:

````
s1#copy running-config startup-config 
Destination filename [startup-config]? 
Building configuration...
[OK]
s1#
