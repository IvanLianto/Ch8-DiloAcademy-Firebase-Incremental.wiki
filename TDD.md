# Content Version History

| Time | Ver | Author | Changes |
| --- | --- | --- | --- |
| 11-12-2021 | 0.0 | Ivan Lianto | Initial Document |

# 1. Introduction

Incremental Game adalah permainan kasual yang dimainkan dengan cara pemain klik pada layar dan pemain akan mendapatkan _gold_ seiring dengan banyaknya pemain menekan pada layar. Pemain juga dapat mendapatkan _gold_ secara otomatis tiap detiknya meskipun pemain tidak melakukan klik pada layar.

## 1.1 Purpose & Objective

Pemain dapat meningkatkan penghasilan _gold_ dengan cara membeli dan meningkatkan _resources_ yang ada sehingga penghasilan pemain akan bertambah.

## 1.2 Project Scope

Beberapa fitur yang terdapat pada permainan ini adalah sebagai berikut:

* _Coin Tap/Clicking_
* _Unlock_ dan _Upgrade Resource_
* _Auto collect_ per-detik
* _Achievement_
* _Local_ & _Cloud Save System_
* _Firebase Analytic_

# 2. Technical Overview
## 2.1 Target System Requirements

Platform: Android 4.1

RAM: 512 MB

## 2.2 Tools Used

| Users | Tool | Use |
| --- | --- | --- |
| Programmer | Unity Engine 2018.3.3f1 | Game Programming |
| Programmer | Java SDK | jdk_v1.8.0_291 and jre_v1.8.0_291-b10 |
| Programmer | Android SDK | Android API Level 30 |
| Programmer | Firebase SDK | Cloud Save dan Analytic |

## 2.3 Engines & Middleware

Game ini dibuat dengan menggunakan Game Engine Unity, Android SDK dan Java SDK _tools_ untuk _android_, dan Firebase sebagai tools untuk menyimpan _save game_ dan melakukan _analytic_.

## 2.4 File Format

| Category | Format | Use |
| --- | --- | --- |
| Sprites | .png | Asset gambar di dalam game |
| Script | .cs | Game Script |

## 2.5 Technical Code

Platform: Android

Programming Languange: C#

# 3. Technical Feature
## 3.1 Coin Tap/Clicking
Pemain dapat klik koin pada layar dan akan mendapatkan _gold_ seiring pemain melakukan klik koin tersebut.

### 3.1.1 Tap Area
Menyediakan area dimana pemain dapat melakukan _tap_ untuk menambah jumlah _gold_.

### 3.1.2 Tap Text
_Text_ yang akan keluar seiring pemain mengklik koin dan akan menampilkan jumlah _gold_ yang didapatkan oleh pemain tiap kliknya.

## 3.2 Unlock dan Upgrade Resources
_Resources_ berguna untuk meningkatkan penghasilan pemain melalui pendapatan pasif tiap detiknya dan klik pada koin.

### 3.2.1 Resources List
Terdapat beberapa _list_ resources yang dapat pemain beli dan _upgrade_

### 3.2.2 Resources Unlock dan Upgrade
Pemain diwajibkan terlebih dahulu membeli _resources_ sebelum pemain melakukan _upgrade_ pada _resources_ tersebut. Pemain juga diharuskan untuk melakukan _unlock_ terlebih dahulu sebelum melakukan _unlock_ pada _resources_ selanjutnya.

## 3.3 Auto Collect per detik
Pemain akan mendapatkan _gold_ secara otomatis tiap detiknya. Namun _gold_ yang didapatkan jumlahnya lebih sedikit dibandingkan ketika pemain mengklik koin.

## 3.4 Achievement
Pemain akan mendapatkan _achievement_ ketika pemain berhasil _unlock resources_ baru.

## 3.5 Local & Cloud Save System
Pemain dapat melakukan _save_ secara lokal yang akan disimpan pada perangkat pemain dan secara _cloud_ menggunakan Firebase. Pemain dapat memilih apakah pemain ingin melakukan secara lokal atau _cloud_

## 3.6 Firebase Analytic
Firebase Analytic memungkinkan _developer_ untuk melakukan _tracking_ pada aktivitas pemain tergantung dari parameter apa saja yang ingin dilacak.

# 4. Technical Design
## 4.1 Class Diagram
![](https://camo.githubusercontent.com/c90473b85165b9d52b2ba3c786c437e39d2b15aac9b898a822981bf1c2fd817a/68747470733a2f2f692e696d6775722e636f6d2f6c6f61686258662e6a7067)

## 4.2 Activity Diagram
![](https://camo.githubusercontent.com/1aecd718975b2cfcc4bb7a0f86cbad117dffaa920efa08f937d9d48f5fcadfff/68747470733a2f2f692e696d6775722e636f6d2f51495649784f352e6a7067)

# 5. Administrative Data
## 5.1 Others
| Category | Value | Note |
| --- | --- | --- |
| Firebase | ivanlianto59@gmail.com | Email Firebase |
| Username | Ivan Lianto | Repository Owner |

