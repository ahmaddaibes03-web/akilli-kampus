# Akıllı Kampüs

Mobil Programlama dersi kapsamında React Native, Expo ve JavaScript ile geliştirilen fotoğraflı ve konum tabanlı kampüs sorun bildirim uygulamasıdır. Veriler cihazda saklanır; sunucu kullanılmaz.

## Özellikler

- Kamera veya galeri üzerinden fotoğraf ekleme
- GPS koordinatlarını ve mümkünse adres bilgisini alma
- AsyncStorage ile bildirim, FileSystem ile fotoğraf saklama
- Bildirimleri listeleme, arama ve kategoriye göre filtreleme
- Dinamik bildirim detay ekranı, harita işaretçisi ve harici harita bağlantısı
- Kayıt sonrası desteklenen cihazlarda dokunsal geri bildirim
- Onay ile bildirim ve fotoğraf silme

## Eklenen iki özellik

1. **Durum güncelleme (Görev 1):** Bildirim detayında Beklemede, İşlemde ve Çözüldü durumları seçilebilir. `bildirimDurumGuncelle` fonksiyonu AsyncStorage'daki ilgili kaydı `map` ile günceller. Ana sayfa yeniden odaklandığında bekleyen bildirim sayısını tekrar hesaplar.
2. **Bildirim paylaşma (Görev 3):** Detay ekranındaki Paylaş butonu, React Native `Share` API ile başlık, kategori, açıklama, tarih ve Google Maps bağlantısını cihazın paylaşım menüsüne gönderir.

## Kurulum

Yeni proje oluşturulacaksa:

```sh
npx create-expo-app@latest akilli-kampus --template blank
cd akilli-kampus
npx expo install expo-router react-native-safe-area-context react-native-screens expo-linking expo-constants expo-status-bar
npx expo install expo-image-picker
npx expo install expo-location
npx expo install @react-native-async-storage/async-storage expo-file-system
npx expo install react-native-maps expo-haptics
```

Kaynak dosyalarını proje köküne kopyalayın. `package.json` içindeki `main` değerini `expo-router/entry` olarak değiştirin. `app.json` içindeki `expo` nesnesine `scheme: akillikampus` ve `plugins` dizisine `expo-router` ekleyin; mevcut ayarları koruyun. JSON dosyasında anahtar ve metin değerleri çift tırnak içinde olmalıdır.

Hazır GitHub deposunu klonlayanlar için `npm install` yeterlidir (deponun package.json ve package-lock.json dosyaları da yüklenmiş olmalıdır).

```sh
npx expo start --go --clear
```

Expo Go ile fiziksel telefonda QR kodu okutun. Gerektiğinde `npx expo-doctor` çalıştırın. Yerel ağ engelliyse `npx expo start --go --tunnel` deneyin.

## Dosya yapısı

| Dosya | Görevi |
| --- | --- |
| app/_layout.js | Stack navigasyonu |
| app/index.js | Ana ekran ve istatistikler |
| app/yeni-bildirim.js | Fotoğraf, konum ve kayıt formu |
| app/bildirimler.js | Listeleme, filtreleme ve arama |
| app/bildirim/[id].js | Detay, harita, durum, paylaşım ve silme |
| components/Buton.js | Tekrar kullanılabilir buton |
| utils/storage.js | Kalıcı veri ve dosya işlemleri |

## Ekran görüntüleri

Telefon üzerinde test tamamlandıktan sonra ana sayfa, yeni bildirim, liste, detay ve ek özelliklerin kişisel bilgi içermeyen ekran görüntülerini buraya ekleyin.

## Test kontrol listesi

Aşağıdaki testler fiziksel telefonda tamamlanınca işaretlenmelidir.

- [ ] T01 – Ana sayfa açılıyor.
- [ ] T02 – Kamera ve fotoğraf önizlemesi çalışıyor.
- [ ] T03 – Galeriden fotoğraf seçilebiliyor.
- [ ] T04 – İzin reddedildiğinde uyarı gösteriliyor.
- [ ] T05 – Fotoğraf seçimi iptal edildiğinde hata oluşmuyor.
- [ ] T06 – GPS koordinatları alınıyor.
- [ ] T07 – Adres alınabiliyor veya koordinatlar korunuyor.
- [ ] T08 – Eksik bilgilerle kayıt engelleniyor.
- [ ] T09 – Yeni bildirim listede görünüyor.
- [ ] T10 – Yeniden açıldığında kayıt ve fotoğraf korunuyor.
- [ ] T11 – Kategori filtreleme çalışıyor.
- [ ] T12 – Arama çalışıyor.
- [ ] T13 – Harita işaretçisi doğru yerde.
- [ ] T14 – Harici harita açılıyor.
- [ ] T15 – Desteklenen cihazda dokunsal geri bildirim oluşuyor.
- [ ] T16 – Bildirim silinebiliyor.
- [ ] Ek 1 – Durum güncellemesi ve ana sayfa istatistiği çalışıyor.
- [ ] Ek 2 – Paylaşım menüsü doğru metni gösteriyor.

Gerçek kişisel fotoğrafları ve hassas konum bilgilerini herkese açık depoda paylaşmayın. `node_modules` ve `.expo` klasörlerini GitHub'a yüklemeyin.
