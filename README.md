# Laporan Praktikum Jarkom Modul 5
| Nama | NRP |
| ------------------ | ----------- |
| Anargya Shafa Setiyadi Putra | 5027251081 |
| Irsa Fairuza | 5027251115 |

## Topologi
<img width="1998" height="1544" alt="topologi" src="https://github.com/user-attachments/assets/2d1e871c-1920-4a5a-8233-dd34ca8dde17" />

## Soal 1
Pada soal ini kita membagi prefix 192.227.0.0/21 untuk 17 LAN dan 16 link antar-router dengan VLSM, memakai prefix terkecil yang muat untuk tiap subnetnya.

Tiap subnet butuh : **jumlah host + alamat network + alamat broadcast**. Dari situ kita cari blok 2ⁿ terkecil yang cukup. Alokasinya dari blok terbesar supaya alamat tiap blok sejajar.

**Contoh perhitungan (subnet Quarters, A5)**
- Host =500, tambah 1 gateway = **501 alamat useable**
- Tambah network dan broadcast = 503 alamat
- 2⁸ = 256 (kurang), 2⁹ = 512 (cukup), jadi host bits = 9 dan prefix = 32 − 9 = /23
- Network `192.227.0.0/23`, gateway `192.227.0.1`, dan broadcast `192.227.1.255`
- Kapasitas usable = 512 − 2 = 510, terpakai 501, sisa 9

**Tabel VLSM (17 LAN, urut)**
| Nama | Subnet | Network | Prefix | Gateway | Broadcast | IP terpakai | Sisa |
|---|---|---|---|---|---|---|---|
| A5 | Quarters | 192.227.0.0 | /23 | 192.227.0.1 | 192.227.1.255 | 501 | 9 |
| A12 | Comm-Net | 192.227.2.0 | /24 | 192.227.2.1 | 192.227.2.255 | 201 | 53 |
| A8 | Hangar-Crew | 192.227.3.0 | /25 | 192.227.3.1 | 192.227.3.127 | 101 | 25 |
| A15 | Sachiel | 192.227.3.128 | /26 | 192.227.3.129 | 192.227.3.191 | 56 | 6 |
| A31 | Medic | 192.227.3.192 | /27 | 192.227.3.193 | 192.227.3.223 | 27 | 3 |
| A11 | Relay-Node | 192.227.3.224 | /27 | 192.227.3.225 | 192.227.3.255 | 26 | 4 |
| A3 | Garden-Staff | 192.227.4.0 | /27 | 192.227.4.1 | 192.227.4.31 | 15 | 15 |
| A7 | Dock-Crew | 192.227.4.32 | /28 | 192.227.4.33 | 192.227.4.47 | 13 | 1 |
| A17 | Lab | 192.227.4.48 | /29 | 192.227.4.49 | 192.227.4.55 | 6 | 0 |
| A32 | Terminal | 192.227.4.56 | /29 | 192.227.4.57 | 192.227.4.63 | 4 | 2 |
| A22 | Cage | 192.227.4.64 | /29 | 192.227.4.65 | 192.227.4.71 | 4 | 2 |
| A29 | Dogma | 192.227.4.72 | /29 | 192.227.4.73 | 192.227.4.79 | 3 | 3 |
| A26 | Monolith | 192.227.4.80 | /29 | 192.227.4.81 | 192.227.4.87 | 3 | 3 |
| A25 | Radar | 192.227.4.88 | /29 | 192.227.4.89 | 192.227.4.95 | 5 | 1 |
| A18 | Archive | 192.227.4.96 | /30 | 192.227.4.97 | 192.227.4.99 | 2 | 0 |
| A20 | Intel | 192.227.4.100 | /30 | 192.227.4.101 | 192.227.4.103 | 2 | 0 |
| A33 | Cmd | 192.227.4.104 | /30 | 192.227.4.105 | 192.227.4.107 | 2 | 0 |

**Tabel VLSM (16 link router ke router)**
router parent mendapat IP usable pertama (.1), router child mendapat usable kedua (.2).

| Nama | Link (parent – child) | Network | Prefix | IP parent | IP child | Broadcast | Terpakai | Sisa |
|---|---|---|---|---|---|---|---|---|
| A1 | Gendou – Yui | 192.227.4.108 | /30 | 4.109 | 4.110 | 4.111 | 2 | 0 |
| A2 | Yui – Shinji | 192.227.4.112 | /30 | 4.113 | 4.114 | 4.115 | 2 | 0 |
| A4 | Yui – Rei | 192.227.4.116 | /30 | 4.117 | 4.118 | 4.119 | 2 | 0 |
| A6 | Yui – Mari | 192.227.4.120 | /30 | 4.121 | 4.122 | 4.123 | 2 | 0 |
| A9 | Gendou – Hikari | 192.227.4.124 | /30 | 4.125 | 4.126 | 4.127 | 2 | 0 |
| A10 | Hikari – Kaworu | 192.227.4.128 | /30 | 4.129 | 4.130 | 4.131 | 2 | 0 |
| A13 | Gendou – Asuka | 192.227.4.132 | /30 | 4.133 | 4.134 | 4.135 | 2 | 0 |
| A14 | Asuka – Kensuke | 192.227.4.136 | /30 | 4.137 | 4.138 | 4.139 | 2 | 0 |
| A16 | Asuka – Ritsuko | 192.227.4.140 | /30 | 4.141 | 4.142 | 4.143 | 2 | 0 |
| A19 | Gendou – Kaji | 192.227.4.144 | /30 | 4.145 | 4.146 | 4.147 | 2 | 0 |
| A21 | Gendou – Misato | 192.227.4.148 | /30 | 4.149 | 4.150 | 4.151 | 2 | 0 |
| A23 | Gendou – Shigeru | 192.227.4.152 | /30 | 4.153 | 4.154 | 4.155 | 2 | 0 |
| A24 | Shigeru – Makoto | 192.227.4.156 | /30 | 4.157 | 4.158 | 4.159 | 2 | 0 |
| A27 | Gendou – Fuyutsuki | 192.227.4.160 | /30 | 4.161 | 4.162 | 4.163 | 2 | 0 |
| A28 | Fuyutsuki – Toji | 192.227.4.164 | /30 | 4.165 | 4.166 | 4.167 | 2 | 0 |
| A30 | Fuyutsuki – Maya | 192.227.4.168 | /30 | 4.169 | 4.170 | 4.171 | 2 | 0 |

Total blok terpakai: `192.227.0.0` sampai `192.227.4.171` = 4 × 256 + 172 = **1196 alamat** (dari 2048 yang tersedia di /21)

<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/78bde52c-77ef-4597-9298-3f4aee722b22" />


<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/c8295284-6e16-4d91-b488-e0a050140c65" />

**Pohon pembagian IP**

<img  width="1998" height="1544" alt="image" src="https://github.com/user-attachments/assets/18dc983b-55f1-4629-9001-c689100f24a3" />


<img width="4683" height="1052" alt="pohon lingkar" src="https://github.com/user-attachments/assets/f4e950b1-5c55-4ad7-8390-ec9fed660e9f" />


## Soal 2
Disini kita memasang semua node sesuai topologi, memberi IP ke tiap interface router, mengaktifkan IP forwarding, dan memberi Gendou alamat dari NAT1 lewat DHCP.
Linux secara default tidak meneruskan paket antar-interface. net.ipv4.ip_forward=1 mengubah node biasa menjadi router. Interface yang masih down tidak bisa dipakai walau sudah punya IP, jadi harus di-up. Konvensi interface: eth0 selalu ke atas (parent), eth1 dan seterusnya ke bawah. Khusus Gendou, eth0 ke NAT1.

Jumlah adapter router diatur sesuai kebutuhan (total 50 ujung kabel: 32 ujung link, 17 LAN, 1 NAT1). Script /`root/soal02.sh` di tiap router berisi tiga hal: aktifkan forwarding, `up`-kan semua `eth*`, lalu `ip addr replace` untuk tiap interface.

### Gendou
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.109/30 dev eth1
ip addr replace 192.227.4.125/30 dev eth2
ip addr replace 192.227.4.133/30 dev eth3
ip addr replace 192.227.4.145/30 dev eth4
ip addr replace 192.227.4.149/30 dev eth5
ip addr replace 192.227.4.153/30 dev eth6
ip addr replace 192.227.4.161/30 dev eth7
ip addr replace 192.227.4.105/30 dev eth8
```

<img width="456" height="122" alt="Gendou" src="https://github.com/user-attachments/assets/07418184-6232-4618-8b28-837d4215f110" />

### Yui
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.110/30 dev eth0
ip addr replace 192.227.4.113/30 dev eth1
ip addr replace 192.227.4.117/30 dev eth2
ip addr replace 192.227.4.121/30 dev eth3
ip addr replace 192.227.3.1/25 dev eth4
```

<img width="460" height="81" alt="Yui" src="https://github.com/user-attachments/assets/8876ebe0-53df-4b72-b98f-bc4e0272b454" />

### Shinji
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.114/30 dev eth0
ip addr replace 192.227.4.1/27 dev eth1
```

<img width="454" height="45" alt="Shinji" src="https://github.com/user-attachments/assets/2c11ffab-29f0-4f12-8d3a-2736dce81d92" />

### Rei
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.118/30 dev eth0
ip addr replace 192.227.0.1/23 dev eth1
```

<img width="458" height="44" alt="Rei" src="https://github.com/user-attachments/assets/a66408cc-567b-4782-b105-80af2dba303a" />

