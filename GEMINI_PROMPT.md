# Gemini senaryo promptu

Videoda gösterdiğim adım: senaryoları **Gemini** yazıyor, ben de birini seçip Claude Code'a gönderiyorum.

## Kullandığım prompt

```
Gelecek ve yapay zekâ ile ilgili, motion design ile anlatılacak faydalı kısa videolar oluşturmak istiyorum. Bana farklı konulardan 10 tane video senaryosu yazar mısın?
```

Orijinal hâli (sesle yazdığım için yazım hataları var, aynen böyle de çalışıyor):

```
Gelecek, yapay zeka ile ilglii motion design ile faydali ksia videolar olusturmak istiyorum bana bi 10 tane video sözü yazar mısın farklı konulardan
```

## Daha ayrıntılı sürüm (isteğe bağlı)

Senaryoların doğrudan seslendirmeye hazır gelmesini istersen:

```
Gelecek ve yapay zekâ ile ilgili, motion design ile anlatılacak faydalı kısa videolar (YouTube Shorts / Reels, 45–60 saniye) oluşturmak istiyorum. Bana farklı konulardan 10 tane video senaryosu yaz.

Her senaryo için:
- İlk 2 saniyede merak uyandıran bir kanca cümlesi
- Seslendirilecek metin (~130–150 kelime, sade Türkçe, konuşur gibi)
- Metindeki her rakam ve iddia için kaynak
- Kısa bir görsel stil önerisi (renk, his, ana görsel fikir)
- Son cümlede izleyiciye kalacak tek bir fikir
```

## Sonraki adım

Seçtiğin senaryoyu olduğu gibi Claude Code'a yapıştır (proje klasöründe `CLAUDE.md` duruyorken) ve şunu ekle:

```
Yeni video yapacağız. CLAUDE.md'deki akışı aynen uygula: konuyu araştır, metni doğrula, bu videoya özel bir stil tasarla, önce ön izleme resmini göster, onaylarsam üret. Video bitince kapak hazırla ve son mesajda YouTube/Instagram başlık, açıklama, etiket ve ilk yorumu kopyalanabilir şekilde yaz.
```
