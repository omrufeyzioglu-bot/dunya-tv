# Dünya TV

Dünyanın her yerinden ücretsiz canlı TV kanallarını izlemek için web uygulaması.
Kanal listesi [iptv-org](https://github.com/iptv-org/iptv) projesinden gelir.

## iPhone'a kurma
1. Safari'de uygulamanın adresini aç (GitHub Pages: `https://<kullanıcı-adı>.github.io/dunya-tv/`).
2. Alttaki **Paylaş** düğmesine bas → **Ana Ekrana Ekle**.
3. Ana ekranda "Dünya TV" simgesi belirir; tam ekran uygulama gibi açılır.

## GitHub Pages'te yayınlama
Depo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, klasör `/ (root)` → Save.

## Dosyalar
- `index.html` – uygulamanın kendisi (tek dosya; bilgisayarda doğrudan da açılabilir)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` – ana ekrana eklenebilir uygulama (PWA) dosyaları