### Mari
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.122/30 dev eth0
ip addr replace 192.227.4.33/28 dev eth1
```

<img width="457" height="44" alt="Mari" src="https://github.com/user-attachments/assets/0fd18bc9-bc70-41e9-8217-0d89f5937d85" />

### Hikari
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.126/30 dev eth0
ip addr replace 192.227.4.129/30 dev eth1
ip addr replace 192.227.2.1/24 dev eth2
```

<img width="456" height="54" alt="Hikari" src="https://github.com/user-attachments/assets/a4cf8c1b-d090-4384-b267-7f03f6445f5d" />

### Kaworu
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.130/30 dev eth0
ip addr replace 192.227.3.225/27 dev eth1
```

<img width="458" height="45" alt="Kaworu" src="https://github.com/user-attachments/assets/36c21398-7b35-41b7-8d41-311aae2a0021" />

### Asuka
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.134/30 dev eth0
ip addr replace 192.227.4.137/30 dev eth1
ip addr replace 192.227.4.141/30 dev eth2
ip addr replace 192.227.4.97/30 dev eth3
```

<img width="459" height="68" alt="Asuka" src="https://github.com/user-attachments/assets/f5e79267-1017-47f5-b508-bff5d266ea42" />

### Kensuke
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.138/30 dev eth0
ip addr replace 192.227.3.129/26 dev eth1
```

<img width="462" height="45" alt="Kensuke" src="https://github.com/user-attachments/assets/a3177172-f195-479f-91be-2fb9be23df4d" />

### Ritsuko
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.142/30 dev eth0
ip addr replace 192.227.4.49/29 dev eth1
```

<img width="454" height="45" alt="Ritsuko" src="https://github.com/user-attachments/assets/e02153ac-883f-4abe-8f36-48396f7f77b8" />

### Kaji
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.146/30 dev eth0
ip addr replace 192.227.4.101/30 dev eth1
```

<img width="464" height="70" alt="Kaji" src="https://github.com/user-attachments/assets/bf350e77-4140-4ec0-9991-ad8f7ba98a2c" />

### Misato
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.150/30 dev eth0
ip addr replace 192.227.4.65/29 dev eth1
```

<img width="458" height="44" alt="Misato" src="https://github.com/user-attachments/assets/5368adc2-0fa8-4bb1-ac84-b4c5f4655a90" />

### Shigeru
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.154/30 dev eth0
ip addr replace 192.227.4.157/30 dev eth1
ip addr replace 192.227.4.81/29 dev eth2
```

<img width="449" height="56" alt="Shigeru" src="https://github.com/user-attachments/assets/b806eea4-1bba-489f-bf05-bd3e24fc96fb" />

### Makoto
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.158/30 dev eth0
ip addr replace 192.227.4.89/29 dev eth1
```

<img width="458" height="44" alt="Makoto" src="https://github.com/user-attachments/assets/6459d860-a15c-4ef7-a1ba-5660de8aacd6" />

### Fuyutsuki
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.162/30 dev eth0
ip addr replace 192.227.4.165/30 dev eth1
ip addr replace 192.227.4.169/30 dev eth2
ip addr replace 192.227.4.57/29 dev eth3
```

<img width="452" height="67" alt="Fuyutsuki" src="https://github.com/user-attachments/assets/cab4cfde-aeb5-4a68-b2d6-7502e40518d1" />

### Toji
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.166/30 dev eth0
ip addr replace 192.227.4.73/29 dev eth1
```

<img width="455" height="45" alt="Toji" src="https://github.com/user-attachments/assets/dee40a2d-47c1-4648-a83e-1763c07bb429" />

### Maya
```bash
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1 2>/dev/null || echo 1 > /proc/sys/net/ipv4/ip_forward
for i in $(ls /sys/class/net | grep eth); do ip link set dev $i up; done
ip addr replace 192.227.4.170/30 dev eth0
ip addr replace 192.227.3.193/27 dev eth1
```

<img width="455" height="43" alt="Maya" src="https://github.com/user-attachments/assets/0c94122a-651c-469e-8457-2b5f73faf7cd" />

### Pengujian

- Gendou
```
ping -c2 192.227.4.110; ping -c2 192.227.4.126; ping -c2 192.227.4.134
ping -c2 192.227.4.146; ping -c2 192.227.4.150; ping -c2 192.227.4.154; ping -c2 192.227.4.162
```

<img width="413" height="439" alt="gendou1" src="https://github.com/user-attachments/assets/e0557819-800c-4103-b329-ccf0a7476262" />

<img width="386" height="175" alt="gendou2" src="https://github.com/user-attachments/assets/35f8f1f8-e4ec-47fe-a2c0-f353ccf15ef3" />

- Yui
```
ping -c2 192.227.4.114; ping -c2 192.227.4.118; ping -c2 192.227.4.122
```

<img width="383" height="266" alt="yui" src="https://github.com/user-attachments/assets/5960bbf3-1002-440f-9c5a-002d0645622c" />

- Hikari
```
ping -c2 192.227.4.130
```

<img width="375" height="88" alt="hikari" src="https://github.com/user-attachments/assets/3df9a54e-bc5e-4c1c-af18-2d2db76149eb" />

- Asuka
```
ping -c2 192.227.4.138; ping -c2 192.227.4.142
```

<img width="382" height="177" alt="asuka" src="https://github.com/user-attachments/assets/f42a6329-34e1-4032-9c47-9ada79371f9c" />

- Shigeru
```
ping -c2 192.227.4.158
```

<img width="376" height="90" alt="shigeru" src="https://github.com/user-attachments/assets/a5f8bd55-c42a-4a86-8609-95c57b1fff3c" />

- Fuyutsuki
```
ping -c2 192.227.4.166; ping -c2 192.227.4.170
```

<img width="378" height="177" alt="fuyutsuki" src="https://github.com/user-attachments/assets/32d5db26-0479-4dbc-bed5-aa507a1d50bf" />

**Kendala: DHCP di Gendou**

Image `debinet` tidak punya client DHCP yang bisa dipakai (`dhclient`, `udhcpc`, dan `dhcpcd` tidak ada), dan `udhcpc` bawaan GNS3 hanya terus mengirim discover tanpa jawaban. Solusinya: node **Gendou diganti ke image alpinet**, lalu `eth0` diatur DHCP lewat Edit network configuration. Setelah itu `eth0` mendapat `192.168.122.x/24` dan default route ke `192.168.122.1`. Router lain tetap memakai `debinet`.

## Soal 3
Pada soal ini kita menghubungkan semua subnet dengan routing statis dan jumlah rute sesedikit mungkin. Router hanya tahu subnet yang terhubung langsung, sisanya harus dengan ip route. Router di bawah cukup punya satu default route ke parent, plus rute ke subnet yang ada di bawahnya. Route summarization: beberapa subnet dalam satu cabang yang bisa digabung tepat menjadi satu blok CIDR ditulis sebagai satu rute. Gendou memakai default route ke NAT1 (dari DHCP).

**Hasil summarization di Gendou**
| Cabang | Subnet asli | Diringkas | Alasan |
|---|---|---|---|
| Asuka | A14 `4.136/30` + A16 `4.140/30` | `192.227.4.136/29` | Rentang 136–143, 136 kelipatan 8 |
| Shigeru | Monolith `4.80/29` + Radar `4.88/29` | `192.227.4.80/28` | Rentang 80–95, 80 kelipatan 16 |
| Yui | A2 `4.112/30` + A4 `4.116/30` | `192.227.4.112/29` | Rentang 112–119, 112 kelipatan 8 |

**Konfigurasi**
- Router yang punya anak (default ke atas + rute ke anak)
- Router ujung hanya default route ke parent

- Gendou (22 rute statis + default dari DHCP)
```bash
#!/bin/sh
# Cabang Yui (via 4.110)
ip route replace 192.227.4.112/29 via 192.227.4.110
ip route replace 192.227.4.120/30 via 192.227.4.110
ip route replace 192.227.3.0/25   via 192.227.4.110
ip route replace 192.227.4.0/27   via 192.227.4.110
ip route replace 192.227.4.32/28  via 192.227.4.110
ip route replace 192.227.0.0/23   via 192.227.4.110
# Cabang Hikari (via 4.126)
ip route replace 192.227.4.128/30 via 192.227.4.126
ip route replace 192.227.2.0/24   via 192.227.4.126
ip route replace 192.227.3.224/27 via 192.227.4.126
# Cabang Asuka (via 4.134)
ip route replace 192.227.4.136/29 via 192.227.4.134
ip route replace 192.227.4.96/30  via 192.227.4.134
ip route replace 192.227.3.128/26 via 192.227.4.134
ip route replace 192.227.4.48/29  via 192.227.4.134
# Kaji (via 4.146)
ip route replace 192.227.4.100/30 via 192.227.4.146
# Misato (via 4.150)
ip route replace 192.227.4.64/29  via 192.227.4.150
# Cabang Shigeru (via 4.154)
ip route replace 192.227.4.80/28  via 192.227.4.154
ip route replace 192.227.4.156/30 via 192.227.4.154
# Cabang Fuyutsuki (via 4.162)
ip route replace 192.227.4.56/29  via 192.227.4.162
ip route replace 192.227.4.72/29  via 192.227.4.162
ip route replace 192.227.4.164/30 via 192.227.4.162
ip route replace 192.227.4.168/30 via 192.227.4.162
ip route replace 192.227.3.192/27 via 192.227.4.162
```

- Yui
```bash
#!/bin/sh
ip route replace default via 192.227.4.109
ip route replace 192.227.4.0/27  via 192.227.4.114
ip route replace 192.227.0.0/23  via 192.227.4.118
ip route replace 192.227.4.32/28 via 192.227.4.122
```

