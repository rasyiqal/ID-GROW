# Aplikasi Data Saham dengan Konversi Mata Uang

Aplikasi web sederhana untuk menampilkan data saham harian dari Alpha Vantage API dengan fitur konversi mata uang ke IDR (Rupiah Indonesia).

## Fitur

- 📊 Menampilkan data saham harian (Open, High, Low, Close, Volume)
- 💱 Konversi dari USD ke IDR
- 🎨 Desain modern dengan Tailwind CSS
- 📱 Responsive design
- ⚡ Data real-time dari Alpha Vantage API
- 🔢 Menampilkan 10 data terakhir

## Teknologi yang Digunakan

- **HTML5** - Struktur halaman
- **JavaScript** - Logika aplikasi dan fetch API
- **Tailwind CSS** - Styling dan design system
- **Alpha Vantage API** - Meta data saham

## Cara Menggunakan

1. **Download/Clone file `saham.html`**
   
2. **Buka file di browser**
   - Double-click file `saham.html`, atau
   - Klik kanan → Open with → pilih browser (Chrome, Firefox, Edge, dll)

3. **Data akan dimuat**
   - Tabel pertama menampilkan harga dalam USD
   - Tabel kedua menampilkan konversi dalam IDR

## Struktur Data

### Data yang Ditampilkan

- **Date**: Tanggal
- **Open**: Harga pembukaan
- **High**: Harga tertinggi
- **Low**: Harga terendah
- **Close**: Harga penutupan
- **Volume**: Volume transaksi

### Mata Uang yang Didukung

Aplikasi saat ini mendukung konversi untuk:
- IDR (Rupiah Indonesia)

### Mengganti Simbol Saham

Edit baris berikut di file `saham.html`:

```javascript
const response = await fetch("https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=MSFT&apikey=YOUR_API_KEY");
```

Ganti `MSFT` dengan simbol saham lain (contoh: `AAPL`, `GOOGL`, `TSLA`, dll)

### Mengubah Jumlah Data yang Ditampilkan

- Limit jumlah baris data:

```javascript
if (count >= 10) break;  // Ubah angka 10 sesuai kebutuhan
```

### Mengubah Kurs Konversi

Edit array `dataConversion` di bagian JavaScript:

```javascript
{ "country": "Indonesia", "id": "IDR", "exchange_rate_per_usd": 15000.00 }
```

Ubah nilai `15000.00` sesuai kurs terbaru.

## API Key

Aplikasi ini menggunakan Alpha Vantage API, namun memiliki batasan:

- **25 requests per hari** (free tier)
- Jika melebihi limit, akan muncul error "Error loading data"

<!-- kode --> 
```javascript
const response = await fetch("https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=MSFT&apikey=YOUR_NEW_API_KEY");
```

## Troubleshooting

### Error Loading Data

**Penyebab:**
- API rate limit exceeded (sudah melebihi 25 requests per hari)
- Koneksi internet bermasalah
- API key tidak valid

**Solusi:**
- Gunakan Koneksi Berbeda
