# 🏛️ AUZEF Tarih · Pasaparola Pro (468 Soru)

İstanbul Üniversitesi **AUZEF Tarih Bölümü** final sınavlarına hazırlık amacıyla geliştirilmiş; **468 soruluk** tam soru havuzuna sahip, mobil uyumlu (PWA destekli), çevrimdışı çalışabilen interaktif **Pasaparola & Deneme Sınavı** uygulamasıdır.

---

## 📦 GitHub'a Yükleme (Klasörsüz · Tek Düzey Yapı)

Alt klasör (`icons/`) sorunu yaşanmaması için tüm uygulama ikonları doğrudan `index.html` ve `manifest.json` içine gömülmüştür. GitHub deponuzun ana dizinine yalnızca şu **4 dosyayı** yüklemeniz yeterlidir:

* `index.html` (468 soru + gömülü mobil ikonlar)
* `manifest.json` (Mobil ana ekran uygulama tanımı)
* `sw.js` (Çevrimdışı çalışma önbelleği)
* `README.md` (Proje açıklaması)

### GitHub Pages Yayınlama Adımları
1. GitHub deponuzun ana sayfasında **Add file → Upload files** diyerek bu 4 dosyayı doğrudan ana dizine sürükleyip **Commit changes** butonuna basın.
2. **Settings → Pages** sekmesine girin.
3. **Branch** bölümünden `main` ve `/ (root)` seçip **Save** butonuna tıklayın.

---

## 📱 Telefonda Uygulama Gibi Kullanma

### Android (Chrome)
1. GitHub Pages linkini Chrome'da açın.
2. Sağ üstteki **⋮** menüsünden **"Ana ekrana ekle"** veya **"Uygulamayı yükle"** seçeneğine dokunun.

### iPhone / iPad (Safari)
1. GitHub Pages linkini Safari'de açın.
2. Alt bardaki **Paylaş** simgesine dokunun ve **"Ana Ekrana Ekle"** seçeneğini seçin.
