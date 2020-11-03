# Flutter Scann QrCode
```javascript
 status : masih error 
```


1. Import dependencies `qrscan` dan `simple_permissions`, lalu jalankan `flutter pub get`,
2. Pada main.dart import qrscan.dart dan simple_permissions.dart,
3. Persiapkan tampilan sederhana yang terdiri dari Text untuk menampilkan data, dan tombol untuk melakukan scan,
4. Buat variable `data` bertipe `String` untuk menampung data hasil scan,
5. Deklarasikan permission untuk INTERNET, CAMERA, dan VIBRATE pada android/app/src/debug/manifest.xml dan android/app/src/profile/manifest.xml seperti berikut : ![manifest.xml](https://user-images.githubusercontent.com/35651583/98022219-e7726300-1e37-11eb-803e-f2ff20244bc4.png)
6. kembali ke main.dart : 
7. buat method scanQr (async), yang mengecek permission camera
8. ceknya : buat variable bolean result = await SImplepersission.checkpermission(Permission.camera);
9. jiika not true maka minta izin dengan cara
10. buat variable PermissionStatus status = PermissionStatus.notDeterminded
11.didalam pengecekan status = await SimplePermission.requestPermission(Permission.camera)

12. jika result atau status == PermissionStatus.authorized: maka scan qrcode nya
13.  String scan Result = await scan();
14  kemudian ubah data di dalam setstate

code : 
![](https://user-images.githubusercontent.com/35651583/98022683-7da68900-1e38-11eb-8917-c81ce01370d0.png)