- Hikari
```bash
#!/bin/sh
ip route replace default via 192.227.4.125
ip route replace 192.227.3.224/27 via 192.227.4.130
```

- Asuka
```bash
#!/bin/sh
ip route replace default via 192.227.4.133
ip route replace 192.227.3.128/26 via 192.227.4.138
ip route replace 192.227.4.48/29  via 192.227.4.142
``` 

- Shigeru
```bash
#!/bin/sh
ip route replace default via 192.227.4.153
ip route replace 192.227.4.88/29 via 192.227.4.158
```

- Fuyutsuki
```bash
#!/bin/sh
ip route replace default via 192.227.4.161
ip route replace 192.227.4.72/29  via 192.227.4.166
ip route replace 192.227.3.192/27 via 192.227.4.170
```

- Shinji
```bash
#!/bin/sh
ip route replace default via 192.227.4.113
```

- Rei
```bash
#!/bin/sh
ip route replace default via 192.227.4.117
```

- Mari
```bash
#!/bin/sh
ip route replace default via 192.227.4.121
```

- Kaworu
```bash
#!/bin/sh
ip route replace default via 192.227.4.129
```

- Kensuke
```bash
#!/bin/sh
ip route replace default via 192.227.4.137
```

- Ritsuko
```bash
#!/bin/sh
ip route replace default via 192.227.4.141
```

- Kaji
```bash
#!/bin/sh
ip route replace default via 192.227.4.145
```

- Misato
```bash
#!/bin/sh
ip route replace default via 192.227.4.149
```

- Makoto
```bash
#!/bin/sh
ip route replace default via 192.227.4.157
```

- Toji
```bash
#!/bin/sh
ip route replace default via 192.227.4.165
```

- Maya
```bash
#!/bin/sh
ip route replace default via 192.227.4.169
```

**Pengujian**
- `ip route` pada Gendo

  <img width="414" height="362" alt="3 6-ipRouteGendou" src="https://github.com/user-attachments/assets/7eddb404-671a-4086-9080-b51e62924c7d" />

- `ip route` Yui

  <img width="409" height="110" alt="yui" src="https://github.com/user-attachments/assets/ca39abb4-6952-45b6-b455-7567a6a68ca1" />

- `ip route` Hikari

  <img width="412" height="68" alt="hikari" src="https://github.com/user-attachments/assets/54449547-6ba3-4772-bd4c-be83097923e0" />
  
- `ip route` Asuka

  <img width="405" height="88" alt="asuka" src="https://github.com/user-attachments/assets/c6088e25-4da2-4300-95a3-e546585c3fb4" />
  
- `ip route` Shigeru

  <img width="406" height="69" alt="shigeru" src="https://github.com/user-attachments/assets/4876f4e0-172e-42f0-a01a-807036c7a59e" />
  
- `ip route` Fuyutsuki

  <img width="405" height="91" alt="fuyutsuki" src="https://github.com/user-attachments/assets/26809a39-8099-4613-8785-12fa22547e18" />

**IP sementara untuk node uji**
Untuk soal 3 sampai 5, node uji diberi IP manual dulu (IP permanen dibuat di soal 6), misalnya Armisael `192.227.4.83/29` gateway `.81`, Lilith `192.227.4.74/29` gateway `.73`, Sachiel `192.227.3.130/26` gateway `.129`, Comm-Net `192.227.2.2/24` gateway `.1`.

```
# Armisael
ip link set eth0 up; ip addr replace 192.227.4.83/29 dev eth0; ip route replace default via 192.227.4.81
# Lilith
ip link set eth0 up; ip addr replace 192.227.4.74/29 dev eth0; ip route replace default via 192.227.4.73
# Sachiel
ip link set eth0 up; ip addr replace 192.227.3.130/26 dev eth0; ip route replace default via 192.227.3.129
# Comm-Net
ip link set eth0 up; ip addr replace 192.227.2.2/24 dev eth0; ip route replace default via 192.227.2.1
```

**Uji ping (di Armmisael)**
```
ip -c2 192.227.4.74 # ke Lilith
ip -c2 192.227.3.130 # ke Sachiel
ip -c2 192.227.2.2 # ke Comm-Net
```

<img width="383" height="100" alt="3 1-amirsaelPingLilith" src="https://github.com/user-attachments/assets/f12b7dd7-5a0a-49d8-a9ec-3d1f55841b0d" />

<img width="380" height="87" alt="3 2-armisaelPingSachiel" src="https://github.com/user-attachments/assets/07680a9b-8d1c-47c8-a62e-1ab36d46f59c" />

<img width="381" height="89" alt="3 3-armisaelPingCommNet" src="https://github.com/user-attachments/assets/5531bc99-859e-4e1a-8cc7-1cc7ac4177fd" />

## Soal 4
Pada soal ini kita memberi seluruh jaringan akses internet lewat Gendo dengan NAT yang tidak perlu diubah saat IP NAT1 berganti, dan memastikan node bisa me-resolve nama domain.

Alamat `192.227.x.x` tidak dikenal internet. Gendou harus menyamarkan alamat sumber dengan IP `eth0`-nya sendiri. Dipakai **MASQUERADE**, bukan SNAT dengan IP tetap, karena MASQUERADE otomatis memakai IP interface keluar saat itu, jadi aman kalau IP NAT1 berganti. Aturan dipasang di tabel `nat`, chain `POSTROUTING`, dengan dua syarat: sumber dari prefix internal (`-s 192.227.0.0/21`) dan keluar lewat `eth0` (`-o eth0`). Traffic antar-LAN tidak keluar lewat `eth0`, jadi tidak ikut di-NAT dan alamat aslinya tetap terlihat.
 DNS: node diberi `nameserver 8.8.8.8` di `/etc/resolv.conf`.

 **Konfigurasi**
 - Gendou
```bash
#!/bin/sh
iptables -t nat -C POSTROUTING -s 192.227.0.0/21 -o eth0 -j MASQUERADE 2>/dev/null || iptables -t nat -A POSTROUTING -s 192.227.0.0/21 -o eth0 -j MASQUERADE
```

- Router lain (`/root/soal04.sh`):
```sh
#!/bin/sh
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

Di Armisael dan Lilith, nameserver 8.8.8.8 diisi manual (nanti dipermanenkan di soal 6).

**Pengujian**
- Armisael `ping 8.8.8.8` dan `ping deb.debian.org`

<img width="408" height="185" alt="4 1-ujiPingArmisael" src="https://github.com/user-attachments/assets/be357e54-0838-429c-9832-7458974bc1bf" />

- Gendou `iptables -t nat -L POSTROUTING -n -v`

<img width="475" height="74" alt="4 3-counterAwalGendou" src="https://github.com/user-attachments/assets/958b6338-cbaa-4172-992a-0baf81115308" />


## Soal 5
Pada soal ini kita mengubah policy INPUT dan FORWARD di Gendou menjadi DROP, lalu mengizinkan hanya yang diperlukan, tanpa merusak soal 2 sampai 4.

- `INPUT`: paket yang menuju Gendou sendiri. `FORWARD`: paket yang melewati Gendou. `OUTPUT`: paket yang dikirim Gendou sendiri (tidak diubah).
- Dengan policy DROP, semua yang tidak diizinkan eksplisit akan dibuang.
- Stateful firewall: aturan ESTABLISHED,RELATED mengizinkan balasan dari koneksi yang dimulai dari dalam, tapi koneksi baru dari luar tidak punya status itu sehingga tetap ditolak.
- Policy DROP dipasang paling akhir, setelah semua aturan izin ada, supaya jalur tidak sempat terputus.

**Aturan yang dipasang**
| Aturan | Chain |
|---|---|
| balasan koneksi yang sudah ada (`ESTABLISHED,RELATED`) | INPUT dan FORWARD |
| jaringan internal ke internet (`-s 192.227.0.0/21 -o eth0`) | FORWARD |
| antar-LAN (`-s 192.227.0.0/21 -d 192.227.0.0/21`) | FORWARD |
| jaringan internal ke Gendou sendiri (`-s 192.227.0.0/21`) | INPUT |
| loopback (`-i lo`) dan DHCP dari NAT1 (`-i eth0 -p udp --sport 67 --dport 68`) | INPUT |

**Konfigurasi**
Gendou
```bash
#!/bin/sh
add() { iptables -C "$@" 2>/dev/null || iptables -A "$@"; }

# a) balasan koneksi yang sudah ada
add INPUT   -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
add FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# loopback dan DHCP dari NAT1
add INPUT -i lo -j ACCEPT
add INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT
# b) internal ke internet
add FORWARD -s 192.227.0.0/21 -o eth0 -j ACCEPT
# c) antar-LAN
add FORWARD -s 192.227.0.0/21 -d 192.227.0.0/21 -j ACCEPT
# d) internal ke Gendou sendiri
add INPUT -s 192.227.0.0/21 -j ACCEPT

