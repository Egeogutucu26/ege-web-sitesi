# Ege Öğütücü — Kişisel Portföy Sitesi

Canlı: [egeogutucu.com](https://egeogutucu.com)

Staj başvuruları için hazırladığım kişisel portföy sitesi. GitHub → Vercel → Squarespace domain
akışıyla deploy edildi (SSL, DNS, Google Search Console dahil).

## Kullanılan Teknolojiler
- HTML/CSS/JS
- Python (sayfaları üreten betik, ek bağımlılık yok)

## Kurulum
```bash
git clone https://github.com/Egeogutucu26/ege-web-sitesi.git
cd ege-web-sitesi
```

## Sayfaları güncelleme
`index.html` (Türkçe) ve `EN.html` (İngilizce) elle düzenlenmez; `scripts/build_site.py` ile üretilir.

```bash
python3 scripts/build_site.py
```

Yeni sertifika eklemek için PDF'i kök klasöre koy, ardından `scripts/build_site.py` içindeki
`CERTIFICATES` listesine dosya adı, tarih, kurum, varsa süre ve Türkçe/İngilizce başlığı içeren
bir satır ekleyip betiği çalıştır.
