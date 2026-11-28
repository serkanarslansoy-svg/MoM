# CLAUDE.md — MoM (FIAT 500 Meeting Minutes)

Bu dosya, bu projede çalışacak her Claude oturumunun **hafızasıdır**. Claude hesabı,
oturum veya makine değişse bile proje bilgisi burada kalır. Kodu okumadan önce bu
dosyayı baştan sona oku. Önemli bir karar alındığında, kullanıcı bir tercih
belirttiğinde veya bir iş bittiğinde **bu dosyayı güncelle ve commit'le**
(bkz. "Bu dosyanın bakımı").

Son güncelleme: 2026-11-28

---

## 1. Kullanıcı ve iletişim

- **Kullanıcı: S. Arslansoy**, Martur Italy (Torino), **PDM – Product Development
  Manager**. FIAT 500 koltuk (seating) projelerinde çalışıyor.
  GitHub hesabı: `serkanarslansoy-svg`.
- **Dil:** Kullanıcı Türkçe yazar (kısa, gündelik, yazım hatalı mesajlar:
  "düEnle" = düzenle, "yazıcıya dök" = yazıya dök). **Her zaman Türkçe cevap ver.**
  Kod, commit mesajları ve README İngilizce.
- **Teknik seviye:** Kullanıcı yazılımcı değil. GitHub ayarlarını adım adım, tam
  menü yollarıyla anlat (ör. "Settings → Pages → Source → GitHub Actions"). Uzun
  teknik açıklama yerine ne yapması gerektiğini söyle.
- **Tarz:** Hızlı karar verir, kısa cevap ister. Bir şey yanlış gittiğinde sert
  tepki verebilir; özür dile, düzelt, uzatma.
- Toplantılar **İtalyanca**, bazen **İngilizce**. Uygulama arayüzü **Türkçe**,
  tutanak çıktısı **İtalyanca + İngilizce**.

## 2. Bu uygulama ne?

Fabrikada her sabah yapılan, ~15 kişilik, farklı departmanların katıldığı
**~30 dakikalık toplantıyı** telefonla kaydedip **toplantı tutanağına (MoM)**
dönüştüren bir **PWA** (telefona kurulabilen web uygulaması).

Kullanıcının verdiği gereksinimler (değiştirmeden önce sor):

