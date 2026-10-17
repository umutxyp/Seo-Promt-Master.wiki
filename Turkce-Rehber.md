![SEO Prompt Master](images/banner.png)

# Türkçe Rehber

Bu sayfa SEO Prompt Master'ı Türkçe olarak kısaca anlatır. Ayrıntılar için her bölümün sonundaki İngilizce sayfalara bakabilirsiniz. Depoda daha uzun bir Türkçe kullanım rehberi de var: [`GUIDE.tr.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/GUIDE.tr.md).

---

## SEO Prompt Master nedir?

Google SEO'sunu, diğer arama motorlarını ve yapay zekâ yanıt motorlarını tek bir depoda toplayan bir araç seti:

| Parça | Ne işe yarar |
|---|---|
| **Denetim aracı** (`tools/seo-audit.mjs`) | Sitenizin robots.txt dosyasını, sitemap'ini ve sayfalarını gerçekten çeker; 100 üzerinden bir **SEO Puanı** ve bir **GEO Puanı** hesaplar. Her bulgu bir kurala (`docs/`) dayanır. |
| **Deploy kontrolü** (`tools/seo-smoke.sh`) | Her deploy'dan sonra çalıştırılan, on saniyelik hızlı bir kontrol |
| **Ajan skill'i** (`install.sh`) | Projenize kurulur; kodlama ajanınıza "SEO denetimini çalıştır" demeniz yeterli olur |
| **Prompt kütüphanesi** | 8 kategoride 47 kopyala-yapıştır prompt (CSV olarak da var) |
| **Bilgi tabanı** (`docs/01`–`18`) | Google Search Central, web.dev ve diğer motorların resmî belgelerinden derlenmiş, kaynak gösterilmiş kurallar |

Hesap, API anahtarı ya da bağımlılık gerekmez. Denetim aracı için tek gereksinim **Node.js 18 veya üstü**.

### Neden işe yarar?

- **Yalnızca öneri vermez, gerçekten çalışır.** Kodu okumak projenin *ne yapmak istediğini* gösterir; sunucunun *ne döndürdüğünü* ise yalnızca bir istek gösterir. Araç, kod incelemesinin göremediği sorunları bulur: şablon bazında soft 404'ler, tek yönlü hreflang setleri, yönlendirmeye ya da `noindex` bir sayfaya işaret eden canonical'lar, `X-Robots-Tag` başlığıyla gelen `noindex`.
- **Sadece Google değil.** robots.txt, RFC 9309'a göre **24 tarayıcı** için ayrı ayrı çözümlenir: Googlebot, Bingbot, YandexBot, Applebot, DuckDuckBot, Baiduspider, Yeti (Naver), SeznamBot ve eğitim, yapay zekâ araması ve kullanıcı tetiklemeli olmak üzere üç gruba ayrılmış 16 yapay zekâ tarayıcısı. Bingbot'u yanlışlıkla engellemek P1 sayılır, çünkü Bing aynı zamanda DuckDuckGo, Yahoo ve Copilot'u da besler.
- **Sınırlarını açıkça söyler.** İçerik kalitesini, backlink'leri ve gerçek kullanıcı Core Web Vitals verisini ölçmez; bunu her raporda belirtir. Yüksek puan, teknik temelin sağlam olduğu anlamına gelir; sıralama garantisi değildir.

---

## Üç kullanım yolu

![Üç kullanım yolu](images/three-paths.png)

| Elinizde… | Kullanın | Ne alırsınız |
|---|---|---|
| Sadece bir URL | **Yol A**: denetim aracı | Yaklaşık bir dakikada puanlı bir rapor |
| Projenin kodu ve bir kodlama ajanı | **Yol B**: ajan skill'i | Denetim → önceliklendirilmiş iş listesi → kodda düzeltmeler → yeniden doğrulanmış puan |
| Belirli bir soru | **Yol C**: prompt kütüphanesi | O iş için hazır bir prompt |

---

## Kurulum

### Gereksinimler

| Araç | Sürüm | Ne için gerekli |
|---|---|---|
| Node.js | 18 veya üstü | `seo-audit.mjs`, `build-prompts-csv.mjs` ve testler |
| Bash, curl, awk | herhangi | `install.sh`, `seo-smoke.sh` |
| Git | herhangi | Depoyu klonlamak |

> **Windows:** `install.sh` ve `seo-smoke.sh` dosyalarını Git Bash veya WSL'den çalıştırın. Denetim aracı (`npx …` ya da `node …\seo-audit.mjs`) PowerShell'de doğrudan çalışır.

### Yol A: kurulum yapmadan çalıştırın

```bash
node --version   # v18 veya üstü olmalı
npx github:umutxyp/Seo-Promt-Master --url https://siteniz.com --md seo-rapor.md
```

`npx` depoyu indirip denetim aracını çalıştırır; projenize hiçbir şey kurulmaz.

### Yol B: projenize kurun

1. Depoyu bir kez klonlayın:
   ```bash
   git clone https://github.com/umutxyp/Seo-Promt-Master.git ~/seo-prompt-master
   ```
