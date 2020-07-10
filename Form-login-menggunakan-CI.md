# Form login menggunakan Ci
1. Download aplikasi codeigniter sesuai kebutuhan windows. Jika sudah di download save folder di xampp-htdocs. Rename folder menjadi form-login

   ![](https://user-images.githubusercontent.com/62324272/87132798-9787f300-c2c0-11ea-931b-2a2deb248eb7.JPG)

2. Download frame login, gunakan frame dari stisla. Simpan dan ekstrak folder pada xampp-htdocs, kemudian folder stisla copy ke folder form-login dibagian public-template.

   ![](https://user-images.githubusercontent.com/62324272/87132853-aa9ac300-c2c0-11ea-96ee-6b2b00c5ee4d.png)

3. Membuat database di SQL dengan email sebagai primarynya.

   ![](https://user-images.githubusercontent.com/62324272/87132918-c1411a00-c2c0-11ea-945f-9c9f8a7fe9ef.JPG)

4. Gunakan software Atom sebagai aplikasi editor code. Buka file App.php dan sesuaikan dengan nama databasenya (line 26)

   ![](https://user-images.githubusercontent.com/62324272/87133045-f6e60300-c2c0-11ea-96df-5419003b2cb6.JPG)

5. Sesuaikan nama database seperti yg di sql pada file database.php

   ![](https://user-images.githubusercontent.com/62324272/87133073-02d1c500-c2c1-11ea-9e59-be6de217f2ca.JPG)

6. Pada folder Controller terdapat beberapa file : File Home.php

   ![](https://user-images.githubusercontent.com/62324272/87133116-0feeb400-c2c1-11ea-9ddc-d64d00fdd2eb.JPG)

7. Lalu file User.php

   ![](https://user-images.githubusercontent.com/62324272/87133141-18df8580-c2c1-11ea-9e46-88cfacec9b07.JPG)

8. Kemudian di folder Models terdapat M_User.php

   ![](https://user-images.githubusercontent.com/62324272/87133156-1f6dfd00-c2c1-11ea-9a61-bfa4d570f385.JPG)

9. Folder Views dan beberapa file di dalamnya

   ![](https://user-images.githubusercontent.com/62324272/87133166-26950b00-c2c1-11ea-8138-6ceeda43132a.JPG)

10. Login.php

    ![](https://user-images.githubusercontent.com/62324272/87133187-2bf25580-c2c1-11ea-8f14-8b5d31e45505.JPG)
    ![](https://user-images.githubusercontent.com/62324272/87133245-3e6c8f00-c2c1-11ea-9eb2-9a689b1f7718.JPG)

11. Register.php

    ![](https://user-images.githubusercontent.com/62324272/87133296-4d534180-c2c1-11ea-9637-d211e38ab73c.JPG)

12. Terdapat folder Templates di folder Views yang berisi beberapa file :
    * Content.php

    ![](https://user-images.githubusercontent.com/62324272/87133315-547a4f80-c2c1-11ea-8817-65b65819381e.JPG)

    * Footer
    
    ![](https://user-images.githubusercontent.com/62324272/87133328-5c39f400-c2c1-11ea-9ac7-b61bdb7bccb1.JPG)

    * Header.php

    ![](https://user-images.githubusercontent.com/62324272/87133349-63610200-c2c1-11ea-9f60-75cd6f4cec89.JPG)

    * Wrapper.php

    ![](https://user-images.githubusercontent.com/62324272/87133383-707df100-c2c1-11ea-9d51-30539a34a2cd.JPG)

13. Tampilan_Login.php

    ![](https://user-images.githubusercontent.com/62324272/87133397-7378e180-c2c1-11ea-8d4a-989e1686fbd3.JPG)

14. Koneksi.php

    ![](https://user-images.githubusercontent.com/62324272/87133418-7bd11c80-c2c1-11ea-9a6e-da6852405001.JPG)

15. Tampilan localhost/form-login/

    ![](https://user-images.githubusercontent.com/62324272/87133431-812e6700-c2c1-11ea-90e9-1b5ce1f8ae33.JPG)

16. Klik Public lalu akan muncul form login seperti ini

    ![](https://user-images.githubusercontent.com/62324272/87133441-85f31b00-c2c1-11ea-852a-f404ceeaf3ce.JPG)

17. Klik buat akun agar bisa login menggunakan akun baru

    ![](https://user-images.githubusercontent.com/62324272/87133456-8b506580-c2c1-11ea-8d5b-97ce2a2f783f.JPG)

18. Ketika registrasi berhasil akan muncul tampilan seperti ini

    ![](https://user-images.githubusercontent.com/62324272/87133465-90151980-c2c1-11ea-9089-b9d6a65d1607.JPG)

19. Setelah registrasi berhasil, cek pada database SQL untuk mengetahui data yang masuk

    ![](https://user-images.githubusercontent.com/62324272/87133484-95726400-c2c1-11ea-89b0-2b45d623ad70.JPG)

20. Tampilan setelah login

    ![](https://user-images.githubusercontent.com/62324272/87133492-9b684500-c2c1-11ea-836d-55d7d4381962.JPG)

21. Jangan lupa Push setelah program berhasil

    git init

    git add .

    git commit -m "form login-form"

    git remote add origin https://github.com/fadilakbar36/Form-Login.git

    git push origin master

## NB: MAAF SAYA LUPA SCREENSHOT SAAT PUSH KE GITHUB

