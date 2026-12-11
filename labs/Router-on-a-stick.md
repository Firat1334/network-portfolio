# Router-on-a-Stick ile Inter-VLAN Routing Uygulaması

Bu laboratuvar çalışmasında, farklı VLAN'lara (Sanal Yerel Alan Ağları) ayrılmış cihazların **Router-on-a-Stick** yöntemi kullanılarak birbirleriyle ve yönetim ağıyla haberleşmesi sağlanmıştır.

## Ağ Topolojisi ve Bileşenler

Topolojide **1 adet Router** ve **2 adet Layer 2 Switch** kullanılmıştır:
* **Switch1:** VLAN 10 istemcilerinin (PC0, PC2, PC5) bağlı olduğu ve Router0 ile trunk bağlantısını sağlayan anahtardır.
* **Switch2:** VLAN 20 istemcilerinin (PC1, PC3, PC4) bağlı olduğu ve Switch1 ile trunk bağlantısı üzerinden haberleşen anahtardır.
* **Router0:** Fiziksel tek bir arayüz (`GigabitEthernet0/1`) üzerinden oluşturulan alt arayüzler (sub-interfaces) aracılığıyla VLAN'lar arası yönlendirme (Inter-VLAN Routing) işlemini gerçekleştirir.

## IP Adresleme ve VLAN Tablosu

Ağda **VLAN 10**, **VLAN 20** ve yönetim/native ağı olarak **VLAN 99** yapılandırılmıştır.

| VLAN ID | Ağ Adresi | Alt Arayüz (Router0) | Varsayılan Ağ Geçidi (Gateway) | Cihazlar / Yönetim IP'leri |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `192.168.10.0/24` | `G0/1.10` | `192.168.10.1` | PC0, PC2, PC5 |
| **VLAN 20** | `192.168.20.0/24` | `G0/1.20` | `192.168.20.1` | PC1, PC3, PC4 |
| **VLAN 99** | `192.168.99.0/24` | `G0/1.33` | `192.168.99.1` | Switch1 (`192.168.99.2/24`)<br>Switch2 (`192.168.99.3/24`) |

> **Not:** Topolojide VLAN 99 için alt arayüz numarası `G0/1.33` olarak tanımlanmış olup `encapsulation dot1Q 99` komutu ile VLAN 99 trafiğini işlemektedir.

## Yapılandırma Özeti

1. **VLAN Oluşturma ve Port Atamaları:** Switch1 ve Switch2 üzerinde VLAN 10, 20 ve 99 tanımlandı. İstemci portları `access` moduna alınarak ilgili VLAN'lara atandı.
2. **Trunk Bağlantıları:** Switch1–Switch2 arası ve Switch1–Router0 (`G0/1`) arası portlar `trunk` moduna alınarak 802.1Q etiketli trafiğin geçişine izin verildi.
3. **Router Alt Arayüzleri (Sub-interfaces):** Router0'ın `G0/1` arayüzü aktif edilip (`no shutdown`), her VLAN için ayrı bir alt arayüz oluşturuldu ve ilgili VLAN ID'leri `encapsulation dot1Q` ile eşleştirilerek gateway IP adresleri atandı.
4. **Yönetim Arayüzleri (SVI):** Switch1 ve Switch2 üzerinde `interface vlan 99` oluşturularak uzaktan yönetim için IP adresleri ve varsayılan ağ geçidi (`ip default-gateway 192.168.99.1`) tanımlandı.
