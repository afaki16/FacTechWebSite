# FacTech Web Sitesi

Statik site, Vercel üzerinde yayınlanır (derleme adımı yok). Arama motorları ve yapay zekâ botları
içeriği JavaScript çalıştırmadan okuyabilsin diye tüm metin düz HTML'dedir.

| Yol | İçerik |
|---|---|
| `/` (`index.html`) | Türkçe ana sayfa (varsayılan, `x-default`) |
| `/en/` (`en/index.html`) | İngilizce ana sayfa |
| `/bot/`, `/en/bot/` (`bot/index.html`, `en/bot/index.html`) | SiteRadarBot bilgi sayfası (botun ne yaptığı, robots.txt, nasıl engellenir). SiteRadar'ın User-Agent'ındaki adres (`Audit:BotInfoUrl`) |
| `assets/css/site.css` | Tüm stiller (açık tema, logodaki lacivert → turkuaz geçiş), animasyonlar |
| `assets/fonts/` | Plus Jakarta Sans (theetify.com ile aynı, kendi sunucumuzdan; OFL lisansı) |
| `assets/js/site.js` | Kayarak belirme, dönen kelime, hero eğim efekti, dil tercihi |
| `assets/img/` | Logo işareti, kurucu fotoğrafı, `projects/` altında ürün/uygulama logoları |
| `robots.txt`, `sitemap.xml` | Arama motorları |
| `llms.txt` | Yapay zekâ asistanları için şirket özeti |
| `og-image.png` | Sosyal medya paylaşım görseli (1200×630) |
| `vercel.json` | Yönlendirmeler, güvenlik başlıkları, önbellek |

Koyu tasarım, tasarım aracından dışa aktarılan JavaScript bundle'ından (commit `6fdfbbb`) statik HTML'e
dönüştürüldü; sayfa düzeni büyük ölçüde satır içi (`style="..."`) stillerde durur.

İçerik değiştiğinde güncellenmesi gereken yerler: iki HTML sayfası, her sayfadaki JSON-LD bloğu
(`<script type="application/ld+json">`), `llms.txt` ve `sitemap.xml` içindeki `lastmod`.
