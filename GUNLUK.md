# Çalışma talimatı

Bu dosya, otomatik açılan oturumun izleyeceği adımlardır. Görev **İstanbul saatiyle günde 10 kez**
(09, 10, 12, 13, 15, 16, 18, 19, 21 ve 22'de) çalışır ve her çalışmada **1 video** (görev metni
başka bir sayı söylüyorsa o kadar) üretip yükler. Günde 10'dan fazla yükleme yapılmaz: kanal
verisinde günün 10. videosundan sonrakiler neredeyse hiç izlenmedi.
Günlük karışım (kanal sahibinin isteği, 27 Kasım'dan beri): **7 haber + 3 viral** (`config.json` →
`daily_mix`; 20-27 Kasım'da viral medyanı haberin yarısıydı: 458'e 918). Haftalık belgesel
10 Aralık'tan beri kendisi 1 dakikalık dikey bir bölüm (`#belgesel`, BELGESEL.md); ayrı tanıtımı
yok ve günlük 10 videoya sayılmaz.
- **Haber:** Türkiye'de şu an en çok konuşulan ve kanalda henüz işlenmemiş konu, kanalda en çok
  izlenen haber türlerine öncelik vererek.
- **Viral:** ilgi çekici, bilgilendirici kısa video ("Dünyanın en...", "Neden...?", şaşırtıcı
  hayvan, ülke ve rekor bilgileri, o an patlayan viral gündem); en çok etkileşim alan konu
  türlerinden, her çalışmada YENİDEN araştırılarak seçilir.
Bu çalışmanın türünü 2. adım söyler; ona uy.
Tarih olarak İstanbul saatine göre bugünü kullan (`TZ=Europe/Istanbul date +%F`).
Senaryo dosyasının adı: `scripts/TARIH-SSDD.json` (ör. `scripts/2026-11-14-1407.json`).
Dosyanın içindeki `"date"` alanı yine yalnızca tarihtir (`"2026-11-14"`).

## 1. Kurulum

```bash
bash setup.sh
```

## 2. Bugünkü durum ve bu çalışmanın türü

```bash
python3 pipeline/upload.py --today
python3 pipeline/upload.py --recent
```

`--today` bugün yüklenen video sayısını türlere göre verir ve **bu çalışmanın türünü** söyler
(`Sıradaki video türü: haber` ya da `viral`). Bu türde 1 video üret. `Sıradaki video türü: yok`
yazıyorsa ya da bugün 10 video yüklendiyse **dur**: video üretme ve yükleme, raporda "bugünkü
videolar tamam" de ve bitir (`upload.py` de 10 videoda yüklemeyi kendisi atlar). Tür, videonun
açıklamasındaki `#viral` etiketinden sayılır; senaryoda `"type": "viral"` olan video bu etiketle
yüklenir.

