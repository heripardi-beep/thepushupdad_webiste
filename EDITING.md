# 📝 Panduan Edit Website The Push Up Dad

Panduan ini dibuat untuk lo yang **gak ngerti coding**. Tujuannya: kasih tau cara update angka, text, dan link di website tanpa harus ngerti HTML/CSS/JavaScript.

---

## 🚀 Yang Bisa Lo Edit

Di file `index.html` ada **1 section khusus** untuk edit data. Cari teks ini:

```
🔧 CONFIG — EDIT BAGIAN INI UNTUK UPDATE WEBSITE
```

Semua yang bisa diedit ada di bawah teks tersebut.

---

## 📂 Cara Buka File untuk Edit

### Di Windows
1. Klik kanan file `index.html`
2. Pilih **"Open with"** → **"Notepad"** (atau "Notepad++" kalau punya)
3. Cari teks `CONFIG = {`

### Di Mac
1. Klik kanan file `index.html`
2. Pilih **"Open With"** → **"TextEdit"**
3. Cari teks `CONFIG = {`

### Di HP
- **Android:** Pakai app "Code Editor" atau "Acode" dari Play Store
- **iOS:** Pakai app "Textastic" atau "Working Copy"

---

## ✏️ Apa yang Bisa Diedit

### 1. **Tanggal Mulai Challenge**

```javascript
startDate: '2026-02-28',
```

Format: `'YYYY-MM-DD'` (tahun-bulan-tanggal)

**Day counter akan auto-calculate dari tanggal ini.** Jadi lo gak perlu update day count setiap hari — website otomatis tau hari ke berapa.

---

### 2. **Push-up Hari Ini** (update kalau perlu)

```javascript
currentPushup: 92,
maxRep: 92,
daysSkipped: 1,
totalPushup: 4182,
```

- `currentPushup` = Push-up hari ini (Day 82 = 92 rep)
- `maxRep` = Personal best yang pernah dicapai
- `daysSkipped` = Total hari yang di-skip
- `totalPushup` = Total akumulasi push-up dari Day 1

**Contoh:** Besok lo udah Day 83, push-up 93 rep:
```javascript
currentPushup: 93,
maxRep: 93,
totalPushup: 4275,  // 4182 + 93
```

---

### 3. **Override Day Count Manual** (jarang dipake)

```javascript
manualDay: null,
```

Biasanya biarin `null` — biar auto-calculate dari `startDate`.

Tapi kalau lo mau **force** tampilkan Day tertentu (misal untuk testing atau ada glitch):
```javascript
manualDay: 100,  // Akan force tampilkan Day 100
```

Setelah dipake, balikin ke `null` lagi.

---

### 4. **Nama & Handle Profile**

```javascript
profile: {
  name: "Heri",
  handle: "@the.push.up.dad",
},
```

Kalau mau ganti handle, edit teks di dalam tanda kutip.

---

### 5. **Detail Equipment (Push-up Bar)**

```javascript
gear: {
  name: "Push-up Bar",
  price: "~Rp 50K",
  description: "Honest review setelah {DAY} hari pake...",
  firstImpression: "Gw beli ini di awal challenge...",
  longTermReview: "Yang paling kerasa...",
  verdict: "Beli kalau lo udah konsisten...",
  affiliateLink: "https://shopee.co.id/",
},
```

**Tips:**
- `{DAY}` di description akan **otomatis diganti** dengan day count saat ini
- `{TOTAL}` di longTermReview akan **otomatis diganti** dengan total push-up
- `<strong>...</strong>` = bikin teks **tebal**
- `<br>` = ganti baris

**Penting:** Ganti `affiliateLink` dengan link asli affiliate lo!

---

### 6. **Link Saweria & Trakteer**

```javascript
saweriaLink: "https://saweria.co/yourusername",
trakteerLink: "https://trakteer.id/yourusername",
```

Ganti `yourusername` dengan username Saweria/Trakteer lo yang asli.

---

### 7. **Social Media Links**

```javascript
tiktokLink: "https://www.tiktok.com/@the.push.up.dad",
instagramLink: "https://instagram.com/the.push.up.dad",
```

Edit kalau username TikTok/Instagram lo berubah.

---

## 💾 Setelah Edit, Apa Langkah Berikutnya?

