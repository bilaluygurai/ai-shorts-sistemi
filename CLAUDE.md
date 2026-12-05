# AI-Shorts-Video — kalıcı kurallar (CLAUDE.md)

> Bu dosya Claude Code'un her Short videoda uyduğu kurallardır. Proje klasörünün köküne `CLAUDE.md` adıyla koy. Bölüm 1.4'teki stil listesi senin filmlerinle dolacak.

## 0. Çalışma şekli (kullanıcıyla)

- **Sadece senaryo gelirse = yeni video isteği** (2026-11-29 kullanıcı isteği). Kullanıcı başka açıklama olmadan bir senaryo metni yapıştırırsa (ya da "Senaryo:" ile başlayan bir metin verirse), mesajın başında şu yazıyormuş gibi davran ve sormadan başla:
  > Yeni video yapacağız. CLAUDE.md'deki akışı aynen uygula: konuyu araştır, metni doğrula, bu videoya özel bir stil tasarla, önce ön izleme resmini göster, onaylarsam üret. Video bitince kapak hazırla ve son mesajda YouTube/Instagram başlık, açıklama, etiket ve ilk yorumu kopyalanabilir şekilde yaz.

  Kapak §6'ya göre **kodla** üretilir (Higgsfield yok). Kullanıcı aynı mesajda açıkça başka bir şey isterse o geçerlidir.
