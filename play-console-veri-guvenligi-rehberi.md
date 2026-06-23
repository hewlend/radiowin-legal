# RadioWin - Google Play Veri Guvenligi Formu Rehberi

Son guncelleme: 24 Haziran 2026

Bu dosya Play Console "Veri guvenligi" formunu doldururken kullanilacak pratik ozettir. Nihai beyan, uygulamanin Google Play'e yuklenecek surumundeki gercek davranisla ayni olmalidir.

## Google Play icin genel cevaplar

- Uygulama kullanici verisi topluyor mu? Evet.
- Veriler ucuncu taraflarla paylasiliyor mu? Evet, belirli durumlarda. Onaylanan istek adi/takma ad, sehir, sarki adi, yazili mesaj ve sesli mesaj yayin akisi icinde diger dinleyicilere gosterilebilir/dinletilebilir. Ayrica istek servisi ve dosya/yayin aktarimi icin servis saglayicilar kullanilabilir.
- Veriler aktarim sirasinda sifreleniyor mu? Evet, mumkun olan yerlerde HTTPS kullanilir. Ucuncu taraf radyo/TV yayin linkleri kendi altyapilarina baglidir.
- Kullanici verilerin silinmesini isteyebilir mi? Evet, gelistirici iletisim adresinden talep edebilir.
- Hesap olusturma var mi? Hayir. Uygulamada kullanici hesabi acma sistemi yoksa Play Console hesap silme alani "uygulama hesap olusturmuyor" seklinde doldurulabilir.
- Reklam kimligi veya reklam amacli veri kullanim var mi? Hayir, mevcut davranisa gore reklam/pazarlama amacli kullanim yok.

## Veri turleri

### Kisisel bilgiler

- Ad veya takma ad: Kullanici istek gonderirken yazabilir.
- Amac: Isteği yayinda ve istek listesinde gostermek.
- Paylasim: Onaylanan isteklerde diger kullanicilara gorunebilir.
- Zorunlu mu? Hayir, kullanici bos birakabilir veya takma ad kullanabilir.

### Konum

- Yaklasik konum / sehir: Uygulama sehir bilgisini otomatik bulmak icin konum izni isteyebilir.
- Amac: "Istanbul'dan Hasan istek yollamis" gibi istek yayin metni olusturmak ve kontrol panelinde sehir bazli online kullanici sayisi gostermek.
- Arka planda konum takibi: Hayir.
- Paylasim: Sehir bilgisi istek listesinde/yayinda gorunebilir.

### Ses

- Ses kaydi: Kullanici istege bagli olarak kisa sesli mesaj kaydedebilir.
- Amac: Istekler Radyosu yayininda sesli mesaj olarak dinletmek.
- Paylasim: Onaylanirsa dinleyicilere yayinlanabilir.
- Zorunlu mu? Hayir.

### Kullanici icerigi

- Yazili mesaj, istek sarki, begeni/begenmeme, kotuye kullanim bildirimi.
- Amac: Istek sistemi, sosyal begeni/bildirim ve moderasyon.
- Paylasim: Onaylanan yazili mesaj ve istek bilgileri diger kullanicilara gosterilebilir. Begenme/begenmeme sayilari toplu olarak gosterilebilir.

### Cihaz veya diger kimlikler

- Uygulama tarafindan uretilen rastgele cihaz kodu.
- Amac: Spam onleme, kotuye kullanim bildirimi, cihaz bazli ban, otomatik onay, tekil oy kontrolu.
- Reklam veya takip amacli kullanim: Hayir.
- Paylasim: Gelistiriciye ait istek servisine gonderilir.

### Uygulama etkinligi / uygulama bilgileri

- Favoriler, tema, son calinan radyo gibi tercihler.
- Amac: Uygulama deneyimini surdurmek.
- Saklama: Cihaz uzerinde yerel olarak saklanir.

## Play Console'da yazilabilecek kisa aciklama

RadioWin; radyo/TV oynatma, istek sarki, yazili mesaj ve sesli mesaj ozelliklerini sunmak icin kullanici tarafindan girilen ad/takma ad, mesaj, secilen sarki, istege bagli ses kaydi, yaklasik sehir bilgisi ve uygulama tarafindan uretilen cihaz kodunu isler. Bu veriler isteklerin yayinlanmasi, moderasyonu, kotuye kullanim onleme, online kullanici sayisi ve uygulama tercihlerini koruma amaclariyla kullanilir. Veriler satilmaz. Onaylanan istek bilgileri ve sesli mesajlar Istekler Radyosu dinleyicilerine gosterilebilir veya dinletilebilir.

## Uygulama ici belirgin aciklama onerisi

Sesli mesaj veya konum izni istemeden once uygulama icinde su metinlerden biri gosterilebilir:

"RadioWin, istek mesajini yayinlamak icin ad/takma ad, sehir, secilen sarki ve yazdigin mesajı istek servisine gonderir. Sesli mesaj kaydedersen bu kayit onaylandiginda Istekler Radyosu dinleyicilerine dinletilebilir."

"RadioWin, sehir bilgisini otomatik bulmak icin konumunu yalnizca istek gonderme sirasinda kullanir. Arka planda konum takibi yapmaz."

"RadioWin, sesli mesaj kaydetmek icin mikrofonu kullanir. Kayit onaylandiginda Istekler Radyosu yayini icinde dinletilebilir."
