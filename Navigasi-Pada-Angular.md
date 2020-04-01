**Langkah - langkah :**
1. Buka locallhost yang telah kita buat minggu lalu.

![image](https://user-images.githubusercontent.com/62321033/78158331-4bc8e080-746b-11ea-8e08-c851c3e71e24.png)

2. Kemudian tambahkan file baru untuk membuat navigasi pada halaman utama di sublime.

![image](https://user-images.githubusercontent.com/62321033/78159360-a7e03480-746c-11ea-8d40-ccd38a67a167.png)

3. Buat halaman baru pada gitbash dengan menggunakan ng g component pages/praktikum.

![image](https://user-images.githubusercontent.com/62321033/78165508-9ea79580-7475-11ea-880e-6bc3f91bab7c.png)

![image](https://user-images.githubusercontent.com/62321033/78160087-a7946900-746d-11ea-891c-25c0cd94c9ff.png)

4. Setelah berhasil membuat halaman akan muncul folder baru didalam folder app secara otomatis.

![image](https://user-images.githubusercontent.com/62321033/78161400-9187a800-746f-11ea-8964-7eaebbd24f5a.png)

5. Pada app.module.ts telah otomatis menambahkan halaman baru yang telah kita buat.

![image](https://user-images.githubusercontent.com/62321033/78161911-56d23f80-7470-11ea-88b3-c3ae69285fcb.png)

6. Selanjutnya kita mengatur routing nya agar ketika kita klik navigasi praktikum akan memunculkan halaman praktikum yang kita buat.

![image](https://user-images.githubusercontent.com/62321033/78162204-b597b900-7470-11ea-9d33-5a0c42f03404.png)

7. Import ini bisa kita dapatkan didalam app.module.ts

![image](https://user-images.githubusercontent.com/62321033/78162579-466e9480-7471-11ea-9916-e14a8c7db50d.png)

8. _<router-outlet></router-outlet>_ ini berfungsi untuk memanggil hasil halaman dari yang kita buat.

![image](https://user-images.githubusercontent.com/62321033/78162877-bc72fb80-7471-11ea-898e-50cbc503414c.png)

![image](https://user-images.githubusercontent.com/62321033/78163070-065be180-7472-11ea-9133-5212b177d747.png)

9. Tambahkan _routerLink_ untuk memanggil page halaman yang telah kita buat yang diatur oleh routing. 

![image](https://user-images.githubusercontent.com/62321033/78163274-5d61b680-7472-11ea-825f-5c3ca9963a54.png)

10. Isi dari halaman bisa kita ubah di dalam ___praktikum1.component.html___ 

![image](https://user-images.githubusercontent.com/62321033/78163604-d103c380-7472-11ea-8c26-33c30fcacd7a.png)

11. Selanjutnya kita tambahkan navigasi _back_ agar dapat kembali seperti awal.

![image](https://user-images.githubusercontent.com/62321033/78164446-f513d480-7473-11ea-9c92-b600e36719e6.png)

12. Untuk memasukan foto, ketik seperti pada gambar dibawah ini kemudian foto masukan pada folder _assets_.

![image](https://user-images.githubusercontent.com/62321033/78165053-f4c80900-7474-11ea-95ad-c1f5404d2d72.png)

![image](https://user-images.githubusercontent.com/62321033/78165239-38bb0e00-7475-11ea-9596-5278a77ba624.png)

13. Setelah selesai semua maka tampilan akhirnya akan seperti ini.

![image](https://user-images.githubusercontent.com/62321033/78164785-7f5c3880-7474-11ea-90cf-43b3e8ec90b8.png)

14. Jika navigasi _back_ di klik maka halaman akan hilang.

![image](https://user-images.githubusercontent.com/62321033/78164939-c2b6a700-7474-11ea-8cea-ef4b53d67f3b.png)

15. Push file ke dalam github menggunakan gitbash.

![image](https://user-images.githubusercontent.com/62321033/78166220-a287e780-7476-11ea-85eb-606b84a908ff.png)

![image](https://user-images.githubusercontent.com/62321033/78166303-be8b8900-7476-11ea-8021-3e2e76b8bdbc.png)

