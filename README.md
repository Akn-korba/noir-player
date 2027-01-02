# NOIR v1.0 BETA

Liquid Glass görünümlü, kişisel ve çevrimdışı müzik çalar.

## İçindekiler
- Yerel MP3, M4A, AAC, WAV ve destekleniyorsa FLAC dosyalarını içe aktarma
- Albümler, favoriler, son eklenenler ve tüm şarkılar
- Sürükle/kaydır şarkı işlemleri, sıra, karışık çalma ve tekrar
- Dinleme istatistikleri ve Web Audio destekli bas/orta/tiz ekolayzır
- Uygulama içi Dynamic Island mini oynatıcı
- Renk, Liquid Glass, mini oynatıcı ve kapak bulanıklığı tercihleri
- PWA çevrimdışı uygulama kabuğu

## Yayına alma
ZIP içindeki dosyaların tamamını mevcut GitHub Pages deposunun kök dizinine yükle ve commit et. Mevcut depo/URL aynı kalabilir.

## Önemli veri güvenliği notu
NOIR, önceki sürümle aynı IndexedDB veritabanını (`noir-library`, sürüm 3) ve aynı `tracks`, `albums`, `listens` store'larını kullanır. Uygulama veritabanını silmez veya sıfırlamaz. Güncellemeden önce yine de orijinal müzik dosyalarını ayrıca yedeklemeni öneririz.

Müzik dosyaları ve dinleme geçmişi cihazın tarayıcısında saklanır; cihazlar arasında otomatik senkronize edilmez. Safari/Chrome site verilerini temizlemek yerel kitaplığı silebilir.

## iPhone'a ekleme
GitHub Pages bağlantını Safari'de aç → Paylaş → Ana Ekrana Ekle. İlk açılışta uygulama kabuğunun önbelleğe alınması için internet bağlantısı gerekir.

## v1.0 BETA interaction/layout hotfix
- Restores the missing song import input and button, Play All button, and Shuffle button that the startup script expects.
- Moves the four-item navigation bar to the bottom edge and places the player immediately above it.
- Updates the service-worker cache name so deployed browsers fetch the repaired app shell.
- Keeps the existing `noir-library` IndexedDB database and its `tracks`, `albums`, and `listens` stores unchanged. Do not clear site data when updating.
