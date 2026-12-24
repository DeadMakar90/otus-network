# Топология

![](img/topology.png)


## Часть 1. Создание и настройка сети

# Таблица адресации

| Устройство | Интерфейс | IP-адрес | Маска подсети |
| --- | --- | --- | --- |
| S1  | VLAN 1 | 192.168.1.11 | 255.255.255.0 |
| S2  | VLAN 1 | 192.168.1.12 | 255.255.255.0 |
| PC-A | NIC | 192.168.1.1 | 255.255.255.0 |
| PC-B | NIC | 192.168.1.2 | 255.255.255.0 |

Сеть создана в соответствии с топологией
Настройки ПК:

![](img/pc1.png)
![](img/pc2.png)

1. Инициализация, сброс и перезагрузка комммутаторов:

```
Switch#show flash
Directory of flash:/

    1  -rw-     4670455          <no date>  2960-lanbasek9-mz.150-2.SE4.bin

64016384 bytes total (59345929 bytes free)

Switch#erase startup-config
Erasing the nvram filesystem will remove all configuration files! Continue? \[confirm\]y\[OK\]
Erase of nvram: complete
%SYS-7-NV_BLOCK_INIT: Initialized the geometry of nvram
Switch#reload
Proceed with reload? \[confirm\]yC2960 Boot Loader (C2960-HBOOT-M) Version 12.2(25r)FX, RELEASE SOFTWARE (fc4)
Cisco WS-C2960-24TT (RC32300) processor (revision C0) with 21039K bytes of memory.
2960-24TT starting...
Base ethernet MAC Address: 000D.BD3A.A9DB
Xmodem file system is available.
Initializing Flash...
flashfs\[0\]: 1 files, 0 directories
flashfs\[0\]: 0 orphaned files, 0 orphaned directories
flashfs\[0\]: Total bytes: 64016384
flashfs\[0\]: Bytes used: 4670455
flashfs\[0\]: Bytes available: 59345929
flashfs\[0\]: flashfs fsck took 1 seconds.
...done Initializing Flash.

Boot Sector Filesystem (bs:) installed, fsid: 3
Parameter Block Filesystem (pb:) installed, fsid: 4

Loading "flash:/2960-lanbasek9-mz.150-2.SE4.bin"...
########################################################################## \[OK\]
Smart Init is enabled
smart init is sizing iomem
TYPE MEMORY_REQ
TOTAL: 0x00000000
Rounded IOMEM up to: 0Mb.
Using 6 percent iomem. \[0Mb/512Mb\]

Restricted Rights Legend
Use, duplication, or disclosure by the Government is
subject to restrictions as set forth in subparagraph
(c) of the Commercial Computer Software - Restricted
Rights clause at FAR sec. 52.227-19 and subparagraph
(c) (1) (ii) of the Rights in Technical Data and Computer
Software clause at DFARS sec. 252.227-7013.
cisco Systems, Inc.
170 West Tasman Drive
San Jose, California 95134-1706
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: <http://www.cisco.com/techsupport>
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen
Initializing flashfs...
fsck: Disable shadow buffering due to heap fragmentation.
flashfs\[2\]: 2 files, 1 directories
flashfs\[2\]: 0 orphaned files, 0 orphaned directories
flashfs\[2\]: Total bytes: 32514048
flashfs\[2\]: Bytes used: 11952128
flashfs\[2\]: Bytes available: 20561920
flashfs\[2\]: flashfs fsck took 2 seconds.
flashfs\[2\]: Initialization complete....done Initializing flashfs.
Checking for Bootloader upgrade..
Boot Loader upgrade not required (Stage 2)
POST: CPU MIC register Tests : Begin
POST: CPU MIC register Tests : End, Status Passed
POST: PortASIC Memory Tests : Begin
POST: PortASIC Memory Tests : End, Status Passed
POST: CPU MIC interface Loopback Tests : Begin
POST: CPU MIC interface Loopback Tests : End, Status Passed
POST: PortASIC RingLoopback Tests : Begin
POST: PortASIC RingLoopback Tests : End, Status Passed
POST: PortASIC CAM Subsystem Tests : Begin
POST: PortASIC CAM Subsystem Tests : End, Status Passed
POST: PortASIC Port Loopback Tests : Begin
POST: PortASIC Port Loopback Tests : End, Status Passed
Waiting for Port download...Complete

This product contains cryptographic features and is subject to United
States and local country laws governing import, export, transfer and
use. Delivery of Cisco cryptographic products does not imply
third-party authority to import, export, distribute or use encryption.
Importers, exporters, distributors and users are responsible for
compliance with U.S. and local country laws. By using this product you
agree to comply with applicable laws and regulations. If you are unable
to comply with U.S. and local laws, return this product immediately.
A summary of U.S. laws governing Cisco cryptographic products may be found at:
<http://www.cisco.com/wwl/export/crypto/tool/stqrg.html>
If you require further assistance please contact us by sending email to
<export@cisco.com>.
cisco WS-C2960-24TT-L (PowerPC405) processor (revision B0) with 65536K bytes of memory.
Processor board ID FOC1010X104
Last reset from power-on
1 Virtual Ethernet interface
24 FastEthernet interfaces
2 Gigabit Ethernet interfaces
The password-recovery mechanism is enabled.
64K bytes of flash-simulated non-volatile configuration memory.
Base ethernet MAC Address : 00:0D:BD:3A:A9:DB
Motherboard assembly number : 73-10390-03
Power supply part number : 341-0097-02
Motherboard serial number : FOC10093R12
Power supply serial number : AZS1007032H
Model revision number : B0
Motherboard revision number : B0
Model number : WS-C2960-24TT-L
System serial number : FOC1010X104
Top Assembly Part Number : 800-27221-02
Top Assembly Revision Number : A0
Version ID : V02
CLEI Code Number : COM3L00BRA
Hardware Board Revision Number : 0x01

Switch  Ports Model            SW Version     SW Image

------ ----- -----            ----------     ----------

*    1 26     WS-C2960-24TT-L 15.0(2)SE4     C2960-LANBASEK9-M

Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: <http://www.cisco.com/techsupport>
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen

Press RETURN to get started!
```

