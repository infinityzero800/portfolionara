# Putra Larono — Portfolio

Portfolio website profesional dengan design modern dan interaktif. Menampilkan pengalaman, skills, dan proyek-proyek terbaik.

## 📋 Fitur

- ✨ Design modern dengan tema dark
- 🎨 Animasi CSS dan JavaScript yang smooth
- 📱 Fully responsive untuk semua device
- ⚡ Performance optimized
- 🔗 SEO-friendly metadata
- 💬 Direct contact links (Email, GitHub, LinkedIn, Instagram, WhatsApp)

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Design**: Custom CSS dengan CSS Variables
- **Fonts**: Google Fonts (Syne, Space Mono)
- **Icons**: Emoji + SVG

## 📁 Struktur Project

```
portfolio/
├── html/
│   └── index.html          # Main HTML file
├── css/
│   └── style.css           # Styling
├── js/
│   └── javascript.js       # Interaktivitas
├── assets/                 # Assets folder (gambar, dll)
├── .gitignore              # Git ignore file
└── README.md               # Dokumentasi
```

## 🚀 Deployment

### Option 1: Vercel (Recommended)

1. Push ke GitHub
2. Go to [vercel.com](https://vercel.com)
3. Import repository
4. Deploy otomatis

### Option 2: Netlify

1. Push ke GitHub
2. Go to [netlify.com](https://netlify.com)
3. New site from Git
4. Deploy

### Option 3: GitHub Pages

1. Push ke GitHub
2. Settings → Pages
3. Set branch ke `main`
4. Pilih folder `html`

### Option 4: Traditional Hosting

1. Upload semua file ke hosting
2. Set root folder ke `html/`
3. Pastikan CSS dan JS terlink dengan benar

## 🔧 Local Development

1. Clone repository

```bash
git clone <repository-url>
```

2. Open dengan Live Server (VS Code)
   - Install Live Server extension
   - Right-click `html/index.html` → Open with Live Server

3. Atau buka langsung di browser:

```bash
cd portfolio/html
# Open index.html dengan browser
```

## 📝 Customization

### Mengubah Data Personal

Edit `index.html` dan ubah:

- Nama, title di section hero
- Contact information
- Project details
- Social media links

### Mengganti Warna

Edit `css/style.css` - CSS Variables:

```css
:root {
  --bg: #020917; /* Background color */
  --accent: #38beff; /* Accent color */
  --text: #e8f4ff; /* Text color */
  /* ... */
}
```

### Menambah Project Baru

Duplicate `.project-card` div dan ubah kontennya:

```html
<div class="project-card">
  <div class="project-num">0X / Kategori</div>
  <div class="project-title">Nama Proyek</div>
  <div class="project-desc">Deskripsi singkat</div>
  <div class="project-tags">
    <span class="tag tag-html">HTML</span>
    <!-- ... -->
  </div>
</div>
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🎯 Performance Tips

1. Minify CSS dan JS untuk production
2. Compress gambar dengan Tinypng
3. Enable Gzip compression di server
4. Use CDN untuk Google Fonts

## 📄 License

Bebas untuk digunakan dan dimodifikasi.

## 💡 Tips Sebelum Deploy

- [ ] Cek semua link bekerja dengan baik
- [ ] Test di mobile device
- [ ] Cek performance dengan PageSpeed Insights
- [ ] Verifikasi semua social media links benar
- [ ] Pastikan email link functional
- [ ] Add favicon jika diperlukan

## 🆘 Troubleshooting

### CSS tidak loaded

- Pastikan path `../css/style.css` benar
- Clear browser cache
- Check file permissions

### JavaScript tidak berjalan

- Check console (F12) untuk error
- Pastikan `../js/javascript.js` benar di path
- Cek apakah ada script error di console

### Links tidak berfungsi

- Verifikasi email format: `mailto:email@example.com`
- Cek social media username
- Test di browser yang berbeda

---

Dibuat dengan ❤️ oleh Putra Larono
