# AtlasHub AI Yönetici — Kurulum

AI Yönetici arayüzü `admin.html` içine eklenmiştir. Güvenli arka uç Cloudflare Worker olarak çalışır.

## Cloudflare'a bağlama

1. Cloudflare hesabında **Workers & Pages** bölümünü aç.
2. **Create application → Connect to Git** ile GitHub'daki `atlasciftci2049-del/AtlasHub` deposunu seç.
3. Worker proje ayarlarında root/build directory olarak `worker` klasörünü seç. Wrangler config dosyası `wrangler.toml` bu klasördedir.
4. Worker adının `atlashub-ai-admin` olduğundan emin ol ve deploy et.
5. Worker → Settings → Variables and Secrets bölümünden aşağıdaki üç değeri **Secret** türünde ekle:
   - `OPENAI_API_KEY`: OpenAI API anahtarın
   - `GITHUB_TOKEN`: yalnızca AtlasHub deposuna erişen fine-grained GitHub token; Contents: Read and write
   - `ADMIN_SECRET`: kendin belirleyeceğin uzun, tahmin edilmesi zor yönetici parolası
6. İsteğe bağlı `OPENAI_MODEL` değişkeni ayarlanabilir. Varsayılan: `gpt-4.1-mini`.
7. Secret'ları ekledikten sonra Worker'ı yeniden deploy et.

## Admin paneli

`https://atlasciftci2049-del.github.io/AtlasHub/admin.html` adresini aç. AI Yönetici alanına Worker'ın `workers.dev` adresini ve `ADMIN_SECRET` değerini gir.

## Güvenlik

- OpenAI anahtarı ve GitHub token'ı HTML/JavaScript içine konmaz; Worker Secret olarak tutulur.
- AI yalnızca izin verilen katalog işlemlerini planlar.
- AI planı otomatik uygulanmaz; panelde **Onayla ve yayınla** düğmesine basılmalıdır.
- Afiş/video URL'leri uydurulmamalıdır; gerekli bağlantıyı kullanıcı sağlamalıdır.
- Bu demo Worker tek yönetici parolası kullanır. Parolayı paylaşma ve başka yerde kullanma.
