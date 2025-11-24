# Assignment 4 – Vue.js: Simple To-Do List

- **Nama** : [MUHAMMAD FAWAZ HADIMAULLOH]
- **NIM** : [F1D02310079]

---

## Deskripsi Tugas

Pada tugas ini saya membangun sebuah aplikasi **To-Do List sederhana** menggunakan **Vue.js**.  
Aplikasi ini menekankan pada konsep dasar Vue seperti:

- Reaktivitas data menggunakan `ref()`
- Two-way binding dengan `v-model`
- Event handling (`@submit.prevent`, `@click`)
- Rendering list menggunakan `v-for`
- Conditional rendering dengan `v-if`

Fitur utama aplikasi:

- Menambah tugas baru
- Menghapus tugas tertentu
- Menampilkan daftar tugas secara dinamis
- Menampilkan pesan _“Tidak ada tugas”_ saat list kosong

---

## Hasil

### 1. Screenshot Tampilan Aplikasi

![Screenshot Aplikasi](./src/assets/image.png)

---

### 2. Penjelasan Singkat Cara Kerja Program

#### **addTask()**

Fungsi ini dijalankan ketika form disubmit:

- Mengecek apakah input tidak kosong.
- Menambahkan objek tugas baru ke array `tasks`.
- Mengosongkan kembali input setelah tugas ditambahkan.

#### **Menampilkan Data dengan `v-for`**

Daftar tugas dirender menggunakan:

```vue
<li v-for="(task, index) in tasks" :key="index"></li>
```

Setiap item akan muncul sesuai isi array `tasks`.

#### **Menghapus Tugas**

Setiap item memiliki tombol `delete`:

```vue
@click="deleteTask(index)"
```

Ketika ditekan, item berdasarkan index akan dihapus dari array.

#### **Pesan Jika Kosong**

Jika array `tasks` tidak memiliki isi, Vue akan menampilkan:

```vue
<p v-if="tasks.length === 0">Tidak ada tugas</p>
```

---
