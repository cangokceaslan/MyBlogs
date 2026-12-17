# Studio yazı şeması

17 Aralık 2026'da `studio-cangokceaslan` üzerinden yalnız `list_articles`, `get_articles` ve `get_article_preview` çağrıldı. Aynı kaydın detay ve önizlemesi başlık, alt başlık, yol, kategori, kapak ve Markdown içeriğini doğruladı. Liste gövdeyi dışarıda bırakıyor. Aşağıdaki doğrulama kuralları yerel Studio kaynak kodundan okunmuştur.

**Örnek kayıt:** Next.js ve React: SSR, CSR ve ISR Arasındaki Farklar ve Doğru Kullanım Alanları · `684f10e232a5b78a64d442e8`.

| Studio alanı | MongoDB ve varsayılan | MCP yazma sözleşmesi | Örnek ve ilişki |
| --- | --- | --- | --- |
| Başlık · `title` | String, `null` | Oluşturmada zorunlu. Trim sonrası 1–300 karakter. Güncellemede isteğe bağlı. | Örnek başlık yukarıda. |
| Alt Başlık · `subtitle` | String, `null` | İsteğe bağlı string, en çok 4096 karakter. | Dolu metin. Arayüzde beş satırlı textarea. |
| Kategoriler · `category` | Tek ObjectId → `ArticleCategories`, `null` | İsteğe bağlı 24 haneli hex string veya `null`. | Tek seçimli menü. Okumada nesne olarak açılır. Frontend Geliştirme, `688e11bd8d44ff42b43a4101`. |
| Yazı URL · `path` | String, `""` | İsteğe bağlı. Trim sonrası 1–250 karakter, Unicode harf/sayı, alt çizgi ve tire. | `nextjs-react-ssr-csr-isr-karsilastirma`. Genel rota `/yazi/{path}`. |
| Anahtar Kelimeler · `keywords` | String, `""` | İsteğe bağlı string, en çok 4096 karakter. | `Next.js, React, SSR, CSR, ISR, …`. Arayüz virgülle ayrılmış metin bekler. |
| Youtube Embed Videosu · `youtubeEmbedUrl` | String, `null` | İsteğe bağlı string, en çok 4096 karakter. MCP şeması URL desenini doğrulamaz. | Örnekte `""`. Genel ekranda video kimliği çözümlenirse video gösteriliyor. |
| Kapak Resmi · `cover` | Tek ObjectId → `Files`, açık varsayılan yok | İsteğe bağlı 24 haneli hex string veya `null`. REST işleyicisi `if (cover)` kullandığı için `null` mevcut kapağı temizlemez. | Okumada dosya nesnesi. Örnek dosya kimliği `688d0bd8d2e3e6a09b04389b`. |
| İçerik · `content` | String, `""` | İsteğe bağlı string, en çok 250.000 karakter. | Markdown editörü `articles` klasörünü kullanır. Örnek 5910 karakter, başlık ve kalın yazı biçimi gözlendi. |

Mongo şemasında bu alanlara `required` uygulanmıyor. Detay formundaki alanlarda HTML `required` görünmüyor. MCP güncellemesi geçerli `id` ve en az bir tanımlı alan ister. REST oluşturma uç noktası başlığı doğrudan geçirir; MCP başlık kuralı daha sıkıdır.

## Kapak dosyası

Kapak Resmi → Düzenle, `UploadFilePopup` açar. Bir resim seçilir veya yüklenir. Dosya kütüphanesi raster dosyaları filtreler. Yerel seçim MIME tipleri `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `image/avif`. UI yükleme metaverisi `file: {name: string, ext: MIME string, size: number}` ve `folder: "articles"`; yazıya kaydedilen değer dosyanın `_id` alanıdır. Dosya modelinde `size` byte sayısını string olarak taşır, `ext` örnekte MIME'dır; ayrıca `name`, `key`, `folder`, `url`, `isUploaded`, `firestoreId`, zaman damgaları ve sürüm alanı bulunur. Canlı örnek `next-js-react-csr-ssr-isr.png`, `image/png`, `"278308"`, `articles`, `true`. Görsel alınmadı.

MCP yükleme sözleşmesi kaynakta şu sırada: dosya adı, isteğe bağlı klasör ve sayısal byte boyutu (1–104.857.600) → imzalı hedefe ham dosya PUT → biletle tamamlama ve boyut/MIME doğrulaması → dosya kimliğini yazıyla ilişkilendirme. Bu akış çalıştırılmadı.

## Sistem ve yayın alanları

| Alan | Tür, yükümlülük ve örnek |
| --- | --- |
| `_id` | Mongo ObjectId, JSON'da string; detay ve önizleme MCP girişinde zorunlu. |
| `index` | Number, varsayılan 0; oluşturma kodu sıradaki değeri atar. Örnek 127. |
| `education` | İsteğe bağlı ObjectId → `Educations`; örnek yazıda görünmedi. Detay formu ve yazı MCP güncellemesi bu alanı sunmuyor. |
| `isPublished` | Boolean, varsayılan false, örnek true. Yayın aracında zorunlu; güncellemede yalnız yayın yetkisiyle sunulur. |
| `publishedAt` | Date, varsayılan null, JSON'da ISO zaman damgası. MCP isteğe bağlı ISO datetime veya null kabul eder; örnek `2025-08-01T18:49:59.877Z`. |
| `createdAt`, `updatedAt`, `__v` | Mongoose zaman damgaları ve sayısal sürüm alanı. Örnekte iki ISO string ve 0 var. |

Detay kategoriyi gövdesiz, önizleme kategoriyi gövdesiyle açtı. Kategori nesnesindeki `cover` kategorinin kendi dosya referansıdır. Studio'nun JSON içe alma menüsü alanları yerel form durumuna alır; Kaydet ayrı işlemdir.

## Açık noktalar

- **Doğrulanmadı:** Üretim dağıtımının yerel kaynak sürümüyle birebir eşleşmesi, üretim veritabanında `path` benzersizliği ve yayına alma için uygulama dışı kurallar.
- **Varsayım:** Taslaklar için kısa ve benzersiz bir yol ile standart YouTube embed bağlantısı seçmek editoryal varsayılandır. Arayüzde dolu YouTube örneği ve canlı yazma davranışı sınanmadı.

## Kaynak izi

Studio yerel HEAD `f009494`. İncelenen ana yollar `src/services/Articles/database/Articles.ts`, `src/services/Files/database/Files.ts`, `src/services/StudioMcp/{tools,uploads}.ts`, `src/app/api/studio/articles/[_id]/route.ts`, `src/screens/Studio/ArticleDetails/index.tsx`, `src/popups/UploadFilePopup/`, `src/utils/Files/rasterImages.ts` ve `src/app/www/yazi/[path]/page.tsx`.
