<div align="center">

<br/>

<img src="assets/icons/logo.png" alt="SREBMusic Logo" width="120" height="120"/>

<br/>

# SREBMusic

### 🎵 Premium Müzik Deneyimi — Yüksek Kalite, Sıfır Sınır

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-6C63FF?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-green?style=for-the-badge)](https://flutter.dev)

<br/>

> **SREBMusic**, YouTube'un devasa müzik kütüphanesine erişimi, lossless indirme kalitesi, gerçek zamanlı şarkı sözleri ve sinematik bir tasarımla bir araya getiren, tamamen Flutter ile geliştirilmiş premium bir müzik uygulamasıdır.

<br/>

---

</div>

## ✨ Özellikler

### 🎧 Oynatıcı
- **Tam Ekran Oynatıcı** — Şarkının kapak fotoğrafından üretilen dinamik aksan rengi ve cam efektiyle büyüleyici arka plan
- **Dönen Vinil Animasyonu** — Şarkı çalarken dönen albüm kapağı, duraklatıldığında duruyor
- **Aşağı Kaydırarak Kapatma** — Tıpkı Spotify gibi ekranı aşağı sürerek oynatıcıyı kapatın
- **Çembersel Seek Bar** — Minimalist ve zarif dairesel ilerleme çubuğu
- **10 Saniye Geri/İleri Atla** — Podcast ve uzun parçalar için idealdir
- **Mini Player** — Uygulamanın her sayfasında görünen, şık animasyonlu küçük oynatıcı

### 🔍 Arama & Keşif
- **Gerçek Zamanlı Arama Önerileri** — YouTube verisiyle anlık otomatik tamamlama
- **Yüksek Kaliteli Akış** — Piped ve Cobalt API'leri üzerinden 320kbps'e kadar akış
- **Sayfa Açma Yükleme** — Sonsuz scroll ile daha fazla sonuç yükleme
- **Arama Geçmişi** — Son aramalarınıza hızla erişin

### 📚 Kütüphane
- **Çevrimdışı İndirme** — Şarkıları cihazınıza yükleyin, internet olmadan dinleyin
- **Album & Playlist Yönetimi** — İstediğiniz kadar albüm ve çalma listesi oluşturun
- **Beğenilen Şarkılar** — Favorilerinize hızla erişin
- **İstatistikler** — Dinleme geçmişinizi ve en çok çalınan şarkıları görüntüleyin
- **Akıllı İndirme Kontrolü** — İndirilen şarkılar tüm sayfalarda anında tanınır

### 🎚️ Ses Kalitesi & Efektler
- **Dolby Atmos Simülatörü** — Sürükleyici surround ses deneyimi
- **7 Bantlı Grafik Ekolayzer** — 60Hz'den 16kHz'e kadar tam frekans kontrolü
- **Ses Hızı & Pitch Ayarı** — İstediğiniz tempo ve tonda dinleyin
- **Lossless Kalite Desteği** — Kayıpsız ses kalitesi seçeneği

### 🌙 Tasarım & UX
- **Dinamik Glassmorphism** — Her şarkıya özel renk paleti ile değişen arayüz
- **Dark Mode** — Göz dostu tam karanlık tema
- **Micro-Animasyonlar** — Yumuşak geçişler ve etkileşim animasyonları
- **Swipe-to-Dismiss Player** — Parmak hareketi ile oynatıcıyı kapatın
- **Albüm Fotoğrafına Dokununca Lyrics** — Şarkı sözleri dönen kapağa bir dokunuşla açılır

### 📖 Şarkı Sözleri
- **Gerçek Zamanlı Lyrics** — LRC formatında senkronize şarkı sözleri
- **Kaydırılabilir Görünüm** — Şarkının ritmine göre otomatik kaydırma
- **Glassmorphic Sheet** — Güzel cam efektli panel tasarımı

### 📱 Paylaşım
- **Premium Hikaye Kartı** — Instagram/Snapchat/WhatsApp için Glassmorphic tasarımlı şarkı paylaşım kartı
- **Link Kopyalama** — YouTube linkini tek dokunuşla panoya kopyalayın
- **Drive Mode** — Sürüş modunda büyük kontroller ile güvenli kullanım

### ⚙️ Ek Özellikler
- **Sleep Timer** — 15, 30, 45, 60, 90 dakika seçeneğiyle uyku zamanlayıcısı
- **Çevrimdışı Mod** — Tüm akışı keserek sadece indirilen şarkıları dinleyin
- **Bildirim Kontrolü** — Kilit ekranından ve bildirim panelinden tam oynatıcı kontrolü
- **Queue Yönetimi** — Çalma listesini anlık düzenleyin
- **CarPlay / Drive Mode** — Araç için optimize edilmiş büyük kontrol arayüzü

---

## 🏗️ Mimari

```
lib/
├── app/
│   ├── routes/         # GetX rotaları ve sayfa tanımları
│   └── theme/          # Uygulama teması, renkler, dinamik arka plan
├── core/
│   ├── constants/      # Uygulama sabitleri (AppConstants)
│   ├── models/         # PlaybackQueue ve diğer core modeller
│   ├── services/       # AudioHandler, IsarService, PipedService, CobaltService
│   └── utils/          # Snackbar, Duration, Color yardımcıları
├── data/
│   ├── constants/      # Kürate edilmiş müzik listeleri
│   └── models/         # Song, Album, Playlist — Isar şema modelleri
└── features/
    ├── home/           # Ana sayfa ve keşif ekranı
    ├── search/         # Arama, otomatik tamamlama ve sonuç listesi
    ├── library/        # Kütüphane, albümler, playlist'ler, istatistikler
    ├── player/         # Tam ekran oynatıcı, mini player, lyrics, drive mode
    └── settings/       # Ekolayzer, Dolby, genel uygulama ayarları
```

---

## 📦 Kullanılan Teknolojiler

| Kategori | Paket |
|---|---|
| **State Management** | `get` (GetX) |
| **Ses Motoru** | `just_audio` + `audio_service` |
| **Ekolayzer** | `just_audio_equalizer` |
| **Yerel Veritabanı** | `isar` + `isar_flutter_libs` |
| **YouTube Verisi** | `youtube_explode_dart` |
| **Görüntü Önbelleği** | `cached_network_image` |
| **Animasyonlar** | `flutter_animate` |
| **Dairesel Slider** | `sleek_circular_slider` |
| **Paylaşım** | `share_plus` |
| **HTTP** | `dio` |

---

## 🚀 Kurulum

### Gereksinimler
- Flutter SDK `>=3.0.0`
- Dart SDK `>=3.0.0`
- Android SDK 21+ veya iOS 13+

### Adımlar

```bash
# 1. Repoyu klonlayın
git clone https://github.com/kullanici-adi/srebmusic.git
cd srebmusic

# 2. Bağımlılıkları yükleyin
flutter pub get

# 3. Isar şemalarını oluşturun
dart run build_runner build --delete-conflicting-outputs

# 4. Uygulamayı çalıştırın
flutter run
```

### APK Derleme

```bash
# Debug APK
flutter build apk --debug

# Release APK (imzalanmış)
flutter build apk --release
```

---

## 📸 Ekran Görüntüleri

> Ana Sayfa, Arama, Kütüphane ve Tam Ekran Oynatıcı ekran görüntüleri yakında eklenecek.

---

## 🛠️ Teknik Notlar

> [!WARNING]
> Uygulama **Isar veritabanı** kullandığı için, şema güncellemelerinden sonra uygulamayı cihazınızdan tamamen silip yeniden yükleyin. Aksi takdirde veritabanı migrate hatası alabilirsiniz.

> [!NOTE]
> YouTube akışı için **Piped API** öncelikli olarak kullanılır, başarısız olursa otomatik olarak **Cobalt API**'ye geçiş yapılır. İkisi de başarısız olursa `youtube_explode_dart` ile doğrudan YouTube'dan akış sağlanır.

---

## 📄 Lisans

Bu proje **MIT Lisansı** ile lisanslanmıştır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakınız.

---

<div align="center">

**SREBMusic** ile müziği hak ettiği kalitede dinleyin. 🎵

<br/>

Made with ❤️ using Flutter

</div>
