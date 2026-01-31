# 📊 Learn Matplotlib in 1 hour!<br> [Learn Matplotlib From Channel Bro Code](https://youtu.be/c9vhHUGdav0?si=XEYFGYmWRRR44OY6)

---

## 📌 1. 🍰 Pendahuluan — Apa itu Matplotlib?<br>

**Matplotlib** adalah pustaka Python standar untuk membuat grafik 2D.

- Fokusnya: membuat **plot/grafik** seperti garis, batang, sebar, histogram, dll.

- Sering dipakai bersama NumPy/Pandas untuk analisis dan visualisasi data.

- Dikenal karena fleksibilitasnya dan integrasi yang baik dengan ekosistem Python (mis. Jupyter Notebook).<br>

**Konsep awal**

- **Figure** — kanvas utama.

- **Axes** — area tempat grafik digambar (bisa lebih dari satu).

- **Plot** — data yang digambarkan pada axes.

---

## 📌 2. 🛠 Install dan Setup

Sebelum memulai coding:

```bash
pip install matplotlib
```

Di Python:

```python
import matplotlib.pyplot as plt
```

---

## 🧠 3. 📊 Contoh Plot Dasar

#### a) Plot Garis (Line Plot)

Digunakan untuk melihat tren data seiring waktu.

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [2, 3, 5, 7, 11]

plt.plot(x, y)
plt.title("Contoh Line Plot")
plt.xlabel("Nilai X")
plt.ylabel("Nilai Y")
plt.show()
```

---

## 🟦 4. Customisasi Plot

Matplotlib memungkinkan penyesuaian:

#### a) Warna, label, dan gaya garis

```python
plt.plot(x, y, color="green", linestyle="--", marker="o")
plt.title("Line Plot dengan Custom Style")
plt.xlabel("X Axis")
plt.ylabel("Y Axis")
plt.grid(True)
plt.show()
```

---

## 📊 5. Plot Batang (Bar Chart)

Cocok untuk membandingkan kategori.

```python
labels = ["A", "B", "C", "D"]
values = [23, 45, 56, 78]

plt.bar(labels, values, color="skyblue")
plt.title("Bar Chart")
plt.xlabel("Kategori")
plt.ylabel("Jumlah")
plt.show()
```

---

## 🧩 6. Scatter Plot (Sebaran Titik)

Visualisasi hubungan dua variabel.

```python
x = [5, 10, 15, 20, 25]
y = [4, 7, 9, 16, 25]

plt.scatter(x, y, color="red")
plt.title("Scatter Plot")
plt.xlabel("X")
plt.ylabel("Y")
plt.show()
```

---

## 📈 7. Histogram

Mengetahui distribusi nilai data.

```python
data = [12, 15, 17, 21, 21, 23, 25, 29, 31, 34, 35, 39]

plt.hist(data, bins=5, color="purple")
plt.title("Histogram")
plt.xlabel("Rentang Nilai")
plt.ylabel("Frekuensi")
plt.show()
```

---

## ➕ 8. Subplots (Beberapa Grafik dalam 1 Figure)

Menampilkan banyak plot sekaligus:

```python
fig, axs = plt.subplots(1, 2)  # 1 baris 2 kolom

axs[0].plot(x, y)
axs[0].set_title("Garis")

axs[1].bar(labels, values)
axs[1].set_title("Batang")

plt.tight_layout()
plt.show()
```

---

## 🎨 9. Label, Judul, dan Grid

Penting untuk membuat grafik lebih informatif:

```python
plt.plot(x, y)
plt.title("Judul Grafik")
plt.xlabel("Sumbu X")
plt.ylabel("Sumbu Y")
plt.grid(True)
plt.show()
```

---

## 📐 10. Menggunakan Data Nyata dengan Pandas

Misalnya kita punya data dalam file CSV:

```python
import pandas as pd

df = pd.read_csv("sales.csv")
plt.plot(df["Bulan"], df["Pendapatan"])
plt.title("Pendapatan per Bulan")
plt.xlabel("Bulan")
plt.ylabel("Pendapatan")
plt.show()
```

> **Catatan:** ini contoh umum dari tutorial Matplotlib untuk data nyata dengan Pandas, bukan cuplikan langsung, tapi cara ini sesuai dengan isi yang diajarkan video serupa “Learn Matplotlib in 1 hour”.

---

## 🧠 11. Tips dan Best Practices

💡 Urutkan data sebelum plot untuk visual yang lebih baik<br>
💡 Label sumbu dengan jelas<br>
💡 Gunakan legenda saat ada banyak plot

```python
plt.legend(["Data 1", "Data 2"])
```

---

## 🏁 Kesimpulan — Mengapa Matplotlib?

**Kelebihan**<br>
✔ Sangat fleksibel dan kuat untuk visualisasi dasar sampai kompleks<br>
✔ Cocok untuk analisis eksplorasi data<br>
✔ Integrasi dengan NumPy/Pandas<br>
📌 Ideal untuk pemula hingga menengah dalam Python visualization.
