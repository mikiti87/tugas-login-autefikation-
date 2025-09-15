Halo! Wah, keren banget project-nya! Aku juga lagi belajar Flutter nih, seru ya.

Aku coba lihat-lihat kode register_page.dart-nya, kayaknya ada beberapa hal kecil yang bisa kita benerin bareng biar makin mantap.

Pertama, aku lihat ada import yang dobel di bagian paling atas. Kayaknya yang satu bisa kita hapus aja biar lebih rapi.

register_page.dart
-1
+0
 Show full code block 
import 'package:flutter/material.dart';
import 'package:flutter_application_1/data/user_data.dart';
import 'package:flutter_application_1/data/user_data.dart';

class RegisterPage extends StatefulWidget {
  const RegisterPage({super.key});

Terus, aku kepikiran, gimana kalau pas registrasi kita cek dulu email-nya udah pernah didaftarin atau belum? Biar nanti datanya nggak ketimpa kalau ada yang daftar pake email yang sama. Kita juga bisa kasih pesan yang lebih spesifik kalau ada kolom yang kosong.

Menurutku, kita bisa ubah sedikit fungsi _register-nya jadi kayak gini:

register_page.dart
-15
+27
 Show full code block 
    String email = _emailController.text;
    String password = _passwordController.text;

    if (fullName.isNotEmpty && email.isNotEmpty && password.isNotEmpty) {
    // Cek dulu kalau ada kolom yang kosong
    if (fullName.isEmpty || email.isEmpty || password.isEmpty) {
      _showErrorDialog('Registrasi Gagal', 'Semua kolom wajib diisi ya!');
      return;
    }

    // Cek kalau emailnya udah ada yang pakai
    if (userData.containsKey(email)) {
      _showErrorDialog('Registrasi Gagal', 'Email ini sudah terdaftar, coba pakai email lain.');
    } else {
      userData[email] = {
        'fullName': fullName,
        'password': password,
          ],
        ),
      );
    } else {
      showDialog(
        context: context,
        builder: (context) => AlertDialog(
          title: const Text('Registrasi Gagal'),
          content: const Text('Harap isi semua kolom.'),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(context),
              child: const Text('OK'),
            ),
          ],
        ),
      );
    }
  }
<img width="1920" height="1080" alt="Screenshot (403)" src="https://github.com/user-attachments/assets/1ed1f83d-6a3d-40c4-9d1e-b54ff9bd224a" />

  // Bikin fungsi kecil buat nampilin error, biar rapi
  void _showErrorDialog(String title, String content) {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text(title),
        content: Text(content),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('OK'),
          ),
        ],
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(

Dengan begini, alurnya jadi lebih jelas buat pengguna. Kalau ada yang salah, pesannya langsung ngasih tau apa masalahnya.

Semoga membantu ya! Semangat terus ngodingnya!