2. Denetlemek istediğiniz projenin klasörüne geçin ve kurulum betiğini çalıştırın:
   ```bash
   cd /projenizin/yolu
   bash ~/seo-prompt-master/install.sh
   ```
3. Ajanınıza şunu söyleyin: **"SEO denetimini çalıştır. Canlı site https://siteniz.com"** (ya da "dev sunucusunu başlat ve localhost'u kullan").

Betik, `.seo-prompt-master/` klasörünü (bilgi tabanı, promptlar, araçlar) ve her ajanın okuduğu giriş dosyalarını oluşturur: `.claude/skills/seo-audit/SKILL.md`, `AGENTS.md`, `.cursor/rules/seo-prompt-master.mdc`, `GEMINI.md` ve `.github/copilot-instructions.md`. `AGENTS.md` ve `GEMINI.md` zaten varsa üzerine yazılmaz, sonlarına bir bölüm eklenir (dosyada SEO Prompt Master zaten geçiyorsa olduğu gibi bırakılır). Diğer giriş dosyaları varsa atlanır. Betiği tekrar çalıştırmak güvenlidir.

> **Not:** `install.sh` betiğini SEO Prompt Master klasörünün içinde çalıştırmayın; betik hata verip durur. Her zaman kendi projenizin klasöründen çalıştırın.

**Güncelleme:** `cd ~/seo-prompt-master && git pull`, ardından projenizde `install.sh` betiğini yeniden çalıştırın. `.seo-prompt-master/` yenilenir; mevcut giriş dosyalarına dokunulmaz (onları da yenilemek için önce silin).

Ayrıntılar: [Installation](Installation)

---

## Yapılandırma

Ayar dosyası yoktur; her şey komut satırı bayrakları, bir ortam değişkeni ve bir konum argümanıyla verilir.

### `seo-audit.mjs` bayrakları

| Bayrak | Varsayılan | Açıklama |
|---|---|---|
| `--url <origin>` | *(zorunlu)* | Denetlenecek site. Şema yazmazsanız `https://` varsayılır. Yalnızca origin kullanılır: `https://siteniz.com/blog` verirseniz `https://siteniz.com` denetlenir. |
| `--max <n>` | `40` | En fazla kaç sayfa çekileceği (ana sayfa dahil) |
| `--concurrency <n>` | `4` | Paralel istek sayısı |
| `--timeout <ms>` | `20000` | İstek başına zaman aşımı |
| `--json <dosya>` | — | Makinelerin okuyacağı JSON raporu bu dosyaya yazar |
| `--md <dosya>` | — | İnsanların okuyacağı Markdown raporu bu dosyaya yazar |
| `--404-paths "<a b>"` | — | Soft 404 için ayrıca yoklanacak, boşluk ya da virgülle ayrılmış şablon kökleri, ör. `"/blog /urunler"` |
| `--fail-on <seviye>` | `P1` | Çıkış kodunun hangi durumda `1` olacağı: `P1`, `P2` (P1 ya da P2) veya `never` (hiçbir zaman) |
| `--user-agent <ua>` | seo-audit UA | User-Agent'ı değiştirir |
| `--insecure` | kapalı | Geçersiz TLS sertifikasını kabul eder (yalnızca staging) |
| `--quiet` | kapalı | Yalnızca özet satırını yazar |
| `--version` | — | Sürümü yazar |
| `--help` | — | Bayrak listesini yazar |

**Çıkış kodları:** `0`: `--fail-on` eşiğinde ya da üstünde açık bulgu yok. `1`: böyle bir bulgu var (ya da `--url` eksik). `2`: geçersiz parametre.

### `seo-smoke.sh` ayarları

| Ayar | Varsayılan | Açıklama |
|---|---|---|
| İlk argüman | `http://localhost:3000` | Kontrol edilecek temel URL (sondaki `/` silinir) |
| `SEO_SMOKE_404_PATHS` | `/` | Soft 404 için yoklanacak, boşlukla ayrılmış şablon kökleri |

Tüm ayarlar ve sabit eşikler: [Configuration](Configuration)

---

## Temel kullanım

### Raporu okumak

| Seviye | Anlamı | Ne yapmalı |
|---|---|---|
| **P1** | Tarama veya indeksleme engeli: sayfa hiç indekslenmeyebilir | Önce bunları düzeltin. Bir P1, o sayfanın puanını 60 ile sınırlar. |
| **P2** | İndekslenmiş ama yanlış temsil ediliyor | Ardından bunları düzeltin |
| **P3** | Bakım ve ince ayar | Ortak bileşenlerden başlayarak toplu düzeltin |

