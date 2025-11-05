# Website Portofolio – Dara Ayu Rahmadilla

Repository ini dibuat untuk memenuhi Tugas Akhir Percobaan 2: Git & Version Control pada mata kuliah Praktikum Pemrograman Web.
Proyek ini berisi website portofolio pribadi yang telah dibuat pada Percobaan 1 (HTML, CSS, gambar). Pada tugas ini, website tersebut dikelola menggunakan Git dengan workflow lengkap: inisialisasi, commit bertahap, pembuatan branch, merge, hingga upload ke GitHub.

---

## 📂 Struktur Proyek

```

TA-JUDUL2/
├── index.html
├── style.css
├── dara.jpg
├── web.png
├── donsal.png
├── bahasaku.png
├── cv/            *(kosong / placeholder)*
└── certificates/  *(kosong / placeholder)*

````

---

## ⚙️ Cara Pembuatan & Workflow Git

### **1. Konfigurasi Git (cukup sekali dilakukan di laptop)**
```bash
git config --global user.name "Dara Ayu Rahmadilla"
git config --global user.email "daraayurd@gmail.com"
git config --list
````

### **2. Membuat folder proyek dan masuk ke dalamnya**

```bash
mkdir TA-JUDUL2
cd TA-JUDUL2
```

(Salin file `index.html`, `style.css`, serta gambar-gambar ke dalam folder ini)

### **3. Inisialisasi Git**

```bash
git init
git status
```

### **4. Commit awal – Menambahkan struktur dasar website**

```bash
git add .
git commit -m "Initial commit: Add base HTML, CSS, and assets"
```

### **5. Commit bertahap berdasarkan section dalam website**

```bash
git add index.html
git commit -m "Add Hero section with navbar and introduction"

git add index.html
git commit -m "Add About section with profile and skills"

git add index.html
git commit -m "Add Education & Experience section"

git add index.html
git commit -m "Add Projects section with project cards"

git add index.html
git commit -m "Add Certificates section layout"

git add index.html
git commit -m "Add Contact and Footer section"
```

### **6. Membuat branch untuk eksperimen styling**

```bash
git branch feature-styling
git checkout feature-styling

# (Edit file style.css, menambahkan warna, hover, layout)
git add style.css
git commit -m "Enhance styling: update colors, layout, and hover effects"
```

### **7. Kembali ke branch utama dan merge**

```bash
git checkout master
git merge feature-styling
git branch -d feature-styling
```

### **8. Hubungkan ke GitHub dan push**

```bash
git remote add origin https://github.com/DaraAyuRahmadilla/TA-JUDUL2.git
git branch -M master
git push -u origin master
```

### **9. Riwayat commit (untuk screenshot laporan)**

```bash
git log --graph --oneline
```

---

## 💻 Cara Menjalankan Website

1. Clone repository:

   ```bash
   git clone https://github.com/DaraAyuRahmadilla/TA-JUDUL2.git
   ```
2. Masuk ke folder:

   ```bash
   cd TA-JUDUL2
   ```
3. Jalankan:

   * Klik dua kali `index.html`
   * Atau buka via browser (Chrome, Edge, Firefox)

---

## 🌿 Branching & Merging

| Branch              | Fungsi                                           |
| ------------------- | ------------------------------------------------ |
| **master**          | Versi utama & stabil dari website portofolio     |
| **feature-styling** | Untuk eksperimen tampilan (warna, layout, hover) |

Setelah styling selesai dan telah diuji, branch `feature-styling` di-merge ke `master` lalu dihapus.

---

## ✨ Teknologi yang Digunakan

* HTML5
* CSS3
* Git & GitHub
* VS Code / Code Editor

---

## 👩‍💻 Author
**Dara Ayu Rahmadilla**
Tugas Akhir – Praktikum Pemrograman Web
Mau langsung aku bantu upload juga?
