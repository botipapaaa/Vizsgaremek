# RuneEmpire

Minecraft multiplayer szerver hálózati infrastruktúra, Cisco Packet Tracer környezetben.

## Projekt

A projekt célja egy biztonságos és jól működő hálózat kialakítása a RuneEmpire Minecraft szerver számára.

A hálózat öt telephelyből áll:

* Budapest – központi iroda és szervertelephely
* Pécs – fejlesztői és üzemeltetési iroda
* Koppenhága  - első külföldi telephely
* Lyon - második külföldi szervertelephely
* Athén - harmadik külföldi szervertelephely

A telephelyek site-to-site VPN kapcsolaton keresztül kommunikálnak egymással.

## Használt technológiák

* Cisco Packet Tracer
* VLAN
* OSPF
* ACL
* NAT / PAT
* IPsec VPN
* Cisco ASA
* IPv4
* IPv6 előkészítés

## Hálózat

A hálózat több VLAN-ra van felosztva a szerverek, menedzsment, irodai gépek és vendég Wi-Fi elkülönítésére.

A főbb VLAN-ok:

| VLAN | Funkció            |
| ---- | ------------------ |
| 10   | Szerver / Publikus |
| 20   | Menedzsment        |
| 30   | Iroda              |
| 70   | Vendég Wi-Fi       |

## Eszközök

* Cisco 4331 router
* Cisco 2960 switch
* Cisco ASA tűzfal
* Server-PT
* AccessPoint-PT

## Projektcsapat

* Élő Botond
* Lippai Roland
* Kollár Dániel

## Dokumentáció

A részletes dokumentáció a repositoryban található.

A projekt vizsgaremek céljából készült.
