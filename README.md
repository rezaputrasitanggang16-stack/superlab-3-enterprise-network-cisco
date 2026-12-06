# superlab-3-enterprise-network-cisco
# SuperLAB-3: Enterprise Campus, Security (ASA) & VoIP Network

Simulasi perancangan infrastruktur jaringan *enterprise* terpadu menggunakan **Cisco Packet Tracer**. Proyek ini menggabungkan arsitektur *campus switching* dengan ketersediaan tinggi (*EtherChannel* & *Multilayer Switching*), keamanan jaringan perimeter menggunakan **Cisco ASA 5505**, serta layanan komunikasi suara **VoIP (Cisco Call Manager Express)**[cite: 7].

## 📌 Arsitektur & Pembagian Segmen Jaringan

Topologi jaringan terbagi menjadi empat area fungsional utama:

1. **Campus Switching & Multi-VLAN (Segmen Kiri)**
   * **Distribution Layer:** Dua unit Multilayer Switch Cisco 3560-24PS (`Multilayer Switch0` dan `Multilayer Switch1`) terhubung ke `Router2 (ISR4331)` dan dikonfigurasi dengan **EtherChannel** untuk redundansi serta peningkatan *bandwidth*.
   * **Access Layer:** Dua unit Switch Cisco 2960-24TT (`Switch0` dan `Switch1`) menggunakan agregasi tautan ganda dan membagi klien ke dalam 4 segmen VLAN: **VLAN-5** (`PC2`, `PC3`), **VLAN-10** (`PC6`, `PC7`), **VLAN-15** (`PC0`, `PC1`), dan **VLAN-20** (`PC4`, `PC5`).
   * **Local Branch:** `Router3 (ISR4331)` melayani segmen klien lokal (`Laptop0`, `Laptop1`, dan `PC9`).

2. **WAN Backbone, Core Ring & Server Farm (Segmen Tengah Atas)**
   * **WAN Link:** Koneksi *point-to-point* Serial (`Se0/1/0`) menghubungkan `Router3` dan `Router4 (ISR4331)`.
   * **Redundant Core:** `Router4`, `Multilayer Switch2`, `Multilayer Switch3`, dan `Router0 (2811)` membentuk topologi cincin/mesh untuk menjaga *high availability*.
   * **Server Farm:** Terhubung ke `Multilayer Switch2` untuk melayani `Server1` dan `Server2`.

3. **Network Security & DMZ (Segmen Tengah Bawah)**
   * **Cisco ASA 5505 (`ASA0`):** Berfungsi sebagai *firewall perimeter* yang terhubung ke jaringan inti (`Et0/0`).
   * **Zone Isolation:** Memisahkan jaringan internal terlindungi (`PC10` pada `Et0/1` / *Inside*) dari server publik yang diisolasi dalam zona **DMZ** (`Server0` pada `Et0/2`).

4. **VoIP & IP Telephony (Segmen Kanan)**
   * **Call Manager Express (CME):** `Router0 (Cisco 2811)` bertindak sebagai pengontrol panggilan suara untuk segmen telepon IP.
   * **Voice & Data VLAN:** Tiga unit **Cisco IP Phone 7960** (`IP Phone0`–`2`) terhubung ke switch dan meneruskan koneksi jaringan secara *daisy-chain* ke tiga PC pengguna (`PC11`–`PC13`).

## 🛠️ Teknologi & Perangkat yang Digunakan

* **Simulator:** Cisco Packet Tracer
* **Perangkat:** Router (Cisco ISR4331, Cisco 2811), Multilayer Switch (Cisco 3560-24PS), Access Switch (Cisco 2960-24TT), Firewall (Cisco ASA 5505), Cisco IP Phone 7960, Server, dan PC/Laptop[cite: 7].
* **Konsep Jaringan:**
  * Multi-VLAN (`VLAN 5, 10, 15, 20`), Trunking (802.1Q) & Inter-VLAN Routing
  * Link Aggregation / EtherChannel (LACP / PAgP)
  * Cisco ASA Firewall (Security Levels, Inside/Outside/DMZ, NAT, ACL)
  * VoIP / Cisco Unified CME (Voice VLAN, DHCP Option 150, Dial-Peer)

## 📂 Cara Menggunakan

1. Clone atau unduh repository ini.
2. Buka file topologi (`.pkt`) menggunakan aplikasi **Cisco Packet Tracer** (versi 8.0 atau lebih baru).
3. Verifikasi status *EtherChannel*, tabel *routing*, kebijakan *firewall* pada `ASA0`, serta registrasi ekstensi pada `IP Phone0`–`2`[cite: 7].

---
**Author:** Reza Putra Sitanggang
