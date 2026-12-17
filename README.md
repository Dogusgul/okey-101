# 101 Okey Taş Asistanı

Telefon tarayıcısında ve GitHub Pages üzerinde çalışacak, kamera görüntüsünü cihazda işleyen statik PWA.

## Çalıştırma

GitHub Pages için bu klasörü bir repoya yükleyip Pages kaynağını `main` / root olarak seçmek yeterlidir. Kamera izinleri güvenli bağlam ister; GitHub Pages HTTPS olduğu için uygundur. Yerelde `file://` yerine bir HTTP sunucusu kullanın.

## Kullanım

1. Kamerayı açın veya fotoğraf seçin.
2. Istakayı çerçeveye hizalayıp tarayın.
3. Renk tahminlerini kontrol edin; her taşa dokunup sayısını girin/düzeltin.
4. “En iyi dizilimi bul” düğmesine basın.

Bu ilk sürümde renk algılama offline görüntü analiziyle yapılır; sayı OCR yerine dokunarak doğrulama vardır. Böylece model indirmeden ve veriyi dışarı göndermeden çalışır. Solver geçerli seri/grupları ve 101 toplamını hesaplar. Masa uygulamasına göre çift açma, katlamalı açılış, okeyin değeri ve özel ceza kuralları ayrıca eklenebilir.
