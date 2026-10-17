![SEO Prompt Master](images/banner.png)

# Türkçe Rehber

Bu sayfa SEO Prompt Master'ı Türkçe olarak kısaca anlatır. Ayrıntılar için her bölümün sonundaki İngilizce sayfalara bakabilirsiniz. Depoda ayrıca daha uzun bir Türkçe kullanım rehberi de var: [`GUIDE.tr.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/GUIDE.tr.md).

---

## SEO Prompt Master nedir?

Google SEO'sunu, diğer arama motorlarını ve yapay zekâ yanıt motorlarını tek bir depoda toplayan bir araç seti:

| Parça | Ne işe yarar |
|---|---|
| **Denetim aracı** (`tools/seo-audit.mjs`) | Sitenizin robots.txt'ini, sitemap'ini ve sayfalarını gerçekten çeker; 100 üzerinden bir **SEO Puanı** ve bir **GEO Puanı** hesaplar. Her bulgu bir kurala (`docs/`) dayanır. |
| **Deploy kontrolü** (`tools/seo-smoke.sh`) | Her deploy'dan sonra çalışan, on saniyelik bir güvenlik kontrolü |
| **Ajan skill'i** (`install.sh`) | Projenize kurulur; kodlama ajanınıza "SEO denetimini çalıştır" demeniz yeterli olur |
| **Prompt kütüphanesi** | 8 kategoride 47 kopyala-yapıştır prompt (CSV olarak da var) |
| **Bilgi tabanı** (`docs/01`–`18`) | Google Search Central, web.dev ve diğer motorların resmî belgelerinden derlenmiş, kaynak gösterilmiş kurallar |

Hesap, API anahtarı ya da bağımlılık gerekmez. Denetim aracı için tek gereksinim **Node.js 18 veya üstü**.

### Neden işe yarar?

- **Gerçekten çalışır.** Kodu okumak projenin *ne yapmak istediğini* gösterir; sunucunun *ne döndürdüğünü* ise yalnızca bir istek gösterir. Araç, kod incelemesinin göremediği sorunları bulur: şablon bazında soft 404'ler, tek yönlü hreflang setleri, yönlendirmeye ya da `noindex` sayfaya işaret eden canonical'lar, `X-Robots-Tag` başlığıyla gelen `noindex`.
- **Sadece Google değil.** robots.txt, RFC 9309'a göre **24 tarayıcı** için ayrı ayrı çözülür: Googlebot, Bingbot, YandexBot, Applebot, DuckDuckBot, Baiduspider, Yeti (Naver), SeznamBot ve eğitim, yapay zekâ araması ve kullanıcı tetiklemeli olarak ayrılmış 16 yapay zekâ tarayıcısı. Bingbot'u yanlışlıkla engellemek P1'dir; çünkü Bing aynı zamanda DuckDuckGo, Yahoo ve Copilot'u besler.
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

| Araç | Sürüm | Kullanan |
|---|---|---|
| Node.js | 18 veya üstü | `seo-audit.mjs`, testler |
| Bash, curl, awk | herhangi | `install.sh`, `seo-smoke.sh` |
| Git | herhangi | depoyu klonlamak için |

> **Windows:** `install.sh` ve `seo-smoke.sh` dosyalarını Git Bash veya WSL'den çalıştırın. Denetim aracı (`npx …` ya da `node …\seo-audit.mjs`) PowerShell'de doğrudan çalışır.

### Yol A: kurulum yapmadan çalıştırın

```bash
node --version   # v18 veya üstü olmalı
npx github:umutxyp/Seo-Promt-Master --url https://siteniz.com --md seo-rapor.md
```

`npx` depoyu indirip denetçiyi çalıştırır; projenize hiçbir şey kurulmaz.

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