`--today` ayrıca **açılış A/B testinin bu videodaki varyantını** söyler (`Açılış (A/B testi): A` ya da
`B`; 3 Aralık'tan beri). Senaryodaki video nesnesine `"acilis": "A"` (ya da `"B"`) yaz ve ilk sahneyi
5. adımdaki o varyanta göre kur; yükleme videoyu `acilis-a`/`acilis-b` etiketiyle yükler, pazartesi
analizi ikisini karşılaştırır. Neden: 27 Kasım'da haber açılışları merak sorusuna çevrildikten sonra
haberde kaydırmadan kalanlar %43'ten %27'ye düştü (viralde değişmedi); test hangisinin doğru olduğunu
ölçüyor.

`--today` **kapanış A/B testinin varyantını** da söyler (`Kapanış (A/B testi): var` ya da `yok`).
`var` ise video nesnesine `"kapanis": true`, `yok` ise `"kapanis": false` yaz. `false` olan videoya
"abone ol" kapanışı eklenmez; video son sahneyle (soru) biter ve başa sarıp tekrar oynar. Neden:
izlenme oranı eğrisinde izleyicinin çoğu son 3 saniyede (kapanışta) çıkıyor ve 186 videodan toplam
82 abone geldi.

`--recent` kanalın son ~50 videosudur (yaklaşık son 3 gün). Son 48 saatte işlenmiş bir konuyu
(aynı olay ya da aynı kişi/kurumun aynı haberi; viralde aynı hayvan, ülke ya da bilgi) yalnızca
önemli YENİ bir gelişme varsa ve yeni gelişmeyi anlatarak tekrar seç.

## 3. Adayları topla (araştırma her çalışmada yapılır)

**Önce kanalın kendi verisine bak (her çalışmada, haber ve viral):**

```bash
mkdir -p out && python3 pipeline/ogren.py > /dev/null && cat out/ogrenim.md
```

Kanal sahibinin isteği: amaç yalnızca üretmek değil, **izletmek**. `out/ogrenim.md` son 21 günde
hangi haber ve viral türlerinin, hangi başlık kalıplarının ve hangi sürenin daha çok izlendiğini
kanalın kendi rakamlarıyla verir. **"Kaydırmayan" sütunu en önemli ölçüdür:** akışta videoyu
görenlerin ne kadarının ilk saniyelerde kaydırmadan kaldığı. 3 Aralık'ta kanalın medyanı %33'tü ve
hiçbir video 3.000 izlenmeyi geçmemişti: YouTube her Short'u önce küçük bir kitleye gösteriyor,
kaydırma çoksa dağıtımı kesiyor. En az kaydırılan çeyrek medyan 1.092, en çok kaydırılan 351 izlendi. Konu türünü, başlığı ve süreyi
bu rapora göre seç; aşağıdaki sabit listeler yalnızca rapor alınamazsa yedektir.

Haber çalışması:

```bash
mkdir -p out && python3 pipeline/trends.py --days 3 > out/gundem.md
```

`out/gundem.md` dosyasını oku. Bu yalnızca aday listesidir; "en çok konuşulan" kararını verirken
birden çok kaynakta/manşette tekrar eden ve arama hacmi yüksek konulara öncelik ver. Gerekirse web
aramasıyla listeyi genişlet.

Viral çalışma:

```bash
mkdir -p out && python3 pipeline/viral.py > out/viral.md && python3 pipeline/trends.py --days 3 > out/gundem.md
```

`out/viral.md`: YouTube Türkiye trendleri ve o saatin iki konu aramasında son 14 günün en çok
izlenen ve en çok etkileşim alan Türkçe kısa videoları (günlük izlenme, (beğeni+yorum)/izlenme,
yorum sayısı), en altta kanalın son 3 günde yüklediği başlıklar. Bu liste yalnızca **konu ve
format fikri** içindir: oradaki videoların görüntüsü, sesi ya da metni ASLA kullanılmaz. Hangi
konuların ve başlık kalıplarının etkileşim aldığına bak, `out/gundem.md`'deki viral gündemi de
değerlendir, sonra web aramasıyla konuyu derinleştir ve doğrula. `viral.py` YouTube kotasından
~200 birim harcar; aynı çalışmada tekrar tekrar çalıştırma.

## 4. Konu seç (bu çalışmada 1 konu)

### 4A. Haber çalışması

- Son 24-48 saatin en çok konuşulan, kanalda henüz işlenmemiş konusunu seç; son dakika gelişmeler önceliklidir.
- **Patlayan konuya aynı gün devam et (7 Aralık):** 4A'daki `stats.py` çıktısında son 48 saatte
  yüklenmiş ve kanal medyanının 5 katını geçmiş (`5.0x` ve üstü; 24 saati dolmayanlar en alttaki
  listede) bir video varsa, bu çalışma önce o konunun YENİ bir gelişmesine bak: resmi karar
  açıklandı, başka il ya da ilçe, yeni rakam, ertesi günün durumu. Örnek: tatil videosu 25.095
  izlenme aldı; ertesi sabahki "Vali Gül açıkladı" güncellemesi 16 saatte 1.715 (medyanın ~2 katı).
  Aynı bilgiyi tekrar eden video yapma; yeni gelişme yoksa normal seçime dön. Aynı konudan günde en
  fazla 3 devam videosu.
- **Kar ve fırtına günlerinde "okullar tatil mi?" en büyük fırsat (7 Aralık verisi):** "İstanbul'da 7
  Aralık pazartesi okullar tatil mi? Kar alarmı" 24 saatte 24.588 izlenme ve 102 yorum aldı; kanalın
  önceki en iyi videosu 2.650'ydi ve hiçbir video 3.000'i geçmemişti. Milyonlarca veli ve öğrenci
  bu soruyu akşamdan ve sabah erkenden arıyor. Meteoroloji'nin kar, fırtına ya da sel uyarısı
  olduğu günlerde:
  - **Akşam çalışmaları (18-22):** "<İl>'de yarın (<gün, tarih>) okullar tatil mi?" Uyarı olan büyük
    illerin (İstanbul, Ankara, İzmir, Bursa, Kocaeli, Konya, Kayseri, Erzurum...) her biri ayrı bir
    arama kitlesidir: farklı iller için ayrı video olabilir, aynı il ve gün için yalnızca bir video.
    Bir günde bu konudan en fazla 4 video; arka arkaya 3'ten fazla değil.
  - **Karar açıklanınca** (valilikler genelde akşam ya da sabah 06-07 arasında açıklar): "<İl>'de
    okullar tatil edildi" ya da "tatil yok" güncellemesi. Bu yeni gelişmedir, 48 saat kuralına
    takılmaz.
  - **Yalnızca resmi kaynak:** valilik, il milli eğitim müdürlüğü ya da MEB açıklaması ve
    Meteoroloji uyarısı (saatleri ve bölgeleriyle). Karar yoksa "valilik henüz karar açıklamadı" de,
    kararın genelde ne zaman ve nereden duyurulduğunu söyle; tahmin etme, "tatil olacak" deme. Yanlış
    tatil haberi veliyi ve kanalı zor durumda bırakır.
  - `yt_title` aranan sorunun kendisi, il ve tarih başta: "Ankara'da 8 Aralık salı okullar tatil
    mi?" Açılış ve kapanış A/B kuralları yine geçerli.
- Çeşitlilik: kanalın son 5 videosunda aynı kategoriden (GÜNDEM, EKONOMİ, SPOR, SİYASET, DÜNYA,
  TEKNOLOJİ, MAGAZİN, SAĞLIK, EĞİTİM, YAŞAM, BİLİM, KÜLTÜR) 3'ten fazla olmasın; denk gelirse
  bir sonraki en güçlü konuya geç.
- **En çok izlenen konu türlerinden üret** (kanal sahibinin isteği). **Esas olan `out/ogrenim.md`'deki
  güncel "Haber türleri" sıralamasıdır:** üst yarıdaki türlerden güçlü aday varsa onu seç; tablonun en
  altındaki 3 türden günde en fazla 1 video, o da yalnızca çok büyük bir son dakika gelişmesiyse.
  İki aday denkse etkileşimi (beğeni/1k, yorum/1k) yüksek türü seç. Ek olarak bak:

  ```bash
  python3 pipeline/stats.py --top 5
  ```

  Her video, kanal medyanının kaç katı izlendiğiyle sıralanır (yalnızca 24 saati dolanlar).
  Listenin dibindeki çok düşük videoları (onlarca izlenme) konu zayıflığı sayma: bunlar 11 Kasım'da
  aynı anda toplu yüklenenler ve eski düzende günün 11.+ yüklemeleri; YouTube onları dağıtmadı.
  3 Aralık verisine göre (152 haber videosu; medyan izlenme ve kaydırmayan oranı) güçlü adaylar
  arasında bu sırayla öncelik ver:
  1. **Spor:** büyük kulüplerin maç sonuçları, milli takım, yıldız Türk sporcular (medyan 1.010,
     kaydırmayan %47; Lukaku %60, Alperen Şengün %58: kanalın en az kaydırılan videoları).
     Büyük maç günü (Galatasaray, Fenerbahçe, Beşiktaş, Trabzonspor'un Avrupa maçları, Milli Takım,
     derbiler) sabah çalışmalarında "X–Y maçı ne zaman, saat kaçta, hangi kanalda?" videosu iyi
     bir aday: "Galatasaray–Aston Villa maçı ne zaman, hangi kanalda?" kanalın en yüksek izlenme
     oranını aldı (%139, akıştan 914 + aramadan 276).
  2. **Büyük siyasi gelişmeler ve davalar, tanınan isimlerle** (990, %44; en çok beğeni ve yorum:
     Özgür Özel 1.884 izlenme).
  3. **Emekli, maaş, asgari ücret** (1.360, %45; "Erdoğan emekli aylığı için tarih verdi" 2.650).
     Yalnızca kesinleşmiş karar ve rakam: açıklanan zam oranı, ödeme tarihi, resmi açıklama.
     Banka promosyon listeleri ve "ilk toplantı yapıldı, karar ne zaman?" gibi bekleme haberleri
     seçme: 7 Aralık'ta "Emekli promosyonu Aralık 2026" 113, "Asgari ücret 2027: İlk toplantı" 174
     izlendi.
  4. **Sınav ve atama, yalnızca geniş kitleli olanlar:** KPSS, YKS, LGS, ALES sonuç ve tarihleri,
     binlerce kişilik atamalar (ör. 40 bin öğretmen ataması). Bunlar daha çok aramadan izleniyor
     (kaydırmayan %28), bu yüzden başlıkta sınavın adı ve "sonuç", "tarih", "atama" açıkça geçsin.
     Okul takvimi, tek kurumun küçük personel alımı, yönetmelik ayrıntısı gibi dar haberleri seçme.
  5. **Savunma sanayii** (930; beğeni ve yorumu en yüksek tür: KIZILELMA).
  Orta: kaza ve afet (868), hava uyarıları (841), teknoloji ve bilim (505); hepsinde kaydırma
  çok (%24-36), yalnızca büyük ve geniş kitleyi ilgilendiren gelişmeyse seç.
  **Seçme:** akaryakıt fiyatı, kampanya, indirim günleri (Efsane Cuma vb.), otopark, harç, tapu
  ve benzeri dar ya da sık tekrarlanan düzenlemeler (cebini ilgilendiren kurallar: medyan 441,
  kaydırmayan %25, iki haftadır en zayıf tür). İstisna: çok geniş kitleyi doğrudan ve ilk kez
  etkileyen büyük bir karar (ör. tüm kredi kartı borçlularına yapılandırma, köprü/tünel cezası
  1.476).
  Geri planda kalsın: dış politika (436, %27) ve piyasa, altın, büyüme verisi (321, %28); yalnızca
  Türkiye'yi doğrudan ilgilendiren çok büyük bir gelişmeyse.
  **Siyaset ve yargı haberleri günde en fazla 3:** `--recent` listesinde bugün bu türden 3 video
  varsa başka türden aday seç. Yine de önemli bir son dakika gelişmesini sırf türü yüzünden atlama;
  doğrulama, yayın yasağı ve tarafsızlık kuralları her zaman önce gelir; çeşitlilik kuralını koru.
- **Uygun yeni konu yoksa video ÜRETME ve YÜKLEME** (dolgu, zayıf ya da tekrar içerik kanalı
  bastırır); raporda "bu saat yeni konu yok" de ve bitir.
- Her konu için web aramasıyla **en az 2 bağımsız, güvenilir kaynaktan** doğrula. Kaynaklar
  çelişiyorsa temkinli yaz ("en az", "ilk belirlemelere göre") ya da o ayrıntıyı hiç yazma.
- Videolar kontrolsüz olarak herkese açık yayınlanıyor; bu yüzden şunlardan **kaçın**:
  doğrulanamayan iddialar; kişilere kesinleşmemiş suç isnadı (resmi açıklama/yargı kararı
  varsa kaynağını belirterek ve "iddia" diliyle aktar); mağdurların ve çocukların kimlikleri;
  ölüm/şiddet olaylarında grafik ayrıntı; sağlık ve yatırım tavsiyesi; bahis/kumar; nefret söylemi.
- **Yayın yasağı kontrolü (zorunlu):** kaza, patlama, saldırı, cinayet, soruşturma gibi olay
  haberlerinde web aramasıyla ("<olay> yayın yasağı") mahkeme/RTÜK yayın yasağı olup olmadığına bak.
  Yasak varsa ya da emin olamıyorsan o konuyu **seçme** (yasaklar sosyal medyayı da kapsar).
- Siyasi konularda tarafsız, yorumsuz dil kullan.
- Metni kendi cümlelerinle yaz; haber sitelerinden cümle kopyalama.

### 4B. Viral çalışma

Amaç: izleyiciyi ilk saniyede durduran, sonuna kadar izleten ve yorum yazdıran **ilgi çekici,
bilgilendirici** bir video. Konuyu `out/viral.md` ile o an etkileşim alan konulardan seç.
Günde yalnızca 3 viral var: **yalnızca aşağıdaki 1-3 türlerinden** seç. Öncelik sırası, kendi
kanalımızın viral verisine göre (10 Aralık, son 21 gün, medyan izlenme ve ilk saniyede kaydırmayan
oranı: gündem bağlantılı 990 ve %46 (n=12), rekorlar 985 ve %35 (n=23), hayvanlar 650 (n=13),
ülkeler 502 (n=6), doğru sanılan yanlışlar 420 (n=5), uzay 232 (n=4)):
1. **Gündemle bağlantılı viral (günde 1-2 viral bu türden):** "Marvel's Iron Man oyunu: 4 yıl
   sonra ilk resmi fragman" 1.352, "Spider-Verse 3 ilk fragman: Vizyon 18 Haziran 2027" 1.042,
   "Star Wars: Starfighter fragmanı 14 milyon izlendi" 1.027. `out/viral.md` trendlerinde ya da
   `out/gundem.md`'de Türkiye'de konuşulan bir konu (oyun, film, dizi, spor, teknoloji, ünlü bir
   eşyanın açık artırması) varsa önce bunu seç; yalnızca ana akım medyada da haber olduysa ve
   bilgilendirici bir açıyla. Akıştaki izleyiciyi en az kaydıran tür bu.
2. **"Dünyanın en..." rekorlar ve uç örnekler, başlıkta rakamla:** "Sultan Kösen: Dünyanın yaşayan
   en uzun insanı 2,51 metre" 1.263, "Kola kuyusu: Dünyanın en derin deliği 12 kilometre" 1.119.
3. **Hayvanlar ve canlılar, yalnızca tek canlı ve tek çarpıcı rakamla:** "Bombardıman böceği:
   Düşmana 100 derece kaynar sprey sıkıyor" 999, "Grönland köpekbalığı: Yaklaşık 400 yıl yaşayan
   canlı" 963. Çarpıcı rakamı olmayan az bilinen canlıları seçme (orman kurbağası 134).
Geri planda kalsın (yalnızca çok güçlü bir aday varsa ve o gün 1-3'ten aday yoksa): doğru sanılan
yanlışlar (medyan 420), ülkeler ve coğrafya (502; seçersen Türk izleyiciye bağla ve `map` sahnesi
kullan), uzay ve gezegenler (232), nesnelerle ilgili "Neden?" soruları (430), hava/iklim
rekorları (en yağmurlu yer 90).

Kurallar:
- Her çalışmada yeniden araştır: `out/viral.md`'deki güncel listeye ve web aramasına bak; aynı
  türü üst üste seçme. Kanalın son ~30 gününe bak ve aynı bilgiyi/konuyu tekrar işleme:
  `python3 pipeline/upload.py --recent 300 | grep viral` (viral videolar `[viral]` ile işaretli).
- **Doğrulama daha sıkı:** internetteki "ilginç bilgi"lerin çoğu efsane ya da abartı. Her iddiayı
  en az 2 güvenilir kaynakta doğrula (ansiklopedi ve kaynakları, bilimsel/müze/üniversite
  sayfaları, National Geographic, BBC, resmi kurum siteleri, ana akım haber). Doğrulanamayan ya da
  efsane çıkan bilgiyi yazma (istersen videoyu "doğru sanılan yanlış" olarak kur).
- Başkasının videosu, görüntüsü, sesi ya da metni KULLANILMAZ; konuyu kendi şablonumuzla (kart,
  harita, serbest lisanslı fotoğraf, rakam) anlat. Gerçek kişi/olay için yapay zekâ görseli yok.
- Kaçın: din ve siyaset kışkırtması, komplo teorileri, sağlık tavsiyesi, şiddetin grafik
  ayrıntısı, çocuklar ve mağdurlar, korku/şok uğruna gerçeği zorlamak. 4A'daki doğrulama,
  kaçınma ve yayın yasağı kuralları burada da geçerli.
- Fotoğraf bulunabilecek konuları seç (hayvan, yer, nesne Wikimedia'da bol); görselsiz anlatılamayan
  konuyu seçme.

## 5. Senaryoyu yaz: `scripts/TARIH-SSDD.json`

Örnek için `scripts/` klasöründeki önceki dosyalara bak. Kurallar:

Oturumda `social-media-skills:hook-writer` ve `social-media-skills:youtube-shorts` skill'leri
varsa açılış ve başlık için onlardan da yararlan; yoksa aşağıdaki kurallar yeterli.

- `slug`: küçük harf, ASCII, tireli. `category`: yukarıdaki listeden.
- **Viral videoda** (örnek: `tests/ornek-viral.json`) video nesnesine `"type": "viral"` ekle (haberde yazma; yükleme açıklamaya
  `#viral` koyar, günlük sayım buna bakar). `category`: DOĞA (hayvan, doğa), SEYAHAT (ülke, şehir,
  vize), İLGİNÇ (genel merak, rekor), VİRAL (sosyal medya gündemi); uygunsa BİLİM, TEKNOLOJİ, SPOR,
  DÜNYA. Ekranda marka yerine "İLGİNÇ" yazar, müzik kategoriye göre seçilir.
  - `title` kalıpları: "Dünyanın en ..." ve rakam ("Tuzlu su timsahı: Dünyanın en güçlü ısırığı 1,7
    ton"), ters köşe ("Hamamböceğini zombiye çeviren böcek"). Soru başlık viralde daha az izlendi
    (3 Aralık: 461'e 621); "neden ...?" ve "biliyor muydun?" kalıplarını kullanma. Vaat videoda
    mutlaka verilir.
  - İlk sahne ters köşeyi tek cümlede söyler (en fazla 12 kelime); sonraki her sahne rakamlı,
    somut, şaşırtıcı bir bilgi verir; en etkileyici bilgi sona yakın gelir.
  - Son sahne yorum yazdırır: 20-24 Kasım'da hiçbir viral video yorum almadı, genel sorular işe
    yaramıyor. Kolay ve somut bir cevap iste, "yaz" diye bitir (en fazla 8 kelime): tahmin
    ("Sence kaç yaşında? Tahminini yaz."), iki seçenek ("Kara mı, deniz mi? Yaz."), "Bunu
    biliyor muydun? Evet ya da hayır yaz." Aynı kalıbı üst üste kullanma.
  - `hashtags`: ilk ikisi konu, sonuncusu `ilginçbilgiler`. `description`'ın ilk cümlesinde
    anahtar kelimeler; `sources`: doğruladığın 2 güvenilir kaynak.
- Shorts kuralı: izleyici ilk 1-3 saniyede kaydırıp geçerse video yayılmaz. Her şey bunun için:
  - `title` (ilk karede tam ve büyük duran yazı, ses kapalı da okunur; 3 Aralık'tan beri ilk karede
    hazır gelir, kelime kelime yazılmaz): en fazla 50 karakter. Konuyu ve en çarpıcı bilgiyi düz ve
    net söylesin: kim/ne + ne oldu + rakam ("Alperen Şengün 43 sayıyla Rockets tarihine geçti").
    Soru ya da "ne zaman, nasıl" kalıbı zorunlu DEĞİL: 3 Aralık verisinde soru başlıklar daha az
    izlendi (haber 908'e 934, viral 461'e 621). Soruyu yalnızca izleyicinin gerçekten aradığı bir
    cevapsa kullan ("KPSS sonuçları açıklandı: Nasıl bakılır?").
  - **Aranan haberlerde** (sınav sonucu ve tarihi, atama kurası, maç saati ve kanalı, ödeme ve
    başvuru tarihi, borç yapılandırması) `yt_title` insanların YouTube'da yazacağı aramanın kendisi
    olsun, anahtar kelimeler başta: "KPSS Ortaöğretim sonuçları açıklandı: Nasıl bakılır?"
    izlenmelerinin %94'ünü aramadan aldı (2.097), "Sağlık Bakanlığı atama kurası çekildi: Sonuç
    nerede?" %60'ını. Bu videolar akışta az kaydırılmasa da aramadan günlerce izlenir.
  - İlk sahne (`heading` yok): TEK cümle, en fazla 12 kelime, ilk kelimesi konunun kendisi.
    **Açılış A/B testi (2. adımdaki varyant):**
    - **A (bilgi):** ilk cümle en çarpıcı bilgiyi doğrudan söyler; rakam ya da isim ilk 5 kelimede.
      "Emekliye ocakta yüzde on sekiz zam geliyor." / "Bu ahtapotun üç kalbi var."
    - **B (merak):** ilk cümle cevabı videoda verilen bir soru ya da açık döngü kurar.
      "Emekli ocakta ne kadar alacak? Rakam belli oldu." / "Bu ülkenin ordusu yok. Peki kim koruyor?"
    Her iki varyantta: başlığı kelimesi kelimesine tekrar etme (başlık zaten ilk karede ekranda),
    "Bakın", "Dikkat", "Son dakika" gibi dolgu girişler yok.
  - **İzlenme oranı eğrisi (YouTube Analytics, 27 Kasım; son 25 haber ve 10 viral):** izleyicinin
    tamamı ilk 4 saniyede kalıyor (açılış çalışıyor), ama açılış cümlesi bitip 2. sahneye geçilince
    kaçış başlıyor: 6. sn %86, 13. sn %65, 22. sn %49, son %11. Ortalama izlenme yüzdesi %48 ve
    %50'nin üstündeki videolar iki kat fazla izleniyor (1.046'ya 398). Bu yüzden:
    - Açılış cümlesi başlığı TEKRAR ETMEZ ve konuyu kapatmaz (varyant A'da da bir bilgi verir ama
      asıl detay sonraki sahnelerde gelir). Kötü: "Avrupa'nın ortasında ordusu olmayan bir ülke var: Lihtenştayn."
      (başlıkla aynı; izleyici 5. sn'de her şeyi öğrenip gitti). İyi: "Bu ülkenin ordusu yok, ama
      kişi başı geliri Türkiye'nin on katı. Nasıl mı?"
    - 2. sahne ilk saniyesinde YENİ ve somut bir bilgi verir (rakam, isim, tarih); arka plan ve
      tanım sonra gelir.
    - Haberde izleyiciyi en çok ilgilendiren bilgi (kimleri kapsıyor, ne zaman, ne kadar) son
      sahneye kadar saklanmaz ama açılışta da tamamen verilmez: açılış "ne oldu"yu, 2. sahne
      "seni nasıl etkiliyor"u söyler.
    - Viralde en çarpıcı bilgiyi açılışta ima et, son bilgi sahnesinde ver.
    Selamlama yok ("Merhaba", "Bugün sizlere..."), kanal adı yok, boş giriş yok.
  - Vaat edilen bilgi videoda mutlaka verilir (tık tuzağı yok; yanıltıcı açılış izlenmeyi düşürür).
- **İzletme kuralları (kanal verisi, 27 Kasım; `out/ogrenim.md` farklı söylüyorsa onu uygula):**
  - Kısa kazanır (3 Aralık, 186 Short): haber 35-45 sn medyan ~960 ve kaydırmayan %37-38, 45 sn üstü
    ~880 ve %30-32; viral 35-40 sn 715, 40-45 sn 370. Ses ~1,8 kelime/sn okuyor.
  - Başlıkta soru ya da hizmet kalıbı zorunlu değil (3 Aralık: soru başlıklar daha az izlendi); düz
    ve net başlık yeterli.
  - Viralde başlıkta rakam şart gibi: rakamlı 597, rakamsız 388.
  - İlk cümle 2. adımdaki A/B varyantına göre kurulur (yukarıda); arka plan sonra.
  - Viral videolar hiç yorum almıyor, haberler alıyor: viral kapanış sorusu tahmin ya da kişisel
    deneyim istesin ("Sence kaç yıl? Yaz.").
- `scenes`: 4-5 sahne; `text`'lerin toplamı **haberde en fazla 66, viralde en fazla 58 kelime**
  (kapanış hariç; yaklaşık 35-38 sn video). `build.py` sınırı aşan senaryoda seslendirmeye geçmeden
  `[dur] Senaryo uzun` diye durur: dolgu ya da tekrar cümlesini sil (açılışa ve en çarpıcı bilgiye
  dokunma) ve aynı komutu tekrar çalıştır. Kısa video hem daha çok izleniyor hem izlenme yüzdesi
  yükseliyor.
  - Diğer sahnelerde `heading` (en fazla 20 karakter) ve 1-2 kısa cümlelik `text`.
  - Her sahne YENİ bir bilgi verir; dolgu ve tekrar cümlesi yok. Videolar arasında aynı kalıp
    cümleleri tekrarlama ("Peki ne oldu?", "Detaylar şöyle" gibi her videoda aynı açılış/geçiş):
    YouTube birbirinin aynısı şablon içeriği bastırıyor.
  - `stat` isteğe bağlı büyük rakam kartı: `value` en fazla 10 karakter, `label` kısa.
    Sayıyla başlayan değerler (`17+`, `%42`, `7,7 milyon`, `$79,99`) ekranda sayarak açılır.
  - Son sahne: konuyla ilgili TEK kısa soru, en fazla 8 kelime (ekranda "Yorumunu bekliyorum"
    kartı çıkar). Kanal logolu "abone ol" kapanışı (2-3 sn) `"kapanis": false` olmayan videoların
    sonuna OTOMATİK eklenir (`config.json` > `outro_text`); senaryoya ayrıca "abone ol / takipte kal"
    cümlesi yazma.
- `yt_title`: **en fazla 60 karakter**; konu (kişi/kurum/olay adı ve ne olduğu) **ilk 40
  karakterde**. Mobilde yalnızca ilk ~40 karakter görünür, masaüstü aramada 60'tan sonrası kesilir.
  `#shorts` YAZMA: açıklamada zaten var, başlıkta yer kaplar (yazılırsa yükleme betiği siler).
  Anahtar kelimeler açık yazılsın. Örnek: "Alperen Şengün 43 sayıyla Rockets tarihine geçti" (48).
  Üretim çıktısında yt_title için `[uyarı]` çıkarsa yalnızca senaryodaki `yt_title`'ı kısalt;
  video yeniden üretilmez.
- `description`: 1-2 cümle; ilk cümle konunun anahtar kelimelerini içersin. `sources`: 2 kaynak URL'si.
- `tags`: 4-6 etiket. `hashtags`: konuya özel 2-3 hashtag (ör. `["#BDDK", "#ekonomi"]`);
  açıklamada en üstte görünür. Genel `#shorts #gündem #haber` otomatik eklenir.
- **Görseller (v2 şablonu)** — her sahneye konuya uygun EN AZ BİR görsel alanı ekle, sahneler
  arasında çeşitlilik olsun (her videoda en az bir `map` ya da `chart` ya da `points`):
  - `icon`: her sahnede (giriş dahil) konuya uygun bir Lucide ikon adı, ör. `landmark` (kurum/banka),
    `trending-up`, `trophy`, `cloud-lightning`, `plane`, `gavel`, `factory`, `shirt`, `cpu`,
    `gamepad-2`, `users`, `briefcase`, `heart-pulse`, `map-pin`, `chart-column`, `flame`, `zap`.
    Listeyi görmek için: `cd video && node -e "console.log(Object.keys(require('lucide-react').icons).join(' '))"`
    (PascalCase adı tireli yaz: `CloudLightning` → `cloud-lightning`).
  - `map`: olayın geçtiği yer `{"place": "İzmir", "lat": 38.42, "lon": 27.14, "label": "9 Kasım · Aliağa"}`.
    Türkiye içindeki yerler Türkiye haritasında, yurt dışı yerler dönen dünya küresinde gösterilir.
    Harita sahnesi 3D'dir ve tam ekran açılır: Türkiye içinde kamera şehre iner ve il yükselir;
    yurt dışında küre Türkiye'den hedefe döner. `place` ekranın ortasında büyük yazılır: en fazla
    16 karakter. `label` en fazla 24 karakter. Koordinatları doğrula; emin değilsen `map` kullanma.
  - `chart`: karşılaştırmalı rakamlar `{"unit": "%", "items": [{"label": "Eylül", "value": 33.3}, ...]}`
    (en fazla 5 madde, en önemlisi sonda). Yalnızca kaynakta geçen rakamlar.
  - `points`: 2-4 kısa madde (her biri en fazla 35 karakter).
  - `photo`: Wikimedia Commons'tan serbest lisanslı fotoğraf `{"file": "File:Tim Cook (2017, cropped).jpg"}`.
    Adayları gör: `python3 pipeline/photos.py search "Tim Cook"` (yalnızca uygun lisanslılar listelenir;
    atıf ekrana ve YouTube açıklamasına otomatik yazılır). Arama sonuçları hatalı olabilir: başlığı
    konuyla birebir eşleşen dosyayı seç ve `file` ile adını aynen yaz. Uygun aday yoksa `photo` koyma.
    - Giriş sahnesine (ilk sahne) konunun ana kişisi/mekânı/kurumunun fotoğrafı konursa tam ekran gösterilir.
    - Fotoğraf yalnızca adı geçen kişiyi, mekânı, kurumu ya da nesneyi göstermeli. Başka bir olayın
      fotoğrafını bu olaymış gibi kullanma (ör. başka bir yangının fotoğrafı). Kaza, afet, suç ve
      mağdur içeren haberlerde fotoğraf kullanma; harita ve ikon kullan. Özel kişilerin fotoğrafı yok.
    - `photo` ile `stat` aynı sahnede olursa rakam fotoğrafın üstünde gösterilir.
    - Wikimedia 429 (çok fazla istek) verirse betik bekleyip yeniden dener; olmazsa sahne fotoğrafsız
      devam eder. Her videoda en fazla 3 fotoğraf kullan.
  - Öncelik: `photo` > `map` > `chart` > `stat` > `points` > `icon`; bir sahnede yalnızca biri gösterilir.
  - Haber ajansı fotoğrafları (AA, Reuters, Getty vb.) ve yapay zekâ görselleri KULLANILMAZ (telif ve
    yanıltma riski); yalnızca `photos.py`'nin bulduğu serbest lisanslı fotoğraflar.
- `say` (isteğe bağlı): seslendirme motorunun doğru okuması için `text`'in okunuş hali.
  Rakamları yazıyla ("on yedi") yaz. Yabancı kelime ve kısaltmalar `okunus.json` sözlüğüyle
  OTOMATİK çevrilir (Apple → Epıl, BDDK → Bededeka, TCMB → Te-Dje-Me-Be; ElevenLabs sesi için
  denenmiş okunuşlar sözlüğün `_elevenlabs` bölümündedir); sözlükteki kısaltmaları `say`'de
  olduğu gibi (BDDK, TCMB, CEO) bırak, kendin heceleme. Sözlükte olmayan TÜRKÇE kısaltmayı mutlaka
  BÜYÜK harf ve tireyle hecele ("Ka-Ye-Ka"): ElevenLabs sesi ham Türkçe kısaltmayı İngilizce harf
  adlarıyla okur (TCMB → "ti-si-em-bi"). İngilizce kısaltmaları (NASA dışı harf harf okunanlar:
  FBI, CEO, NBA) olduğu gibi bırak. Yabancı adı okunduğu gibi ("Pleysteyşın") yaz. Boşluklu
  yazım ("Be De De Ka", "si i o") YAZMA: önceki kelimeyle birleşip bozuluyor. **Cümle sayısı
  `text` ile aynı olmalı.**

## 6. Videoları üret ve kontrol et

```bash
python3 pipeline/build.py scripts/TARIH-SSDD.json
```

Her videodan birkaç kare çıkarıp bak (taşan/bozuk yazı var mı) ve süreleri kontrol et (60 sn altı):

```bash
for f in out/TARIH/*.mp4; do ffmpeg -v error -y -ss 8 -i "$f" -frames:v 1 -vf scale=540:-1 "${f%.mp4}.png"; done
```

Sorun varsa senaryoyu düzeltip yalnızca o videoyu yeniden üret (`--only 3`).

`[ok]` satırındaki `ses:` bilgisi okuyan motoru gösterir (ör. `ElevenLabs brian (eleven_v4_turbo), 292
kredi` ya da `Chatterbox, kanal sahibinin sesi`). Ana ses kullanılamazsa (ör. ElevenLabs kredisi
bitti) betik bunu `[bilgi]` satırıyla yazar ve videoyu yedek sesle baştan üretir; hata değildir.
`[uyarı] ElevenLabs kredisi bitmek üzere` görürsen (kalan kredi satırı, anahtarda izin varsa yazılır)
yüklemeye devam et ve raporda belirt.

`[ok]` satırındaki `miks:` bilgisi sesi özetler (ör. `19 efekt (ElevenLabs) + müzik (ElevenLabs
haber-2), -14.0 LUFS / tepe -1.9 dBTP`). Müzik haberin kategorisine göre seçilir (spor: enerjik;
siyaset/dünya: gergin; teknoloji/yaşam/magazin/kültür/bilim: modern; diğerleri: haber). `sentez`
yazıyorsa kütüphane o makinede okunamamış ve eski sentez sesler kullanılmıştır; hata değildir.
Efektler görsel olaylara (sahne geçişi, fotoğraf, harita iğnesi, sayaç, abone ol tıklaması) otomatik
bağlanır; senaryoya ek alan gerekmez. `basit miks (yedek)` yazıyorsa gelişmiş miks o makinede
çalışmamıştır; bu hata değildir, yüklemeye devam et ve raporda belirt.

`altyazı:` bilgisi altyazı zamanlamasını gösterir: `kelime hizalı 11/12 cümle` normaldir (her kelime
sesteki anında vurgulanır; hizalanamayan cümle orantılı zamanlanır). `oransal` yazıyorsa kelime
hizalama o makinede çalışmamıştır; hata değildir, yüklemeye devam et. Görüntüdeki hafif film greni
bilinçlidir (`config.json` → `grain`); dosyalar bu yüzden ~50 MB olabilir.
`harita: 3D` normaldir; `harita: 2D (yedek)` 3D'nin o makinede çizilemediğini ve videonun eski 2D
haritayla otomatik yeniden üretildiğini gösterir; hata değildir, yüklemeye devam et.

## 7. Yükle

Yüklemeden hemen önce `python3 pipeline/upload.py --recent | head -5` ile son yüklemelere tekrar
bak: başka bir çalışma az önce aynı konuyu yüklediyse YÜKLEME, raporda belirt.

```bash
python3 pipeline/upload.py scripts/TARIH-SSDD.json
```

Betik aynı videoyu iki kez yüklemez (`state/uploaded.json`). Yüklemeyi yalnızca `upload.py`'nin kendi
verdiği hata durdurur: o zaman videoları üretilmiş bırak, yeniden deneme döngüsüne girme ve hatayı
raporla. Üretim adımındaki seslendirme bilgileri (ör. "ElevenLabs ... bu videoda kullanılamadı;
video yedek sesle baştan üretiliyor") beklenen durumlardır; yüklemeyi **engellemez**, yüklemeye
devam et ve raporda hangi sesin kullanıldığını belirt.

## 8. Raporla

Commit ve push YAPMA: zamanlanmış oturumların bu depoya yazma izni yok, kayıt da gerekmiyor (aynı
konuyu tekrarlamamak için 2. adımda kanalın son videolarına bakılıyor). Bir "push edilmemiş commit"
uyarısı görürsen yok say.

Son mesajında bu çalışmanın türünü (haber/viral), yüklenen videonun başlık + bağlantısını,
atlanan/başarısız adımları ve nedenlerini yaz.
