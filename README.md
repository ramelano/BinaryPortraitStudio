# Binary Portrait Studio

Fotoğrafları animasyonlu **0 ve 1** parçacık portrelerine dönüştüren, tek dosyalık interaktif bir HTML5 Canvas uygulaması.

🔗 **Canlı Demo:** https://ramelano.github.io/BinaryPortraitStudio/

Görseller sunucuya yüklenmez; tüm işlem tarayıcıda, kullanıcının kendi cihazında yapılır.

## Özellikler

- **Geniş format desteği:** `.JPG`, `.PNG`, `.WEBP` ve iPhone `.HEIC`/`.HEIF` dosyaları doğrudan tarayıcıda açılır (HEIC dönüşümü için [heic2any](https://github.com/alexcorvi/heic2any) kullanılır).
- **Üç yükleme yolu:** Dosya seçme, ekrana sürükleyip bırakma veya panodan Ctrl+V / Cmd+V ile yapıştırma. Fotoğraf yoksa "Örnek Geometrik Demo" ile denenebilir.
- **Renk paletleri:** Kehribar & Bakır, Kızıl & Altın, Orijinal Renkler, Matrix Fosfor Yeşili, Gümüş Monokrom.
- **Hareket modları:** Sinematik Dalga & Nefes, Girdap Birleşimi (Vortex), Etkileşimli İmleç Alanı. "Tekrar Birleştir" ile animasyon baştan oynatılır.
- **Ayarlanabilir görünüm:** Detay / yoğunluk, kontrast & netlik ve fosfor parıltısı (glow) kaydırıcıları.
- **Dışa aktarma:** Yüksek çözünürlüklü `PNG` kaydetme veya portreyi ve seçili ayarları içeren, çevrimdışı açılabilen tek dosyalık `.html` indirme.
- **Tam ekran görünüm:** Arayüz gizlenip tekrar gösterilebilir (H tuşu veya sağ üstteki buton).
- **İki dilli arayüz:** Türkçe (`TR`) ve İngilizce (`EN`) arasında anında geçiş.

## Kullanım

1. [Canlı demoyu](https://ramelano.github.io/BinaryPortraitStudio/) aç ya da `index.html` dosyasını modern bir tarayıcıda yerel olarak çalıştır. Kurulum, derleme aracı veya bağımlılık gerekmez.
2. Bir fotoğraf seç, sürükleyip bırak ya da panodan yapıştır.
3. Paleti, hareket modunu ve kaydırıcıları zevkine göre ayarla.
4. Sonucu **PNG Kaydet** ile görsel olarak ya da **Tek Dosya HTML İndir** ile paylaşılabilir bir sayfa olarak al.

> Not: Arayüzün stil kütüphanesi (Tailwind CSS) ve HEIC dönüştürücü CDN üzerinden yüklenir; ilk açılışta internet bağlantısı gerekir.

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