Betik, `.seo-prompt-master/` klasörünü (bilgi tabanı, promptlar, araçlar) ve her ajanın okuduğu giriş dosyasını oluşturur: `.claude/skills/seo-audit/SKILL.md`, `AGENTS.md`, `.cursor/rules/seo-prompt-master.mdc`, `GEMINI.md` ve `.github/copilot-instructions.md`. `AGENTS.md` ve `GEMINI.md` zaten varsa üzerine yazılmaz, sonlarına ekleme yapılır. Diğer giriş dosyaları varsa atlanır. Betiği tekrar çalıştırmak güvenlidir.

> **Not:** `install.sh`'yi SEO Prompt Master klasörünün içinde çalıştırmayın; betik hata verip durur. Her zaman kendi projenizin klasöründen çalıştırın.

**Güncelleme:** `cd ~/seo-prompt-master && git pull`, ardından projenizde `install.sh`'yi yeniden çalıştırın. `.seo-prompt-master/` yenilenir; mevcut giriş dosyalarına dokunulmaz (yenilemek için önce silin).

Ayrıntılar: [Installation](Installation)

---

## Yapılandırma

Ayar dosyası yoktur; her şey komut satırı bayraklarıyla verilir.

### `seo-audit.mjs` bayrakları

| Bayrak | Varsayılan | Açıklama |
|---|---|---|
| `--url <origin>` | *(zorunlu)* | Denetlenecek site. Şema yazmazsanız `https://` varsayılır. Yalnızca origin kullanılır. |
| `--max <n>` | `40` | En fazla kaç sayfa çekileceği (ana sayfa dahil) |
| `--concurrency <n>` | `4` | Paralel istek sayısı |
| `--timeout <ms>` | `20000` | İstek başına zaman aşımı |
| `--json <dosya>` | — | Makinece okunur rapor |
| `--md <dosya>` | — | İnsanca okunur Markdown rapor |
| `--404-paths "<a b>"` | — | Soft 404 için ayrıca yoklanacak şablon kökleri, ör. `"/blog /urunler"` |
| `--fail-on <seviye>` | `P1` | Hangi durumda `1` ile çıkacağı: `P1`, `P2` ya da `never` |
| `--user-agent <ua>` | seo-audit UA | User-Agent'ı değiştirir |
| `--insecure` | kapalı | Geçersiz TLS sertifikasını kabul eder (yalnızca staging) |
| `--quiet` | kapalı | Yalnızca özet satırını yazar |
| `--version` | — | Sürümü yazar |

**Çıkış kodları:** `0` sorun yok, `1` `--fail-on` seviyesinde ya da üstünde açık bulgu var (veya `--url` eksik), `2` geçersiz parametre.

### `seo-smoke.sh` ayarları

| Ayar | Varsayılan | Açıklama |
|---|---|---|
| İlk argüman | `http://localhost:3000` | Kontrol edilecek temel URL |
| `SEO_SMOKE_404_PATHS` | `/` | Soft 404 için yoklanacak, boşlukla ayrılmış şablon kökleri |

Tüm ayarlar ve sabit eşikler: [Configuration](Configuration)

---

## En önemli kullanım

### Raporu okumak

| Seviye | Anlamı | Ne yapmalı |
|---|---|---|
| **P1** | Tarama veya indeksleme engeli: sayfa hiç indekslenmeyebilir | Önce bunları düzeltin. Bir P1, o sayfanın puanını 60 ile sınırlar. |
| **P2** | İndekslenmiş ama yanlış temsil ediliyor | Sonra bunları |
| **P3** | Hijyen ve cila | Ortak bileşenlerden başlayarak toplu düzeltin |

