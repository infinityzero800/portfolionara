# Favicon Generator Guide

Untuk menambahkan favicon ke portfolio Anda, ikuti langkah ini:

## 1. Generate Favicon Online

Visit: https://favicon.io/

### Langkah:

1. Pilih "Text" atau "Image" tab
2. Masukkan inisial Anda "PL" atau upload gambar
3. Customize warna sesuai tema portfolio (#38BEFF)
4. Download file

## 2. Upload ke Folder

1. Extract file yang di-download
2. Copy `favicon.ico` ke root folder portfolio
3. Copy `apple-touch-icon.png` ke root folder

## 3. Add ke HTML Head

Tambahkan ini ke `html/index.html` di section `<head>`:

```html
<!-- Favicon -->
<link rel="icon" type="image/x-icon" href="../favicon.ico" />
<link rel="apple-touch-icon" href="../apple-touch-icon.png" />
```

## Alternative Favicon Services

- **RealFaviconGenerator**: https://realfavicongenerator.net
- **Favicon Generator**: https://www.favicon-generator.org
- **ConvertIO**: https://convertio.co/favicon-generator/

## Recommended Favicon Design

Gunakan inisial "PL" dengan warna #38BEFF (accent color portfolio Anda) pada background dark (#020917).

---

## Testing Favicon

Setelah deploy:

1. Buka portfolio di browser
2. Check di tab browser (refresh jika perlu)
3. Bookmark dan check favicon di bookmark

Jika favicon tidak muncul:

- Clear browser cache (Ctrl+Shift+Delete)
- Try different browser
- Check file permissions