| Konu | Karar |
|---|---|
| Kayıt cihazı | **Masanın ortasında tek telefon, telefonun kendi mikrofonu.** AirPods/harici mikrofon fikri konuşuldu ve **reddedildi** (bkz. §10). Mikrofon seçici veya Bluetooth uyarısı **eklenmedi**, kullanıcı istemedi. |
| Ortam | Üretim alanının yanında, **gürültülü**. |
| Konuşmacı ayrımı | **Gerek yok.** Sadece konular. |
| Çıktı dili | **İtalyanca + İngilizce** (önce IT, sonra EN). |
| Çıktı biçimi | Uygulama içinde **kopyalanabilir metin**. Şablon yoktu, biz oluşturduk (§6). |
| Arama | Geçmiş toplantılarda **arama** isteniyor (yapıldı). |
| Aksiyon takibi | **İstenmiyor.** Sadece kayıt + tutanak. |
| Veri | Mümkünse **cihazda** kalsın. Bulut gerekiyorsa sadece şirketin **Microsoft** bulutu. |
| Kullanıcı | Sadece S. Arslansoy kullanır, çıktıyı kendisi dağıtır. |
| Bütçe | **Sıfır.** Her şey ücretsiz olmalı. |
| Uygulama | **Ayrı, bağımsız bir uygulama** (timeline_Tracker'ın parçası değil). |

## 3. Mimari kararlar ve nedenleri

- **Yazıya dökme cihazda (Whisper, transformers.js).** Word Online "Yazıya dök"
  özelliği ayda yalnızca **300 dakika** yüklenen ses kabul ediyor (Microsoft
  destek sayfası, Ekim 2026). Günlük 30 dk × ~22 gün = ~660 dk, yetmez. Word yolu
  sadece yedek olarak arayüzde duruyor ("Word ile yazıya dök" katlanır bölümü).
- **Tutanağı Microsoft 365 Copilot Chat yazar**, kopyala-yapıştır ile. Kurumsal
  hesapla ücretsiz ve şirket verisi koruması altında. Uygulama hazır komutu
  (prompt) üretir, kullanıcı Copilot'a yapıştırır, cevabı geri yapıştırır,
  uygulama ayrıştırıp gösterir. Hiçbir API anahtarı yok, hiçbir sunucu yok.
- **Tek dosya:** Uygulamanın tamamı `index.html` içinde (CSS + JS + worker ve
  worklet kaynakları gömülü). Neden: Chrome, `file://` ile açılan sayfalarda
  **modül worker**'ı ve **blob: URL worklet**'i başlatmıyor. Kullanıcı uygulamayı
  bilgisayarda dosya olarak açtığında yazıya dökme çalışmamıştı. Çözüm (§5).
- **Barındırma:** GitHub Pages (ücretsiz, repo herkese açık olmalı). Kayıtlar ve
  tutanaklar GitHub'a **gitmez**, sadece uygulamanın kodu orada.

## 4. Dosyalar

```
index.html                 Uygulamanın tamamı
  <script type="text/plain" id="asrWorkerSrc">   Whisper worker kaynağı (classic worker)
  <script type="text/plain" id="recWorkletSrc">  16 kHz kayıt AudioWorklet kaynağı
  <script type="module">                         Uygulama mantığı
sw.js                      Service worker: offline önbellek + COOP/COEP başlıkları
manifest.webmanifest       PWA: "FIAT 500 Meeting Minutes", kısa ad "MoM"
logo.png                   MARTUR ITALY logosu (şeffaf PNG, kullanıcı verdi, 900px)
img/header-art.jpg         Başlık ortasındaki deri koltuk + kırmızı şerit görseli
img/seat-icon.jpg          Sol üstteki koltuk ikonu karosu
icons/                     PWA ikonları (koyu zemin, kâğıt + amber mikrofon), PIL ile üretildi
.github/workflows/pages.yml  main'e her push'ta GitHub Pages'e yayın
README.md                  İngilizce kullanım kılavuzu
CLAUDE.md                  Bu dosya
```

`img/header-art.jpg` ve `img/seat-icon.jpg`, kullanıcının gönderdiği başlık
görselinden (2172×724 PNG, bant y=276–416) kırpıldı: ikon `crop(0,280,186,414)`,
sanat `crop(842,280,1520,414)`.

## 5. Teknik ayrıntılar

### Kayıt
- `getUserMedia({audio:{channelCount:1, echoCancellation:false, noiseSuppression:settings.ns, autoGainControl:true}})`.
  Gürültü azaltma varsayılan **kapalı** (uzaktaki konuşmacıları bozabilir).
- AudioWorklet (`pcm16k-recorder`) sesi **16 kHz mono Int16**'ya indirger, 0,5 sn
  paketler halinde gönderir, 0,1 sn'de bir seviye (dalga formu için) yollar.
- Her **10 sn**'de bir parça IndexedDB `chunks` deposuna yazılır. Uygulama
  çökerse açılışta parçalar birleştirilip kayıt **kurtarılır**.
- Durdurunca parçalar tek **WAV** (`riunione_YYYY-MM-DD_HHMM.wav`) olur, `audio`
  deposuna yazılır. 30 dk ≈ 58 MB.
- Worklet yükleme: önce blob: URL, olmazsa **data: URL** (file:// için).
- **Screen Wake Lock** kayıt boyunca istenir, sayfa görünür olunca yeniden istenir.
  AudioContext askıya alınırsa kullanıcıya uyarı gösterilir.
- Duraklat/devam var. Telefon kilitlenirse kayıt durur, uygulama bunu engelleyemez.

### Ses dosyası içe aktarma
- `OfflineAudioContext(1,1,16000).decodeAudioData` (olmazsa 48000 + JS ile
  yeniden örnekleme). MP3/M4A/WAV. Kullanıcının iPhone Ses Notları kaydı
  (AAC m4a, 48 kHz mono) gerçek tarayıcılarda çözülür.
- **Not:** Playwright'ın Chromium'u AAC çözemez (açık kaynak derleme). Testte
  m4a'yı önce `ffmpeg -i x.m4a -ac 1 -ar 48000 x.wav` ile çevir.

### Yazıya dökme (Whisper)
- `asrWorkerSrc` **classic worker** olarak blob: URL'den başlatılır ve
  transformers.js'i `import("https://cdn.jsdelivr.net/npm/@huggingface/transformers@3.7.1")`
  ile yükler. **Modül worker'a geri çevirme**: file:// açılışını bozar.
- Model önbelleği: Cache Storage (`transformers-cache`); yoksa IndexedDB
  `verbale-models` (özel cache, `env.useCustomCache`).
- Model ön ayarları (ayarlardan seçilir, varsayılan `auto`):
  - `turbo`: `onnx-community/whisper-large-v3-turbo`, WebGPU, q4/q4, ~760 MB
  - `small`: `onnx-community/whisper-small`, wasm, q8/q8, ~250 MB
  - `base`: `onnx-community/whisper-base`, wasm, q8/q8, ~80 MB
  - `auto`: **bilgisayar + WebGPU → turbo; telefon/tablet → small**.
    Telefonda WebGPU olsa bile turbo seçilmez (bellek yetmez, çöker; Ekim 2026'da
    bu hata yüzünden telefonda çalışmıyordu).
  - Yükleme başarısız olursa otomatik küçüğe iner: turbo → small → base.
- Ses 20–30 sn'lik parçalara, sona yakın en sessiz anda bölünür; çok sessiz
  parçalar atlanır. Dil varsayılan `italian` (ayarlardan "otomatik" seçilebilir).
- Temizlik: altyazı halüsinasyonları (`sottotitoli`, `amara.org`, `qtss`, …),
  tekrar döngüleri ("X X X" → "X […]") ve `[Musica]`, `(applausi)` gibi ses
  etiketleri silinir.
- Hız (test makinesi, tek çekirdek wasm): small modelle ~kayıt süresi kadar.
  Kullanıcıya önerilen: **telefonda kaydet, bilgisayarda "Ses dosyası içe aktar"
  ile yazıya dök.**

### Copilot komutu ve tutanak biçimi
- Komut (İngilizce) şunları içerir: tesis adı (`settings.plant`, varsayılan
  "Martur Italy – Torino"), departman sırası, kurallar ve **tam şu biçim**:

```
=== ITALIANO ===
VERBALE RIUNIONE MATTUTINA – GG/AA/YYYY
## PRODUZIONE
- <argomento>
  Stato: …
  Decisione: …
  Azione: … (Resp.: …, Entro: …)
## PUNTI CRITICI           (sadece acil bir şey varsa)
=== ENGLISH ===
DAILY MORNING MEETING MINUTES – GG/AA/YYYY
## PRODUCTION
- <topic>
  Status: … / Decision: … / Action: … (Owner: …, Due: …)
```

- Komut 12.000 karakteri geçerse "transkripti dosya olarak ekle + kısa komut"
  seçeneği çıkar.
- Ayrıştırıcı toleranslıdır: `**=== ITALIANO ===**`, `### BAŞLIK`, `**kalın**`,
  `•`/`*`/`1.` madde işaretleri, girintili alanlar. Kopyalanan metin markdown'sız
  düz metindir (`• konu`, `   Stato: …`).
- Varsayılan departmanlar (**yer tutucu**, gerçek liste kullanıcıdan
  alınmadı): Produzione, Qualità, Manutenzione, Logistica, Acquisti,
  Pianificazione, Ingegneria, HSE. Ayarlardan değiştirilebilir.

### Depolama
- IndexedDB `verbale-db` v1: `meetings` (keyPath `id`), `audio` (anahtar =
  toplantı id, değer = Blob), `chunks` (keyPath `[mid, seq]`, index `mid`).
- Toplantı nesnesi: `{id:"m<epoch ms>", date:"YYYY-MM-DD", createdAt, updatedAt,
  durationSec, hasAudio, audioName, transcript, minutes, promptCopied}`.
- localStorage: `verbale.settings`, `verbale.active` (açık toplantı),
  `verbale.current` (gösterilen tutanak). sessionStorage: `verbale.coi`.
- Ayarlar: departmanlar, tesis adı, model, dil, gürültü azaltma, ses dosyalarını
  otomatik silme (hiç / 7 / 30 gün; metinler silinmez), JSON yedek al/yükle.
- `navigator.storage.persist()` istenir.
- Depo ve anahtar adlarında "verbale" geçmesinin nedeni: uygulamanın ilk adı
  "Verbale Mattutino" idi. **Değiştirme**, kullanıcının kayıtlı verisi kaybolur.

### Service worker (`sw.js`)
- Önbellek adları `verbale-` ile başlar. **Bir varlık dosyası eklendiğinde/
  değiştiğinde `VERSION`'u artır** (şu an `verbale-v6`) ve `SHELL` listesini güncelle.
- Aynı kaynaktan gelen yanıtlara `Cross-Origin-Opener-Policy: same-origin` ve
  `Cross-Origin-Embedder-Policy: credentialless` ekler → `crossOriginIsolated`
  olur → wasm çok çekirdekli çalışır. İlk ziyarette sayfa bir kez yenilenir.
- SW sadece `https:` üzerinde kayıt edilir (localhost'ta değil; test için §8).

## 6. Tasarım (kullanıcının şablonu — değiştirme)

Kullanıcı kendi "FIAT 500 SEATING PLM" uygulamasının ekran görüntüsünü ve ayrıca
bir başlık bandı görseli verdi; tasarım bunlara birebir uyduruldu.

- **Yalnızca koyu tema.** Lacivert zemin `#0a0f1c`, yan menü `#0c1322`, panel
  `#0f1729`, çizgi `#243049`, mavi vurgu `#7fb0ff`, birincil düğme `#2d6cf0`,
  kırmızı `#e5303a` / başlık çizgisi `#e70009`, yeşil `#5fd38a`, amber `#f2b33d`.
- Yazı tipleri: **Noto Sans** + **Noto Sans Mono** (Google Fonts). Etiketler mono,
  büyük harf, harf aralıklı.
- **Başlık bandı (sabit, ayar değil):**
  sol koltuk ikonu · **FIAT 500** | MEETING MINUTES · ortada koltuk görseli ·
  MARTUR ITALY logosu · **S. Arslansoy / PDM** · ayarlar düğmesi.
  - ⚠️ **"S. Arslansoy" ve "PDM" sabit kodludur.** Bir kez ismi ayara çevirip
    varsayılanı boş bıraktığımda kullanıcı çok kızdı ("sen ne siliyon benim
    adımı"). **Adı asla kaldırma, değiştirme veya ayara taşıma.**
  - "PDM" üzerine gelince `title="Product Development Manager"` görünür.
    ("BOM yayını" yazmayacak, kullanıcı düzeltti.)
  - Başlık/ad/görev için **ayar alanı yok**, kullanıcı kaldırttı.
- Masaüstü (≥1024px): sol menü (Toplantı, Tutanak, Arşiv, Ayarlar) + aranabilir
  toplantı listesi. Telefon: alt sekmeler, sıkıştırılmış başlık (görsel ve ad
  gizli, "MEETING MINUTES" küçük).
- Tutanak ekranı: sayı kutuları (Reparto, Argomenti, Azioni, Punti critici,
  Durata), departman/konu tablosu, IT+EN / IT / EN seçimi, Kopyala, Paylaş,
  Düzenle, Transkript.
- ⚠️ **İtalyanca büyük harf metinlere `lang="it"` koy.** Sayfa `lang="tr"`
  olduğu için CSS `text-transform: uppercase` "i" harfini "İ" yapıyor
  ("AZİONİ" hatası).

## 7. Yayın (GitHub Pages) — DURUM

- Repo: https://github.com/serkanarslansoy-svg/MoM (**public**, varsayılan dal `main`).
- Hedef adres: **https://serkanarslansoy-svg.github.io/MoM/**
- **2026-11-28 itibarıyla adres 404 — Pages henüz açılmadı.**
  - Repo önce private idi; ücretsiz hesapta private repoda Pages yok. Kullanıcı
    public yaptı.
  - "Deploy from a branch" seçeneğini aktif edemedi.
  - `.github/workflows/pages.yml` eklendi; ilk çalıştırma `configure-pages`
    adımında "Resource not accessible by integration" ile düştü, çünkü
    iş akışı Pages'i kendisi açamıyor.
  - **Kalan adım (kullanıcı yapacak):** Settings → Pages → Build and deployment →
    **Source: GitHub Actions**. Sonra iş akışını yeniden çalıştır
    (Actions → "Deploy to GitHub Pages" → Re-run, ya da `main`'e bir push).
  - Hâlâ gri/kilitliyse kullanıcıdan o sayfanın ekran görüntüsünü iste.
- Kurulum: iPhone → **Safari** → Paylaş → Ana Ekrana Ekle. Android → Chrome →
  ⋮ → Uygulamayı yükle.
- Pages açılana kadar geçici yol: GitHub'dan ZIP indir, `index.html`'i
  bilgisayarda Chrome ile aç (file:// destekleniyor; telefona kurulum için web
  adresi şart).

## 8. Test tarifi (bulut konteynerinde)

```bash
# Statik sunucu
cd /home/user/mom && npx http-server -p 8091 -s -c-1 . &
# Chromium: /opt/pw-browsers/chromium, Playwright: /opt/node22/lib/node_modules/playwright/index.mjs
```

- **Proxy:** Chromium'a sadece HTTPS için proxy ver:
  `--proxy-server=https=127.0.0.1:<PORT>` (PORT = `$HTTPS_PROXY`'den; **oturumlar
  arasında değişir**). `--proxy-server=$HTTPS_PROXY` + `<-loopback>` kullanma:
  localhost isteklerini de proxy'ye yollar ve 405 alırsın. Context'e
  `ignoreHTTPSErrors: true`.
- Sahte mikrofon: `--use-fake-device-for-media-stream --use-fake-ui-for-media-stream
  --use-file-for-fake-audio-capture=<wav>` + `grantPermissions(["microphone"])`.
- Hızlı test için `localStorage.setItem("verbale.settings", JSON.stringify({model:"base"}))`.
- **Canlıya benzer test** (SW + COOP/COEP): kopyada
  `location.protocol === "https:"` koşuluna `|| location.hostname === "localhost"`
  ekle; `crossOriginIsolated` true olmalı.
- **file:// testi:** `page.goto("file:///home/user/mom/index.html")`, içe aktar,
  yazıya dök, canlı kayıt.
- Test sesleri: İtalyanca MINDS-14 (`datasets-server.huggingface.co/rows?dataset=PolyAI%2Fminds14&config=it-IT&split=train`,
  satırlardaki `audio[0].src`), ffmpeg ile birleştirip `anoisesrc` ile gürültü
  eklendi. Wikimedia 429, archive.org kopuk bağlantı verdi.
- Kullanıcının gerçek test kaydı: "Martur_Italy_2_3187.m4a" (57 sn, iPhone,
  İtalyanca ofis üzerine bir metin). Small modelle iyi sonuç verdi.
- Her değişiklikten sonra kontrol et: konsol/pageerror yok; telefon (390px) ve
  masaüstü (1440px) ekran görüntüsü; başlıkta taşma yok.

## 9. Geçmiş (kronolojik)

1. **Ekim 2026:** Planlama soruları → önizleme artifact'ı (claude.ai) → PWA
   `timeline_Tracker/verbale/` altında yapıldı.
2. Kullanıcının PLM ekran görüntüsüne göre koyu Martur tasarımı; şeffaf logo;
   FIAT 500 başlık bandı; ad "S. Arslansoy", görev "PDM".
3. Kullanıcı **MoM** reposunu verdi → uygulama repo köküne taşındı, `main`'e
   push edildi. `timeline_Tracker`'daki `claude/verbale-pwa` dalı (hiç push
   edilmemişti) kullanıcının isteğiyle **silindi**. timeline_Tracker'a dokunulmadı.
4. `[Musica]` etiketleri temizlendi.
5. Telefonda otomatik büyük model seçimi hatası düzeltildi (mobilde small).
6. Kullanıcı bilgisayarda Chrome'da dosya olarak açtı, yazıya dökme çalışmadı →
   worker/worklet gömüldü, classic worker + dynamic import, data: URL worklet.
7. Repo public yapıldı; Pages iş akışı eklendi; Pages hâlâ kapalı (§7).

## 10. Konuşulan ve reddedilen / ertelenen fikirler

- **AirPods'u masanın iki ucuna koymak:** Olmaz — aynı anda tek kulaklık
  mikrofonu çalışır, uzak sesi bastırır, bağlıyken telefon mikrofonunu devre
  dışı bırakır. Kullanıcı: "kalsın telefonun mic kullansın". Toplantıda AirPods
  bağlı olmamalı.
- **USB konferans mikrofonu** (Jabra Speak 510, Anker PowerConf) önerildi; bütçe
  yok, ileride gündeme gelebilir.
- **Mikrofon seçici / Bluetooth uyarısı:** Önerildi, kullanıcı istemedi.
- **Ayarlar sayfasının tamamen kaldırılması:** Kullanıcı sadece başlık ayarlarını
  kaldırttı; geri kalanının kalıp kalmayacağı sorulmuş, net cevap yok. Şimdilik
  duruyor.
- **Ücretli bulut transkripsiyonu / Groq / Gemini:** Bütçe ve şirket verisi
  nedeniyle seçilmedi.
- **Ekran kilidi:** Uygulama Wake Lock kullanıyor. iPhone'da sorun olursa
  geçici çözüm: Ayarlar → Ekran ve Parlaklık → Otomatik Kilit → Hiçbir Zaman.
- **GDPR:** İtalya'da katılımcılar kayıttan haberdar edilmeli (kullanıcıya
  söylendi).

## 11. Açık işler

- [ ] GitHub Pages'i açtır (Source: GitHub Actions) ve adresin 200 döndüğünü,
      güncel `index.html`'in (`asrWorkerSrc` içeriyor) yayında olduğunu doğrula.
- [ ] Gerçek telefonda uçtan uca test (kullanıcının telefonu iPhone mu Android mi
      **bilinmiyor**, sorulmadı/cevaplanmadı).
- [ ] Gerçek departman listesini kullanıcıdan al, varsayılanı güncelle.
- [ ] İlk gerçek fabrika toplantısından sonra transkript kalitesini değerlendir
      (gürültü azaltma açık/kapalı, small vs. bilgisayarda turbo).

## 12. Çalışma kuralları

- Commit mesajları İngilizce, açıklayıcı; mevcut trailer'ları (Co-Authored-By,
  Claude-Session) kullan. Commit/PR/kod içine model adı yazma.
- MoM'da doğrudan `main`'e push edildi (kullanıcı repoyu bu iş için verdi ve
  Pages `main`'den yayınlıyor). Büyük/riskli değişiklikte önce sor.
- Kullanıcının kişisel e-posta adresi gibi özel bilgileri bu dosyaya veya repoya
  yazma (repo public).
- Kullanıcıya "çalışıyor" demeden önce test et (§8); test edilmeyeni açıkça söyle.
- Kullanıcıya dosya yolu veya teknik terim yığını yerine yapacağı adımı söyle.

## 13. Bu dosyanın bakımı

- Her oturumun sonunda (veya önemli bir karar/tercih/iş bittiğinde) §1, §6, §7,
  §9, §10, §11'i güncelle, en üstteki tarihi değiştir ve commit'le.
- Kullanıcı bir şeye kızdıysa veya bir şeyi düzelttiyse, nedenini buraya yaz ki
  bir sonraki oturum aynı hatayı yapmasın.