2. Базовые параметры каждого коммутатора

Настройка имен:
```
Switch>en
Switch#conf t

Enter configuration commands, one per line. End with CNTL/Z.

Switch(config)#hostname S1
S1(config)#no ip domain-lookup
```
Настройка адресации:
```
S1(config)#int vl 1
S1(config-if)#ip a 192.168.1.11 255.255.255.0
S1(config-if)#no sh
```
Назначение паролей:
```
S1(config)#service password-encryption
S1(config)#line vty 0 4
S1(config-line)#pass cisco
S1(config-line)#login
S1(config-line)#line con 0
S1(config-line)#pass cisco
S1(config-line)#logging syn
S1(config)#enable secret class
```

## Часть 2. Таблицы MAC-адресов
Вывод mac-адресов ПК:
MAC-адрес компьютера PC-A: 0060.47A4.6B49
MAC-адрес компьютера PC-B: 0090.2127.0248

Вывод mac-адресов портов Fa 0/1:

МАС-адрес коммутатора S1 Fast Ethernet 0/1: 0030.a3a1.6b01

МАС-адрес коммутатора S2 Fast Ethernet 0/1: 0005.5e45.2601

  Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0030.a3a1.6b01    DYNAMIC     Fa0/1

Вопрос: Записаны ли в таблице МАС-адресов какие-либо МАС-адреса?

Ответ: Да

Вопрос: Какие МАС-адреса записаны в таблице? С какими портами коммутатора они сопоставлены и каким устройствам принадлежат?

Ответ: В таблице записан MAC-адрес соседнего коммутатора. Сопоставлен с портом Fa0/1 и принадлежит коммутатору S1

Вопрос: Если вы не записали МАС-адреса сетевых устройств в шаге 1, как можно определить, каким устройствам принадлежат МАС-адреса, используя только выходные данные команды show mac address-table? Работает ли это решение в любой ситуации?

Вопрос: Если вы не записали МАС-адреса сетевых устройств в шаге 1, как можно определить, каким устройствам принадлежат МАС-адреса, используя только выходные данные команды show mac address-table? Работает ли это решение в любой ситуации?

Ответ: При помощи команды show mac address-table можно определить, к какому порту подключено устройство, после чего можно либо по физике, либо по схеме (при ей наличии) посмотреть, какое устройство подключено к этому порту коммутатора. Так же можно узнать, какое устройство подключено к этому порту, если есть предстваление, какому устройству принадлежит mac-адрес. Данное решение не совсем рабочее, т.к mac адреса далеко не всегда есть на схемах (ни разу не видел), иногда mac адреса устройст могут быть "кривые" после различных манипуляций с прошивками и т.д.

## Часть 3. Сборс таблицы mac-адресов
Сброс таблицы mac-адресов и повторный вывод таблицы:

Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

Вопрос: Указаны ли в таблице МАС-адресов адреса для VLAN 1? Указаны ли другие МАС-адреса?

Ответ: Нет

Вопрос: Появились ли в таблице МАС-адресов новые адреса спустя 10 секунд?

Ответ: Да


## Часть 4. С компьютера PC-B отправляю эхо-запросы устройствам в сети и смотрю таблицу МАС-адресов коммутатора

1. На компьютере PC-B откройте командную строку и еще раз введите команду arp -a
```
C:\\>arp -a
No ARP Entries Foun
```
Вопрос: Не считая адресов многоадресной и широковещательной рассылки, сколько пар IP- и МАС-адресов устройств было получено через протокол ARP?

Ответ: 0

1. Из командной строки PC-B отправляю эхо-запросы на компьютер PC-A, а также коммутаторы S1 и S2.

Вопрос: От всех ли устройств получены ответы?

Ответ: Да

1. Подключившись через консоль к коммутатору S2, ввожу команду show mac address-table.

Вопрос: Добавил ли коммутатор в таблицу МАС-адресов дополнительные МАС-адреса? Если да, то какие адреса и устройства?

Ответ: Да. Появились MAC-адреса компьютера PC-A, PC-B и S1

1. На компьютере PC-B откройте командную строку и еще раз введите команду arp -a.
```
C:\\>arp -a
Internet Address Physical Address Type
  Internet Address      Physical Address      Type
  192.168.1.2           0090.2127.0248        dynamic
  192.168.1.11          00e0.8f30.599b        dynamic
  192.168.1.12          0090.2bba.dee3        dynamic
```
Вопрос: Появились ли в ARP-кэше компьютера PC-B дополнительные записи для всех сетевых устройств, которым были отправлены эхо-запросы?

Ответ: Да