1. **Save file** (Ctrl+S di Windows, Cmd+S di Mac)
2. **Buka file di browser** untuk preview perubahan (double-click `index.html`)
3. Kalau udah OK, **upload ulang ke hosting** (Netlify/Vercel)

### Cara Upload ke Netlify (Gratis)

**Pertama kali deploy:**
1. Buka [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag file `index.html` ke browser
3. Tunggu beberapa detik
4. Dapet URL kayak `random-name-12345.netlify.app`
5. Bisa di-customize jadi `thepushupdad.netlify.app` di Settings

**Update website nanti:**
1. Login ke Netlify
2. Pilih site lo
3. Klik **"Deploys"** → **"Drag and drop"**
4. Drag file `index.html` baru
5. Auto-update dalam 30 detik

---

## ⚠️ Hal yang HARUS Dihindari

### 1. **Jangan Hapus Tanda Petik `"` atau Koma `,`**

❌ **SALAH:**
```javascript
currentPushup: 92    // Lupa koma
saweriaLink: https://saweria.co/heri  // Lupa tanda petik
```

✅ **BENAR:**
```javascript
currentPushup: 92,
saweriaLink: "https://saweria.co/heri",
```

### 2. **Jangan Edit Bagian "JANGAN EDIT BAGIAN DI BAWAH INI"**

Setelah CONFIG selesai, ada teks:
```
🚫 JANGAN EDIT BAGIAN DI BAWAH INI
```

Jangan disentuh — itu kode yang bikin website jalan. Edit di situ bisa bikin website rusak.

### 3. **Selalu Backup Sebelum Edit Besar**

Sebelum edit besar, **copy file `index.html`** dan rename jadi `index_backup.html`. Kalau ada masalah, lo bisa restore.

---

## 🆘 Troubleshooting

### Website jadi blank setelah edit
- Ada typo atau hilang tanda kutip/koma
- **Solusi:** Restore dari backup, edit ulang pelan-pelan

### Foto profile gak muncul
- Bagian base64 foto ke-edit gak sengaja
- **Solusi:** Restore dari backup

### Angka gak update di website
- File `index.html` belum di-save
- Browser cache lama
- **Solusi:** Save file, lalu refresh browser (Ctrl+Shift+R)

### Day count gak sesuai
- Tanggal `startDate` salah
- Komputer/HP tanggalnya salah
- **Solusi:** Cek `startDate` dan tanggal device

---

## 📞 Skenario Update yang Sering Terjadi

### Skenario 1: Update Push-up Hari Ini (Daily)

Edit 2 baris ini:
```javascript
currentPushup: 93,        // ← ganti angka
totalPushup: 4275,        // ← tambah dengan push-up hari ini
```

Save, deploy ulang. Done.

### Skenario 2: Capai New Personal Best

```javascript
maxRep: 95,    // ← angka baru
```

### Skenario 3: Skip Hari Ini

```javascript
daysSkipped: 2,    // ← tambah 1
```

### Skenario 4: Ganti Affiliate Product

```javascript
gear: {
  name: "Matras Yoga",          // ← nama baru
  price: "~Rp 80K",              // ← harga baru
  description: "...",            // ← desc baru
  // ... isi semua field baru
  affiliateLink: "https://...",  // ← link baru
},
```

---

## 🎯 Tips untuk Maintain Website

1. **Bookmark file `index.html`** di komputer lo — jangan sampai ilang
2. **Backup mingguan:** Copy file ke folder `backups/` setiap minggu
3. **Update Day count:** GAK PERLU karena auto-calculate
4. **Update push-up rep:** Bisa update mingguan (5 menit tiap minggu)
5. **Test setelah edit:** Selalu buka di browser sebelum upload

---

## 📋 Quick Reference: Yang Update Sendiri vs Manual

| Yang Auto-Update | Yang Manual Update |
|---|---|
| ✅ Day counter (dari date) | ❌ Push-up hari ini |
| ✅ Days remaining | ❌ Max rep |
| ✅ Progress percentage | ❌ Skip days |
| ✅ Date di gear section | ❌ Total push-up |

---

## 💡 Bantuan Lebih Lanjut

Kalau bingung atau ada error:
1. **Restore dari backup** dulu
2. Coba edit 1 baris aja, save, test
3. Pelan-pelan tambah edit lainnya

Inget: **website gak rusak permanen.** Lo selalu bisa restore dari backup atau re-deploy versi lama.

---

**Made with consistency, not motivation.** 👊