- **SEO Puanı:** bulgulardan hesaplanan teknik arama motoru hazırlığı. "Where the points went" tablosu, puanın hangi kategoride kaybedildiğini gösterir.
- **GEO Puanı:** yapay zekâ yanıt motorlarına hazırlığı ölçer. Bileşenleri: açık bir yapay zekâ tarayıcı politikası, sunucuda render edilen içerik, çıkarılabilir yapı, `sameAs` içeren bir varlık ve SEO Puanı'nın %15'i. robots.txt yapay zekâ tarayıcıları hakkında açık bir tutum almıyorsa GEO Puanı en fazla 60 olur.
- **"provisional"** etiketi, sitemap'in yalnızca bir kısmının örneklendiğini gösterir; `--max` değerini artırın.
- **Tarayıcı erişim tablosu:** arama motorlarından biri engellenmişse bu neredeyse her zaman bir hatadır. Yapay zekâ eğitim tarayıcısını engellemek ise meşru bir karardır; yapay zekâ arama tarayıcısını engellerseniz o ürün sizi kaynak olarak göstermez.

Ayrıntılar: [Reading the Report](Reading-the-Report) · [Audit Tool](Audit-Tool)

### Ajanla denetim ve düzeltme (Yol B)

![START.md iş akışı](images/workflow.png)

| Faz | Ne olur | Yazdığı dosya |
|---|---|---|
| 0 Hazırlık | Framework, render modeli ve i18n tespit edilir; başlangıç için denetim aracı çalıştırılır | Stack raporu |
| 1 Keşif | **Her** route listelenir ve `public-index`, `public-noindex` ya da `private` olarak sınıflandırılır | `ROUTES-INVENTORY.md` |
| 2 Denetim | İndekslenebilir her sayfada 9 maddelik kontrol | `SEO-AUDIT-PROGRESS.md` |
| 3 Önceliklendirme | Önce altyapı olmak üzere tek iş listesi; başlangıç puanları | (aynı dosya) |
| 4 Düzelt ve doğrula | Düzelt → typecheck → lint → build → yeniden çek → işaretle | (aynı dosya) |
| 5 Canlı sinyaller | İsteğe bağlı: canlı bir URL ve oturuma bağlanmış bir MCP SEO aracı varsa gerçek Core Web Vitals, canlı sayfa taraması ve sitemap kapsamı | (aynı dosya) |

- **Oturum yarıda kalırsa:** yeni bir oturumda *"SEO denetimine devam et"* deyin. İki ilerleme dosyası her şeyi tutar.
- **Sorduğu iş kararlarını yanıtlayın** (ör. "`/tools/x` indekslensin mi?" ya da yapay zekâ tarayıcı politikası).

Ayrıntılar: [Agent Workflow](Agent-Workflow)

### Deploy sonrası kontrol

```bash
SEO_SMOKE_404_PATHS="/ /blog /urunler" bash .seo-prompt-master/tools/seo-smoke.sh https://siteniz.com || rollback
```

`rollback` yerine kendi geri alma adımınızı yazın. CI örneği ve `--fail-on` seçimi: [Deployment](Deployment) · [Smoke Test](Smoke-Test)

### Tek bir prompt kullanmak (Yol C)

1. [Prompt kütüphanesini](Prompt-Library) açıp bir kategori seçin.
2. İhtiyacınız olan promptun `text` bloğunu kopyalayın.
3. Her `{{değişken}}` yerine kendi bilginizi yazın ve herhangi bir asistana yapıştırın.

> **İpucu:** Promptlar İngilizcedir; yapay zekâ asistanları bunları sorunsuz anlar. Yanıtı Türkçe almak için promptun sonuna **"Yanıtını Türkçe ver."** ekleyin.

---

## Sık karşılaşılan sorunlar

| Sorun | Çözüm |
|---|---|
| Her URL "no response" görünüyor | `node --version` 18 veya üstü mü? Site bu makineden erişilebilir mi? Gerekirse `--timeout 60000`. |
| "bot-protection challenge" uyarısı | Cloudflare, Akamai, Imperva gibi bir hizmet aracın isteğine sayfa yerine bir doğrulama ekranı döndürdü; bu sayfalar puanlanmaz. Search Console'da Ayarlar → Tarama istatistikleri bölümünde 403/503 artışına bakın ve doğrulanmış botlara WAF'ta izin verin. |
| "No sitemap URLs found" | robots.txt dosyasında `Sitemap:` satırı yok ve `/sitemap.xml` bulunamadı; yalnızca ana sayfa denetlendi. |
| "You are already in the SEO Prompt Master repository." | `install.sh` betiğini kendi projenizin klasöründen çalıştırın. |
| Smoke testte `/sitemap.xml → 404` | Betik tam olarak `/sitemap.xml` yolunu kontrol eder; sitemap'iniz başka bir yoldaysa bu satır başarısız olur. |

Tüm liste ve SSS: [Troubleshooting](Troubleshooting)

---

## Emeği geçenler ve katkı

SEO Prompt Master'ı, **[Codeshare Technology](https://codeshare.me)**'nin kurucusu ve CEO'su **Umut Bayraktar** ([@umutxyp](https://github.com/umutxyp)) geliştiriyor ve sürdürüyor. Proje MIT lisanslıdır.

Katkıda bulunmak isterseniz: her SEO iddiası resmî bir kaynakla desteklenmeli, değişiklikten sonra `npm test` çalıştırılmalıdır. Ayrıntılar: [Contributing](Contributing)

Bu proje işinize yaradıysa depoya **yıldız** vermeyi unutmayın.