# policy DROP dipasang terakhir
iptables -P INPUT DROP
iptables -P FORWARD DROP
```

**Pengujian**
- `iptables -S` di Gendo

<img width="385" height="120" alt="5 1-ipTablesGendo" src="https://github.com/user-attachments/assets/1397311e-fc2c-4306-9fbd-249213eb6c61" />

- Armisael `ping 8.8.8.8` masih berhasil

<img width="376" height="87" alt="5 2-pingArmisael" src="https://github.com/user-attachments/assets/e10e849e-d489-4cf4-a0f9-c646a7db3077" />

- `iptables -L FORWARD -n -v` pada GEndo setelah ping

<img width="704" height="67" alt="5 4-ipTablesFORWARDGendou" src="https://github.com/user-attachments/assets/27d4a5f3-18ce-4fd6-9b0b-38a99e9a407f" />

Terlihat counter aturan (a) dan (b) naik, serta policy DROP 0 paket.
- `iptables -L INPUT -n -v` pada Gendo

<img width="703" height="80" alt="5 4-ipTablesGendou" src="https://github.com/user-attachments/assets/f77df1ac-6dda-4a45-94cb-2e872dfc52b2" />

Terlihat bahwa aturan (c) counternya naik.

Koneksi baru dari sisi NAT1 tidak punya aturan ACCEPT yang cocok (aturan d hanya untuk sumber `192.227.0.0/21`, dan hanya balasan `ESTABLISHED,RELATED` yang boleh masuk lewat `eth0`), sehingga ke policy DROP. Counter DROP di INPUT yang bertambah menunjukkan paket asing dari sisi NAT1 dibuang.

## Soal 6
Pada soal ini kita memberi IP statis dan gateway ke semua node non-router sesuai aturan glosarium, dan menyimpannya agar bertahan setelah restart.

Aturan glosarium: gateway = IP usable pertama; host mendapat usable berikutnya sesuai urutan nama node di switch

**Tabel IP host**
| Node | IP/prefix | Gateway |
|---|---|---|
| Quarters | 192.227.0.2/23 | 192.227.0.1 |
| Comm-Net | 192.227.2.2/24 | 192.227.2.1 |
| Hangar-Crew | 192.227.3.2/25 | 192.227.3.1 |
| Sachiel | 192.227.3.130/26 | 192.227.3.129 |
| Pen-Pen | 192.227.3.194/27 | 192.227.3.193 |
| Medic-Bay | 192.227.3.195/27 | 192.227.3.193 |
| Relay-Node | 192.227.3.226/27 | 192.227.3.225 |
| Garden-Staff | 192.227.4.2/27 | 192.227.4.1 |
| Dock-Crew | 192.227.4.34/28 | 192.227.4.33 |
| Entry-Plug | 192.227.4.50/29 | 192.227.4.49 |
| Dummy-Plug | 192.227.4.51/29 | 192.227.4.49 |
| Magi-Casper | 192.227.4.58/29 | 192.227.4.57 |
| Magi-Balthasar | 192.227.4.59/29 | 192.227.4.57 |
| Magi-Melchior | 192.227.4.60/29 | 192.227.4.57 |
| Unit-01 | 192.227.4.66/29 | 192.227.4.65 |
| Unit-02 | 192.227.4.67/29 | 192.227.4.65 |
| Unit-00 | 192.227.4.68/29 | 192.227.4.65 |
| Lilith | 192.227.4.74/29 | 192.227.4.73 |
| Adam | 192.227.4.75/29 | 192.227.4.73 |
| Zeruel | 192.227.4.82/29 | 192.227.4.81 |
| Armisael | 192.227.4.83/29 | 192.227.4.81 |
| Radar-Array | 192.227.4.90/29 | 192.227.4.89 |
| Archive-Vault | 192.227.4.98/30 | 192.227.4.97 |
| Spy | 192.227.4.102/30 | 192.227.4.101 |
| Tokyo3-Core | 192.227.4.106/30 | 192.227.4.105 |

**Konfigurasi**
### Quarters
```
auto eth0
iface eth0 inet static
    address 192.227.0.2
    netmask 255.255.254.0
    gateway 192.227.0.1
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.0.2/23
GW=192.227.0.1
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Comm-Net
```
auto eth0
iface eth0 inet static
    address 192.227.2.2
    netmask 255.255.255.0
    gateway 192.227.2.1
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.2.2/24
GW=192.227.2.1
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Hangar-Crew
```
auto eth0
iface eth0 inet static
    address 192.227.3.2
    netmask 255.255.255.128
    gateway 192.227.3.1
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.3.2/25
GW=192.227.3.1
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Sachiel
```
auto eth0
iface eth0 inet static
    address 192.227.3.130
    netmask 255.255.255.192
    gateway 192.227.3.129
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.3.130/26
GW=192.227.3.129
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Pen-Pen
```
auto eth0
iface eth0 inet static
    address 192.227.3.194
    netmask 255.255.255.224
    gateway 192.227.3.193
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.3.194/27
GW=192.227.3.193
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Medic-Bay
```
auto eth0
iface eth0 inet static
    address 192.227.3.195
    netmask 255.255.255.224
    gateway 192.227.3.193
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.3.195/27
GW=192.227.3.193
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Relay-Node
```
auto eth0
iface eth0 inet static
    address 192.227.3.226
    netmask 255.255.255.224
    gateway 192.227.3.225
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.3.226/27
GW=192.227.3.225
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Garden-Staff
```
auto eth0
iface eth0 inet static
    address 192.227.4.2
    netmask 255.255.255.224
    gateway 192.227.4.1
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
#!/bin/sh
IP=192.227.4.2/27
GW=192.227.4.1
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

### Dock-Crew
```
auto eth0
iface eth0 inet static
    address 192.227.4.34
    netmask 255.255.255.240
    gateway 192.227.4.33
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.34/28
GW=192.227.4.33
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Entry-Plug
```
auto eth0
iface eth0 inet static
    address 192.227.4.50
    netmask 255.255.255.248
    gateway 192.227.4.49
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.50/29
GW=192.227.4.49
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Dummy-Plug
```
auto eth0
iface eth0 inet static
    address 192.227.4.51
    netmask 255.255.255.248
    gateway 192.227.4.49
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.51/29
GW=192.227.4.49
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Magi-Casper
```
auto eth0
iface eth0 inet static
    address 192.227.4.58
    netmask 255.255.255.248
    gateway 192.227.4.57
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.58/29
GW=192.227.4.57
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Magi-Balthasar
```
auto eth0
iface eth0 inet static
    address 192.227.4.59
    netmask 255.255.255.248
    gateway 192.227.4.57
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.59/29
GW=192.227.4.57
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Magi-Melchior
```
auto eth0
iface eth0 inet static
    address 192.227.4.60
    netmask 255.255.255.248
    gateway 192.227.4.57
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.60/29
GW=192.227.4.57
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Unit-01
```
auto eth0
iface eth0 inet static
    address 192.227.4.66
    netmask 255.255.255.248
    gateway 192.227.4.65
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.66/29
GW=192.227.4.65
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Unit-02
```
auto eth0
iface eth0 inet static
    address 192.227.4.67
    netmask 255.255.255.248
    gateway 192.227.4.65
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.67/29
GW=192.227.4.65
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Unit-00
```
auto eth0
iface eth0 inet static
    address 192.227.4.68
    netmask 255.255.255.248
    gateway 192.227.4.65
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.68/29
GW=192.227.4.65
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Lilith
```
auto eth0
iface eth0 inet static
    address 192.227.4.74
    netmask 255.255.255.248
    gateway 192.227.4.73
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.74/29
GW=192.227.4.73
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Adam
```
auto eth0
iface eth0 inet static
    address 192.227.4.75
    netmask 255.255.255.248
    gateway 192.227.4.73
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.75/29
GW=192.227.4.73
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Zeruel
```
auto eth0
iface eth0 inet static
    address 192.227.4.82
    netmask 255.255.255.248
    gateway 192.227.4.81
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.82/29
GW=192.227.4.81
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Armisael
```
auto eth0
iface eth0 inet static
    address 192.227.4.83
    netmask 255.255.255.248
    gateway 192.227.4.81
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.83/29
GW=192.227.4.81
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Radar-Array
```
auto eth0
iface eth0 inet static
    address 192.227.4.90
    netmask 255.255.255.248
    gateway 192.227.4.89
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.90/29
GW=192.227.4.89
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Archive-Vault
```
auto eth0
iface eth0 inet static
    address 192.227.4.98
    netmask 255.255.255.252
    gateway 192.227.4.97
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.98/30
GW=192.227.4.97
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Spy
```
auto eth0
iface eth0 inet static
    address 192.227.4.102
    netmask 255.255.255.252
    gateway 192.227.4.101
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.102/30
GW=192.227.4.101
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

### Tokyo3-Core
```
auto eth0
iface eth0 inet static
    address 192.227.4.106
    netmask 255.255.255.252
    gateway 192.227.4.105
    up echo nameserver 8.8.8.8 > /etc/resolv.conf
