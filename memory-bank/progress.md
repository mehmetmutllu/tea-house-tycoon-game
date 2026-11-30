# progress — Durum Panosu

Durum: ✅ bitti · 🔧 devam · ⏳ bekliyor

> **Bu dosya kısa tutulur** (pano tablosu + aktif faz). Oturum başına **1-2 satır**;
> anlatı yok — sayı raporda, karar `decisions.md`'de, zaman çizelgesi git'te.
> Bitmiş fazların tam anlatısı: `memory-bank/arsiv/progress-tamamlanan.md`.
> Kural: `docs/oturum-akisi-mantik.md` (D-084).

## İLERLEME PANOSU — oturum sayacı
`docs/pano/ilerleme-panosu.html` · https://claude.ai/artifact/1Y8JNb3MckS3EhfSXJKKRs
Bu tablo **kaynaktır**; pano JSON'u buradan **türetilir**: `npm run pano` (elle sayı yazılmaz).

**Oturum bütçesi (TOPLAM 127 · YAPILAN 124 · %98):**

| Dönem | Faz | Yapılan/Toplam |
|---|---|---|
| Kuruluş (5 Haz – 11 Ağu) | F0 planlama · F1 greybox · F2 servis · F2Q görev · F3 roller · F6 sanat · DN denetim | **28/28 ✅** |
| Yayın programı (1 Eyl →) | P plan ve maket | 6/6 ✅ |
| | G görsel taban | 4/4 ✅ |
| | A temizlik | 3/3 ✅ |
| | B model geçişi + maket taşıması | 13/13 ✅ |
| | **C zincir ve denge** | **5/5 ✅** |
| | İA iş akışı hızlandırma (D-084) | 3/3 ✅ |
| | D meta katman | 9/9 ✅ |
| | E arayüz ve cila | 4/5 🔧 |
| | **S sanat ve arayüz geçişi** | **24/24 ✅** |
| | H oynanış düzeltmeleri | 2/2 ✅ |
| | **R geri bildirim turları (2026-09-16)** | **4/4 ✅** |
| | **F paketleme ve yayın** | **6/8** 🔧 |
| | **T tur serisi (geri bildirim + performans)** | **13/13 ✅** |
| **Program toplam** | | **96/99** |

Bütçe düzeltmelerinin tarihçesi (73 → 121) ve bitmiş fazların tam anlatısı: `memory-bank/arsiv/progress-tamamlanan.md`.

