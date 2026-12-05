# 🏛️ AUZEF Tarih · Pasaparola Pro (468 Soru)

İstanbul Üniversitesi **AUZEF Tarih Bölümü** final sınavlarına hazırlık amacıyla geliştirilmiş; **468 soruluk** tam soru havuzuna sahip, mobil uyumlu (PWA destekli), çevrimdışı çalışabilen interaktif **Pasaparola & Deneme Sınavı** web uygulamasıdır.

---

## ✨ Öne Çıkan Özellikler

* **🎯 A'dan Z'ye İnteraktif Pasaparola Çarkı (28 Harf):** Türk alfabesindeki 28 harfe göre otomatik soru eşleştirme, çark üzerinden harf seçimi, pas geçme ve tur sonu tekrar döngüsü.
* **📚 6 Ders · 468 Soruluk Tam Havuz:**
  * 20. Yüzyılda Gayrimüslimler
  * Osmanlı Tarihi (1789-1908)
  * Osmanlı İktisat Tarihi
  * Osmanlı Teşkilat ve Kültür Tarihi
  * Sömürgecilik Tarihi
  * Osmanlı Diplomasi Tarihi
* **🧠 Aralıklı Tekrar (Leitner 1-3-7 Gün Sistemi):** Yanlış yapılan sorular otomatik olarak tekrar kutularına alınır; doğru cevaplandıkça 1, 3 ve 7 günlük tekrar periyotlarına taşınır.
* **📝 20 Soruluk AUZEF Final Sınav Simülasyonu:** 30 dakikalık gerçek sınav düzeni, kararsız kalınan sorular için **Bayrakla İşaretleme (🚩)** ve sınav sonunda **4 Yanlış 1 Doğruyu Götürür** net hesaplaması.
* **⚖️ Kavram Karşılaştırma Kartları:** *Aynalıkavak Tenkihnamesi / Küçük Kaynarca*, *İştira / Sürsat / Nüzul*, *Sekban-ı Cedid / Eşkinci / Asakir-i Mansure* ve *İltizam / Malikâne / Esham* gibi çeldirici kavramların yan yana özeti.
* **🗣️ Sesli Okuma (TTS) & Sesli Cevap (Speech-to-Text):** Soruları Türkçe sesli dinleme ve klasik yazmalı modda mikrofonla sesli cevap verebilme.
* **🎨 4 Farklı Uygulama Teması & Profil Sistemi:** Gece Mavisi, Osmanlı Kehribarı, Zümrüt Yeşili ve Aydınlık Gündüz temaları; kullanıcı profili, XP puanı ve unvan sistemi.
* **☁️ Yedekleme & Firebase Senkronizasyonu:** JSON içe/dışa aktarma, yazdırılabilir PDF çalışma kağıdı çıktısı ve isteğe bağlı Firebase Realtime Database bulut eşitlemesi.

---

## 📱 Mobil Uygulama Olarak Kurulum (Ana Ekrana Ekleme)

Uygulama **PWA (Progressive Web App)** standartlarına uygun olarak hazırlanmıştır. GitHub Pages üzerinden yayınladıktan sonra telefonunuza uygulama gibi kurabilirsiniz:

### Android (Chrome)
1. GitHub Pages bağlantısını **Google Chrome** ile açın.
2. Sağ üst köşedeki **⋮ (Üç Nokta)** menüsüne dokunun.
3. **"Ana ekrana ekle"** veya **"Uygulamayı yükle"** seçeneğine dokunun.
4. Ana ekranınıza **Pasaparola** ikonu eklenecek ve tam ekran (çevrimdışı destekli) çalışacaktır.

### iPhone / iPad (Safari)
1. GitHub Pages bağlantısını **Safari** tarayıcısında açın.
2. Alt bardaki **Paylaş (Yukarı Ok)** simgesine dokunun.
3. Aşağı kaydırıp **"Ana Ekrana Ekle"** seçeneğine dokunun ve **Ekle**'ye basın.

---

## 🚀 GitHub Pages ile Ücretsiz Yayınlama Adımları

1. GitHub hesabınızda yeni bir **Public** depo (repository) oluşturun (örneğin: `auzef-tarih-pasaparola`).
2. Bu klasördeki tüm dosyaları (`index.html`, `manifest.json`, `sw.js`, `README.md` ve `icons/` klasörü) deponun ana dizinine yükleyin.
3. Depo sayfasında **Settings (Ayarlar)** → **Pages** sekmesine gidin.
4. **Source** altından **Deploy from a branch** seçeneğini seçin, dal olarak `main` ve klasör olarak `/ (root)` seçip **Save** butonuna basın.
5. 1-2 dakika içinde `https://kullanici-adiniz.github.io/auzef-tarih-pasaparola/` adresinden uygulamanız yayına girecektir.

---

## 📂 Proje Klasör Yapısı

```text
auzef-pasaparola-github/
├── index.html          # Ana uygulama (468 soru, HTML + CSS + JS tek dosya)
├── manifest.json       # Mobil PWA uygulama tanımı ve ikon ayarları
├── sw.js               # Çevrimdışı (offline) önbellek servis çalışanı
├── README.md           # Proje dokümantasyonu ve kurulum rehberi
└── icons/
    ├── apple-touch-icon.png  # iOS Ana Ekran ikonu (180x180)
    ├── icon-192.png          # Android / PWA ikonu (192x192)
    ├── icon-512.png          # Yüksek çözünürlüklü PWA ikonu (512x512)
    └── icon.svg              # Vektörel uygulama simgesi
```