```
```bash
cat > /root/soal06.sh <<'EOF'
#!/bin/sh
IP=192.227.4.106/30
GW=192.227.4.105
ip link set dev eth0 up
ip addr flush dev eth0
ip addr replace $IP dev eth0
ip route replace default via $GW
echo "nameserver 8.8.8.8" > /etc/resolv.conf
EOF
sh /root/soal06.sh
```

**Pengujian**
Pada node Unit-01
```
ip -br a;
ping -c2 192.227.4.65; # Unit-01 ke gateway, berhasil
ip route;
ping 8.8.8.8;
ping deb.debian.org;
```

<img width="444" height="388" alt="6 1-ujiUnit01" src="https://github.com/user-attachments/assets/ef014cb7-e174-4b55-81fe-73c7b1f52aa7" />

## Soal 7
Pada soal ini kita iptables dan netcat-traditional, menyalakan listener sesuai port, lalu mengirim pesan dari Lilith. `netcat` (`nc`) membuka koneksi TCP sederhana: satu sisi jadi listener, sisi lain jadi klien. Listener `nc` traditional hanya melayani satu koneksi lalu keluar, jadi dibungkus `while true` dan dijalankan di background (`&`).

| Node | Port TCP |
|---|---|
| Magi-Casper (192.227.4.58) | 5000 |
| Magi-Balthasar (192.227.4.59) | 5000 dan 5001 |
| Magi-Melchior (192.227.4.60) | 5000 |

**Konfigurasi**
- Magi-Casper
```bash
#!/bin/sh
apt-get update
apt-get install -y iptables netcat-traditional
update-alternatives --set nc /bin/nc.traditional
pkill -f "nc -l" 2>/dev/null
while true; do nc -l -p 5000 >> /tmp/p5000.log; done &
```

<img width="302" height="15" alt="7 1-pasangListenerCasper" src="https://github.com/user-attachments/assets/c11b9d0f-7b96-4e6f-a3d9-35c6951e63ef" />

- Magi-Balthasar
```bash
#!/bin/sh
apt-get update
apt-get install -y iptables netcat-traditional
update-alternatives --set nc /bin/nc.traditional
pkill -f "nc -l" 2>/dev/null
while true; do nc -l -p 5000 >> /tmp/p5000.log; done &
while true; do nc -l -p 5001 >> /tmp/p5001.log; done &
```

<img width="314" height="35" alt="7 2-pasangListenerBalthasar" src="https://github.com/user-attachments/assets/393c40b8-06cb-443b-9548-e5674cf8d91e" />

- Magi-Melchior
```bash
#!/bin/sh
apt-get update
apt-get install -y iptables netcat-traditional
update-alternatives --set nc /bin/nc.traditional
pkill -f "nc -l" 2>/dev/null
while true; do nc -l -p 5000 >> /tmp/p5000.log; done &
```

<img width="309" height="17" alt="7 3-pasangListenerMelchior" src="https://github.com/user-attachments/assets/8ff1c2a7-e325-4dde-93f0-affc61b843fc" />

**Pengujian kirim pesan (dari Lilith)**
```bash
echo "halo casper"     | nc -w 2 192.227.4.58 5000
echo "halo balthasar"  | nc -w 2 192.227.4.59 5000
echo "halo balthasar2" | nc -w 2 192.227.4.59 5001
echo "halo melchior"   | nc -w 2 192.227.4.60 5000
```

**Lihat pesan tiap Magi**
```bash
cat /tmp/p5000.log    # Casper, Balthasar, Melchior
cat /tmp/p5001.log    # Balthasar saja
```

<img width="558" height="54" alt="7 4-pesanCasper" src="https://github.com/user-attachments/assets/8a03af1d-a99b-4173-a25d-0c6c22b7a300" />


<img width="578" height="74" alt="7 5-pesanBalthasar" src="https://github.com/user-attachments/assets/b44b3846-ad81-47b5-91c8-8be9b03e0561" />


<img width="558" height="54" alt="7 6-pesanMalchior" src="https://github.com/user-attachments/assets/091cc14d-2f90-4c3e-a984-8d778ab40b94" />

## Soal 8
Menyalakan layanan di Pen-Pen dan Tokyo3-Core, membuktikan koneksi ke port yang dilayani dijawab, dan port yang tidak dilayani langsung gagal. Port 80 dijawab Welcome to {hostname}, port 8080 di Tokyo3-Core dijawab syifa imutz. listener sekarang harus mengirim balasan, jadi isi dikirim lewat pipe: `echo "teks" | nc -l -p PORT`. Port tanpa listener otomatis ditolak (connection refused) oleh kernel selama tidak ada firewall yang men-DROP. Itu terlihat dari durasi sangat singkat dan exit code bukan 0, tanpa menunggu timeout.

| Node | IP | Port |
|---|---|---|
| Pen-Pen | 192.227.3.194 | 80 |
| Tokyo3-Core | 192.227.4.106 | 80 dan 8080 |

**Konfigurasi**
- Pen-Pen
```bash
#!/bin/sh
apt-get update
apt-get install -y iptables netcat-traditional
update-alternatives --set nc /bin/nc.traditional
pkill -f "nc -l" 2>/dev/null
while true; do echo "Welcome to $(hostname)" | nc -l -p 80; done &
```

<img width="335" height="16" alt="8 1-pasangListenerPen" src="https://github.com/user-attachments/assets/b17e3721-b52d-499a-9b58-480fcf030240" />

- Tokyo3-Core
```bash
#!/bin/sh
apt-get update
apt-get install -y iptables netcat-traditional
update-alternatives --set nc /bin/nc.traditional
pkill -f "nc -l" 2>/dev/null
while true; do echo "Welcome to $(hostname)" | nc -l -p 80; done &
while true; do echo "syifa imutz" | nc -l -p 8080; done &
```

<img width="348" height="32" alt="8 2-pasangListenerTokyo" src="https://github.com/user-attachments/assets/ef5ab851-e00a-4721-a7ce-343629a3f093" />

**Pengujian dari Lilith**
```bash
nc -w 2 192.227.3.194 80    # Pen-Pen port 80
nc -w 2 192.227.4.106 80    # Tokyo3-Core port 80
nc -w 2 192.227.4.106 8080  # Tokyo3-Core port 8080
```

<img width="578" height="147" alt="8 3-pesanDiLilith" src="https://github.com/user-attachments/assets/cae9e229-cb6f-4cce-90e3-c3ec15282eae" />

**Bukti port gagal tertutup**
```bash
time nc -w 2 192.227.4.106 22
echo $?
time nc -w 2 192.227.3.194 22
echo $?
```

<img width="498" height="252" alt="8 4-portGaDilayani" src="https://github.com/user-attachments/assets/959675b2-8131-4191-8353-92da06024ea7" />

Waktu 0,006 s dan 0,008 s jauh di bawah timeout 2 detik (`-w 2`), jadi paket ditolak seketika oleh kernel, bukan di-DROP. Exit code 1 menandakan koneksi gagal.

## Soal 9
Lilith tidak bisa ping Armisael, padahal Armisael masih bisa ping gateway-nya sendiri. Script break_routing.sh dijalankan di Shigeru tanpa dibaca isinya, lalu penyebabnya dicari. 
Paket diteruskan melewati beberapa lapis: (1) `ip_forward` sebagai sakelar global, (2) policy routing (`ip rule`) yang dicek sebelum tabel utama, (3) tabel routing utama, dan (4) jenis rute khusus seperti `blackhole` (paket dibuang diam-diam) dan `unreachable` (ditolak dengan error).

<img width="466" height="91" alt="9 2-gagalPingArmisael" src="https://github.com/user-attachments/assets/9282454a-47f7-4f37-a9a9-42b64559c66d" />


<img width="455" height="143" alt="9 3-armisaelPingGateway" src="https://github.com/user-attachments/assets/7ae66f32-ff14-4be8-9ad4-c9252602a2dd" />

**Diagnosis**
Kondisi Shigeru sebelum dan sesudah script dibandingkan lewat `ip_forward`, `ip route`, `ip rule`, dan `ip route show table all`.

**Kondisi normal yang seharusnya**
```bash
cat /proc/sys/net/ipv4/ip_forward > /root/normal.txt
ip route >> /root/normal.txt
ip rule >> /root/normal.txt
cat /root/normal.txt
```

<img width="477" height="140" alt="9 1-kondisiNormal" src="https://github.com/user-attachments/assets/203fed72-57c9-4409-b54f-a1c8d62f7f74" />

| # | Temuan | Normalnya | Perbaikan |
|---|---|---|---|
| 1 | `ip_forward` = 0 | 1 | `echo 1 > /proc/sys/net/ipv4/ip_forward` |
| 2 | `default via 192.227.4.158 dev eth1` (ke Makoto) | `default via 192.227.4.153 dev eth0` (ke Gendou) | `ip route replace default via 192.227.4.153 dev eth0` |
| 3 | `blackhole 192.227.4.72/29` | tidak ada | `ip route del blackhole 192.227.4.72/29` |
| 4 | `ip rule` prioritas 90: `from all iif eth2 lookup 100`, dan tabel 100 berisi `unreachable default` | tidak ada rule tambahan | `ip rule del priority 90`, lalu `ip route flush table 100` |

- **Forwarding 0:** Shigeru berhenti meneruskan paket antar-interface. Paket yang hanya menuju Shigeru sendiri (ke gateway `.81`) tidak butuh forwarding, tapi paket ke Armisael lewat Shigeru butuh. Itu sebabnya Armisael masih bisa ping gateway-nya.
- **Default route salah arah:** semua traffic yang tidak dikenal dikirim ke Makoto (anak cabang), yang mengembalikannya lagi ke atas, sehingga terjadi routing loop. Balasan ke luar tidak pernah sampai.
- **Blackhole `192.227.4.72/29`:** subnet Dogma (tempat Lilith) dibuang diam-diam, jadi Shigeru tidak pernah bisa membalas ke Lilith.
- **Policy rule + tabel 100:** paket yang masuk dari `eth2` (Armisael dan Zeruel) tidak memakai tabel utama, tapi dipaksa ke tabel 100 yang isinya `unreachable`. Prioritas 90 lebih awal daripada tabel `main` (32766), jadi paket dari zona Monolith tidak bisa keluar ke mana pun.

**Perbaikan di Shigeru**
```bash
#!/bin/sh
echo 1 > /proc/sys/net/ipv4/ip_forward
ip route replace default via 192.227.4.153 dev eth0
ip route del blackhole 192.227.4.72/29 2>/dev/null
ip rule del priority 90 2>/dev/null
ip route flush table 100 2>/dev/null
```

**Pembuktian**
Setelah dilakukan perbaikan, kita buktikan bahwa sudah dalam kondisi normal.
- di Lilith
```
ping -c2 192.227.4.83 
```

<img width="451" height="123" alt="9 4-LilithBisaPingArmisael" src="https://github.com/user-attachments/assets/007084b4-57ae-4ccd-921e-79f6aeca0190" />

Terlihat bahwa Lilith berhasil ping ke Armisael

- di Armisael
```
ping -c2 8.8.8.8 
ping -c2 192.227.4.74
```

<img width="454" height="198" alt="9 5-armisaelBisaPing" src="https://github.com/user-attachments/assets/821a5ef9-6190-493e-a9c0-b797ceaa62ba" />

Terlihat bahwa Armisael sudah bisa ping 8.8.8.8 dan ping ke Lilith.

## Soal 10
**Kondisi Normal (Misato dan Gendou)**
```bash
ip route > /root/normal10.txt
ip rule >> /root/normal10.txt
iptables-save >> /root/normal10.txt
cat /proc/sys/net/ipv4/ip_forward >> /root/normal10.txt
cat /root/normal10.txt
```
<img width="423" height="505" alt="10 1-kondisiNormalGendo" src="https://github.com/user-attachments/assets/05e2f92c-fc47-4b71-9891-c3e86720a91b" />

<img width="486" height="138" alt="10 2-kondisiNormalMisato" src="https://github.com/user-attachments/assets/0b679df4-3671-4944-8139-22829fca23f4" />

Unit-01, Unit-02, dan Unit-00 (Switch-Cage) tidak bisa ping 8.8.8.8, sementara Spy (Switch-Intel) normal dan ping Cage ke Lilith juga normal. break_nat.sh dijalankan di Misato dan di Gendou. Ping ke internet butuh rute pergi, NAT di Gendou, dan rute pulang. Aturan NAT dibaca dari atas ke bawah. Aturan RETURN berarti "berhenti memeriksa chain ini", sehingga aturan di bawahnya tidak pernah tercapai. Kalau alamat sumber sudah berubah sebelum sampai Gendou, aturan -s 192.227.0.0/21 di Gendou tidak cocok lagi.

**Permasalahan**
- di Unit-01
```
# Unit-01
ping -c2 8.8.8.8
ping -c2 192.227.4.74
```

<img width="460" height="143" alt="10 4-Unit01Ping" src="https://github.com/user-attachments/assets/006f9d2f-5ac7-41f1-94ff-31025a2569f5" />

Terlihat bahwa ping 8.8.8.8 gagal dan ping ke Lilith berhasil

- di Spy
```
ping -c2 8.8.8.8
```

<img width="463" height="105" alt="10 3-SpyBisaPing" src="https://github.com/user-attachments/assets/153b5c18-6b92-4f99-981a-5ebb2a1de318" />

Terlihat bahwa ping 8.8.8.8 berhasil

**Diagnosis Gendou setelah script rusak**
```bash
iptables -t nat -S
iptables -S
iptables -t mangle -S
iptables -t raw -S
ip rule
ip route
cat /proc/sys/net/ipv4/ip_forward
```

<img width="392" height="343" alt="10 6-diagnosisGendou" src="https://github.com/user-attachments/assets/a865eb5d-504e-4128-a289-8c7f644bdc93" />

<img width="423" height="386" alt="10 7-diagnosisGendou" src="https://github.com/user-attachments/assets/342c4fda-f765-4c92-b761-611c8d5363a8" />

**Temuan**
| # | Node | Temuan | Normalnya |
|---|---|---|---|
| 1 | Misato | `-A POSTROUTING -s 192.227.4.64/29 ! -d 192.227.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1` | tabel `nat` kosong |
| 2 | Gendou | `-A POSTROUTING -s 192.227.4.64/29 -o eth0 -j RETURN` **di atas** aturan MASQUERADE | hanya satu aturan MASQUERADE |

**Kenapa Cage terdampak tapi Intel tidak**
Kedua aturan hanya cocok untuk sumber `192.227.4.64/29`, yaitu subnet **Cage**. Spy ada di subnet Intel (lewat Kaji), jadi tidak tersentuh dan tetap di-NAT oleh MASQUERADE. Ping Cage ke Lilith tetap normal karena tujuannya internal: SNAT di Misato punya syarat `! -d 192.227.0.0/16` dan RETURN di Gendou hanya untuk `-o eth0`, jadi lalu lintas antar-LAN tidak tersentuh.

**Kenapa ping internetnya gagal**
- Misato mengganti alamat sumber paket dari Cage menjadi `172.31.99.1`. Di Gendou, alamat itu tidak cocok dengan `-s 192.227.0.0/21` (MASQUERADE maupun aturan FORWARD), sehingga paket tidak di-NAT dan kemungkinan dibuang oleh policy DROP. Balasan dari internet juga tidak punya jalan pulang ke `172.31.99.1`.
- Di Gendou, aturan `RETURN` menghentikan pencocokan sebelum MASQUERADE, jadi paket Cage keluar dengan alamat asli `192.227.4.x` yang tidak bisa dibalas internet.

**Perbaiki Misato**
```bash
#!/bin/sh
iptables -t nat -D POSTROUTING -s 192.227.4.64/29 ! -d 192.227.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1 2>/dev/null
```

**Perbaiki Gendo**
```bash
#!/bin/sh
iptables -t nat -D POSTROUTING -s 192.227.4.64/29 -o eth0 -j RETURN 2>/dev/null
iptables -t nat -C POSTROUTING -s 192.227.0.0/21 -o eth0 -j MASQUERADE 2>/dev/null || iptables -t nat -A POSTROUTING -s 192.227.0.0/21 -o eth0 -j MASQUERADE
```

Hanya di router Gendo alamat sumber diterjemahkan, satu-satunya router yang terhubung ke NAT1. Misato tidak boleh menerjemahkan alamat, karena Gendou lalu tidak bisa mencocokkan alamat sumber aslinya.

### Uji perbaikan
```bash
# Unit-01
ping -c2 8.8.8.8
# Spy
ping -c2 8.8.8.8
# Gendou
iptables -t nat -L POSTROUTING -n -v
iptables -t nat -S
```

<img width="586" height="129" alt="10 8-unit01Sehat" src="https://github.com/user-attachments/assets/bc5d6b00-0746-40fb-81a0-6899a2b5f9ff" />

<img width="584" height="131" alt="10 9-spySehat" src="https://github.com/user-attachments/assets/c226fc43-5df1-4cfb-9ebc-c9e95e5f378f" />

<img width="450" height="119" alt="10 10-gendouPunyaMASQUERADE" src="https://github.com/user-attachments/assets/b47e4452-af2a-42a8-ba74-154076d7f161" />

## 11. Casper hantu

Tidak ada perangkat lain yang boleh mem-ping Casper. Casper sendiri tetap boleh mem-ping keluar, dan TCP 5000 tetap hidup.

**Perintah (dari node lain, bukan dari Casper sendiri):**

```sh
# Magi-Balthasar, Lilith, Magi-Melchior
ping -c 3 -W 2 192.227.4.58

