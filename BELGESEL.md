# Haftalık belgesel

Bu dosya haftalık zamanlanmış oturumun izleyeceği adımlardır. Görev **her cuma** çalışır, bir
bölümü baştan sona üretir ve **gizli** yükler. Normalde video **cumartesi 12:00'de (İstanbul)
kendiliğinden yayına girer**; kanal sahibi o zamana kadar YouTube Studio'da izleyip isterse siler
(istisnalar: bölüm 0 → "Yayın kuralı"). Shorts hattından (GUNLUK.md) bağımsızdır; Shorts'un günlük
10 video sayımına girmez (`#belgesel`).

Bölüm: **dikey, 1 dakikalık** (anlatım 45-58 sn + 3 sn kapanış kartı; 1080x1920 Shorts), belgesel
tarzı (tek kamera, arşiv görselleri, rakam kartları, haritalar). Film motorla 16:9 çizilir, sonra
`belgesel/tanitim.py --bolum` onu dikey Shorts düzenine çevirir: üstte seri etiketi ve kanca, ortada
film, altta kelime kelime büyük altyazı, sonda "BÖLÜM N+1 CUMA" kartı. **Neden (10 Aralık, kanal
sahibinin kararı):** 4 dakikalık yatay bölümler Shorts kanalında gösterilmedi (Bölüm 1-3: 5-15 günde
8, 11 ve 14 izlenme), aynı düzendeki dikey tanıtım ise 868 izlenme aldı ve belgesele yalnızca 3 kişi
geçti. İzleyici Shorts akışında; bölüm de orada olmalı.
**Konu: aşağıdaki güncel serinin sıradaki bölümü.** Seri bittiğinde ya da bölüm kurallara uygun
yapılamıyorsa yedek konu: gerçek bir siber saldırı, sonuçları ve korunma önerileri ("SİBER OTOPSİ"
serisi; bölüm 2'deki adaylar).

Motor: `belgesel/engine` (cinematic-film; MIT, github.com/Moh4696/cinematic-skill'den uyarlandı).
Motorun kendi kılavuzu `belgesel/engine/SKILL.md` ve `belgesel/engine/references/*.md`; sahne
yazmadan önce `SKILL.md` ile `references/film.md`'yi oku. Örnek pilot (45 sn):
`belgesel/ornek-wannacry/` (script.json + scene.py).

## 0. Güncel seri: YENİ NESİL SUÇ (Türkiye'de yeni nesil suç örgütleri)

Kanal sahibinin ana serisi. Odak: örgütlerin **gençleri ve çocukları nasıl kullandığı, bunun
bedeli, devletin karşı hamlesi ve ailelerin ne yapabileceği**. Suçluyu değil, kurbanı, aileyi ve
önlemeyi anlat. Bölümler (sırayla):

| # | Bölüm | Odak |
|---|---|---|
| 1 | Tetikçi çocuklar | Örgütler neden çocukları kullanıyor; resmi rakamlar; "kolay para" vaadinin gerçek bedeli; aileler için uyarı işaretleri |
| 2 | Ekrandaki suç ilanı | Sosyal medya ve mesajlaşma uygulamalarından eleman toplama (genel, platform/kanal adı ve ilan ayrıntısı yok); dijital ebeveynlik |
| 3 | Haraç ve kurşunlama | İşyerlerine yönelik tehdit ve kurşunlama olayları, esnafın korkusu, ihbar yolları |
| 4 | Sokaklar Güvende | Devletin karşı hamlesi: operasyonlar, yasal düzenlemeler, resmi bilanço |
| 5 | Kara para ve yasa dışı bahis | Örgütlerin parası nereden geliyor; gençleri borca sokan bahis tuzağı |
| 6 | Sahte polis, sahte savcı | Telefon dolandırıcılığı çağrı merkezleri; yaşlıları koruma |

**Sıradaki bölüm:** `python3 pipeline/upload.py --belgeseller` çıktısında "YENİ NESİL SUÇ Bölüm N"
ve "YENİ NESİL SUÇ N" geçen başlıklara bak; sıradaki = en büyük N + 1 (hiç yoksa 1). 6 bölüm
bittiyse yedek konuya geç. (Bölüm 1-3 yatay yayınlandı; dikey ilk bölüm 4.)

**Yayın kuralı:** `yukleme.json`'da
- Bölüm 1: `"privacy": "private"`, `publish_at` YOK (kanal sahibi izleyip kendisi yayına alır).
- Sonraki bölümler: listede bu seriden "GİZLİ (tarih yok)" duran bir bölüm varsa (sahibi henüz
  onaylamadı) yine `"privacy": "private"` ve tarih yok; yoksa normal kural (cumartesi 12:00).

**Seri kuralları (zorunlu; bölüm 4'teki genel kurallara ek). Biri sağlanamıyorsa o bilgiyi kullanma:**
- **Çocukların kimliği asla:** suça sürüklenen ya da mağdur çocuğun adı, baş harfi, yaşı+mahallesi,
  okulu, yüzü (bulanık bile), sesi, aile bilgisi yok. Tekil çocuk vakası anlatma; resmi toplu
  rakamlar ve genel örüntü kullan.
- **Örgüte reklam yok (TCK 220/8 örgüt propagandası):** örgüt adı, lider/üye adı ya da lakabı,
  sembol, el işareti, şarkı, sosyal medya videosu, silah/para/lüks yaşam görseli yok. "Bir suç
  örgütü", "örgüt lideri olduğu iddia edilen kişi" de. Operasyon adı örgüt adını içeriyorsa onu da
  kullanma. Anlatım "kazanç" değil **bedel** üzerinden: cezaevi, ölüm, yıkılan aileler.
- **Kişi adı yok:** şüpheli, sanık, mağdur adı yok (kesinleşmiş hüküm olsa bile gerekmez). Ad
  yalnızca resmi açıklama yapan kamu görevlisi için (bakan, başsavcı) ve kimin söylediği belirtilir.
- **Yayın yasağı ve gizlilik kontrolü:** kullanacağın her olay/soruşturma için "yayın yasağı" ve
  "kısıtlama kararı" araması yap (haber metinleri, RTÜK duyuruları); kararı olan olayı hiç kullanma.
  Devam eden davada suçu kesinleşmiş gibi anlatma ("iddianameye göre", "savcılığın açıklamasına göre").
- **Yöntem tarifi yok, taklit riski yok:** silah temini, ödeme ve para aktarma yolu, ilan metni,
  fiyat listesi, uygulama/kanal/kullanıcı adı, polisten kaçma, eylem planı anlatılmaz. Okul
  saldırısı ve benzeri taklit riski yüksek olaylar seri dışı.
- **Şiddet anı yok:** güvenlik kamerası, olay yeri, kan, cenaze, gözaltı görüntüsü, kelepçeli kişi
  yok. Haber ajansı/gazete fotoğrafı yok (telif); Commons'tan genel görseller.
- **Siyaset yok:** hükümeti ya da muhalefeti övme/yerme; rakamı kimin açıkladığını söyle, yorum katma.
- **Kaynak:** her rakam ve iddia için resmi açıklama (İçişleri, Adalet Bakanlığı, Emniyet,
  Jandarma, başsavcılık, TBMM, TÜİK) + **en az 2 ana akım yayın** (BBC Türkçe, DW Türkçe, TRT
  Haber, Anadolu Ajansı, büyük gazeteler). Çelişen rakamı kullanma. `kaynaklar.md`'ye yaz.
- **Önleme bölümü:** aileler ve gençler için 2 somut adım (1 dakikada 3-4 adım sığmaz; uyarı işaretleri: açıklanamayan
  para/eşya, yeni ve gizli çevre, ikinci telefon/gizli uygulama, okuldan kopma; ne yapmalı:
  yargılamadan konuşmak, okul rehberlik servisi, resmi destek ve ihbar hatları). **Hat numaralarını
  resmi sitesinden doğrula** (ör. 112 Acil Çağrı; Aile ve Sosyal Hizmetler Bakanlığı ALO 183);
  doğrulanamayan numarayı yazma.
- **Kapanış sorusu** örgüt ya da olay hakkında bilgi/yorum istemez; ör. "Sence bu çocukları en çok
  kim koruyabilir: aile mi, okul mu? Yaz."

**Başlık:** önce konunun kendisi, sonda seri: `Sokaklar Güvende: Bir yılda kaç örgüt çökertildi? |
YENİ NESİL SUÇ 4` (toplam en fazla 70 karakter; Shorts akışında ilk ~40 karakter görünür, o yüzden
seri adı sonda). Açıklamanın ilk satırı "YENİ NESİL SUÇ Bölüm N: konu"; sonda: "Bu video
bilgilendirme ve farkındalık amaçlıdır. Kişilerin adı ve çocukların kimliği bilerek verilmemiştir;
rakamlar resmi açıklamalardan alınmıştır." ve doğrulanmış destek/ihbar hatları.

**Akış (dikey, ~55 sn; bölüm 5'teki tablo yerine):**

| Süre | Bölüm |
|---|---|
| 0:00-0:05 | Soğuk açılış: tek cümle, resmi bir rakam ya da genel bir an, isimsiz ("Bir gece yarısı bir işyerinin camına mermi isabet ediyor. Tetiği çeken on altı yaşında.") |
| 0:05-0:20 | Ne oluyor: olgu ve 1-2 resmi rakam (kimin açıkladığıyla) |
| 0:20-0:35 | Nasıl işliyor ve bedeli (genel; tarif yok): vaat edilen ile gerçek, ya da devletin karşı hamlesi |
| 0:35-0:50 | **Aileler ve gençler ne yapabilir?** 2 adım + doğrulanmış 1 hat, her biri tek satır, ikon + kart |
| 0:50-0:55 | Kapanış: tek soru ("Sence bu çocukları en çok kim koruyabilir: aile mi, okul mu? Yaz.") |

Ardından araç 3 sn'lik "BÖLÜM N+1 CUMA" kartını ekler; "abone ol" satırı yazma (Shorts verisinde
kapanış satırı izleyiciyi kaçırıyor; kart bu işi görür).

**Ton:** heyecan = tempo, merak ve gerilim; eğlence ya da hayranlık değil. `narrate_el.py`'ye
`--tone "[dramatic]"`; açılış ve gerilim satırlarına `"tone": "[tense]"`; önleme bölümündeki
satırlara `"tone": ""` (etiketsiz, sakin ve net). `[excited]` kullanma.

**Görseller (bölüm 8'deki asgari sayılar geçerli, içeriği şöyle):** Türkiye haritası (resmi
açıklamadaki il sayısı/dağılım, `look=SIBER`), resmi rakamlar için `Counter` ve `Timeline`,
Commons'tan **genel ve kimliksiz** fotoğraflar "TEMSİLÎ" etiketiyle (gece şehir, adliye ya da
emniyet binası dış cephesi, boş sokak, okul binası, telefon tutan el; yüzü seçilen kişi yok),
canlandırma: `Screen(kind="chat")` (genel ifadeli mesajlaşma: kanal adı "Kanal", mesajlar "Kolay
para. Hemen başla." gibi; gerçek ilan metni, fiyat, kullanıcı adı yok); ölçek için `Counter` ya
da `DeviceGrid` (ör. operasyon yapılan il sayısı). İkonlar: users, users-round,
smartphone, message-circle, messages-square, gavel, scale, landmark, siren, shield, shield-check,
banknote, house, school, hand-heart, handshake, eye, phone, megaphone, ear, triangle-alert.
Kanca (dikey düzende üstte bütün bölüm boyunca duran 2-5 kelime): başlıkla aynı vaadi taşısın
("SOKAKLAR NASIL GÜVENE ALINIR"); silah, örgüt adı, yüz yok. Küçük resim gerekmez (Shorts).

## 1. Kurulum

```bash
bash setup.sh && bash belgesel/setup.sh
```

## 2. Konu seç

Güncel seri sürüyorsa konu onun sıradaki bölümüdür (bölüm 0); bu bölümün geri kalanı yedek siber
konular içindir. Kanalın önceki belgeselleri ve durumları (tekrar etme):

```bash
python3 pipeline/upload.py --belgeseller
```

Yedek siber adaylar (başlık `SİBER OTOPSİ Bölüm N: ...`; önce izleyicinin kendi hayatına
dokunanlar, korunma önerileri ona göre işe yarar):
- Fidye yazılımları: WannaCry (2017, pilotta kısaca işlendi; tam bölüm yapılabilir), NotPetya ve
  Maersk (2017), Colonial Pipeline (2021), Kaseya (2021)
- Veri sızıntıları ve hesap ele geçirme: Equifax (2017), Yahoo (2013-2014), 23andMe (2023),
  LinkedIn, Facebook 533 milyon kullanıcı verisi (2021)
- Sosyal mühendislik ve oltalama: Twitter ünlü hesaplar (2020), MGM Resorts (2023), SIM kart
  değiştirme dolandırıcılıkları
- Altyapı ve tedarik zinciri: Stuxnet (2010), SolarWinds (2020), Ukrayna elektrik şebekesi (2015),
  Mirai ve kameralar (2016)
- Banka soygunları: Bangladeş Merkez Bankası (2016)
Türkiye'den bir olay seçersen yalnızca resmi açıklaması ve yargı süreci net olanı seç; kişileri
suçlu ilan etme. Konuyu web aramasıyla ve YouTube'da (Türkçe) ne kadar ilgi gördüğüne bakarak seç.
Aynı türü (ör. iki fidye yazılımı) üst üste seçme.

## 3. Araştır ve doğrula

- Her tarih, rakam ve iddia için **en az 2 güvenilir kaynak**: resmi raporlar (ABD CISA, FBI,
  Europol, İngiltere NAO, mahkeme belgeleri, şirketin kendi açıklaması), ana akım haber (BBC,
  Reuters, AP, Wired), Britannica/Vikipedi ve oradaki kaynaklar. Çelişen rakamda temkinli ifade
  ("en az", "tahminen") ya da o rakamı hiç kullanma.
- Faile dair kesin hüküm verme: "ABD ve İngiltere hükümetleri saldırıyı Kuzey Kore ile
  ilişkilendirdi" gibi, kimin söylediğini belirterek yaz.
- Kaynakları proje klasöründe `kaynaklar.md` dosyasına (URL + hangi bilgi) yaz.

## 4. Güvenlik ve etik kuralları (zorunlu)

- **Saldırı tarifi YOK:** zararlı yazılımın nasıl yazıldığı/çalıştırıldığı, açık kodu, komut,
  araç adı ile kullanım adımı, sistemlere sızma yöntemi adım adım anlatılmaz. "Windows'taki eski bir
  açığı kullandı; yaması iki ay önce yayınlanmıştı" düzeyinde kal.
- Saldırganı övme, kahramanlaştırma; kurbanların kişisel verisini (sızan bilgiler, ekran
  görüntülerindeki adlar) gösterme.
- Gerçek kişi/olay için yapay zekâ görseli yok. Kod içinde çizilen ekran/belge canlandırmasıysa
  üstüne "CANLANDIRMA" yaz; yalnızca gerçekte yazmış metni alıntıla (ör. fidye ekranındaki cümle).
- Şirket logolarını büyük görsel olarak kullanma; adı yazıyla geç.
- Korunma önerileri genel ve güvenli olsun (güncelleme, yedek, iki aşamalı doğrulama, parola
  yöneticisi, şüpheli bağlantı/ek, SIM kilidi, resmi kanaldan teyit); ürün reklamı yapma.

## 5. Senaryo: `belgesel/projeler/SLUG/script.json`

```bash
mkdir -p belgesel/projeler && python3 belgesel/engine/new_project.py belgesel/projeler/SLUG
mkdir -p belgesel/projeler/SLUG/fonts && cp belgesel/fonts/*.ttf belgesel/projeler/SLUG/fonts/
```

Biçim `belgesel/ornek-wannacry/script.json` gibi: `takes` (bölümler) içinde `lines`; her satırda
`text` (ekranda/altyazıda), `spoken` (rakamlar yazıyla, yabancı adlar okunduğu gibi: "Vana Kray",
"Markıs Haçins"), `hero` (o satırda kameranın baktığı tek şey), `typed` (ekrana basılan kısa yazı).
**Anlatım heyecanlı olsun (kanal sahibinin isteği):** şimdiki zamanla anlat ("ekranlar kırmızıya
dönüyor"), kısa ve vurucu cümleler kur, bölüm geçişlerinde merak bırak ("Ve durmuyor:", "Fatura mı?",
"Ve ertesi gün…"), her bölümün sonunda bir sonrakine çeken bir soru ya da ters köşe koy. Satıra
`"tone"` ile duygu etiketi verilebilir: varsayılan `[excited]`; gerilim için `[tense]`, ağır anlar için
`[dramatic]` (etiket okunmaz, tonu belirler). Örnek: `belgesel/ornek-wannacry/script.json`.
Toplam **95-110 kelime, 10-13 satır** (dikey bölüm; anlatım 45-58 sn: pilotta 75 kelime 41 sn
sürdü). Her satır kısa, tek bilgi, tek kahraman: film telefonda küçük göründüğü için bir satırda
birden fazla şey gösterme. Akış (yedek SİBER OTOPSİ konusu için; YENİ NESİL SUÇ'ta bölüm 0'daki
akış geçerli):

| Süre | Bölüm |
|---|---|
| 0:00-0:05 | Soğuk açılış: en çarpıcı an, tek cümle ("Bir cuma sabahı 150 ülkede ekranlar kilitlendi.") |
| 0:05-0:20 | Ne oldu: tarih, ilk belirti, nasıl yayıldı (teknik tarif olmadan) |
| 0:20-0:35 | Sonuçlar: etkilenenler, 1-2 rakam, gerçek hayattaki karşılığı |
| 0:35-0:50 | **"Nasıl korunursun?"** 2 öneri, her biri tek satır ve tek kart |
| 0:50-0:55 | Kapanış: tek soru ("Sen hiç böyle bir mesaj aldın mı? Yaz."); "abone ol" yok |

Kontrol: `python3 belgesel/engine/make_beats.py --project belgesel/projeler/SLUG` (uyarıları düzelt).

## 6. Seslendirme

```bash
python3 belgesel/narrate_el.py --project belgesel/projeler/SLUG
python3 belgesel/engine/build_narration.py --project belgesel/projeler/SLUG
```

Brian (ElevenLabs, `config.json` → `belgesel_model`, tam model); okunuş sözlüğü uygulanır.
YENİ NESİL SUÇ serisinde ilk komuta `--tone "[dramatic]"` ekle (bölüm 0, "Ton"). Anlatım
(`audio/timing.json`'daki son satırın bitişi) 45 sn'nin altında ya da 58 sn'nin üstündeyse
senaryoyu uzat/kısalt ve yalnızca değişen satırları yeniden seslendir.

## 7. Görseller

- Arşiv fotoğrafları: `python3 belgesel/engine/fetch_commons.py search "..."` ve `get` (yalnızca
  serbest lisanslılar; atıf `credits.md`'ye yazılır). Liste `photos.json`'da. Kişi fotoğrafı yalnızca
  hikâyede adı geçen kamuya mal olmuş kişiler için.
- Yayılmayı ya da yerleri göstermek için harita: `map.json` + `python3 belgesel/engine/make_map.py`.
- Sonra: `python3 belgesel/engine/prep_assets.py --project belgesel/projeler/SLUG`.

## 8. Sahne ve kontrol

`scene.py`'yi `references/film.md`'ye göre yaz (örnek: `belgesel/ornek-wannacry/scene.py`).
Görünüm `night`, vurgu kırmızı (saldırı) ve sarı (rakam, öneri). Her satırda tek kahraman.

**Görsel zenginlik (kanal sahibinin isteği; düz yazı/kart videosu YAPMA).** Motorun parçalarına ek
olarak `belgesel/engine/extras.py` var (`from extras import Icon, Screen, DeviceGrid, Timeline, SIBER`):
- `Screen(x, y, w, t_in, kind, title, lines)`: monitörde hareketli CANLANDIRMA. `ransom` (fidye ekranı,
  geri sayım), `terminal` (satır satır kayıt; "[!]" ile başlayan satır kırmızı), `email` (oltalama
  e-postası: Kimden, Konu, gövde, bağlantı), `progress` (dosyalar şifreleniyor), `login` (giriş formu),
  `chat` (mesajlaşma: title kanal adı; ">" ile başlayan satır giden mesaj, diğerleri gelen).
  Ekranda yalnızca genel ifadeler yaz; komut, kod, gerçek kişi verisi yok.
- `DeviceGrid(x, y, cols, rows, cell, t_in, dur)`: bilgisayarlar sırayla kırmızıya döner (yayılma).
- `Icon(ad, x, y, size, t_in, ring=RENK, label="...")`: `belgesel/icons` içindeki 90 Lucide ikonu
  (lock, shield-check, hospital, server, skull, mail-x, smartphone, key-round, refresh-cw, wifi-off,
  fuel, landmark, banknote, credit-card, cloud, users, siren, ...).
- `Timeline(x, y, w, [(t, "TARİH", "olay"), ...], t_in)`, koyu harita: `GeoMap(doc.map(ad), K, look=SIBER)`.
Her bölümde en az: **3 gerçek fotoğraf/belge** (Commons; kişi, kurum, yer, olayın gerçek haritası
ya da belgesi; bulunamazsa sunucu, hastane, şehir gibi temsilî fotoğraf "TEMSİLÎ" etiketiyle),
**1 harita ya da sayaç** (ölçek), **1 ekran canlandırması** (konuya uygun tür) ve önleme bölümünde
**her adım için ikon + kısa kart**. Arka arkaya ikiden fazla satır yalnızca yazıdan oluşmasın;
fotoğrafı büyük ve kameraya yakın kullan, üstüne ikon/ekran bindir.

**Dikey düzen için (film 16:9 çizilir, telefonda 1080x608'lik bir şerit olarak görünür):** kamerayı
yakın tut, her satırda kahraman kadrajın en az yarısını kaplasın; ekrana basılan yazı (`typed`, kart,
sayaç) kare yüksekliğinin en az %8'i olsun (1080p'de ~90 px), yoksa telefonda okunmaz. Altyazıyı
araç filmin altına basar: karelerdeki pembe çizgi kuralı dikey bölümde geçerli değil (`--probe`
komutuna `--no-safe` ekleyip çizgiyi kapatabilirsin), ama önemli yazıyı yine de kadrajın ortasında tut.

```bash
python3 belgesel/engine/render.py --project belgesel/projeler/SLUG --probe T1,T2,... --size 1280x720
```

Her satırdan bir kare al, kareleri tek sayfada birleştirip **bak**: yazı okunuyor mu, kadrajdan
taşan var mı, koyu üstüne koyu yazı var mı, boş kare var mı. Düzeltmeden render alma.
Karelerdeki pembe kesikli çizginin altı **altyazı alanıdır** (alt %22; altyazılar sonra basılır):
kart, sayaç, ikon etiketi ya da ekran yazısı o çizginin altına düşmesin (bölüm 1'de önleme
kartlarının alt satırı altyazıyla çakıştı). Gerekirse kamerayı (`film.shot` y değeri) aşağı kaydır.

## 9. Ses, render ve dikey bölüm

```bash
cd belgesel/projeler/SLUG
python3 ../../engine/render.py --project . --cues
python3 ../../engine/build_sfx.py --project .
python3 ../../engine/mix_soundtrack.py --project . --music ../../../assets/sounds/music/gergin-1.mp3 --music-eq-dip 3 --music-db -4
python3 ../../engine/render.py --project . --size 1920x1080 --out out/film.mp4 --audio audio/mix.m4a
python3 ../../tanitim.py --project . --bolum --lines 1-SON --hook "2-5 KELİMELİK KANCA" \
    --series "YENİ NESİL SUÇ · BÖLÜM N" --end-text "BÖLÜM N+1 CUMA" \
    --end-sub "Seri her cuma kanalımızda" --out out/bolum.mp4
cd ../../..
```

- `--lines 1-SON`: `script.json`'daki ilk ve son satırın id'si (bütün bölüm). Altyazı basılmamış
  `out/film.mp4` kullanılır (`burn_captions.py` çalıştırma: altyazıyı `tanitim.py` filmin altına
  büyük basar). Araç süre 45-58 sn dışındaysa uyarır: o zaman senaryoyu düzelt (bölüm 6).
- Serinin son bölümünde `--end-text "SERİ BİTTİ"` ve `--end-sub "Bütün bölümler kanalımızda"`.
- Render 1 dakika için ~5-8 dk sürer; komutlara yeterli zaman aşımı ver.
- `out/bolum.mp4`'ten 4 kare al (1., 15., 35. sn ve son 2 sn) ve **bak**: kanca iki satırı aşmıyor
  mu, filmdeki yazı telefonda okunur mu, altyazı taşıyor mu, kapanış kartı doğru bölümü mü yazıyor.
- Müzik için `gergin-1` ya da `gergin-2` kullan (haftadan haftaya değiştir).

## 10. Yükle (gizli; cumartesi 12:00'de yayın ya da sahibin onayı)

`belgesel/projeler/SLUG/yukleme.json`:

```json
{
  "slug": "sokaklar-guvende",
  "video": "out/bolum.mp4",
  "yt_title": "Sokaklar Güvende: Bir yılda kaç örgüt çökertildi? | YENİ NESİL SUÇ 4",
  "description": "YENİ NESİL SUÇ Bölüm 4: Sokaklar Güvende. İkinci cümlede konu ve anahtar kelimeler.",
  "sources": ["https://...", "https://..."],
  "credits": ["Fotoğraf adı — yazar, lisans (bağlantı)"],
  "tags": ["yeni nesil suç", "..."],
  "seri": "suc",
  "publish_at": "2026-12-12T12:00:00"
}
```

Sahibin onayına bırakılacak bölümde `publish_at` yerine `"privacy": "private"` yaz (bölüm 0,
"Yayın kuralı"): video gizli kalır, tarih konmaz.

- `yt_title` en fazla 70 karakter; konu ilk 40 karakterde, seri adı ve numarası sonda; tık tuzağı yok.
- `chapters` ve `thumbnail` yazma (Shorts'ta görünmez).
- `publish_at`: bu haftanın cumartesisi 12:00 (İstanbul); "Yayın kuralı" aksini söylüyorsa yok.
- Video dikey ve 3 dakikadan kısa olduğu için YouTube onu Shorts olarak yayınlar. Açıklamaya
  `#belgesel` eklenir: günlük Shorts sayımına (10 video) girmez, `--belgeseller` listesinde görünür.
- `seri`: `"suc"` (YENİ NESİL SUÇ) ya da `"siber"` (SİBER OTOPSİ); açıklama dipnotu ve varsayılan
  etiketler `config.json` → `belgesel_seriler`'den gelir (suç serisinde destek hatları ve sorumluluk notu).

```bash
python3 pipeline/upload.py --belgesel belgesel/projeler/SLUG/yukleme.json
```

### 10b. Dikey tanıtım Shorts'u (fragman; artık üretilmiyor)

**10 Aralık'tan beri ayrı tanıtım YOK:** bölümün kendisi dikey Shorts. Geçmiş: Bölüm 3 4 dakikalık
yatay belgesel olarak çıktı, 30-50 sn'lik tanıtımı 868 izlenme aldı, belgesel 5 günde 14'te kaldı;
3 Aralık karar kuralı (7 günde 100 izlenme altı → dikey bölüm) işledi ve kanal sahibi dikeye geçişi
onayladı. İzlenme analizi dikey bölümleri kanalın Shorts medyanıyla (~950-1.050) ve bu tanıtımla
karşılaştırır. Aşağıdaki komutlar yalnızca ileride ayrı bir yatay belgesel yapılırsa kullanılır.

```bash
cd belgesel/projeler/SLUG
python3 ../../tanitim.py --project . --lines A-B --hook "2-5 KELİMELİK KANCA" --series "YENİ NESİL SUÇ · BÖLÜM N"
cd ../../..
```

- `--lines A-B`: `script.json` satır id'leri; genelde soğuk açılış ve onu izleyen, merak bırakan
  satır(lar). Toplam 30-50 sn, bir soru ya da ters köşeyle bitsin. Önleme ve kapanış satırlarından
  alma (onlar belgeselde kalsın). Araç `out/film.mp4` (altyazısız) ve `audio/mix.m4a` kullanır,
  kendi büyük altyazısını basar, sona 3 sn "TAMAMI KANALDA" kartı ekler.
- `out/tanitim.mp4`'ten 3 kare al (ör. 2., 15. sn ve son 2 sn) ve bak: kanca okunuyor mu, altyazı
  taşıyor mu.
- `belgesel/projeler/SLUG/tanitim.json`:

```json
{
  "slug": "SLUG",
  "video": "out/tanitim.mp4",
  "yt_title": "Çocukları tetikçi yapan 'kolay para' tuzağı",
  "description": "1-2 cümle: belgeselin vaadi.",
  "belgesel_url": "https://youtube.com/watch?v=BELGESEL_ID",
  "credits": ["belgeseldeki atıfların aynısı"],
  "tags": ["..."],
  "seri": "suc",
  "publish_at": "belgeselle aynı (ya da belgesel tarihsiz gizliyse \"privacy\": \"private\")"
}
```

```bash
python3 pipeline/upload.py --tanitim belgesel/projeler/SLUG/tanitim.json
```

Başlık belgeselinkinden farklı olsun ("Bölüm N" yazma), en fazla 70 karakter. Açıklamaya `#fragman`
eklenir; tanıtım o günün Shorts sayımına girer (viral hakkından düşer). YouTube API "ilgili video"
bağlantısını kuramıyor: raporda kanal sahibine "Studio'da tanıtımın **İlgili video** alanına
belgeseli seç" diye hatırlat.

## 11. Rapor

Commit ve push YAPMA. Son mesajda: konu (seri ve bölüm no), dikey bölümün bağlantısı (gizli; yayın
zamanı ya da "sahibin onayını bekliyor"), süre, kanca, kullanılan kaynaklar, yayın yasağı kontrolünün
sonucu, ElevenLabs kredisi, atlanan/sorunlu adımlar.
