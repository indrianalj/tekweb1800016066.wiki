Langkah-Langkah :
1.	Download source code CodeIgniter 4 lalu Ekstrak file tersebut 
![1](https://user-images.githubusercontent.com/62321656/86557119-6dac9480-bf7f-11ea-8ab8-e61e27abd869.png)

2.	Jika sudah diekstrak pindahkan file nya ke folder Xampp/htdocs lalu beri nama sesuai dengan kebutuhan kita 
![2](https://user-images.githubusercontent.com/62321656/86556782-72247d80-bf7e-11ea-87a7-04519cda3af1.png)

3.	Cek instalasi CodeIgniter apakah sudah berhasil atau belum dengan cara buka CMD lalu ketikkan perintah seperti berikut
![3](https://user-images.githubusercontent.com/62321656/86556794-781a5e80-bf7e-11ea-83ea-bb5873981b91.png)

4.	Jika sudah lalu buka browser, ketikkan localhost:8080. Jika berhasil akan muncul tampilan seperti berikut
![4](https://user-images.githubusercontent.com/62321656/86557004-1d353700-bf7f-11ea-8cc3-42d551a9f6d6.png)

5.	Membuat database, lakukan seperti pada gambar berikut
![5](https://user-images.githubusercontent.com/62321656/86556801-810b3000-bf7e-11ea-9b76-d96e74fda1eb.png)
![6](https://user-images.githubusercontent.com/62321656/86556814-89636b00-bf7e-11ea-885c-53ace48d6cb2.png)

6.	Untuk menghubungkan database yang telah kita buat, kita perlu mengubah skrip database.php seperti berikut
![7](https://user-images.githubusercontent.com/62321656/87065385-2b16e080-c23b-11ea-9a84-5434c1e29197.png)

7.	Buat file baru bernama m_user.php. Pada file m_user.php buat skrip seperti berikut
![8](https://user-images.githubusercontent.com/62321656/87065389-2c480d80-c23b-11ea-9b2e-40b668e1bd63.png)


8.	Buat file baru bernama Home.php. Pada file home.php buat skrip seperti berikut
![9](https://user-images.githubusercontent.com/62321656/87065392-2ce0a400-c23b-11ea-9335-56eebbc889eb.png)



9.	Untuk membuat template nya kita menggunakan skrip yg ada di bootstrap dibawah ini
![10](https://user-images.githubusercontent.com/62321656/87065394-2fdb9480-c23b-11ea-819f-e7ac564007f5.png)

10.	Pada file login.php ubah kode seperti berikut
![11](https://user-images.githubusercontent.com/62321656/87065407-30742b00-c23b-11ea-9e15-375e8fd81410.png)


11.	Pada folder views buat file baru bernama user_form.php. Buat kode seperti berikut pada file use_form.php
![12](https://user-images.githubusercontent.com/62321656/87065411-310cc180-c23b-11ea-89cf-9f209d00d1fc.png)
![13](https://user-images.githubusercontent.com/62321656/87065413-323dee80-c23b-11ea-8b2c-76ba76264dec.png)


12.	Jika langkah sebelumnya sudah berhasil maka hasil running akan menjadi seperti berikut
![14](https://user-images.githubusercontent.com/62321656/86989315-5ca09500-c1c4-11ea-8020-7b050d10dd0e.png)

13.	agar tampilan form login menjadi rata tengah kita perlu mengubah skrip seperti berikut
![15](https://user-images.githubusercontent.com/62321656/87065419-32d68500-c23b-11ea-9816-199979e6df0e.png)

14.	lalu hasilnya akan menjadi seperti berikut
![16](https://user-images.githubusercontent.com/62321656/87065425-3538df00-c23b-11ea-9acf-1bb784693a82.png)

15.	tambahkan skrip pada file login.php seperti berikut
![17](https://user-images.githubusercontent.com/62321656/87065430-366a0c00-c23b-11ea-8f63-eca045d7493b.png)

16.	buat file baru pada folder views seperti berikut. tambahkan skrip pada file user_view yang telah kita buat seperti berikut
![18](https://user-images.githubusercontent.com/62321656/87065433-3702a280-c23b-11ea-8107-e3445056ebea.png)

17.	tambahkan lagi file pada folder controllers seperti berikut. tambahkan skrip pada file user.php yang telah kita buat seperti berikut
![19](https://user-images.githubusercontent.com/62321656/87065436-379b3900-c23b-11ea-9176-584dd49292e0.png)

18.	Jika di run maka hasil dari skrip user.php dan user_view.php akan menjadi seperti berikut
![20](https://user-images.githubusercontent.com/62321656/87065438-3a962980-c23b-11ea-836b-8ca089848d50.png)

19.	Untuk memberi tampilan peringatan bahwa email/password yang dimasukkan salah kita perlu menambahkan skrip seperti gambar dibawah ini
![21](https://user-images.githubusercontent.com/62321656/87065444-3b2ec000-c23b-11ea-9138-196e3f791054.png)
![22](https://user-images.githubusercontent.com/62321656/87065450-3bc75680-c23b-11ea-9a70-9d4460a8ad24.png)

20.	Jika berhasil maka akan muncul peringatan salah seperti dibawah ini
![salah log](https://user-images.githubusercontent.com/62321656/87438317-92f17080-c619-11ea-9423-47a8ec4a1663.png)

21.	Untuk Logout setelah berhasil masuk pada menu Login Form maka kita perlu menambahkan skrip seperti berikut
![24](https://user-images.githubusercontent.com/62321656/87065367-25b99600-c23b-11ea-8056-3269227e9c30.png)
![25](https://user-images.githubusercontent.com/62321656/87065379-28b48680-c23b-11ea-9f02-0c4b83f696bd.png)

22.	Untuk memberi tampilan nama user setelah berhasil login maka perlu menambahkan skrip seperti berikut
![26](https://user-images.githubusercontent.com/62321656/87065383-2a7e4a00-c23b-11ea-8025-ac3acb5b8ad0.png)

23. maka hasilnya akan seperti berikut
![hello](https://user-images.githubusercontent.com/62321656/87438351-9a187e80-c619-11ea-9bcd-b007c0013a6f.png)

Sekian dan terimakasih. mohon maaf apabila ada kekurangan dalam pembuatan Tugas ini, karena saya pun masih belajar. semangat:)

