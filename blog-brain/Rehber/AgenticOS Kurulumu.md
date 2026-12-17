# AgenticOS kurulumu

- **Workspace:** MyBlogs, AgenticOS içindeki çalışma grubu.
- **Second Brain:** Blog Brain, MyBlogs Workspace üyesi. Harici klasör `MyBlogs/blog-brain`. AgenticOS bu klasörü salt okunur bilgi bağlamı olarak kaydetti ve durumu **Ready** gösterdi.
- **Çıktı:** Workspace'e Source veya workflow eklenmedi. Gerekirse ileride ayrı bir yazılabilir Source açıkça seçilir. Workspace üyeliği dosya yazma izni vermez.
- **Doğrulama:** AgenticOS 0.2.0 uygulamasında MyBlogs kaydının 1 Second Brain içerdiği ve bu kaydın Blog Brain olduğu görüldü.

## MCP bağlantı yolu

AgenticOS'un yerel MCP yüzeyi istemcilerin AgenticOS ile konuşması içindir. Yerel kaynaktaki korumalı Codex yürütmesi, `agenticos_execution` dışındaki etkin MCP sunucularını reddediyor. Bu nedenle Studio sorgularını korumalı workflow'a eklemek yerine Studio'nun salt okunur MCP araçlarını zaten sunan Codex oturumunda çalıştır. Gerekli ve hassas olmayan sonuçları [[Studio/Studio Yazı Şeması|şema notu]] gibi Markdown notlarına geçir. AgenticOS bunları atanmış Second Brain içinden okur.

Yerel kaynak izi: MyAgenticOS, `agentic-os-development/development-vault/20 Product/AgenticOS User Guide.md` içindeki **Second Brains and Sources** ve **MCP connection and model control** bölümleri ile `AgenticOS/src/main/codex/execution-mcp-{inventory,overrides}.ts`. Bu kurulumda MCP eşleştirmesi veya workflow çalıştırması yapılmadı.

## Daha sonra

Bir editoryal workflow istendiğinde MyBlogs Workspace'i ve Blog Brain'i açıkça seç. Başlangıç girdileri konu, okur sorusu, sürüm ve varsa ilgili yazı yolu olabilir. İlk doğrulamayı konuşma çıktısıyla yap. Dosya çıktısına geçilecekse hedef Source ve alt dizin ayrıca belirlenir.
