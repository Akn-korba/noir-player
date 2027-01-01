# NOIR — GitHub Pages yayını

## 1) GitHub deposu oluştur
1. https://github.com/new adresini aç.
2. Repository name alanına `noir-player` yaz.
3. Public seç.
4. Add a README seçeneğini kapalı bırak.
5. Create repository'ye bas.

## 2) Dosyaları yükle
1. Yeni deponun ana sayfasında **uploading an existing file** bağlantısına bas.
2. Bu ZIP'ten çıkan klasörün İÇİNDEKİ dosyaların tamamını seçip yükle:
   - index.html
   - manifest.webmanifest
   - sw.js
   - icon-192.png
   - icon-512.png
   - apple-touch-icon.png
   - README.md
3. Commit changes'e bas.

## 3) GitHub Pages'i aç
1. Depoda Settings > Pages bölümüne gir.
2. Build and deployment altında Source: **Deploy from a branch** seç.
3. Branch: **main**, folder: **/(root)** seç.
4. Save'e bas.
5. Birkaç dakika sonra Pages bölümünde verilen `https://...github.io/noir-player/` adresini aç.

## 4) iPhone'a yükle
1. iPhone'da Safari'yi aç ve GitHub Pages adresini ziyaret et.
2. Paylaş simgesine dokun.
3. Ana Ekrana Ekle'yi seç.
4. Adı NOIR olarak bırakıp Ekle'ye dokun.

## Önemli
- NOIR uygulama kabuğu çevrimdışı açılabilir; müzik dosyaları her cihazın kendi tarayıcı deposunda saklanır.
- Mac'teki ve iPhone'daki kitaplık otomatik senkronize olmaz. Şarkıları iPhone'a ayrıca eklemelisin.
- iPhone'da ana ekrana eklenmiş PWA'nın depolama alanı iOS tarafından yönetilir; önemli müzik dosyalarının ayrıca yedeğini tut.
- Bu sürümde iPhone kilitliyken arka planda kesintisiz çalma garanti edilmez.
- GitHub deposu Public olacağı için yalnızca uygulama dosyalarını yükle; kişisel müzik dosyalarını depoya ekleme.
