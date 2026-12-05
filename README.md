# AI Shorts Sistemi: Gemini + Claude Code

Tek bir senaryodan motion design'lı, seslendirmeli, altyazılı bir YouTube Short / Instagram Reels üretmek için kullandığım sistem.

- **Gemini** senaryoları yazar.
- **Claude Code** gerisini yapar: araştırma, doğruluk kontrolü, videoya özel stil, ön izleme, üretim, kapak, başlık, açıklama ve etiketler.

Videoda anlattığım dosyalar bunlar.

## İçindekiler

| Dosya | Ne işe yarar |
|---|---|
| [`GEMINI_PROMPT.md`](GEMINI_PROMPT.md) | Gemini'ye 10 senaryo yazdırdığım prompt + Claude'a gönderdiğim mesaj |
| [`CLAUDE.md`](CLAUDE.md) | Sistemin kalbi: Claude Code'un her videoda uyduğu kurallar (akış, stil, ses dengesi, kapak, paylaşım metinleri) |

## Akış

```
Gemini → 10 senaryo
   ↓  birini seç
Claude Code (CLAUDE.md'yi okur)
   → konuyu araştırır, rakamları doğrular
   → bu senaryoya özel motion design stili tasarlar
   → ön izleme gösterir  ✋ onay
   → seslendirme (ElevenLabs) + animasyon (HTML/SVG + Playwright) + altyazı + müzik
   → kapak + YouTube/Instagram başlık, açıklama, etiketler
```

**Ön izleme kapısı** en önemli kısım. Stil beğenilmezse üretime geçilmez, böylece limit boşa gitmez.

## Kurulum

1. [Claude Code](https://claude.com/claude-code)'u kur. Masaüstü uygulamasında **Code** sekmesini de kullanabilirsin.
2. Bir proje klasörü aç ve bu repodaki `CLAUDE.md`'yi klasörün köküne koy.
3. Animasyon HTML/SVG sahnesi olarak yazılır ve Playwright ile kare kare çizilir. Python araçlarını kur:
   ```
   pip install playwright faster-whisper numpy scipy pillow
   python -m playwright install chromium
   ```
4. Seslendirme için bir [ElevenLabs](https://elevenlabs.io) anahtarı al. Anahtarı proje kökünde `.env` dosyasına yaz:
   ```
   ELEVENLABS_API_KEY=...
   ```
   - `.env`'yi asla paylaşma; `.gitignore`'da duruyor.
5. Node.js, Python ve FFmpeg kurulu olmalı. Claude eksik olanı söyler.

## Kendine göre değiştir

`CLAUDE.md` benim kanalıma göre yazıldı: Türkçe, 9:16, ElevenLabs, her videoda farklı stil. Senin kanalına uymayan kuralları silebilir ya da değiştirebilirsin.

- **Bölüm 1.4** yaptığın stillerin listesi. Her onaylanan videoda Claude oraya bir satır ekler ve sonraki videolarda tekrar etmez.
- **Bölüm 0** limit kontrolü: video başına ne kadar kullanım gittiğini ölçüp günceller.

## Bağlantılar

- Instagram: [@bilaluygurai](https://instagram.com/bilaluygurai)
