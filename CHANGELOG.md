# Değişiklik günlüğü

## v2.4 · Aralık 2026

Yeni
- **Takılınca yardım:** aynı seviyede üst üste 2 kayıptan sonra yeniden denerken bir ipucu bildirimi çıkar; `H` tuşu çözümün henüz konmamış ilk aracını parlayan halkayla gösterir (tekrar `H` kapatır). Yalnız bellekte tutulur, kayıt anahtarı yok; öğreticide ve `?auto`'da kapalı.
- **Kayıp teşhisi:** kaybedince sonuç ekranında "Neden olmadı?" kutusu hangi havuzların dolmadığını, ne kadar su kaçtığını ve ne denenebileceğini söyler.
- **Canlı geri bildirim:** su ilk kez boşa aktığında (2★ kaybı) bir kez uyarı çıkar; araç koyup 12 sn Başlat'a basmayana tek seferlik hatırlatma gösterilir.

Dokunulmayanlar: su simülasyonu (`PSim`), `LEVELS`, puanlama, tüm kayıt anahtarları. Yenilikler penceresinin 4. maddesi bu sürümü anlatacak şekilde değişti (madde sayısı 4).

## v2.3 · Aralık 2026

Yeni
- **3★ hedefi bildirimi:** seviye (ve günlük meydan okuma) başlarken "★★★ için en çok N araç" bildirimi çıkar; varsa kişisel rekor da yazılır.
- **3★ serisi ve ömür boyu istatistik:** üst üste 3 yıldızlı kazançlar sayılır (sonuç ekranında 2 ve üstü gösterilir; 3★'dan az kazanç seriyi sıfırlar, kayıp bozmaz). Ana menüde toplam zafer, havuz, su ve en iyi seri görünür. Yeni kayıt anahtarı: `arena.pamukkale.stats`.
- **Sonuç ekranında klavye kısayolu:** `R` tekrar dener, `N` sonraki seviyeye geçer (günlükte yalnız `R`).

Dokunulmayanlar: su simülasyonu (`PSim`), `LEVELS`, puanlama, mevcut kayıt anahtarları. Yenilikler penceresinin 4. maddesi bu sürümü anlatacak şekilde değişti (madde sayısı 4).

## v2.2 · Aralık 2026

Yeni
- **Tema seçici:** Ayarlar ekranına **Sistem / Aydınlık / Karanlık** tema seçimi eklendi (`arena.pamukkale.settings` içinde `theme` alanı; eski kayıtlar otomatik olarak sistem temasını kullanır).
- **Dokunmatik kontrol ipucu:** Dokunmatik cihazlarda 1 parmak yerleştirme, uzun basışla silme ve 2 parmakla kamera/yakınlaştırma için tek seferlik ipucu eklendi.

Düzeltme
- **Aydınlık tema CSS'i:** `:root:not([data-theme="light"])` kuralları `@media (prefers-color-scheme: dark)` içine alındı; aydınlık modda araç tepsisi, seviye kartları ve öğretici simgesi artık koyu stile düşmüyor.
- **Kayıt koruması (`?auto`, `?nosave`, `?demo`):** Test ve demo bayrakları artık kullanıcının kampanya ve rekor kayıtlarının (`localStorage`) üzerine yazmıyor.
- **Ses, gölge ve akış hataları:** Sekme gizliyken kuş seslerinin ve müziğin kuyruğa birikmesi önlendi; Düşük → Yüksek kalite geçişinde gölgeler ve parçacık sınırı doğru güncelleniyor; `?sim=N` biten seviyede ikinci kez `finish()` tetiklemiyor; `?auto` botu kaybedilen seviyeyi `won` listesine eklemiyor; `ArenaCore.his` azaltılmış hareket için doğru `reducedMotion` anahtarını okuyor.
- **Yükleme ekranı, bildirimler ve mobil düzen:** Başlık ekranı yükleme tamamlanana kadar gizlenir; bildirimler (`#toasts`) alt tepsinin üstüne alınarak öğretici/ipucu çubuğunu örtmesi önlendi; dar telefonlarda (`<=430px`) üst bilgi hapı iki satıra rahatça yayılır, kısa yatay ekranda dokunma hedefleri 44 px'e çıkarıldı, 541–760 px aralığında kalan süre sayısı görünür kaldı.
- **Seviye 1 öğretici ve dil senkronu:** Öğretici 1. adımda 3 yıldızlı çözüm olan **Set** aracını gösterir; sonuç ekranında dil değişince satır içi geri bildirim çubuğu yeni dile güncellenir.
- **`?noassets` uyumu ve paylaşım kartı:** `?noassets` artık `assets/3d/` 3D dokularını ve gökyüzünü atlayıp prosedürel sahneyi kullanır (`summary().assets` gerçek durumu bildirir); `og:image` ve `twitter:image` `docs/card-3d.jpg` olarak güncellendi.
- **Çizim ve bellek iyileştirmeleri:** Su yokken veya "Hareketi azalt" açıkken her karede `shimmer` GPU yüklemesi yapılmaz; canlı parçacık yokken tampon güncellenmez; zemin/su örneklemesindeki geçici nesne tahsisleri kaldırıldı; üst çubuk (HUD) yalnız değer değiştiğinde DOM yazar; kalite tespiti için açılan geçici WebGL2 bağlamı serbest bırakılır.

Dokunulmayanlar: su simülasyonu (`PSim`), 23 seviye verisi (`LEVELS`), kayıt anahtarları (`arena.pamukkale.save`, `.settings`, `.best`, `.records`) ve oyun dengesi aynı.

## v2.1 · Kasım 2026

Yeni
- **Seviye rekoru:** her seviyede en az araçla kazandığın sonuç yerel olarak kaydedilir (`arena.pamukkale.records`). Sonuç ekranı rekorunu gösterir, kırdığında "Yeni rekor" yazar; seviye listesinde düğmenin başlığında ve erişilebilir adında görünür.
- **Daha coşkulu zafer:** seviye bitince her havuzdan su parçacıkları fışkırır, dokunmatik cihazda kısa titreşim gelir. "Hareketi azalt" açıksa ya da kalite düşükse parçacık sayısı azalır.
- **Yenilikler penceresi ve sürüm etiketi:** ana menüde "Yenilikler" düğmesi (yeni sürümde nokta ile işaretlenir), menü altında "v2.1 · Kasım 2026" ve "Diğer oyunlar" bağlantısı. Escape ile kapanır.

Düzeltme
- Açıklama metni (description, Open Graph, Twitter) Türkçe ve İngilizce yazıldı; paylaşım kartına başlık, açıklama, görsel ve görsel metni eklendi.
- Boş (`data:,`) simge yerine gerçek bir SVG simge; `canonical` ve `theme-color` eklendi.
- Başlık ekranında boş "en iyi" hapı küçük bir leke gibi görünüyordu; gizlendi. Öğretici "Geç" düğmesi dokunmatik cihazda 44 px yüksekliğe çıkarıldı.
- Bulunamayan adresler için `404.html` eklendi.
- `tools/smoke.mjs` ve `tools/gate.mjs`: `PW_CHROMIUM` ortam değişkeniyle kurulu bir tarayıcı yolu verilebilir (CI davranışı değişmez).

Dokunulmayanlar: su simülasyonu, seviyeler, kayıt anahtarları (`arena.pamukkale.save`, `.settings`, `.best`) ve oyun adresi aynı. Eski kayıtla açılış denendi (bkz. `test/duman.mjs`).

## v2.0 · Kasım 2026

Yeniden tasarım (pastel traverten, kostikli su), 23 seviye, savak kapaklı "Kalsiyum Zamanı" bölgesi, günlük meydan okuma, erişilebilirlik paneli.
