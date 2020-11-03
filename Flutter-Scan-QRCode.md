# Flutter Scann QrCode
```javascript
 status : success 
```


1. Import dependencies `qrscan`  , lalu jalankan `flutter pub get`, seperti berikut: 

![](https://user-images.githubusercontent.com/35651583/98026279-75048180-1e3d-11eb-9bc3-28663b238009.png)

2. Pada main.dart import qrscan.dart  , seperti berikut : 

![image](https://user-images.githubusercontent.com/35651583/98026504-cd3b8380-1e3d-11eb-9e23-201831526193.png)

3. Persiapkan tampilan sederhana yang terdiri dari Text untuk menampilkan data, dan tombol untuk melakukan scan,
4. Buat variable `data` bertipe `String` untuk menampung data hasil scan,
5. Deklarasikan permission untuk INTERNET, CAMERA, dan VIBRATE pada android/app/src/debug/manifest.xml dan android/app/src/profile/manifest.xml seperti berikut : ![manifest.xml](https://user-images.githubusercontent.com/35651583/98026136-4090c580-1e3d-11eb-923f-478978de0fc6.png)
6. kembali ke main.dart : 
7. buat method scanNow (async),  untuk menjalankan kamera untuk scan , seperti berikut:

![function scan](https://user-images.githubusercontent.com/35651583/98026818-4aff8f00-1e3e-11eb-8765-59e0af88b7e5.png)

8. panggil method scanNow pada atribute onpreess button, jalankan aplikasi.


hasil : 
![](https://raw.githubusercontent.com/leyan95/qrcode_scanner/master/example/android/app/src/main/res/drawable/qr_scan.gif)