# Magi-Casper
ping -c 3 192.227.4.59
ping -c 3 192.227.4.74

# Unit-00: TCP 5000 Casper tetap hidup
nc -w 3 192.227.4.58 5000 </dev/null; echo "status $?"
```

**Hasil:** _(isi setelah dijalankan; target: 100% loss dari Balthasar, Lilith, Melchior; ping dari Casper berhasil; `status 0`)_

---

## 12. Teknisi kelewat semangat

Setelah `break_fw.sh` dijalankan dan diperbaiki, Casper harus bisa `apt-get update` dan menerima TCP 5000 dari Unit-00, dengan policy INPUT tetap DROP.

**Perintah di Magi-Casper:**

```sh
apt-get -o APT::Update::Error-Mode=any update
echo "Status APT: $?"
```

**Hasil:**

```
Get:1 http://deb.debian.org/debian trixie InRelease [140 kB]
Get:2 http://deb.debian.org/debian trixie-updates InRelease [47.3 kB]
Get:3 http://deb.debian.org/debian-security trixie-security InRelease [43.4 kB]
Get:4 http://deb.debian.org/debian trixie/main amd64 Packages [9679 kB]
Get:5 http://deb.debian.org/debian trixie-updates/main amd64 Packages [1108 B]
Get:6 http://deb.debian.org/debian-security trixie-security/main amd64 Packages [311 kB]
Fetched 10.2 MB in 2s (6717 kB/s)
Reading package lists... Done
Status APT: 0
```

**Perintah di Magi-Casper (setelah pesan dikirim dari Unit-00 ke port 5000):**

```sh
grep -Fx 'Uji 12' /root/casper-5000.log
```

**Hasil:**

```
Uji 12
Uji 12
```

**Perintah (policy tetap DROP):**

```sh
iptables -S | head -1
```

**Hasil:** _(isi setelah dijalankan; target: `-P INPUT DROP`)_

---

## 13. Brankas Balthasar

Hanya Casper dan semua pilot yang boleh menyambung ke TCP 5000 dan 5001. Node lain ditolak seketika.

**Perintah di Magi-Balthasar:**

```sh
cat /root/magi-balthasar.rules
```

**Hasil:**

```
# Generated by iptables-save v1.8.11 (nf_tables) on Fri Nov 27 00:02:43 2026
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:MAGI13 - [0:0]
-A INPUT -p tcp -m multiport --dports 5000,5001 -j MAGI13
-A MAGI13 -s 192.227.4.58/32 -j ACCEPT
-A MAGI13 -s 192.227.4.66/32 -j ACCEPT
-A MAGI13 -s 192.227.4.67/32 -j ACCEPT
-A MAGI13 -s 192.227.4.68/32 -j ACCEPT
-A MAGI13 -s 192.227.3.130/32 -j ACCEPT
-A MAGI13 -p tcp -j REJECT --reject-with tcp-reset
COMMIT
# Completed on Fri Nov 27 00:02:43 2026
```

**Perintah di Unit-01 dan Lilith:**

```sh
for p in 5000 5001; do
  printf 'Uji 20 dari %s ke port %s\n' "$(hostname)" "$p" |
    nc -w 3 192.227.4.59 "$p"
  echo "$(hostname) port $p: status $?"
