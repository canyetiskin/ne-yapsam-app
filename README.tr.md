# Ne Yapsam?

Oyun, film, dizi, yemek, kitap, müzik ve aktivite listelerini tek yerde tutan, karar veremediğinde senin yerine seçen Android uygulaması.

[English README](README.md)

<p align="center"><img src="docs/home.png" width="320" alt="Ana ekran"></p>

## İndir

**[En son APK'yı indir](https://github.com/canyetiskin/neyapsam-app/releases/latest)** (Assets altındaki `NeYapsam.apk`)

1. Bağlantıyı telefonda aç, `NeYapsam.apk` dosyasını indir.
2. Dosyayı aç. Android sorarsa bu kaynaktan uygulama kurmaya izin ver.
3. **Ne Yapsam?**'ı aç, üç adımlı karşılama ekranını geç.

Android 7.0 ve üzeri gerekir. Güncelleme: yeni APK'yı eskisinin üstüne kur; Android izin vermezse önce kaldır (öncesinde Ayarlar, Yedek ile yedek al).

Kaynak kod gizlidir. Bu depoda indirmeler ve anlatım var.

## Özellikler

- **Bana bir tane seç.** Kendi listelerinden zar atar. Bitirdiklerini çıkarabilir, sadece favorilerden seçebilirsin. Seçtiğin "bugünün seçimi" olur ve günlük seri sayılır.
- **Yedi bölüm.** Oyun, film, dizi, yemek, kitap, müzik, aktivite. Kullanmadıklarını kapat.
- **Ara ve ekle.** İsim yaz, kapağıyla ekle ya da elle ekle (yemeğe kendi fotoğrafın, aktiviteye emoji). Kapağı kendi resminle değiştirebilirsin.
- **Dizi takibi.** Sezon ve bölümü kaydet, tek dokunuşla sonrakine geç.
- **Puan, not, favori ve platform etiketi.**
- **PC'de aç.** Bilgisayardaki küçük köprü programıyla seçtiğin oyunu (Steam, Epic, GOG, `.exe`) başlatır, Spotify'da albüm araması açar ya da Google'da `the 100 2.sezon 1.bölüm` gibi arama yapar.
- **İstatistik, genel arama, günlük hatırlatma, yedekleme.**
- **Açık, koyu ya da otomatik tema, 6 renk, 5 dil** (Türkçe, English, Deutsch, Español, Français).
- **Gizlilik.** Hesap, reklam, takip yok. Veriler telefonda kalır; internet yalnızca isimle arama yaparken kullanılır.

<p align="center"><img src="docs/pick.gif" width="260" alt="Zar atma"> &nbsp; <img src="docs/add.gif" width="260" alt="Arayıp oyun ekleme"></p>

Ekran görüntülerindeki kapaklar gerçek değil, üretilmiş yer tutucu görsellerdir. Diğer ekran görüntüleri için [İngilizce README](README.md#screenshots) bölümüne bak.

## Kullanım

| İşlem | Nasıl |
|---|---|
| Bir şey eklemek | Bölümü aç, **+**; ya da her yerden alttaki **+** |
| Tüm listelerde aramak | Alttaki **Ara** |
| Uygulama seçsin | Ana ekranda **Bana bir tane seç** |
| Bugünün seçimini yapmak | **Bunu seçiyorum**; bitince ✓ |
| Kapağı değiştirmek | Öğeyi aç, **Kapağı değiştir** |
| Yedek almak | Ayarlar, **Yedek**: kopyala/paylaş; yeni telefonda yapıştırıp **Geri yükle** |
| Uygulama içi yardım | Alttaki **Yardım** |

## PC bağlantısı

Telefondan Windows bilgisayarında oyun, Spotify ve Google araması açmak için. Telefon ve PC aynı Wi-Fi'de olmalı.

<p align="center"><img src="docs/pc.gif" width="260" alt="PC bağlantısı"></p>

1. PC'ye [Node.js](https://nodejs.org) (LTS) kur.
2. [Son sürümden](https://github.com/canyetiskin/neyapsam-app/releases/latest) **`NeYapsam-PC-Bridge.zip`** dosyasını indir, aç, **`kur.bat`**'a çift tıkla. Köprü arka planda çalışır, Windows ile birlikte başlar. Güvenlik Duvarı sorarsa "Özel ağlar"a izin ver.
3. Otomatik açılan `bilgi.txt`'de **adres** ve **kod** yazar.
4. Telefonda **Ayarlar, Bilgisayar**: adresi ve kodu gir, **Bağlantıyı dene**. "Bağlandı" yazmalı.
5. Oyun sayfasında **PC'de aç**, ya da **Seçince PC'de otomatik aç**'ı etkinleştir.

| Bölüm | PC'de ne olur |
|---|---|
| Steam'den eklenen oyun | Steam üzerinden başlar |
| Diğer oyunlar | Oyun sayfasına yazdığın adres (`epic://…`) ya da `.exe` yolu |
| Müzik | Spotify'da "sanatçı + albüm" araması (otomatik çalmaz) |
| Dizi ve film | Tarayıcıda "ad sezon bölüm" Google araması |

Güvenlik: Köprü kodsuz hiçbir şey çalıştırmaz, 5 yanlış denemede 1 dakika kilitlenir, yalnızca bilinen başlatıcı adreslerini, google.com / open.spotify.com sayfalarını ve var olan `.exe`/`.lnk` dosyalarını açar. Router'dan 47821 portunu açma. Kaldırmak için `kaldir.bat`.

## Gizlilik

Hesap, reklam, analiz yok. Listelerin, notların ve ayarların telefonda kalır. İnternet yalnızca isimle arama yaparken kullanılır; arama sözcüğün ve kapak istekleri TVMaze, iTunes Search, Steam Store, Open Library'ye (kendi anahtarını girersen TMDB/RAWG'ye) gider. Tam metin: [Gizlilik politikası](docs/privacy-policy.html).

## Emeği geçenler ve lisans

Geliştirici: **Can Yetişkin** (CY). İletişim: canyetiskin@hotmail.com

Veri kaynakları: TVMaze, Apple iTunes Search, Steam Store, Open Library; isteğe bağlı TMDB ve RAWG. Bu ürün TMDB API'sini kullanır ancak TMDB tarafından onaylanmamıştır. Simgeler: Lucide (ISC). Yazı tipi: Outfit (SIL OFL). Tüm marka ve kapak görselleri sahiplerine aittir.

Telif 2026 CY. Tüm hakları saklıdır.