- **SEO Puanı:** bulgulardan hesaplanan teknik arama hazırlığı. "Where the points went" tablosu, puanın hangi kategoride kaybedildiğini gösterir.
- **GEO Puanı:** yapay zekâ yanıt motorlarına hazırlık: açık bir yapay zekâ tarayıcı politikası, sunucuda render edilen içerik, çıkarılabilir yapı, `sameAs` içeren bir varlık ve SEO Puanı'nın %15'i.
- **"provisional"** etiketi, sitemap'in yalnızca bir kısmının örneklendiğini gösterir; `--max` değerini artırın.
- **Tarayıcı erişim tablosu:** arama motorlarından biri engellenmişse bu neredeyse her zaman bir hatadır. Yapay zekâ eğitim tarayıcısını engellemek ise meşru bir karardır.

Ayrıntılar: [Reading the Report](Reading-the-Report) · [Audit Tool](Audit-Tool)

### Ajanla denetim ve düzeltme (Yol B)

![START.md iş akışı](images/workflow.png)

| Faz | Ne olur | Yazdığı dosya |
|---|---|---|
| 0 Hazırlık | Framework, render modeli ve i18n tespit edilir; başlangıç için denetim aracı çalıştırılır | Stack raporu |
| 1 Keşif | **Her** route listelenir: `public-index`, `public-noindex` veya `private` | `ROUTES-INVENTORY.md` |
| 2 Denetim | İndekslenebilir her sayfada 9 maddelik kontrol | `SEO-AUDIT-PROGRESS.md` |
| 3 Önceliklendirme | Önce altyapı olmak üzere tek iş listesi; başlangıç puanları | (aynı dosya) |
| 4 Düzelt ve doğrula | Düzelt → typecheck → lint → build → yeniden çek → işaretle | (aynı dosya) |
| 5 Canlı sinyaller | İsteğe bağlı: bağlı bir MCP SEO aracıyla gerçek Core Web Vitals | (aynı dosya) |

- **Oturum yarıda kalırsa:** yeni bir oturumda *"SEO denetimine devam et"* deyin. İki ilerleme dosyası her şeyi tutar.
- **Sorduğu iş kararlarını yanıtlayın** (ör. "`/tools/x` indekslensin mi?" ya da yapay zekâ tarayıcı politikası).

Ayrıntılar: [Agent Workflow](Agent-Workflow)

### Deploy sonrası kontrol

```bash
SEO_SMOKE_404_PATHS="/ /blog /urunler" bash .seo-prompt-master/tools/seo-smoke.sh https://siteniz.com || rollback
```

CI örneği ve `--fail-on` seçimi: [Deployment](Deployment) · [Smoke Test](Smoke-Test)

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
| "bot-protection challenge" uyarısı | Cloudflare/Akamai/Imperva aracın isteğini engelledi; bu sayfalar puanlanmaz. Search Console → Ayarlar → Tarama istatistikleri'nde 403/503 artışına bakın ve doğrulanmış botlara WAF'ta izin verin. |
| "No sitemap URLs found" | robots.txt'de `Sitemap:` satırı yok ve `/sitemap.xml` bulunamadı; yalnızca ana sayfa denetlendi. |
| "You are already in the SEO Prompt Master repository." | `install.sh`'yi kendi projenizin klasöründen çalıştırın. |
| Smoke testte `/sitemap.xml → 404` | Betik tam olarak `/sitemap.xml` yolunu kontrol eder; sitemap'iniz başka bir yoldaysa bu satır başarısız olur. |

Tüm liste ve SSS: [Troubleshooting](Troubleshooting)

---

## Emeği geçenler ve katkı

SEO Prompt Master, **Umut Bayraktar** ([@umutxyp](https://github.com/umutxyp)) tarafından geliştirilir; Umut Bayraktar, **[Codeshare Technology](https://codeshare.me)**'nin kurucusu ve CEO'sudur. Proje MIT lisanslıdır.

Katkıda bulunmak isterseniz: her SEO iddiası resmî bir kaynakla desteklenmeli, değişiklikten sonra `npm test` çalıştırılmalıdır. Ayrıntılar: [Contributing](Contributing)

Bu proje işinize yaradıysa depoya **yıldız** vermeyi unutmayın.
