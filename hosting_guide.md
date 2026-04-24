# 🚀 Panduan Hosting Portfolio

Portfolio Anda siap untuk di-deploy! Berikut adalah opsi hosting yang tersedia:

## 1. ⭐ Vercel (RECOMMENDED)

**Gratis, cepat, dan mudah**

### Langkah-langkah:

1. Push project ke GitHub
2. Buat akun di https://vercel.com
3. Click "New Project"
4. Select repository
5. Framework: Other
6. Root Directory: `html`
7. Deploy!

**Kelebihan:**

- ✅ Gratis untuk static sites
- ✅ Domain gratis (.vercel.app)
- ✅ Custom domain supported
- ✅ SSL certificate otomatis
- ✅ Performance exceptional

**Kekurangan:**

- ❌ Domain default panjang

---

## 2. 🎯 Netlify

**Alternatif terbaik setelah Vercel**

### Langkah-langkah:

1. Push ke GitHub
2. Daftar di https://netlify.com
3. Click "New site from Git"
4. Connect GitHub
5. Select repository
6. Build settings:
   - Build command: (kosongkan)
   - Publish directory: `html`
7. Deploy!

**Kelebihan:**

- ✅ Gratis
- ✅ Hosting + domain gratis
- ✅ Analytics included
- ✅ Easy deployment

---

## 3. 📘 GitHub Pages

**Paling sederhana jika sudah di GitHub**

### Langkah-langkah:

1. Push ke GitHub
2. Masuk ke repository settings
3. Scroll ke "Pages" section
4. Source: main branch
5. Folder: `/html`
6. Save!

**URL:** `https://username.github.io/portfolio`

**Kelebihan:**

- ✅ Gratis
- ✅ Langsung terhubung ke repo
- ✅ Otomatis update

**Kekurangan:**

- ❌ URL agak panjang
- ❌ Limited features

---

## 4. 🌐 Traditional Web Hosting

**Jika ingin full control**

### Provider Recommended (Indonesia):

- **Hostinger** (Mulai Rp 20rb/bulan)
- **Domainesia** (Mulai Rp 25rb/bulan)
- **Niagahoster** (Mulai Rp 39rb/bulan)
- **Rumahweb** (Mulai Rp 50rb/bulan)

### Langkah-langkah:

1. Beli hosting plan
2. Connect domain
3. Setup FTP/SSH access
4. Upload semua file
5. Set root folder ke `/html`
6. Test semua links

**File yang perlu diupload:**

```
/html/index.html
/css/style.css
/js/javascript.js
/assets/ (jika ada)
```

---

## 5. 💻 AWS/Google Cloud (Advanced)

**Untuk yang ingin scalable infrastructure**

### AWS S3 + CloudFront:

1. Create S3 bucket
2. Enable static website hosting
3. Upload files
4. Setup CloudFront distribution
5. Connect custom domain

**Biaya:** $0.50-$5/bulan (depending on traffic)

---

## 🎯 RECOMMENDED FLOW

Untuk pemula → **Vercel** (paling mudah)
Alternatif → **Netlify**
GitHub projects → **GitHub Pages**
Full control → **Hostinger/Domainesia**

---

## ✅ Checklist Sebelum Deploy

- [ ] Semua link berfungsi (test local dulu)
- [ ] Mobile responsive sudah ditest
- [ ] Social media links benar
- [ ] Email link bekerja
- [ ] Tidak ada console error (F12)
- [ ] Loading time cepat
- [ ] Favicon sudah ditambahkan (optional)
- [ ] Meta tags lengkap (sudah ada)

---

## 📊 Post-Deployment Testing

### 1. Performance Check

- https://pagespeed.web.dev
- https://gtmetrix.com

### 2. SEO Check

- https://www.seobility.net/en/seocheck/
- https://smallseotools.com/seo-checker/

### 3. Responsive Design

- https://responsivedesignchecker.com
- Test di berbagai device

### 4. Link Validation

- https://www.brokenlinkcheck.com/

---

## 🔗 Domain Custom (Optional)

Setelah deploy, Anda bisa add custom domain:

### Recommended Domain Registrar:

- Namecheap
- GoDaddy
- Niagahoster
- IDwebhost

### Cara setup custom domain di Vercel:

1. Vercel Settings → Domains
2. Add custom domain
3. Copy nameserver dari Vercel
4. Paste ke domain registrar
5. Wait 24-48 jam untuk propagate

---

## 💬 Need Help?

Untuk pertanyaan tentang deployment:

- Dokumentasi Vercel: https://vercel.com/docs
- Netlify Guides: https://docs.netlify.com
- GitHub Pages: https://pages.github.com

---

**Your portfolio is ready to go live! 🚀**

Pilih platform di atas, follow langkah-langkahnya, dan portfolio Anda akan online!
