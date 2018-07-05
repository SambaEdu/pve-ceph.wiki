A faire sur le switch 8G :

* Switch 1 : réseau SN (ceph) à 8 ports

* Switch 2 : réseau SN (ceph) à 4 ports et réseau Sync à 4 ports (synchro proxmox)

 

Pensez à changer l’adresse ip et le hostname des switchs pour les mettre en conformité avec votre réseau.

Pensez à flasher vos switchs en vers YA.16.05.0008 pour switch J997A

Il faut que vous définissiez un identifiant et un mot de passe pour vos switchs

(password manager user-name Admin en cli)

 

Seul le vlan 1 gestion est transmis aux autres switchs du réseau pour permettre la gestion des switchs et des logs à distance. Il est possible que l’on doive rajouter l’ip igmp sur le vlan 98.

J’ai mis un exemple de configuration avec serveur sntp et rsyslog externe (ce qui est le cas chez moi)

 
`switch 2 galilee.txt`

`; J9774A Configuration Editor; Created on release #YA.16.05.0008`
`; Ver #12:00.04.19.02.13.98.82.34.61.18.28.f3.84.9c.63.ff.37.27:06`
`hostname "RGA-SRV-SW2"`
`logging 192.168.1.99`
`logging facility local0`
`timesync sntp`
`sntp unicast`
`sntp server priority 1 192.168.1.99`
`time timezone 120`
`snmp-server community "public" unrestricted`
`snmp-server location "A029BIS"`
`vlan 1`
   `name "Gestion"`
   `no untagged 1-8`
   `untagged 9-10`
   `ip address 192.168.1.238 255.255.255.0`
   `exit`
`vlan 98`
   `name "SN"`
   `untagged 1-4`
   `no ip address`
   `exit`
`vlan 99`
   `name "Sync"`
   `untagged 5-8`
   `no ip address`
   `exit`
`no dhcp config-file-update`
`no dhcp image-file-update`
`no dhcp tr69-acs-url`
`activate software-update disable`
`activate provision disable`
`password manager`


switch 1 base.txt

; J9774A Configuration Editor; Created on release #YA.16.05.0008
; Ver #12:00.04.19.02.13.98.82.34.61.18.28.f3.84.9c.63.ff.37.27:06
hostname "RGA-SRV-SW1"
snmp-server community "public" unrestricted
snmp-server location "A029BIS"
vlan 1
   name "Gestion"
   no untagged 1-8
   untagged 9-10
   ip address 192.168.1.239 255.255.255.0
   exit
vlan 98
   name "SN"
   untagged 1-8
   no ip address
   exit
vlan 99
   name "Sync"
   no ip address
   exit
no dhcp config-file-update
no dhcp image-file-update
no dhcp tr69-acs-url
activate software-update disable
activate provision disable
password manager


switch 1 galilee.txt

; J9774A Configuration Editor; Created on release #YA.16.05.0008
; Ver #12:00.04.19.02.13.98.82.34.61.18.28.f3.84.9c.63.ff.37.27:06
hostname "RGA-SRV-SW1"
logging 192.168.1.99
logging facility local0
timesync sntp
sntp unicast
sntp server priority 1 192.168.1.99
time timezone 120
snmp-server community "public" unrestricted
snmp-server location "A029BIS"
vlan 1
   name "Gestion"
   no untagged 1-8
   untagged 9-10
   ip address 192.168.1.239 255.255.255.0
   exit
vlan 98
   name "SN"
   untagged 1-8
   no ip address
   exit
vlan 99
   name "Sync"
   no ip address
   exit
no dhcp config-file-update
no dhcp image-file-update
no dhcp tr69-acs-url
activate software-update disable
activate provision disable
password manager


switch 2 base.txt

; J9774A Configuration Editor; Created on release #YA.16.05.0008
; Ver #12:00.04.19.02.13.98.82.34.61.18.28.f3.84.9c.63.ff.37.27:06
hostname "RGA-SRV-SW2"
snmp-server community "public" unrestricted
snmp-server location "A029BIS"
vlan 1
   name "Gestion"
   no untagged 1-8
   untagged 9-10
   ip address 192.168.1.238 255.255.255.0
   exit
vlan 98
   name "SN"
   untagged 1-4
   no ip address
   exit
vlan 99
   name "Sync"
   untagged 5-8
   no ip address
   exit
no dhcp config-file-update
no dhcp image-file-update
no dhcp tr69-acs-url
activate software-update disable
activate provision disable
password manager
`