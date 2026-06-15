# Tugas Praktikum 09 - Abstract & Interface

Nama  : M. Krisna Y. P  
Kelas : Malam Karyawan TI C  
Mata Kuliah : Pemrograman Berorientasi Objek  

---

## Tentang Modul Ini

Modul 9 membahas tentang **Abstract Class** dan **Interface** di Java. Dua konsep ini dipakai buat bikin kerangka program yang lebih rapi dan terstruktur.

---

## Materi yang Dipelajari

- **Abstract Class** — class yang nggak bisa langsung dibuat objeknya, harus diturunin dulu ke class lain
- **Abstract Method** — method yang wajib di-override sama class turunannya
- **Interface** — semacam kontrak, class yang implement interface wajib nyediain semua method yang ada di dalamnya
- Perbedaan antara `abstract class` dan `interface`

---

## Konsep Singkat

```java
// Abstract Class
abstract class Hewan {
    abstract void suara(); // wajib diisi di class turunan

    void makan() {
        System.out.println("Hewan sedang makan");
    }
}

// Interface
interface Berlari {
    void lari(); // otomatis abstract
}

// Implementasi
class Kucing extends Hewan implements Berlari {
    @Override
    void suara() {
        System.out.println("Meow!");
    }

    @Override
    public void lari() {
        System.out.println("Kucing berlari kencang");
    }
}
```

---

## Tools

- Java JDK 8+
- IDE: NetBeans / IntelliJ / VS Code
- Terminal / CMD

---

## Cara Jalanin

1. Clone repo ini
   ```bash
   git clone https://github.com/azaniahmad/TUGAS-PRAKTIKUM-09-ABSTRACT-INTERFACE.git
   ```
2. Buka project di IDE
3. Compile dan run file `.java` yang tersedia

---

> Dibuat untuk memenuhi tugas praktikum PBO — UNISBA Blitar 2024/2025