done
```

**Hasil Unit-01:**

```
Unit-01 port 5000: status 0
Unit-01 port 5001: status 0
```

**Perintah di Lilith (status disimpan langsung):**

```sh
for p in 5000 5001; do
  nc -w 3 192.227.4.59 "$p" </dev/null
  rc=$?
  printf 'Lilith port %s: status %s\n' "$p" "$rc"
done
```

**Hasil Lilith:**

```
Lilith port 5000: status 1
Lilith port 5001: status 1
```

**Perintah di Magi-Balthasar:**

```sh
grep -H -F 'Uji 20 dari ' /tmp/p5000.log /tmp/p5001.log
iptables -nvxL MAGI13 --line-numbers
```

**Hasil (setelah uji Unit-01 dan dua percobaan Lilith pertama):**

```
/tmp/p5000.log:Uji 20 dari Unit-01 ke port 5000
/tmp/p5001.log:Uji 20 dari Unit-01 ke port 5001
Chain MAGI13 (1 references)
num      pkts      bytes target     prot opt in     out     source               destination
1           0        0 ACCEPT     all  --  *      *       192.227.4.58         0.0.0.0/0
2          10      602 ACCEPT     all  --  *      *       192.227.4.66         0.0.0.0/0
3           0        0 ACCEPT     all  --  *      *       192.227.4.67         0.0.0.0/0
4           0        0 ACCEPT     all  --  *      *       192.227.4.68         0.0.0.0/0
5           0        0 ACCEPT     all  --  *      *       192.227.3.130        0.0.0.0/0
6           2      120 REJECT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            reject-with tcp-reset
```

**Perintah (setelah Lilith mencoba lagi):**

```sh
iptables -nvxL MAGI13 --line-numbers | grep REJECT
```

**Hasil:**

```
6           4      240 REJECT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            reject-with tcp-reset
```

Counter `REJECT` naik dari 2 ke 4, tepat dua paket untuk dua percobaan Lilith.

**Hasil uji Melchior dan ping 8.8.8.8 dari Balthasar:** _(isi setelah dijalankan)_

---

## 14. Jam kunjungan sang pinguin

Jadwal (WIB): pilot 08.00–16.00 Senin–Jumat, staf 17.00–23.00 setiap hari, terduga Dummy System tidak pernah. Jam iptables memakai UTC.

**Perintah di Pen-Pen:**

```sh
date; date -u
```

**Hasil:**

```
Mon Nov 30 13:52:33 UTC 2026
Mon Nov 30 13:52:33 UTC 2026
```

**Perintah di Spy (terduga Dummy System, harus selalu ditolak):**

```sh
ping -c 3 -W 2 192.227.3.194
nc -w 3 192.227.3.194 80 </dev/null; echo "status $?"
```

**Hasil:**

```
PING 192.227.3.194 (192.227.3.194) 56(84) bytes of data.

--- 192.227.3.194 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2045ms

status 1
```

**Kondisi 1 (jadwal asli): Lilith dan Unit-01** _(isi setelah dijalankan; target: Lilith berhasil, Unit-01 gagal)_

```sh
ping -c 3 -W 2 192.227.3.194
time nc -w 3 192.227.3.194 80 </dev/null; echo "status $?"
```

**Kondisi 2 (variabel jadwal diubah): Unit-01, Lilith, Spy** _(isi setelah dijalankan; target: Unit-01 berhasil, Lilith gagal, Spy gagal)_

---

## 15. Banjir ping di pusat komando

Tokyo3-Core hanya menjawab maksimal 5 ping per detik. Ping di bawah batas tidak terganggu, dan ping keluar dari Tokyo3-Core tidak dibatasi.

**Perintah di Lilith:**

```sh
ping -i 0.1 -c 50 192.227.4.106
for i in 1 2 3 4 5; do ping -c 1 192.227.4.106; sleep 3; done
```

**Perintah di Tokyo3-Core:**

```sh
iptables -nvL INPUT --line-numbers
ping -i 0.2 -c 20 8.8.8.8
```

**Hasil:** _(isi setelah dijalankan; target: ping rapat sebagian hilang, ping biasa semua berhasil, counter rule pembuangan naik, ping keluar tidak terbatas)_

---

## 16. Pencuri yang mencoba setiap pintu

Koneksi TCP dari Dummy-Plug ke port 22, 23, dan 3306 di Tokyo3-Core dicatat dengan prefix `SCAN-NERV:` lalu ditolak seketika. Port 80 dan 8080 tetap bisa diakses.

**Perintah di Dummy-Plug:**

```sh
for p in 22 23 3306 80 8080; do
  echo "Port $p"
  time nc -w 3 192.227.4.106 "$p" </dev/null
  echo "Status: $?"
done
```

**Hasil:**

```
Port 22

real    0m0.004s
user    0m0.002s
sys     0m0.001s
Status: 1
Port 23

real    0m0.005s
user    0m0.000s
sys     0m0.003s
Status: 1
Port 3306

real    0m0.003s
user    0m0.000s
sys     0m0.002s
Status: 1
Port 80
Welcome to Tokyo3-Core

real    0m0.004s
user    0m0.002s
sys     0m0.001s
Status: 0
Port 8080
syifa imutz

real    0m0.004s
user    0m0.000s
sys     0m0.003s
Status: 0
```

**Perintah di Tokyo3-Core:**

```sh
iptables -nvL CORE16 --line-numbers
```

**Hasil:**

```
Chain CORE16 (1 references)
num   pkts bytes target     prot opt in     out     source               destination
1        3   180 LOG        all  --  *      *       0.0.0.0/0            0.0.0.0/0            LOG flags 0 level 4 prefix "SCAN-NERV:"
2        3   180 REJECT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            reject-with tcp-reset
```

**Uji klien lain (Lilith ke port 22, counter tidak boleh naik):**

```sh
nc -w 3 192.227.4.106 22 </dev/null
iptables -nvL CORE16 --line-numbers
```

**Hasil:** counter `LOG` dan `REJECT` tetap 3 setelah percobaan Lilith.

**Penyimpanan agar bertahan setelah restart:**

```sh
mkdir -p /etc/network/tokyo3 &&
cp /root/soal16.sh /root/layanan-core.sh /etc/network/tokyo3/ &&
(cd /etc/network/tokyo3 && apt-get download netcat-traditional) &&
ls -lh /etc/network/tokyo3/
```

```
total 72K
-rw-rwxr--+ 1 1000 1000 359 Nov 26 23:33 layanan-core.sh
-rw-r--r--+ 1 root root 62K Jan  3  2025 netcat-traditional_1.10-50_amd64.deb
-rw-rwxr--+ 1 1000 1000 382 Nov 26 23:33 soal16.sh
```

```sh
cat > /root/tokyo-core16-start.sh <<'EOF'
#!/bin/sh
set -e
[ "$IFACE" = eth0 ] || exit 0
dir=/etc/network/tokyo3

sh "$dir/soal16.sh"
if ! command -v nc.traditional >/dev/null; then
  dpkg -i "$dir/netcat-traditional_1.10-50_amd64.deb"
fi
sh "$dir/layanan-core.sh"
EOF

sh -n /root/tokyo-core16-start.sh &&
install -m 755 /root/tokyo-core16-start.sh /etc/network/if-up.d/tokyo-core16 &&
echo "Startup nomor 16 terpasang"
```

**Cek setelah Stop → Start:**

```sh
ss -lnt
iptables -S | wc -l; iptables -t nat -S | wc -l
```

```
State     Recv-Q    Send-Q       Local Address:Port        Peer Address:Port
LISTEN    0         1                  0.0.0.0:8080             0.0.0.0:*
LISTEN    0         1                  0.0.0.0:80               0.0.0.0:*
11
4
```

---

## 17. Sihir hitam di jalur paket

Di Fuyutsuki, setiap koneksi TCP dari Magi-Casper ke Zeruel dialihkan ke Pen-Pen. Ping tidak dialihkan. Listener TCP 9000 menyala di Pen-Pen dan Zeruel.

**Rule DNAT di Fuyutsuki:**

```sh
iptables -t nat -nvL PREROUTING --line-numbers
```

**Hasil (sebelum uji):**

```
Chain PREROUTING (policy ACCEPT 32 packets, 2322 bytes)
num   pkts bytes target     prot opt in     out     source               destination
1        0     0 DNAT       tcp  --  eth3   *       192.227.4.58         192.227.4.82         to:192.227.3.194
```

**Perintah di Magi-Casper:**

```sh
printf 'uji-17\n' | nc -w 3 192.227.4.82 9000; echo "Status nc: $?"
```

**Hasil:**

```
Status nc: 0
```

**Perintah di Pen-Pen:**

```sh
grep -Fx 'uji-17' /tmp/listener9000.log
```

**Hasil:**

```
uji-17
```

**Perintah di Fuyutsuki (setelah uji):**

```sh
iptables -t nat -nvL PREROUTING
```

**Hasil:**

```
Chain PREROUTING (policy ACCEPT 32 packets, 2322 bytes)
 pkts bytes target     prot opt in     out     source               destination
    1    60 DNAT       tcp  --  eth3   *       192.227.4.58         192.227.4.82         to:192.227.3.194
