---
layout: default
title: Let's Collab
lang: th
---
# [ Let's Collab ] งานกลุ่ม

ทดลองสร้าง user ของแต่ละคนบน Linux Server แล้วให้ทุกคนในกลุ่ม SSH เข้ามาพร้อมกันจากคนละแอปและคนละอุปกรณ์

## ข้อมูลเครื่องที่ใช้ทดสอบ

- **Server:** CentOS 7 (รันบน VirtualBox ตั้ง Network เป็น Bridged Adapter ต่อ Hotspot วงเดียวกัน)
- **Server IP:** `172.20.10.3` (Port `22`)

| User | แอป / ระบบที่ใช้ | Terminal | IP ใน `who` |
|------|------------------|----------|-------------|
| `jakkapat` | Termius (iOS) | pts/0 | 172.20.10.1 |
| `matnalin` | a-Shell (iPadOS) | pts/1 | 172.20.10.2 |
| `piyongkul` | PuTTY (Windows) | pts/2 | 172.20.10.9 |
| `nathawat` | WebSSH (iPadOS) | pts/3 | 172.20.10.4 |

## ขั้นตอนการทำ

1. สร้าง user ตามชื่อของแต่ละคนและตั้งรหัสผ่านด้วย `root`
   ```bash
   useradd piyongkul
   passwd piyongkul

   useradd matnalin
   passwd matnalin

   useradd jakkapat
   passwd jakkapat

   useradd nathawat
   passwd nathawat
   ```

2. แก้ไฟล์ `/etc/ssh/sshd_config` เปิด `UseDNS no` แล้วรีสตาร์ท `sshd` เพื่อให้ตอนเช็ค `who` เครื่องที่ปล่อย Hotspot แสดงเป็นเลข IP จริงแทนคำว่า `gateway`
   ```bash
   vi /etc/ssh/sshd_config
   # แก้เป็น UseDNS no
   systemctl restart sshd
   ```

3. ให้ทุกคน SSH เข้ามาที่ `172.20.10.3` พร้อมกัน แล้วพิมพ์ `whoami` กับ `who` เช็คผู้ใช้งานที่ออนไลน์อยู่

## รูปผลการทดลอง

### การสร้าง User บนเครื่อง Server
![](img/ssh-collab-useradd.png)

### เช็ค IP เครื่องและรัน `who` บน Server
![](img/ssh-collab-who.png)

### หน้าจอฝั่งผู้ใช้งานแต่ละคน

**1. piyongkul - PuTTY (Windows)**
![](img/ssh-collab-piyongkul.png)

**2. matnalin - a-Shell (iPadOS)**
![](img/ssh-collab-matnalin.jpg)

**3. jakkapat - Termius (iOS)**
![](img/ssh-collab-jakkapat.jpg)

**4. nathawat - WebSSH (iPadOS)**
![](img/ssh-collab-nathawat.jpg)

## สมาชิกกลุ่ม ซอลคลองหลวง

- Jakkapat Srimek 6730200031 (`jakkapat`) · [ดูรายงาน](https://jakkapat1513123.github.io/Lets-collab)
- Matnalin Chotwattanasakul 6730200685 (`matnalin`) · [ดูรายงาน](https://matnalinc-dotcom.github.io/Lets-collab)
- Piyongkul Tongrujiroj 6730200618 (`piyongkul`) · [ดูรายงาน](https://kluaykai.github.io/Lets-collab)
- Nathawat Thalanggan 6730200138 (`nathawat`) · [ดูรายงาน](https://nathawat138.github.io/Lets-collab)

