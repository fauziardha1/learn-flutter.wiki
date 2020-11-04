`status : success`

1. siapkan tampilan
2. plugin http: any
3. di main.dart import http.dart as http
4. buat class PostResult, dengan atribute yang sama dengan response json api,
5. buat method factory di class PostResult yang menghasilkan object PostResult
6. buat method static Future yang menambil data dari http dan memanggil factory sebagai kembalian : 

   didalam static future methode siapkan parameter yang dibutuhkan,

   siapkan url api nya

   panggil methode http.post() dan tampung kembaliannya di variable dynamic misal 'dataMentah',

   convert dataMentah jadi json dengan json.decode(dataMentah), dan tampung di variable baru misal 'dataJson',

   kembalikan dengan memanggil factory methode dan dataJson sebagai parameternya


code :+1: : 

![image](https://user-images.githubusercontent.com/35651583/98071815-2388e080-1e97-11eb-98de-eb25da3eba36.png)
![image](https://user-images.githubusercontent.com/35651583/98071715-e02e7200-1e96-11eb-81de-c27d81f1e84b.png)

![screenshot-2020-11-04_12 14 19 291](https://user-images.githubusercontent.com/35651583/98071966-87130e00-1e97-11eb-8a09-3ce74cedfa4f.png)
![screenshot-2020-11-04_12 16 23 043](https://user-images.githubusercontent.com/35651583/98072051-b590e900-1e97-11eb-9b74-e2c34a0393f1.png)