**Sonraki program (D-174, 2026-11-12):** 1.0.7 arayüz + puanla + analitik → Kat 2 (K2-0…K2-6, ~11-15 oturum) · `docs/kat2-plan.md`
  · 2026-11-12 (5.): ✅ K2-1 tur 1 — Kat 2 planı oyunun parçalarıyla 4 aday çizildi, **B bölmeli salonlar** seçildi · D-179 · `tools/kat2-maket.tsx` · sıradaki: tur 2 eşya görünüşü
  · 2026-11-12 (6.): ✅ K2-1 tur 2a — 5 salon ayrımı + 8 zemin takımı → **tam bölme + tek düz ahşap** · D-180 · sıradaki: tur 2b eşya görünüşü
  · 2026-11-12 (6.): ✅ K2-1 tur 2b — eşya görünüşü + masa yükseltme yolları → okey G · tavla A · cezve 7 (KayKit) · merdiven 2 · D-181 · K2-1 tasarımı bitti
  · 2026-11-12 (7.): 🔧 K2-2a — kat altyapısı: kayıt (additive) · merdiven geçişi + perde · boş Kat 2 salonu · Kat 1 arkada işler · D-182 · bekçi 16 test · sıradaki K2-2b
  · 2026-11-12 (8.): ✅ K2-2b — Kat 1'de tamir edilmiş merdiven (yolluklu) · Kat 2'de kat bandı + Kat 1 ipuçları susar · dev planı sis düzeltmesi · D-183 · vitest 1904 · duman 77/77 · sıradaki K2-3
  · 2026-11-13: 🔧 K2-3a — okey + Türk kahvesi döngüsü (mantık): 6 kol ölçüldü → V4 (3 dk · 25 sn'de 2 kahve · %60 kahve) · D-184 · store + kayıt + çarpışma · bekçi 16 test, mutasyon 6/6 · vitest 1920 · duman 77/77 · sıradaki K2-3b görsel
  · 2026-11-13 (2.): ✅ Kat 2 sprint S1 — 3 paralel ajan: görsel döngü (K2-3b) · tavla + salonlar (K2-3c mantık) · kasa/çevrimdışı ölçümü (K2-4) → D-185 · D-186 · D-187 · `docs/sprintler/kat2-S1-defter.md` · vitest 1952 · duman 77/77 · sıradaki S2
  · 2026-11-13 (3.): 🔧 Kat 2 sprint S2 — 4 paralel ajan: kasa+çevrimdışı koda (D-185) · tavla/2. ocak/garson mantığı (D-186) · zincir ölçümü (öneri SB9 5,0 sa) · görsel (garson, 2 ocak, bölme adayları) · vitest 1986 · yarım kapanış: kasa final koşusu + karar paketi yarın
  · 2026-11-13 (4.): ✅ Kat 2 sprint S2 kapandı — kasa final + mutasyon 2/2 · yol ağı pervaz takılması düzeldi (eski "+%28" bulgusu yanılgıydı) · D-188 pad SB9 · D-189 garson 3/2/1 · D-190 alçak bölme · 2. ocak yeri ve Kat 2 akışı açık → akış sayfası TUP2kGBiStuvSudKxAYigp · vitest 1987 · duman 77/77
  · 2026-11-13 (5.): ✅ Kat 2 akış turu (kod yok) — geniş kadraj adayları 3 turda: merdiven = Kat 1 pad'i · hazır masa + küçük mutfak · tek mutfak 2 ocak · sağ arka lavabo · bölme yok, sıva duvar açılınca kalkar · P3 perde · düzen N7 tam ayna · sıra okey→lavabo→tavla · D-191 · `tools/kat2-akis.tsx` · sayfa Xejd4pNeiebku7FsPmjM3T
  · 2026-11-13 (6.): ✅ K2-6 — D-191 mantığı koda: N7 · geçitsiz duvar · 2. ocak bantta · hazır masa+ocak · lavabo Kat 1 gibi · merdiven pad'i 9.400 · zincir SB9-L1 4,90 sa · D-192 · bekçi 15 test, mutasyon 4/4 · vitest 2002 · duman 77/77 · sıradaki: görsel parça
  · 2026-11-13 (7.): ✅ K2-6 görsel — tam boy sıva duvar (açılınca gömülür) · P3 perde simgeli levha (Kat 1 dahil) · Kat 2 lavabo odası + kaba inşaat · merdiven dönüşüm anı · yol bekçisi N7 (mutasyon 2/2) · D-193 · vitest 2006 · duman 77/77 · sıradaki: Kat 2 metinleri ChatGPT + K2 kalan
  · 2026-11-13 (8.): ✅ Kat 2 metinleri — ChatGPT mikrometin turu: bant "Oyun Salonu" · Coffee Station · Okey Room · Collected! · Garson EN her yerde Server · D-193 görseli onaylandı · D-194 · vitest 2006 · duman 77/77 · sıradaki: K2 kalan seçimi
  · 2026-11-13 (9.): ✅ Kat 2 sprint S3 — 4 paralel ajan: masa Sv1-5 (UG/SB3T, Kat 1'in tek hedef + görev kapısı) · Kat 2 sesleri · görev hattı 18+2 + kutlama · 6 başarım · analitik · D-195 · vitest 2095 · duman 78/78 · sıradaki: metin turu + 1.1 kapısı
  · 2026-11-13 (10.): ✅ Kat 2 metinleri (D-196) · bant odağı + deneme APK (D-197, `.deneme` paketi, Kat 1 kısayolu) · kullanıcı tüm oyunu deniyor · sıradaki: geri bildirim turu → 1.1
  · 2026-11-17: ✅ Kat 2 ön set = köz mangalı, mutfak seviyesiyle büyür (yol C) · mutfakta ada yok · zemin koyu kahve + krem · D-199 · deneme APK 2026-11-17 masaüstünde
  · 2026-11-17 (2.): ✅ Kat 2 = Kat 1 mantığı: garson her masaya + ocak 5 / garson hız·tepsi·2. garson yükseltmesi (yarım fiyat), mangal ocak seviyesiyle · D-200 · docs/kat2-ocak-garson-raporu.md · vitest +17
  · 2026-11-17 (3.): 🔧 Kat 2 işleyişi = Kat 1 ölçüldü (garson pad · lavabo seviyesi · bulaşık) + Kat 1 gerçek geliri 899 coin/dk (eski 79) → Kat 2 fiyatları +7.400 · D-201 karar, uygulama sonraki oturum · docs/kat2-isleyis-raporu.md
  · 2026-11-17 (4.): ✅ D-201 Parça 1 MANTIK: config = K-Bt2 (3 garson pad · bulaşıkçı · lavabo L2-L6 tetiği · bulaşık · fiyat kayması) · bekçi kat2-isleyis 12 test, mutasyon 4/4 · final tam koşu = ölçüm (8,11 sa) · vitest 2131 · duman yeşil · sıradaki: Parça 2 görsel
  · 2026-11-17 (5.): ✅ D-201 Parça 2 görsel — masada fincan + telveli kirli · bakır leğen · bulaşıkçı · tepside kirli · lavabo seviyeyle büyür + Yükselt noktası · pad etiketleri Kat 1 · bekçi mutasyon 2/2 · final aynı 8,11 sa · vitest 2135 · duman 78/78
  · 2026-11-17 (6.): ✅ Kat 2 bahçe ağaçları zeminden taşmıyor · eski ölçüm aracı silindi · D-202 bulaşıkçı temiz ≤ 2'de götürür (Kat 1 Salon 2 servis 8,3 → 9,8/dk, temiz yok %22,5 → %2,2; Kat 2 aynı 8,11 sa) · vitest 2145 · duman 78/78
  · 2026-11-18: ✅ **Google Play'de yayında** (kullanıcı) · Kat 1 masa L0/L2/L4 → Kat 2 8,11/7,26/6,69 sa (yalnız ölçüm) · lint 4 hata düzeldi · bardak-t8 korunumu leğeni sayıyor (damgalar temiz)
  · 2026-11-18 (2.): ✅ Kat 2'nin son 2 metni ChatGPT turundan geçti · komple test için deneme APK masaüstünde (`TeaHouse-deneme-tam-2026-11-18.apk`) · vitest 2145 · duman 78/78 · sıradaki: kullanıcının testi → nihai → 1.1
  · 2026-11-18 (3.): ✅ son tarama (6 tarama + 5 düzeltme Opus ajanı) · kayıt/bulut Kat 2 kaybı · personel tüm masalara · tek tepsi · doku sızıntısı · yönlendirme · reklam soğuması · Capacitor 8.6.2 · D-203 · Kat 2 8,06 sa · vitest 2232 · duman 78/78 · APK …-18b
  · 2026-11-18 (4.): ✅ D-204 Kat 2 = Kat 1 (XP · günlük/Hedefler · çevrimdışı Sv/lavabo · İzle eki) · Kat 2 8,22 sa · günlük 7/7 · seviye 12→14 · rapor `docs/kat2-kat1-esit-raporu.md`
  · 2026-11-18 (5.): ✅ D-205 Hedefler Mekân + Usta + KÜNYE Kat 2'yi sayar · Usta Kat 2'de 0-5 kademe (çarpan tavanı +%10 aynı) · Kat 2 süresi aynı · rapor `docs/kat2-hedefler-raporu.md`
  · 2026-11-20: 🔧 tarayıcı oyun testi (dev paneli Kat 2) → 39 geri bildirim G-92…G-130 → sprint S5 6 ajan, yarıda durduruldu; dal `s5-wip`, devir notları
  · 2026-11-19: ✅ Kat 2 sprint S4 — D-206 çarpan + Usta Kat 2'de + görevler üçe (Kat 2 7,40 sa) · D-207 varış kuyu önü · D-208 gölge/ön kurulum · metin turu · Firestore kuralı · vitest 2314
  · 2026-11-20/21: ✅ Kat 2 sprint S5 — oyun testi G-92…G-130, 4 dalga paralel ajan + 3 ölçüm turu · D-209 denge (bulaşıkta para, 18 sn, K2T, hız+%25 + 4. garson, görev bölme, G-92 tepsi 25+%40) · D-210 görsel (alçak duvarlar, tabela kemeri, alt kat cephesi, bakır leğen, görev kartı M1+M2) · Kat 2 7,78 sa · kaçan %2,1 · vitest 2445 · duman 79/79
  · 2026-11-24: ✅ tam oyun testi (kilit yok) + T1-T9 düzeltme · Kat 2 kadraj kapısı · iPad hedef oku · Usta ✕ · sokak boşluğu · D-211 · `docs/tam-test-2026-11-24.md` · vitest 2451 · duman 79/79 · sıradaki: yeni deneme APK + Kat 2 testi
  · 2026-11-16: ✅ Play için 1.0.7 (10007) AAB'si zip'ten masaüstüne çıkarıldı (App Store sürümü, Kat 2 yok) · kod değişikliği yok
  · 2026-11-15: ✅ G5 kol G2 config'te (hemen kahve + anında para, 90 sn oyun, ücret 38) · kahve seti: sap ustaya, servis tepsisi, kahveci usta · ön set seçimi bekliyor
  · 2026-11-14: ✅ Oyun testi G1-G4 (D-198) — kasa kalktı/Kat 1 parası akar · Kat 2 mutfağı Kat 1 kopyası + katı ön tezgâh · ön bölme 0,6 · grup tek sıra · G5 okey ölçüldü (karar bekliyor) · bekçi mutasyon 4/4
  · 2026-11-13 (11.): ✅ **iOS 1.0.7 App Store'da yayında** · yeni sürüm şimdilik gönderilmiyor (kullanıcı) · kod değişikliği yok

**v1 kapsam çizgisi:** prestij · Kat 2 · sipariş nesnesi · aktif WC döngüsü · dekor instancing
**v1.1'e**; v1 = Kat 1 + elmas/Usta + offline tavan + reklam/IAP + mağaza.

---

## Faz C — ZİNCİR VE DENGE (5/5) ✅
- ✅ **C1 — ölçü donduktan sonraki tek ölçüm (D-078)** …
- ✅ **D-079 — açılış temposu ölçütü bayat ilan edildi ve güncellendi** …
- ✅ **C2 — Tek Odak'ın dördüncü kanalı (D-080)** …
- ✅ **C3 — sipariş kuyruğu ölçüldü, üstlenme BAĞLAYICI oldu (D-081)** …
- ✅ **C4 — bardak kilidi ölçüldü ve açıldı (D-082 → D-083)** …
- ✅ **C5 — sim gerçeğe yaklaştırıldı (D-086)** …

## Faz İA — İŞ AKIŞI HIZLANDIRMA (3/3) ✅ — D-084
- ✅ **P1 — mantık kuruldu + hafıza kesimi.** …
- ✅ **P2 — `tools/olcum-lib.ts` + üç damga + `OLCUM=kisa|tam`.** …
- ✅ **P3 — kapanış otomasyonu:** …

## Faz D — META KATMAN (9/9) ✅
- ✅ **D1 — geç-oyun eğrisinin 20 dk ihlali ölçüldü ve ölçütün PROFİLİ sabitlendi (D-087)**
- ✅ **D2 — görev hattının kimliği sıra numarası olmaktan çıktı (D-088)** …
- ✅ **D3 — hedefler (koleksiyon) kuruldu; ödül YOĞUNLUKTAN geliyor, büyüklükten değil (D-089)**
- ✅ **D4 — hedef ödülünün KALIBI ölçüldü; sabit ₺ kalktı, KALICI GELİR ÇARPANI geldi (D-090)**
- ✅ **D5 — oyuncunun dünyasına kendi ızgarası; iki dünya ölçüldü (D-091)** …
- ✅ **D6 — İtibarın ödülü ÖLÇÜLDÜ; planın kolu elendi, taşıma hızı geldi (D-092)** …
- ✅ **D7 — Usta katmanı: ödeyen tek kanal MASA BAHŞİŞİ (D-093)**
- ✅ **D8 — Usta ve günlük görevin ETKİLEŞİMİ kuruldu (D-094)** *(tur adı `D7b`)* …
- ✅ **D9 — meta katmanın YIĞINI ölçüldü; D-087 KAPANDI, zincir borcu %20,1 KABUL (D-095)**

## Faz E — ARAYÜZ VE CİLA (4/5) 🔧
- ✅ **E1 — bilgi mimarisi + Görevler/Hedefler ekranı** (kuruluş turunda yapıldı; D-049…D-052)
- ✅ **E2 — duman testi `package.json`'a BAĞLANDI: `npm run duman`** …
- ✅ **E3 — ses SİSTEMİ kuruldu; `tick.ts`e DOKUNULMADI**
- ✅ **E4 — ses kaynağı seçildi: dosya değil KOD; motor büyütüldü (D-096)** *(tur adı `E3b`)*
- 🔧 **E5 — hareketli onboarding** · kod birleşti (5 adım, Atla) · 4 küçük görsel soru kullanıcıda

## Faz S — SANAT VE ARAYÜZ GEÇİŞİ (24/24) ✅ — her kalem ≈ 1 oturum — kullanıcı geri bildirimi 2026-09-09
- ✅ **S1 — pad ve yükseltme dili yeniden yazıldı** …
- ✅ **S2 — pad/modal etkileşimi kullanıcı testiyle düzeltildi (D-098)** …
- ✅ **S3 — mutfak KayKit'e geçti; ön hat da dahil (D-099)** …
- ✅ **S4 — duvar REDDEDİLDİ, mutfak zemini + bulaşık + aksesuarlar geçti (D-100)** …
- ✅ **S5 — dekorun sekiz türü KayKit'e geçti (D-101)** …
- ✅ **S6 — sokak görünen şeride indi · pencere duvara gömüldü · tente kondu (D-102)**
- ✅ **S6/② — kullanıcı testi: "duvardan ayrı duruyor" TEK sayıydı (D-103)** …
- ✅ **S7 — WC odası: kabin kapısı KayKit'e geçti, seviye mekânsal okunuyor, kayboluş örtüldü (D-104)**
- ✅ **S8 — giriş cephesi VİTRİN oldu; D-037 sekiz oturum sonra koda girdi (D-105)**
- ✅ **S17 — OYNANIŞ/GÖRSEL HATA TURU (D-115)** …
- ✅ **S18 — ARAYÜZ DOKUNUŞLARI (D-115b)** …
- ✅ **S19 — ÖLÇÜM + KARAR TURU (tur adı S19a), kod yazılmadı (D-116)** …
- ✅ **S20 — D-116'nın UYGULAMASI (tur adı S19b) · D-117** …
- ✅ **S21 — MUTFAK: sınır okunur oldu + çaycı salonun yükünü anlatıyor (tur adı S20) · D-118**
- ✅ **S22 — KADEMELİ MUTFAK: oda 6 kademeyle büyüyor (tur adı S21) · D-119** …
- ✅ **S9 — SES ASSETLERİ — BİTTİ (D-122) (D-096'nın kapsam sınırı açılıyor)** …
- ✅ **S10 — UI tasarım dili: ARAŞTIRMA + MAKET (D-106)** …
- ✅ **S11 — UI tasarım dili: DİL koda girdi (D-109)** …
- ✅ **S12 — UI tasarım dili: YAPI koda girdi (D-110)** …
- ✅ **S13 — yeni ücretsiz KayKit paketleri (D-111)** …
- ✅ **S14 — karakterler: PERSONEL (D-112)** …
- ✅ **S15 — müşteriler skinned + üç görsel kusur (D-113)** …
- ✅ **S16 — elde tepsi tutma (D-114)** …
- ✅ **S24 — YÜKSELTME TETİĞİ ARTIK ÇİZİLEN ÇERÇEVE · D-121** …
- ✅ **S23 — OK KENDİ BLOĞUNA GİRDİ, PANEL OYUNUN GÖVDESİNİ GÖSTERİYOR (tur adı S19c) · D-120**

## Faz R — GERİ BİLDİRİM TURLARI (4/4) ✅ — kullanıcının 2026-09-16 oturumu
- ✅ **R1 — görev şeridi (G-41…G-44)** …
- ✅ **R2 — mutfak yerleşimi + çarpışma (G-35…G-38)** …
- ✅ **R3 — HUD çerçeveleri (G-45…G-49)** …
- ✅ **R4 — çevre sanatı (G-50)** …

## Faz H — OYNANIŞ DÜZELTMELERİ (2/2) ✅ — her kalem ≈ 1 oturum
- ✅ **H1 — oynanış hataları (G-01 · G-02 · G-03)** …
- ✅ **H2 — yükseltme SIRASI** …

## Faz F — PAKETLEME VE YAYIN (6/8) 🔧
- ✅ **F2 — telefon yükü** …
- ✅ **F1 — kabuk + imza** (tur adı F1a) …
- ✅ **F3 — reklam (AdMob)** …
  · tur 2: altyapı koda indi — A1 8.1.0 · SDK sabit · çocuk kipi (AAID/Sandbox yok) · geçişli C1′ 3 dk · banner yok · D-149 · APK 11,24 MiB
  · F3b: ödüllü ödülü — 2× seviye/günlük/kısa yokluk · Usta günde 1 · video hakkı oranlı · Kat 1 −%4,5 · D-150 · `docs/odullu-raporu-f3b.md` · kalan: cihaz turu (gerçek dolgu/UMP) + gerçek AdMob kimliği
- ✅ **F4 — satın alımlar (RevenueCat)** *(tur adı F4a)* · başlangıç 100 💎 · paketler 25/60/150 (vitrin kapalı) · Reklamları Kaldır + günlük 10 💎 · geri yükle · D-152 · `docs/iap-raporu-f4a.md` · 💎 talebi 250 tavan bulundu
- ✅ **F7 — Play Games: bulut kaydı + başarımlar (XP)** *(tur adı F4b)* · kendi native eklentimiz (PGS v2) · daha ileri kayıt kazanır · 19 başarım / 1000 XP ödülsüz · kimlik girilene dek KAPALI · D-153 · `docs/play-games-kurulum.md` · kalan: Console kurulumu + gerçek cihazda giriş/bulut turu
- 🔧 **F8 — 💎 kozmetik vitrini + başlangıç paketinin kozmetiği** *(tur adı F4c)* · F4c-1 ✅ Kıyafet/Tepsi 💎 · Kurucu (K4) paketle · teklif ilk Usta sonrası · D-154 · fiyat TASLAK · F4c-2 ✅ dekor: 9 yuva bugünkü düzende (trafik %0) · sırt duvar profilinden (konsol/TV de düzeldi) · 3. Salon'a kadar kilitli · yılbaşı sol önde · D-155 · `docs/dekor-raporu-f4c2.md` · F4c-3 ✅ tabela: alınlığı dolduran levha + oyuncunun kafe adı (girişte bir kez, Ayarlar'dan), 💎 cephe yok, yükleniyor "Tea House Tycoon" · D-156 · `docs/tabela-raporu-f4c3.md` · mutasyon 11/11 · final K0 = K2 · F4c-4 ✅ dekor salondaki yerinde (çapraz uzak %25, oto kadraj) · teklif T3 · 14 metin + alım bildirimi/sesi/ödül kartı · D-157 · `docs/magaza-raporu-f4c4.md` · mutasyon 12/12 · duman 67/67
- ⏳ **F5 — mağaza vitrini + uyum** …
  · 2026-09-28 yayın sprinti (D-158): iOS önce, `com.mutlubadem.teahouse`, Codemagic · ASC kaydı + AdMob iOS + RevenueCat projesi kuruldu · mağaza taslağı artifact KfNEdtK71YzUupBjrvyxEj · 4 ajan dalı birleşti · ilk paket three'siz (1.633 → 396 kB) · tarama yüksekleri Y-16/17/23/25/34 ✅
  · 2026-09-28 (3.) D-159: ad her yerde Tea House Tycoon · ASC 5 IAP + metin + mor bantlı 24 görsel yüklendi · Codemagic uygulaması · gizlilik sitesi · ikon · iPad · i18n altyapı + UI sarıldı (config verisi sırada)
  · 2026-09-28 (4.) D-160: i18n bitti (Dil ayarı + bekçi + EN duman) · yükleme ekranı + iOS açılış görseli · Luckiest Guy · ASC App Privacy yayımlandı · → RevenueCat kuruldu → Codemagic derleme 1 → **iOS 1.0.0 + 5 IAP incelemeye gönderildi (17:06)**
  · 2026-10-03 D-161: Google Play teslim zip'i (PDF rehber + görseller + metinler) hazır · 2026-10-04 AdMob Android + RevenueCat goog_ girildi → `npm run play` → TAM zip kullanıcıya · kalan: arkadaş Play'e yükler + servis hesabı JSON'u → RC
  · 2026-10-07: Görevler sekmesi halkası yalnız hazır günlük ödülde (hat görevi bitişi bant kendisi kutlar) · Apple 10 gündür "Waiting for Review" → kullanıcı hızlandırılmış inceleme istedi
  · 2026-10-08: takılı iOS gönderimi geri çekildi → Codemagic build 2 (görev halkası dahil) + 5 IAP yeniden incelemeye gönderildi (15:22)
  · 2026-10-09: genel tarama (9 Opus ajan, kod yok) → Sprint A (mağaza/kayıp/perf) → B (ChatGPT tasarım turu) → C (UI) planı · D-162 · `docs/tarama-raporu-2026-10-09.md` · ASC: hâlâ Waiting for Review, hesap tarafı temiz
  · 2026-10-10: **Sprint A bitti** (4 Opus ajan): mağaza yeniden deneme + uzlaşma + kalıcı kimlik · reklam rıza/ATT + zaman aşımı · kalıcı kayıt + yedek · görev çift ödeme · perf P1 (kare −%36 / mağaza −%81) · Başlangıç geri yükleme kol A · D-163 · `docs/sprintler/sprint-A-defter.md` · Android 1.0.1 TAM zip · iOS parçaları `ios-1.0.1` dalında bekler
  · 2026-10-10 (2.): **Sprint B kısmi** — ekran envanteri (22 ekran) · 38 kozmetik küçük resmi + bekçi · UI kit kesim betikleri · mikrometin turu (16 metin, öğretici EN ≤ 25) · ChatGPT tasarım yönü 2 tur REDDEDİLDİ, mağaza cilası (imza korunarak) çizildi, kullanıcı turu durdurdu · D-164 · `docs/sprintler/sprint-B-plan.md` · vitest 1861
  · 2026-10-12: iOS hâlâ Waiting for Review (8 Eki gönderimi) → Apple'a "App Review Status" sorgusu gönderildi, vaka no 102994418818
  · 2026-10-13: **Sprint C tur 1** — ses arka planda susar (appStateChange) · mağaza: kayan ikonlu sekmeler, küçük resimli şerit, paket afişi/ızgarası · askılı tepsi tek elde · dekor arka planı sabit · Kurucu yeleği · açık ekranlar · ChatGPT cila + 2×16 ikon onaylandı · D-165 · `docs/sprintler/sprint-C-plan.md` · vitest 1861
  · 2026-10-13 (2.): **Sprint C tur 2 — ikonlar** · ChatGPT ızgaralarının asılları indirildi, 32 bitmap ikon (para/elmas/gezinme/sekmeler/paketler/yükseltme/görev fotoğrafı) · D-166 · vitest 1862 · duman 74/74
  · 2026-10-13 (3.): zemin rengi + Başlangıç afişi seçildi (Ametist · koyu mor ışınlı sandıklı afiş, 5 + 9 aday oyundan çekildi) · D-167 · kod sonraki oturumda
  · 2026-10-13 (4.): Ametist + afiş koda girdi (sandık sağ orta, alınmış hâl soluk renk, Ayarlar metni 4,8:1) · D-167 · kart sayıları koyu ton (S2, ≥ 4,5:1) · vitest 1862 · duman 74/74
  · 2026-10-14: ChatGPT revizesi tam ekranlara girdi — kontursuz kart + yumuşak gölge, beyaz geri, mor seçili sekme, kilitli SIRADA · D-168 · vitest 1862 · duman 74/74 · test APK kullanıcıda · Apple: bekle (geri çekme sırayı sıfırlar) · Play 1.0.2 (10002) AAB + TAM zip hazır
  · 2026-10-20: **iOS 1.0.0 yayında** → 1.0.3 (10003) iki platform: Android ikon + açılış Capacitor varsayılanından gerçeğe (D-169) · `ios-1.0.1` birleşti, iCloud yeteneği açıldı · Codemagic derlemesi yeşil (iCloud eklentisi ilk derlemede geçti) · Play AAB + zip masaüstünde · vitest 1862 · duman 74/74
  · 2026-10-21: App Store Header/Search tanıtım videoları — kare kare kayıt aracı (`tools/magaza-video.mjs`), header drone turu ✅, search 6 çekimli kesmeli (TR/EN işlenecek) · masa açılışında oyuncu kayar (D-171) · D-170 · `docs/magaza-tanitim-video-raporu.md` · vitest 1862 · duman 74/74 (ilk koşu q_coin kararsızlığıyla 16/23) · kullanıcı sonuçtan tam memnun değil → önce header araştırması
  · 2026-10-21 (2.): videolar tur 3 — header önden takip + açılan kamera · search 18 sn, beklemesiz, oyun kadrajı · geniş ekranda görev bandı sağa kayma hatası düzeldi (translate) + nav arası 8 px · vitest 1864 · duman 74/74 · **iOS 1.0.4 incelemede** (videolar + kök geliştirici adresi) · D-172
  · 2026-10-22: Liftoff + Unity AdMob bidding (iOS+Android, 4 grup, engelleme açık) · adaptörler + SKAdNetwork 161 · iOS 1.0.5 derlendi (incelemeye gönderilmedi) · Play 1.0.5 zip masaüstünde · D-173 · `docs/reklam-mediation-raporu.md` · vitest 1865
  · 2026-10-28: Play kapalı test (14 gün) aktiflik için 1.0.6 (10006) — kod değişikliği yok, yalnız sürüm; zip masaüstünde `TeaHouseTycoon-1.0.6-vc10006-GooglePlay.zip`
  · 2026-11-11: Play kapalı test 2. tur bitti → üretim erişimi başvuru formu cevapları (TR açıklamalı, EN metin) masaüstünde `TeaHouse-Uretim-Erisimi-Formu.txt`, arkadaş girecek
  · 2026-11-12: 1.0.7 arayüz turu — görev kartı ince hap (D-175) · zemin işareti beyaz kenarlık (D-176) · menülerde alt menü açık (D-177); adaylar canlı oyundan aynı kadrajda · vitest 1872 · duman 74/74 (q_coin kararsızlığı sık) · sıradaki: Firebase geri bildirim + analitik
  · 2026-11-12 (2.): duman q_coin kararsızlığı çözüldü (test yarışı: 2. müşteri geç servis + denetim lifetime'a bakıyordu → coinsCollected) · 18/18 yeşil · 2 mutasyon · vitest 1872 · duman 74/74
  · 2026-11-12 (3.): Firebase `tea-house-tycoon` — Ayarlar'da geri bildirim (Firestore REST, yalnız-ekle kuralı) + yerel analitik (görev/nokta/seviye olayları) · D-178 · vitest 1883 · duman 76/76 · kalan: gizlilik metni + ASC/Play veri beyanı → 1.0.7 derlemesi
  · 2026-11-12 (4.): gizlilik/destek sitesi + ASC App Privacy güncellendi · Firebase reklam sinyalleri kapalı · **iOS 1.0.7 (derleme 6) incelemede** · Play 1.0.7 zip masaüstünde (Data safety adımlı)
- ✅ **F6 — açılış ekranı + ekran yönü + yatay/tablet HUD** (F1b iki tur + tur 3) …

## Faz T — TUR SERİSİ: GERİ BİLDİRİM + PERFORMANS (13/13) ✅
- ✅ **T1 — onarım (G-78/79/77/69/70):** …
- ✅ **T2 — görev akışı · iki tur (T2a mantık D-134 · T2b görsel D-135)**
- ✅ **T4 — performans (G-80): şarj kanadı uygulandı, kasma kanadı T5'e devredildi.** …
- ✅ **T3 — denge (varyant kapısı, iki commit) · T8a'da kapandı** (K9/K10 → T8b)
- ✅ **T5 — nav (`findNavPath`) · iki tur: T5 kol + T5b tarayıcı A/B** …
- ✅ **T6 — izdiham / sürüklenme (G-91)** …
  · T6b tarayıcı ölçümü: kare ×1,15 (telefon) · bellek −%22 · izdiham kare hızına bağlı · masaüstü damgalı · `docs/izdiham-raporu-t6.md` §Performansa yansıması
- ✅ **T7 — banket ortadan büyür + ada-başı tek kademe + WC kabini elle çizildi (D-141)** · Kat 1 −%4,3 (eşikler aynı) · `docs/banket-raporu-t7.md`
- ✅ **T8 — zincir (G-86) + T3 denge + nokta kapısı + seviye ₺ + bardak havuzu · D-142** *(tur adı T8a)* · Kat 1 5,58 sa (−%7,7, eşikler temiz) · `docs/zincir-raporu-t8a.md` · vitest 1423
- ✅ **T10 — tezgâh arkası: pay 0,75 + personel arkada · leğen 10 sn toplu · Türk tost makinesi · D-143** *(tur adı T8b)* · geç oyun servis −%3 · `docs/tezgah-raporu-t8b.md` · vitest 1430 · F sorusu kapandı: A (D-144)
- ✅ **T9 — performans + kod: N2-kesin yol önbelleği (tick ×10, birebir) · g1 elendi (eski iyileşme sahteydi) · sıra kilidi düzeldi · lint 0 · D-145** *(tur adı T9a)* · telefon öykünmesi kare işi −%21,2 · `docs/performans-raporu-t9a.md` · vitest 1446
- ✅ **T11 — oynanış taraması: 34 bulgu, hat 30/50'de KİLİT (`q_tost5`) · D-146** *(tur adı T9b)* · `docs/tarama-raporu-t9b.md` · kod yazılmadı
- ✅ **T12 — mantık/kilit: q_tost5 kilidi açıldı · ok canlı masada · sıcak dönüş çevrimdışı · kayıt kilidi+derin birleştirme · Usta pad gibi · servis gövdeden (K5=G7) · D-147** *(tur adı T9c)* · köşe servisi %69,3 → %100 · `docs/servis-raporu-t9c.md`
- ✅ **T13 — arayüz/metin: para tek biçim · hat sonu günlük bant · Sv 2-4 "Harika!" · Çaycı/Seviye · ipucu/bildirim/dokunma düzeltmeleri · q_tost5 = 3 tost · D-148** *(tur adı T9d)* · elle 5 tost ort. 5,1 dk → 3 tost 2,7 dk · `docs/tost-raporu-t9d.md` · 10/10 mutasyon

## Kullanıcı geri bildirimleri
G-01…G-91 tam listesi + kullanıcının kendi cümleleri: `docs/geribildirim-oyun-testi-<tarih>.md` (09-09 · 09-16 · 09-17 · 09-18 · 09-21). Turlara dağılımı Faz T'de.

## Bilinen açık kalemler
- **`logic.test.ts` › "eşikleri doğru biçimler" bir kez kararsız düştü** (2026-09-24, tam takımda; tek başına 3/3, tam takım 2/2 yeşil). Test saf `fmt` + `toLocaleString`; kaynağı bulunmadı.
- **`outputMultByLevel` yok** — servis çıktı çarpanı basamak-başı değil merdiven-geneli …
- **Sim'de serbest oyun bloğu ölü kod** (D1 Bulgu 5).
- **Sim'in taşıma tavanı 4 masada fazla kötümser** (model 6,36 < ölçülen 7,53 müşteri/dk) …
- **`npm run pano`'nun günlük uyarısı yalnız TARİHE bakıyor** — aynı gün iki oturum kapanınca sessiz kalıyor.
- D-046 ④ kaba, ⑤ yok · sipariş nesnesi v1.1'de.
- Gölgenin telefondaki maliyeti ölçülmedi — **Faz F riski**.
- Bundle ~1.17MB (three.js) — Faz F'de kod-bölme.

## Sunum hazırlığı (STYLY, 2026-11-30)
- Yerleşim süreç arşivi yayında: maket v2-v15 · ölçü · oyun içi · Kat 2 turları tek sayfada · `docs/surec-arsivi/` · push sunuma kadar yok.