- **Her videoya başlamadan önce limit kontrolü: Claude + ElevenLabs** (2026-11-29 kullanıcı isteği). Araştırmaya bile geçmeden ilk iş **ikisini birden** kontrol et, sonucu kullanıcıya tek satırda bildir ("Claude 5 saat: %X dolu, haftalık: %Y dolu · ElevenLabs: kalan Z, gereken ~W").
  - **Claude limiti:** `mcp__ccd_session_mgmt__get_usage` (yüklü değilse `ToolSearch` ile `select:mcp__ccd_session_mgmt__get_usage`). Ölçü (Pro plan, Opus · orta efor): tek bir Short (araştırma → ön izleme → üretim → kapak → metinler) 5 saatlik pencerenin çoğunlukla **%10–15**'ini harcar; stil tarifi senaryoyla gelir ve ön izleme ilk seferde onaylanırsa en ucuz hâli budur. Reddedilen her konsept maliyeti **+%15–20** artırır; çok sahneli veya 3B ağırlıklı filmler %25–40'a çıkabilir. Video bitince ölçüp bu satırı güncelle.
    - 5 saatlik pencere **≤ %45 dolu** ve haftalık **≤ %90 dolu** → yeterli, devam et.
    - 5 saatlik pencere **%45–60 dolu** → **dur ve söyle**: limit üretimin ortasında dolabilir. Seçenek sun: sadece araştırma + ön izlemeyi şimdi yapıp üretimi limit yenilenince (`resetsAt`) yapmak ya da yenilenmeyi beklemek. Kullanıcı karar verene kadar başlama.
    - 5 saatlik pencere **> %60 dolu** ya da haftalık **> %90 dolu** → **dur**, hiçbir işe başlama; doluluk oranını ve yenilenme zamanını söyle.
    - Plan limiti okunamıyorsa (`unavailable` / `not_applicable`) bunu söyle ve kullanıcıya sor.
  - **ElevenLabs:** kotayı kontrol et (`/v1/user/subscription`, anahtar `.env`'deki `ELEVENLABS_API_KEY`; `grep "^ELEVENLABS_API_KEY="`). Kalan = `character_limit − character_count`. Gereken = senaryonun seslendirilecek hâlinin karakter sayısı (rakamlar yazıyla) **+ %30 pay** (düzeltme/yeniden seslendirme için).
    - Kalan ≥ gereken → yeterli.
    - Kalan < gereken → **dur**, hiçbir işe başlama; kalanı, gerekeni ve kotanın ne zaman yenileneceğini (`next_character_count_reset_unix`) söyle, kullanıcının kararını bekle. Başka TTS'e veya ücretli bir şeye kendiliğinden geçme.
    - Kontrol yapılamıyorsa (anahtar geçersiz, ağ hatası) bunu da söyle ve dur.
  - İkisi de yeterliyse devam et; biri bile yetmiyorsa dur.
- **Limit verimliliği** (2026-11-29 kullanıcı isteği: aynı kalite, daha az Claude limiti). Kazanç tekrarlardan gelir; stil tasarımı ve sahne kodunda kısma yapılmaz.
  - **Her video yeni bir sohbette.** Bir sohbette ikinci video başlatılacaksa kullanıcıya yeni sohbet öner (uzun geçmiş her adımı pahalandırır).
  - **Önceki filmleri okuma;** araçlar `_sablon/`'dan gelir, kullanımı `_sablon/README.md`'de (§5). Stil farkını kontrol için sadece §1.4 listesi yeter.
  - **Sahne kodu bir kez yazılır:** ön izleme ve final aynı `src/page.html` (§5 adım 1–2).
  - **Görselleri az ve küçük oku:** ön izlemede `preview/style_board_small.jpg` + `preview/clip_sheet.jpg`; üretimde en fazla 1–2 kontak sayfası (`tools/sheet.py`, 10 kare); sadece sorunlu kareyi büyük oku. Düzeltmeden sonra sadece değişen kareleri yeniden render et.
  - **Araştırma:** en fazla ~5 arama; WebFetch sadece gerekirse. Bulguları hemen `SOURCES.md`'ye özetle.
  - **Kısa çıktı:** komutlar sadece sonuç satırını yazsın (`| tail -2`, `grep WER`); dosyaları baştan sona değil, gereken kısmı oku; değişiklikleri `Edit` ile yap, dosyayı yeniden yazma.
  - Video bitince `get_usage` ile harcanan 5 saatlik pencere yüzdesini ölç ve "Her videoya başlamadan önce limit kontrolü" maddesindeki "Ölçü" satırını (şu an %10–15) güncelle.
- **Konsept her zaman resimle, asla metinle sorulmaz** (2026-12-01 kullanıcı isteği: "metin olarak söylersen anlayamıyorum"). Stil/konsept önerisini sohbette yazıyla anlatıp onay isteme; doğrudan ön izleme resmini (stil panosu + klip, §1.6) üret ve göster. Konsept reddedilirse yeni konsepti de yine resimle göster. Metindeki doğruluk düzeltmeleri (§2) yazıyla sorulabilir, ama ön izlemeyle aynı mesajda.
- **Kullanıcıyla her zaman Türkçe konuş** (durum mesajları dahil).
- Uzun işlerde ara ara kısa Türkçe durum bilgisi ver (ne bitti, ne sürüyor, bir sorun varsa ne).
- Akış (örnek film: `derin-kok/`): senaryo gelir → araştırma + doğruluk kontrolü → **senaryo analizi** (§1.1) → videoya özel **öğreten motion design** stili → **ön izleme (stil panosu + 10–12 sn hareketli klip) → onay bekle** (bulunan metin hatalarını da düzeltme önerisiyle aynı anda sor) → üretim → video teslim → kapak + YouTube/Instagram metinleri (§6) → **son mesajda başlık, açıklama, etiketler, Instagram açıklaması ve ilk yorum sohbette kopyalanabilir bloklar halinde verilir** (sorulmadan).

## 1. Her video: ÖĞRETEN MOTION DESIGN — ama her senaryoda FARKLI stil

(2026-11-28 kullanıcı kararı, `derin-kok/` filminde netleşti.) Her video **animasyon + motion design + bilgi** birleşimidir. Amaç iki tane:
1. **Tutmak:** izleyici videoyu sonuna kadar izlemeli.
2. **Öğretmek:** izleyici video bitince en az bir şeyi öğrenmiş ve hatırlıyor olmalı.

Bu **format** her videoda sabittir. **Görsel stil** (konsept, dünya, renk, tipografi, hareket dili, karakter, bilgi grafiği dili, geçiş, altyazı, ses) **her senaryoda baştan tasarlanır** ve önceki filmlerin hiçbirine benzememelidir. İzleyici her yeni videoda "bu yeni" demeli.

### 1.1 Önce senaryo analizi (STYLE.md'nin ilk bölümü)
Stil kafadan seçilmez; senaryodan çıkarılır. Şu tabloyu doldur:
| Soru | Ne yazılır |
|---|---|
| Kime konuşuyor? | Hedef izleyici ve derdi |
| Tür | Liste/formül, karşılaştırma, efsane-gerçek, hikâye, süreç, uyarı… |
| Duygu yolculuğu | Ör. panik → rahatlama → güven |
| İzleyici ne öğrenmeli? | 1–4 akılda kalacak madde + her birinin **neden**i |
| Somut öğeler | Metinde geçen gerçek nesneler, kişiler, mekânlar, sayılar |
| Tutma kancaları | İlk 3 sn'deki görsel + soru, ilerleme merakı, doruk anı, final |

### 1.2 Her videoda olması gerekenler (öğreten motion'ın sabit parçaları)
- **Kanca (0–3 sn):** metnin sorununu **görsel olarak** gösteren hızlı bir olay + ekranda büyük kinetik soru/başlık. (derin-kok: haftalık takvime kurs kartları yağar, sayaç artar.)
- **Görünür yapı:** izleyici nerede olduğunu bilmeli. Madde/aşama sayısı ekranda bir **ilerleme göstergesiyle** takip edilir (formül çubuğu, adım sayacı, harita, seviye…; biçimi her filmde farklı).
- **Her ana fikir = mini bilgi grafiği:** tek bir veri görselleştirmesi (gösterge, çubuk, bağ, eğri, sayaç…) + tek cümle + kaynak satırı. Sayılar **sayarak/dolarak** gelir. Sadece `SOURCES.md`'de doğrulanmış bilgi kullanılır (§2).
- **Kinetik tipografi:** anahtar kelimeler ekranda büyük ve hareketli. Seslendirmeyle eş zamanlı, okunaklı.
- **Karakter / nesne animasyonu:** fikri **hareketle** anlatan kısa sahneler (koşan çocuk, okunan kitap, çizilen problem). Süs değil, anlatım.
- **Ritim:** her 2–3 sn yeni bir görsel olay. Bölümler arasında stilin kendi geçiş dili.
- **Final tekrarı:** sonda öğrenilenlerin toplu özeti (madde + tek satır) + yorum/kaydet çağrısı. İzleyici son kareyi ekran görüntüsü olarak saklayabilmeli.
- Metafor kullanılacaksa **konunun kendi dünyasından** olmalı. İzleyici "bunun konuyla ne alakası var" dememeli.

### 1.3 Her videoda değişmesi gerekenler (stil)
Yeni film, önceki filmlerle şu başlıkların **çoğunda** farklı olmalı:
- Görsel konsept ve dünya (ör. düz renk motion / kâğıt-kolaj / ışık-gölge / tahta-tebeşir / mikroskop altı / harita / oyun arayüzü / bant-kaset…)
- Renk paleti ve arka plan yaklaşımı
- Tipografi (font ailesi, Türkçe karakter kontrolüyle)
- İlerleme göstergesinin biçimi ve bilgi grafiklerinin dili
- Karakter/nesne çizim tarzı
- Geçiş dili (ör. daire açılma, kâğıt yırtılma, ışık sönme, kayma, zoom, katlanma)
- Altyazı kutusu tasarımı ve ses/müzik karakteri
Stil tasarlarken aşağıdaki listeyi kontrol et ve `STYLE.md`'ye "önceki filmlerden farkı" diye kısa bir not yaz.

### 1.4 Yapılmış stiller (tekrar etme)
Her onaylanan stil buraya tek satır olarak eklenir; yeni film bunlara benzememeli. Örnek kayıtlar:

- `derin-kok/` → **"Öğreten Motion: 3+1"**: madde başına renk kodlu düz zeminler (turuncu/mavi/mor/yeşil), üstte kalıcı formül çubuğu, dev soluk numaralar, flat çocuk karakter, beyaz "BİLİM NE DİYOR?" kartları (gösterge, bağ sayacı, çubuk), daire açılma geçişi, Rubik, krem zeminde "UNUTMA" tekrar listesi. 2026-11-28 kullanıcı formatı beğendi ("bunun gibi ama her video farklı"); 2026-11-29 geliştirilerek üretildi (`derin-kok.mp4`, 71 sn): zeminde yumuşak ışık lekeleri, ifadeli tek çocuk karakter, tam ekran veri anları, formül çipinden açılan daire geçişi, temsili "FARK" eğri grafiği, kodla kapak.

- `okyanus-bulut/` → **"Derin Sonar"** → teslimde "fazla AI slop" bulundu, **sade belgesel** hâline çevrildi: parlayan HUD/köşebent/LED halkaları/kutulu paneller kaldırıldı; mat gri kapsül (midye lekeleri, gölge), koyu deniz yeşili `#071318`/`#10262D` + vinyet, soluk hüzmeler, Fraunces serif başlıklar, küçük harf mono etiketler, ince çizgili veri blokları, kutusuz gölgeli altyazı (vurgu kum sarısı `#F2D59A`). **Ders: parlama + HUD köşebentleri + camgöbeği neon = AI slop hissi; sakin palet ve serif daha iyi.** İlk hâli (kullanıcının stil tarifi: derin okyanus sinematiği + sualtı sonar HUD): kanca kırmızı aşırı ısınmış sunucu odası (24→81°C, ısı dalgaları) → su yükselip ekranı kaplar, dalış; okyanus laciverti `#04101E`/`#0B2A44` + ışık hüzmeleri + deniz karı + baloncuklar, camgöbeği `#06B6D4` LED halkalı yatay çelik kapsül; sonar ping halkaları, köşebentli HUD (SONAR · BÖLÜM, derinlik sayacı); sağ kenarda dikey derinlik iskandili ilerleme (01 ISI -12 · 02 SOĞUTMA -24 · 03 ARIZA -35 M); YZ çipi + ELEKTRİK/TEMİZ SU çubukları, kapsül kesitinde serpantin deniz suyu + "TATLI SU: 0 L", O₂→N₂ molekül değişimi, 8:1 arıza kutuları paneli; ortadan açılan sonar halkası geçişi; koyu cam + sonar tarama çizgili altyazı; noktalardan bulut denize batar + "UNUTMA · DALIŞ KAYDI"; Lexend + Sometype Mono; 50 Hz uğultu → dalış → D minör pad + 84 BPM sinüs sonar arpeji. 2026-12-03 onaylandı (ilk ön izlemede).

- `noromorfik-cip/` → **"Sinaptik Ateşleme"** (kullanıcının stil tarifi: biyo-mimetik çip + sinaptik ateşleme): kömür siyahı `#0A0B0D`, dünya = çip paketi + kalıp ızgarası; klasik çip = kör edici kırmızı `#FF2E2E` hep yanan hücreler (sıcak çekirdek + kırmızı bulanık hale) + kare saat dalgası; nöromorfik = karanlık ızgara, bacaktan giren beyaz veri noktası → tek hücreden komşulara sıçrayan mavi `#00F0FF` kıvılcım + sinaps çizgisi, sonra söner; kanca kırmızı ızgara "ŞEHİR KADAR ELEKTRİK" → ekran ikiye bölünür, beyin nokta bulutu + ampul "20 W" → noktalar çip ızgarasına dönüşür "SIRRI KOPYALA"; 3.000.000.000 KEZ/SANİYE sayacı + GÖREV VAR/YOK; KLASİK vs NÖROMORFİK bölünmüş ekran (saat dalgası / spike treni, 16 hücreli enerji ölçerleri), "ATEŞLE" → "NEREDEYSE SIFIR"; köşesi kesik "VERİ SAYFASI" kartında 1000 hücre söner → 1 mavi, "1000× DAHA AZ"; kablosu kopan sunucu "İNTERNETSİZ" + mini çipli çizgi dron/robot/saat; üstte çip bacağı ilerleme (01 SAAT · 02 SİNYAL · 03 UÇTA); ekranı geçen mavi spike treni + kararma geçişi; koyu plaka + mavi mini spike ikonlu altyazı; "UNUTMA" renk şeritli kartlar; Oswald + IBM Plex Mono; 50 Hz uğultu + 8 Hz saat tıkı → La minör pad + spike tıkları → La majör. 2026-12-04 onaylandı (ilk ön izlemede).

### 1.5 Reddedilen yaklaşımlar ve dersleri (2026-11-28, `derin-kok/preview/v1…v4`)
- **Uzak metafor** (bitki kökleri, atletizm pisti): "konuyla ne alakası var". Metafor konunun içinden çıkmalı.
- **Tek mekân, tek açı** (çocuğun masası, tepeden): "basit, her sahne aynı". Sahneler görsel olarak çeşitlenmeli.
- **Sadece güzel illüstrasyon** (sahne sahne silüetler): "animasyon değil, öğreten motion istiyorum". Bilgi grafiği, yapı ve tekrar şart.
- `tersine-ogrenme/` (2026-11-30): "Zihin Salonu" (spor salonu, halter, ağırlık plakaları) → "ağırlık ne alaka?". Senaryoda tek bir kelime ("antrenör") geçmesi metaforu konunun içinden yapmaz; dünya, videonun **anlattığı şeyin** (burada: öğrenme, hafıza, YZ ile ders) kendisinden çıkmalı.
- `tersine-muhendislik/` (2026-11-30): "Söküm Tezgâhı" (atölye, vida, soyut parçalar) ve "Röntgen: deri/iskelet" (tıp metaforu, "biraz anlamsız") reddedildi. Kullanıcı ne istedi: konunun kendi dünyası, düzgün araştırma, izleyiciyi tutan, mantıklı ve faydalı bir yapı. Başka alandan ödünç metafor (atölye, hastane) getirme.
- `celik-adam/` (2026-12-01): "Dayanıklılık Testi" (saman çöpü figür dağılır, perçinli çelik plakalardan çelik adam kurulur, beton gri zemin) → "pek hoşuma gitmedi, senaryoyla ilgili olsun, daha ilgi çekici". Terimin kelime anlamını (saman/çelik malzemesi) görselleştirmek yetmedi; dünya, senaryonun anlattığı **durumdan** (tartışma, sunum, yankı odası, YZ'den karşı argüman istemek) çıkmalı.
- `yasak-listesi/` (2026-12-02): "Yasak Bandı" (ürün stüdyosu, klişe etiketleri, sarı-siyah bant), turuncu olasılık ağacı, "Yasak Kelime" kart oyunu (masa, buzzer, desteler) ve 3'lü hızlı panodaki klavye / kinetik tipografi / slot makinesi reddedildi; kullanıcı kendi stil promptunu yazdı (minimal teknik, siyah-beyaz-kırmızı). Ders: prompt/YZ konularında süslü dünya ve oyun metaforu yerine sade, yüksek kontrastlı teknik motion istendi; 2 ret sonrası kullanıcıdan kısa bir stil tarifi istemek daha ucuz.
- `soru-sanati/`: ilk öneri ("Sürekli Form") "daha iyisi yapılabilir" diye reddedildi. İlk öneriyi güçlü bir görsel buluşla getir; ana motif her sahnede değil, doruk anlarında çıksın.

### 1.6 STYLE.md, ön izleme ve onay
- `STYLE.md` sırası: senaryo analizi (§1.1) → konsept (öğreten parçaların bu filmdeki biçimi, sahne sahne) → önceki filmlerden farkı → palet → tipografi → hareket ve geçiş dili → bilgi grafikleri → altyazı → ses tasarımı → yasaklar.
- **Onay kapısı:** üretime (seslendirme, render) geçmeden önce kullanıcıya göster:
  1. **Stil panosu:** 3–4 anahtar kare, 1080×1920 (kanca, bir bilgi kartlı madde, farklı bir madde, final tekrarı).
  2. **10–12 sn hareketli ön izleme klibi** (kanca → bir madde → tekrar), `preview/preview_clip.mp4`. Motion'ı sabit kare anlatmaz.

  Onay gelmeden devam etme. Onaylanan stil §1.4'e eklenir. Araç: `tools/preview.py board | clip | sheet` (şablondan; ön izleme `src/page.html` içindeki `window.PREVIEW`'dan çekilir).
- Görseller (kapak dahil) **kodla** (SVG/HTML + Playwright) üretilir (§6).
- Genel yasaklar (her stilde): emoji, ucuz neon/parlama, zıplayan "AI slop" animasyonlar, anlamsız efekt yığını, doğrulanmamış sayı. Hareket ve efekt anlatıma hizmet etmeli.

## 2. Araştırma ve doğruluk

- Metindeki her sayı/alıntı/tarih kaynağından doğrulanır. Yanlış veya abartılı ifadeler (ör. kelimesi kelimesine olmayan alıntı, "yüzde" yerine "yüzdelik dilim") kullanıcıya düzeltme önerisiyle bildirilir; metni kullanıcının onayı olmadan sessizce değiştirme.
- Kaynaklar film klasöründe `SOURCES.md`'ye yazılır.

## 3. Format (Shorts)

- **Dikey 9:16, 1080×1920**, 24 fps (gerekirse 30), Türkçe. YouTube Shorts / Reels / TikTok.
- İlgi çekici olmalı: hook ilk 1–3 saniyede (görsel + soru), her 2–4 saniyede yeni bir görsel olay, sonda yoruma çağrı.
- Görsel konu ekranın üst ~%65'inde; altyazı alt bölgede (platform arayüzüne çarpmayacak şekilde, alttan ≥ 300 px boşluk), en fazla 2 satır, her cue ≥ 1.8 sn, yüksek kontrast.
- Sayılar seslendirmede yazıyla, ekranda rakamla. Fontta olmayan sembolleri (ör. ₺) kullanma; "TL" yaz.

## 4. Ses dengesi — konuşma her zaman net anlaşılır

Kullanıcı şikâyeti: arka plandaki efektler/müzik bazen fazla yüksek, söylenen anlaşılmıyor. Kurallar:

- Konuşma bölgelerinde ses (voice) RMS'i, müzik + efektlerin toplamından **en az 15 dB** yukarıda; müzik yatağı ses altında ~−20 dB.
- Müzik konuşma sırasında sidechain ile ek ~6 dB kısılır (atak ~80 ms, bırakma ~400 ms) ve 300 Hz–4 kHz bandı ayrıca oyulur.
- Efektler (SFX) seyrek: çoğunlukla cümle aralarına yerleştirilir; konuşma üstüne düşen efektin tepe seviyesi sesin tepe seviyesinden ≥ 10 dB aşağıda. Sürekli doku/foley yok veya çok kısık.
- Kontrol kapısı: final miks faster-whisper (`language="tr"`) ile tekrar yazıya dökülür; sadece-ses kaydına göre kelime hatası artıyorsa yatak kısılıp yeniden miks yapılır. Teslimden önce ölçülen dB farkları raporlanır.
- Master: −14 LUFS, true peak ≤ −1 dB.

## 5. Üretim hattı

**Yeni film = `cp -r _sablon <film>`** (2026-11-29). `_sablon/` stilsiz üretim motorudur: ses, cue, render, miks dengesi/ölçümü (`tools/mixlib.py`), ön izleme (`tools/preview.py`), kapak çekimi, `build.sh`, sayfa çekirdeği (`src/core.js`: matematik, metin ölçme, ses senkronu, render sözleşmesi). Kullanımı **sadece `_sablon/README.md`'den** öğren (yarım sayfa); önceki filmlerin klasörlerini (kod, araç, sahne) **okuma**.
- **Stil şablona girmez:** `_sablon/` içinde renk, font, şekil, sahne, geçiş, altyazı tasarımı, müzik veya efekt sesi bulunmaz ve eklenmez. Bunların hepsi filmin kendi `src/page.html`, `mix.py` (SFX/müzik kısmı) ve `cover/cover_draw.js` dosyalarında her filmde sıfırdan yazılır (§1.3). Bir film için yazdığın yardımcı genelse (stille ilgisi yoksa) `_sablon/`'a taşı ve README'ye bir satır ekle.
- Yardımcılar: `tools/whisper_check.py`, `tools/sheet.py`, `tools/probe.py`, `tools/patch_voice.py`.

- **Seslendirme her zaman ElevenLabs ile** (Higgsfield/Edge gibi başka TTS kullanılmaz). Anahtar proje kökündeki `.env` dosyasında `ELEVENLABS_API_KEY` olarak durur; anahtarın kendisi bu dosyaya, koda veya sohbete yazılmaz, araçlar `.env`'den okur. Kotayı kontrol ederken `grep "^ELEVENLABS_API_KEY="` kullan.
- **ElevenLabs kotası:** ücretsiz plan ayda 10.000 karakter. İlk kontrol videonun en başında yapılır (§0); seslendirmeden hemen önce bir kez daha kontrol et (`/v1/user/subscription`). Yetmiyorsa kullanıcıya söyle; sadece değişen cümleleri aynı sesle üretip eklemek mümkünse `tools/patch_voice.py` yöntemini kullan (önceki/sonraki metin bağlamıyla).

1. Araştırma → `SOURCES.md`; senaryo analizi + stil → `STYLE.md` → sahneler **doğrudan `src/page.html`'de** (ön izleme `window.PREVIEW` ile aynı dosyadan) → `tools/preview.py board/clip` → **kullanıcı onayı** (§1.6).
2. `TREATMENT.md` (yapı, çekim listesi, cue haritası, ses tablosu). Onaydan sonra sahneler yeniden yazılmaz; sadece `TM` (senkron noktaları, `wt()`) ve `SC` zaman çizelgesi seslendirmeye oturtulur.
3. `script.txt` → `tools/eleven_tts.py` (ElevenLabs; anahtar `.env` içinde `ELEVENLABS_API_KEY`, koda veya sohbete yazılmaz). Ücretsiz plan kütüphane seslerini API'de kullanamaz; hazır çok dilli sesler (ör. Brian `nPczCjzI2devNBz1zQrb`) + `eleven_multilingual_v2`.
4. Whisper kontrolü (faster-whisper, `language="tr"`), `tools/tighten.py` (uzun duraklar ≤0.38 sn).
5. `tools/cues.py` → `voice/cues.json` + `subtitles_tr.srt`.
6. `tools/build_page.py` (→ `index.html`), `tools/render.py stills/range` ile kontak sayfası incele, düzelt.
7. `tools/render.py events` → `mix.py` (§4 kurallarıyla) → whisper miks kontrolü.
8. `tools/render.py video 4` → `build.sh` içindeki mux (−14 LUFS, TP ≤ −1 dB).
9. Teslim: `<ad>.mp4`, `poster.jpg`, `subtitles_tr.srt`, `STYLE.md`, `TREATMENT.md`, `SOURCES.md`, `CREDITS`, `build.sh`.
10. Kapak + paylaşım metinleri (§6): `kapak.jpg`, `PAYLASIM.md`.
11. **Son adım:** teslim mesajının sonunda paylaşım metinlerinin tamamını sohbette kopyalanabilir bloklar olarak yaz (§6 "Sohbette son mesaj").

## 6. Kapak ve paylaşım (YouTube + Instagram)

Video bittikten sonra, kullanıcı istemese de teklif et / hazırla:
- **Kapak (`kapak.jpg`, 1080×1920):** ilgi çekici, tıklanır, küçük boyda okunur. **Her kapak tamamen kodla üretilir** (2026-11-29 kullanıcı kararı): filmin kendi sahne/çizim kodu ve fontlarıyla `cover/cover.html` → Playwright → `kapak.jpg` (örnek: `okul-kalibi/cover/shoot_cover.py`). Kapak için Higgsfield veya başka görsel üretici yapay zekâ kullanılmaz, kredi harcanmaz. Başlık en fazla ~6 kelime, Instagram ızgara kırpmasının güvenli alanında (y 285–1635). Küçük boy (180×320) ve 4:5 kırpma kontrolü yapılır.
- **Higgsfield:** kapak ve seslendirme için kullanılmaz (2026-11-29). Başka bir iş için gerekirse önce bakiye ve maliyete bak, kullanıcıya sor.
- **`PAYLASIM.md`:** YouTube başlığı (+2 alternatif, `#shorts`), YouTube açıklaması (kaynaklar ve hashtag'lerle; ilk 3 hashtag en önemlileri), YouTube etiketleri, Instagram açıklaması + hashtag'ler, sabitlenecek ilk yorum. Açıklamalar da doğruluk kurallarına (§2) uyar.
- **Sohbette son mesaj (her videoda, sorulmadan):** iş bitince son mesajda şunları ayrı ayrı kopyalanabilir kod blokları halinde yaz: YouTube başlığı + 2 alternatif, YouTube açıklaması (kaynaklar + hashtag'ler), YouTube etiketleri, Instagram açıklaması + hashtag'ler, sabitlenecek ilk yorum. Kullanıcı bunları doğrudan kopyalayıp yapıştırır; "PAYLASIM.md'de var" demek yetmez. (2026-11-28 kullanıcı isteği.)
- Yükleme/paylaşımı kullanıcı yapar; izinsiz hiçbir yere yükleme.

## Notlar

- Fontlar film klasöründe `fonts/` altında, OFL lisans dosyalarıyla birlikte tutulur.
