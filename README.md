# İLF MMC Website - Deploy Təlimatları

## 📁 Folder Strukturu

```
ilf-website/
├── index.html          ← Ana səhifə (front-end)
├── images/             ← Şəkillər qovluğu
│   ├── logo.png        ← Şirkət logosu
│   ├── hero.jpg        ← Ana səhifə böyük şəkil (1920x1080 tövsiyə)
│   ├── about.jpg       ← Haqqımızda bölməsi şəkli (800x600)
│   ├── project-1.jpg   ← Layihə şəkli 1 (800x500)
│   ├── project-2.jpg   ← Layihə şəkli 2 (800x500)
│   └── partners/       ← Tərəfdaş logoları
│       ├── aznet.png
│       ├── a2z.png
│       └── ...
└── README.md           ← Bu fayl
```

## 🖼️ Şəkillərin əlavə edilməsi

HTML faylda hər şəkil yeri `<!-- IMAGE: açıqlama -->` kommentləri ilə işarələnib.
Şəkilləri `images/` qovluğuna JPG/PNG formatında qoyun.

**Tövsiyə olunan şəkil ölçüləri:**
- Hero (ana) şəkil: 1920x1080px, JPG, max 500KB
- About şəkil: 800x600px, JPG, max 300KB
- Layihə şəkilləri: 800x500px, JPG, max 200KB
- Logo: PNG (şəffaf fon), max 100KB
- Tərəfdaş logoları: 200x80px, PNG, max 50KB

## 🚀 Vercel-də Deploy (ən asan)

### Addım 1: GitHub-a yüklə
```bash
git init
git add .
git commit -m "İLF MMC website"
git remote add origin https://github.com/SIZIN_USERNAME/ilf-website.git
git push -u origin main
```

### Addım 2: Vercel-ə qoş
1. https://vercel.com saytına daxil ol (GitHub ilə giriş)
2. "New Project" → GitHub repo-nu seç
3. "Deploy" düyməsinə bas
4. 30 saniyə gözlə — sayt hazırdır!

**Nəticə:** `ilf-website.vercel.app` ünvanında saytınız canlı olacaq.
Custom domain (məs: ilf.az) əlavə etmək üçün Vercel Settings → Domains.

## 🌐 Render-də Deploy

1. https://render.com saytına daxil ol
2. "New" → "Static Site" seç
3. GitHub repo-nu qoş
4. Build command: (boş burax)
5. Publish directory: `.`
6. "Create Static Site" bas

## 💻 Netlify-da Deploy (alternativ)

1. https://netlify.com saytına daxil ol
2. `ilf-website` qovluğunu drag-and-drop et
3. Hazırdır!

## 🔧 Custom Domain (ilf.az) qoşulması

### Vercel üçün:
1. Vercel Dashboard → Project → Settings → Domains
2. `ilf.az` yaz və "Add" bas
3. DNS-də bu qeydləri əlavə et:
   - A record: `76.76.19.19`
   - CNAME: `cname.vercel-dns.com`

### SSL sertifikatı:
Vercel/Render/Netlify **avtomatik pulsuz SSL** verir. Əlavə heç nə etmək lazım deyil.

## ✏️ Məzmunu redaktə etmək

### Sadə variant (şəkil/mətn dəyişikliyi):
1. `index.html` faylını istənilən kod redaktorunda açın (VS Code tövsiyə olunur)
2. Mətni tapıb dəyişin
3. Şəkilləri `images/` qovluğunda dəyişin
4. Git push edin — Vercel avtomatik yeniləyəcək

### Admin Panel (gələcək üçün):
Əgər texniki biliyə ehtiyac olmadan məzmun dəyişmək istəyirsinizsə,
headless CMS həlləri mövcuddur:
- **Cloudinary** — şəkil idarəetməsi (pulsuz plan var)
- **Tina CMS** — vizual redaktor
- **Decap CMS** — GitHub-a birbaşa yazır

## 📱 Əlaqə formu işlətmək

Hazırda form yalnız alert göstərir. Real form üçün:

### Formspree (ən asan, pulsuz):
1. https://formspree.io saytında qeydiyyat
2. Form endpoint al (məs: `https://formspree.io/f/xyzabc`)
3. HTML-dəki `handleSubmit()` funksiyasını bu ilə əvəz et:

```javascript
async function handleSubmit() {
  const data = {
    name: document.getElementById('contactName').value,
    email: document.getElementById('contactEmail').value,
    phone: document.getElementById('contactPhone').value,
    service: document.getElementById('contactService').value,
    message: document.getElementById('contactMsg').value
  };
  
  const res = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify(data)
  });
  
  if (res.ok) {
    alert('Mesajınız göndərildi!');
  }
}
```

Bu şəkildə form məlumatları birbaşa e-poçtunuza gələcək.

## 📊 SEO və Analytics

### Google Analytics əlavə etmək:
`</head>` teqindən əvvəl bu kodu yapışdırın:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Google Search Console:
1. https://search.google.com/search-console
2. Domain-i əlavə edin
3. Sitemap: `https://ilf.az/sitemap.xml` (yaradılmalıdır)
