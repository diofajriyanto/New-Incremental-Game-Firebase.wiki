# 1. Introduction
Game Incremental merupakan sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progressnya. Game Incremental menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player

## 1.1Purpose & Objective

Incremental Game bertujuan dimana player yang senang bermain game menggunakan element tap tap dan menghasilkan gold untuk mengupgrade resource. Target dari Incremental Game adalah player di haruskan untuk mengupgrade setiap resource yang di berikan agar menambah gold agar banyak dan memperbanyak tap tap pada gambar coin

## 1.2Project Scope

Pada game ini akan diimplementasikan fitur-fitur berikut:
- Tap tap untuk menghasilkan gold
- Mengupgrade resource
- Membuka setiap resource yang tersedia (unlock resource)
- Menyimpan data ke Local maupun Cloud Firebase

# 2. Technical Overview
## 2.1Target System Requirements
Platform/OS: Android 7<br>
RAM: 512 MB

## 2.2Tools Used
| Type | Extension | Description |
| ------ | ------ |------  |
| Prog | Java SDK |Java version 16.0.2  |
| Prog | Unity |Ver 2018.4.3 |
| Prog | Firebase | Firebase Ver 8.3.0  |<br>
## 2.3Engines & Middleware

Game ini dibuat menggunakan unity engine project 2D (Unity2D), dan menggunakan Firebase sebagai database bagian cloud 

## 2.4File Format
| Type | Extension | Description |
| ------ | ------ |------  |
| Asset | .png |Image used in game  |
| Code | .cs |Game script |
| Audio | Mp3 | SFX  |<br>

## 2.5Technical Code
### 2.5.1Technical specification
| Type |  Description |
| ------ | ------  |
| Platfrom | Android Mobile  |
| Programming language | C# |<br>

# 3. Technical Feature
## 3.1Fitur Upgrade Resourse
Penjelasan fitur dan problem yang dihadapi, dan solusinya

Pada game Incremental Game, memiliki Resource yang perlu di upgrade oleh player untuk meningkatkan pendapatan gold perdetik
### 3.1.1Resource  UI

Game object Resource UI menambahkan beberapa child dari Resource UI untuk menampilkan tampilan upgrade pada resourcenya
### 3.1.2Solution 2
Pada auto collect akan langsung menghasilkan gold dengan ketentuan waktu tertentu dan gold yang di dapatkan dapat digunakan untuk mengupgrade resource

Ex : semakin banyak player tap tap pada area tap, maka semakin banyak pula gold yang di hasilkan setiap detik. Dan untuk upgrade resource, semakin tinggi upgrade resource nya maka akan semakin banyak pula penghasilan gold perdetik
### 3.1.3Selected Implementation
Solusi yang dipilih dan alasannya

Game object Resource UI yang berada di folder prefabs dan script resource controller ditambahkan guna untuk meng upgrade resource yang telah di sediakan pada Incremental Game

## 3.2Fitur Penyimpanan Local dan Cloud menggunakan Firebase
Penjelasan fitur dan problem yang dihadapi, dan solusinya

Pada fitur penyimpanan data Local dan Cloud menggunakan Firebase ini, saat bermain game Incremental Game, gold yang di hasilkan dengan jumlah tertentu akan tersimpan didatabase dan jika di mainkan kembali jumlah goldnya akan sama 
### 3.2.1Penyimpanan Local  

Data yang disimpan pada penyimpanan local akan di simpan melalui penyimpanan telepon atau HP
### 3.2.2Penyimpanan Cloud
Data yang tersimpan pada penyimpanan cloud akan disimpan melalui penyimpanan Firebase yang telah di buat 
### 3.2.3Selected Implementation
Solusi yang dipilih dan alasannya

Pada penyimpanan Local dan Cloud Firebase ini digunakan untuk menyimpan gold yang sudah diperoleh user agar jika dimainkan kembali, goldnya tidak mengulang serta resource nya tidak mengulang juga. Dan perbedaan dari penyimpanan Local dan Cloud yaitu sama sama menyimpan data tetapi pada penyimpanan Local itu data yang tersimpan berada pada HP dan penyimpanan Cloud itu data yang tersimpannya di data base Firebase

## 3.3	Fitur auto collect gold
Penjelasan fitur dan problem yang dihadapi, dan solusinya

Pada fitur auto collect gold ini, player dapat menghasilkan gold tanpa harus tap gold
### 3.3.1Implementasi Game Manager

Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager
### 3.3.2Selected Implementation
Selected Implementation 1 yaitu menggunakan game manager untuk pemanggilan auto collect goldnya

# 4. Technical Design
## 4.1Class Diagram

[[https://github.com/diofajriyanto/New-Incremental-Game-Firebase/blob/setup-and-fire-analytics/Untitled%20Diagram.jpg]]

## 4.2Activity Diagram

[[https://github.com/diofajriyanto/New-Incremental-Game-Firebase/blob/setup-and-fire-analytics/Untitled%20Diagram%20(1).jpg]]

# 5. Administrative Data
## 5.1Database
| Item | Value | Note |
| ------ | ------ |------  |
| Email | diofajriyanto22@gmail.com |Email untuk firebasenya  |
| DB username | Dio | Untuk username |
| DB password | Fajriyanto | Untuk password  |<br>

# 6. Reusable Codes
1.GameManager.cs digunakan untuk mengakses Button dan upgrade resource<br>
2.AchievementController.cs mengatur popup notifikasi pada saat membuka achievement<br>
3.TapText.cs  digunakan untuk tap tap pada area tap<br>
4.ResourceController.cs  digunakan untuk mengatur gold info, auto collect dan prefabs UI<br>
5.AnalysisManager.cs digunakan untuk analisis siapa saya yang bermain game<br>
## 6.1 Modul
### 6.1.1Description
Modul ini digunakan untuk mengimplementasikan game Incremental Game yang saya buat

link drive : <a href="https://drive.google.com/file/d/1TzLyAvY7wEL0YnlG5DV3tYP-OAymYJsq/view?usp=sharing"> Technical Design Document </a>