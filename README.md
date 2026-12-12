# imarda.ai bağlayıcısı

Claude, ChatGPT, Gemini ve MCP destekleyen diğer yapay zekâ asistanlarını [imarda.ai](https://imarda.ai) bölge verisine bağlar. Türkiye'de arsa ve arazi alacak kişiler için il, ilçe ve mahalle düzeyinde m² fiyatı, nüfus, şehrin büyüme yönü, yapılaşma senaryosu, devlet ve özel sektör yatırımları ile TOKİ ve Milli Emlak'ın satışa çıkardığı arsaları verir.

*English: connects AI assistants to imarda.ai, a land research service for Turkey. A public, read-only remote MCP server; no account or API key needed. Tool output is in Turkish.*

- Bağlantı adresi: `https://imarda.ai/api/mcp` (Streamable HTTP, giriş yok, salt okunur)
- Kurulum adımları (bütün asistanlar): https://imarda.ai/yapay-zeka-baglantisi

## Kurulum

| Asistan | Nasıl |
|---|---|
| Claude (web, masaüstü, mobil) | [Claude'a ekle](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=imarda.ai&connectorUrl=https%3A%2F%2Fimarda.ai%2Fapi%2Fmcp) |
| Claude Code | `claude plugin install imarda --marketplace mkubilaytekin/imarda-ai-baglayici` ya da `claude mcp add --transport http imarda https://imarda.ai/api/mcp` |
| ChatGPT | Eklentiler → + → Özel MCP sunucusu ekle → adres, kimlik doğrulama yok |
| Gemini CLI | `gemini extensions install https://github.com/mkubilaytekin/imarda-ai-baglayici` |
| Antigravity | `agy plugin install ./` (bu depo) ya da `mcp_config.json` içeriğini `~/.gemini/config/mcp_config.json` dosyasına ekleyin |
| Cursor, VS Code, diğerleri | `{ "mcpServers": { "imarda": { "type": "http", "url": "https://imarda.ai/api/mcp" } } }` |

## Araçlar

| Araç | Ne verir |
|---|---|
| `il_sirala` | 81 ili seçilen ölçüte göre sıralar |
| `il_ozeti` | Bir ilin fiyat, nüfus, büyüme yönü, yatırım ve risk özeti |
| `ilce_sirala` | İlçeleri sıralar (bütçe ve nüfus süzgeciyle) |
| `ilce_ozeti` | Bir ilçenin özeti |
| `mahalle_sirala` | Bir ilçenin mahallelerini sıralar |
| `mahalle_ozeti` | Bir mahallenin özeti |
| `il_yatirimlari` | İldeki devlet ve özel sektör yatırımları |
| `buyume_simulasyonu` | 20 yıllık büyüme senaryosu |
| `devlet_arsalari` | TOKİ ve Milli Emlak'ın satışa çıkardığı arsalar |
| `fiyat_karsilastir` | Bir ilan fiyatını bölge ortalamasıyla karşılaştırır |

## Örnek sorular

- Konya'da arsa için hangi ilçelere bakmalıyım?
- Gaziantep Şahinbey'de şehir hangi yöne büyüyor?
- Bütçem m² başına 2.000 TL; nüfusu 100 binin üstünde hangi ilçelere bakabilirim?

## Sınırlar

- Kapsam Türkiye'de arsa ve arazidir; konut ve kira verisi yoktur.
- Tek parsel (ada/parsel) sorgusu bağlayıcıda yoktur; imarda.ai'de çalışır.
- Veriler yatırım tavsiyesi değildir. Bağlayıcı bilgi belediye ve tapu müdürlüğündedir.
- Bağlayıcı kimlik bilgisi almaz; yalnız aracın girdisi (yer adı, ölçüt) sunucuya gelir. [Gizlilik](https://imarda.ai/gizlilik) · [Koşullar](https://imarda.ai/kosullar) · [İletişim](https://imarda.ai/iletisim)

## Bu depodaki dosyalar

- `.claude-plugin/`, `.mcp.json`, `skills/`: Claude Code / Claude eklentisi
- `gemini-extension.json`, `GEMINI.md`: Gemini CLI uzantısı
- `plugin.json`, `mcp_config.json`: Antigravity eklentisi
- `server.json`: MCP Registry kaydı