```

**Tabel conntrack di Fuyutsuki:** _(isi setelah `conntrack` terpasang)_

```sh
apt-get install -y conntrack
conntrack -L -p tcp --dport 9000
```

**Pesan tidak muncul di Zeruel:** _(isi setelah dijalankan)_

```sh
grep -Fx 'uji-17' /tmp/listener9000.log || echo "tidak ada (benar)"
```

**Ping tidak dialihkan (dari Casper):** _(isi setelah dijalankan)_

```sh
ping -c 2 192.227.4.82
```

**Listener TCP 9000 agar bertahan setelah restart (Pen-Pen, Zeruel, Armisael, Lilith):**

```sh
cat > /root/listener9000.sh <<'EOF'
#!/bin/sh
[ "$IFACE" = eth0 ] || exit 0
[ -z "$(ss -H -lnt 'sport = :9000')" ] || exit 0
nohup sh -c 'while :; do nc -l -p 9000; sleep 1; done' \
  </dev/null >>/tmp/listener9000.log 2>&1 &
EOF

sh -n /root/listener9000.sh &&
install -m 755 /root/listener9000.sh /etc/network/if-up.d/zzzzz-listener9000 &&
echo "$(hostname): startup TCP 9000 terpasang"
```

```
Pen-Pen: startup TCP 9000 terpasang
Zeruel: startup TCP 9000 terpasang
Armisael: startup TCP 9000 terpasang
Lilith: startup TCP 9000 terpasang
```

---

## 18. Gerbang Monolith dan Radar

Node di dalam zona (Zeruel, Armisael, Radar-Array) boleh memulai koneksi ke mana saja. Node di luar zona tidak boleh memulai koneksi ke dalam, kecuali ping dari subnet Terminal.

**Perintah:**

```sh
# Casper (harus berhasil)
ping -c 3 192.227.4.82
ping -c 3 192.227.4.90

# Lilith (harus gagal)
ping -c 3 -W 2 192.227.4.82
ping -c 3 -W 2 192.227.4.90

# Zeruel dan Radar-Array (harus berhasil, balasan sampai)
ping -c 3 192.227.4.74

# Shigeru
iptables -nvL FORWARD --line-numbers
```

**Hasil:** _(isi setelah dijalankan)_

---

## 19. Hukuman untuk sang pengkhianat

Semua lalu lintas masuk dan keluar Armisael diblokir dari luar Armisael. Zeruel tetap normal.

**Perintah di Zeruel (harus berhasil):**

```sh
for t in 8.8.8.8 192.227.4.74; do ping -c 2 $t; done
nc -w 3 8.8.8.8 53 </dev/null; echo "Seele: $?"
nc -w 3 192.227.4.74 9000 </dev/null; echo "Lilith: $?"
```

**Hasil:**

```
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=110 time=21.6 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=110 time=22.2 ms

--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 21.608/21.920/22.232/0.312 ms
PING 192.227.4.74 (192.227.4.74) 56(84) bytes of data.
64 bytes from 192.227.4.74: icmp_seq=1 ttl=60 time=1.09 ms
64 bytes from 192.227.4.74: icmp_seq=2 ttl=60 time=0.722 ms

--- 192.227.4.74 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.722/0.905/1.088/0.183 ms
Seele: 0
Lilith: 0
```

**Rule isolasi (dipasang di luar Armisael):**

```sh
# Shigeru
iptables -I FORWARD 1 -s 192.227.4.83 -j DROP
iptables -I FORWARD 1 -d 192.227.4.83 -j DROP
iptables -I INPUT 1 -s 192.227.4.83 -j DROP
iptables -I OUTPUT 1 -d 192.227.4.83 -j DROP

# Zeruel (tetangga satu switch tidak lewat Shigeru)
iptables -I INPUT 1 -s 192.227.4.83 -j DROP
iptables -I OUTPUT 1 -d 192.227.4.83 -j DROP
```

**Perintah di Armisael (harus gagal):** _(isi setelah rule terpasang)_

```sh
for t in 8.8.8.8 192.227.4.82 192.227.4.74; do ping -c 2 -W 2 $t; done
ping -c 2 -W 2 192.227.4.81
nc -w 3 8.8.8.8 53 </dev/null; echo "Seele: $?"
nc -w 3 192.227.4.82 9000 </dev/null; echo "Zeruel: $?"
nc -w 3 192.227.4.74 9000 </dev/null; echo "Lilith: $?"
```

---

## 20. Uji kebakaran Geofront

Tiga node: Fuyutsuki (router), Magi-Casper, Magi-Balthasar. Rule disimpan dengan `iptables-save` ke `/root/<nama>.rules`, semua rule (termasuk tabel nat) dan rute tambahan dihapus, lalu dipulihkan dua kali berturut-turut dengan `iptables-restore` dan `/root/<nama>.sh`.

### Magi-Balthasar

**Cadangan:**

```sh
cat /root/magi-balthasar.rules
cat /root/magi-balthasar-rute-awal.txt
```

```
default via 192.227.4.57 dev eth0
192.227.4.56/29 dev eth0 proto kernel scope link src 192.227.4.59
```

(Isi `magi-balthasar.rules` sama seperti di nomor 13.)

**Penghapusan dan pemulihan pertama:**

```sh
(
  set -e
  cat > /root/pulih-magi-balthasar.sh <<'EOF'
#!/bin/sh
ip -4 route replace default via 192.227.4.57 dev eth0
EOF

  iptables -F
  iptables -X MAGI13
  iptables -t nat -F
  ip -4 route del default via 192.227.4.57 dev eth0

  echo "Setelah dihapus"
  iptables -S
  iptables -t nat -S
  ip -4 route show

  echo "Pemulihan pertama"
  iptables-restore < /root/magi-balthasar.rules
  sh /root/pulih-magi-balthasar.sh
  iptables -S > /root/filter-1.txt
  iptables -t nat -S > /root/nat-1.txt
  ip -4 route show | sort > /root/rute-1.txt
  sort /root/magi-balthasar-rute-awal.txt > /root/rute-awal-urut.txt
  diff -u /root/rute-awal-urut.txt /root/rute-1.txt
  wc -l /root/filter-1.txt /root/nat-1.txt
)
```

```
Setelah dihapus
-P INPUT ACCEPT
-P FORWARD ACCEPT
-P OUTPUT ACCEPT
-P PREROUTING ACCEPT
-P INPUT ACCEPT
-P OUTPUT ACCEPT
-P POSTROUTING ACCEPT
192.227.4.56/29 dev eth0 proto kernel scope link src 192.227.4.59
Pemulihan pertama
 11 /root/filter-1.txt
  4 /root/nat-1.txt
 15 total
```

**Pemulihan kedua:**

```sh
(
  set -e
  iptables-restore < /root/magi-balthasar.rules
  sh /root/pulih-magi-balthasar.sh

  iptables -S > /root/filter-2.txt
  iptables -t nat -S > /root/nat-2.txt
  ip -4 route show | sort > /root/rute-2.txt

  wc -l /root/filter-1.txt /root/filter-2.txt /root/nat-1.txt /root/nat-2.txt
  for jenis in filter nat rute; do
    diff -u "/root/$jenis-1.txt" "/root/$jenis-2.txt"
  done
  echo "Kedua pemulihan Balthasar identik"
)
```

```
 11 /root/filter-1.txt
 11 /root/filter-2.txt
  4 /root/nat-1.txt
  4 /root/nat-2.txt
 30 total
Kedua pemulihan Balthasar identik
```

**Bukti fungsi:** uji Unit-01 (status 0 pada port 5000 dan 5001) dan Lilith (status 1 pada kedua port, counter `REJECT` naik 2 → 4) ada di nomor 13.

### Magi-Casper

**Bukti fungsi setelah dua kali pemulihan:**

```sh
# Unit-00
printf 'Uji 20 Casper pulih\n' | nc -w 3 192.227.4.58 5000
echo "Status nc: $?"
```

```
Status nc: 0
```

```sh
# Magi-Casper
grep -Fx 'Uji 20 Casper pulih' /root/casper-5000.log
```

```
Uji 20 Casper pulih
```

```sh
# Magi-Casper (APT setelah pemulihan)
apt-get -o APT::Update::Error-Mode=any update
echo "Status APT: $?"
```

```
Status APT: 0
```

### Ringkasan tiga node

| Node | Baris filter, pemulihan 1 → 2 | Baris NAT, pemulihan 1 → 2 | Bukti fungsi |
|---|---:|---:|---|
| Fuyutsuki | 3 → 3 | 5 → 5 | Pesan Casper ke alamat Zeruel diterima Pen-Pen |
| Magi-Casper | 7 → 7 | 4 → 4 | TCP 5000 menerima pesan Unit-00 dan APT berhasil |
| Magi-Balthasar | 11 → 11 | 4 → 4 | Unit-01 diterima dan Lilith ditolak pada kedua port |

### Cek setelah Stop → Start

```sh
ss -lnt
iptables -S | wc -l; iptables -t nat -S | wc -l
```

| Node | Listener | Baris filter | Baris NAT |
|---|---|---:|---:|
| Magi-Casper | 5000 | 7 | 4 |
| Magi-Balthasar | 5000, 5001 | 11 | 4 |
| Pen-Pen | 80, 9000 | 22 | 4 |
| Tokyo3-Core | 80, 8080 | 11 | 4 |
| Zeruel | 9000 | 3 | 4 |
| Armisael | 9000 | 3 | 4 |
| Lilith | 9000 | 3 | 4 |


```sh
iptables -S | sort | uniq -d
```
