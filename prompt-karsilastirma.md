# Gemini ve ChatGPT Prompt Karşılaştırması

## Kısa sonuç
İki dosyanın ana isteği aynı. ChatGPT sürümü daha okunaklı ve düzenli, ama **Gemini sürümündeki ikinci yarıyı tamamen kaybetmiş**: ulaşım tablosu, "dönüş yok" ve md dosyası isteği.

## Karşılaştırma tablosu
| Konu | Gemini (`gemini_promptlar.md`) | ChatGPT (`chatgpt_seyahat_prompt.md`) |
|---|---|---|
| Metin | Senin yazdığın hâliyle, birebir | Düzeltilmiş ve yeniden biçimlendirilmiş |
| Başlık | Yok | «ChatGPT Seyahat Planı Promptu» |
| Yazım/noktalama | Olduğu gibi (`ankaradan`, `şuanlık`, `şeylereide`) | Düzeltilmiş (`Ankara'dan`, `Şu anlık`, `şeyleri de`) |
| Paragraf yapısı | Tek blok, noktalama az | Cümlelere bölünmüş |
| Özet bölümü | Yok | «İstek Özeti» madde listesi eklenmiş |
| Başlangıç noktası (Ankara) | Var | Var |
| Rota (batıdan, tüm Türkiye) | Var | Var |
| 10 şehir | Var | Var |
| Estetik/görsellik odağı | Var | Var |
| Şehir başına «ünlü olduğu şeyler» tablosu | Var | Var |
| Gün ve bütçe sonra | Var | Var |
| **Dönüş yok** | **Var** | **Yok** |
| **Şehirler arası ulaşım tablosu** (hangi araç, nereden binilecek, fiyat, süre, nerede inilecek) | **Var** | **Yok** |
| **Çıktı md dosyası olsun** | **Var** | **Yok** |
| Dosya kaydetme talimatı («Gemini promptlar adlı md yap») | Var (Gemini'ye özel) | Yok |

## ChatGPT sürümünde eksik kalanlar
1. **Dönüş yok.** Plan yalnızca ileriye gidiyor; sonraki şehirleri sen sonra planlayacaksın.
2. **Ulaşım tablosu.** Şehirler arasında nereden hangi araca binileceği, fiyat, süre ve nerede inileceği.
3. **Çıktı biçimi.** Sonucun md dosyası olarak verilmesi.

Özet bölümü bu üç maddeyi de içermiyor, bu yüzden ChatGPT yalnızca şehir listesi ve ünlü şeyler tablosu verir.

## Gemini sürümündeki zayıf noktalar
- Okunması zor: noktalama yok, uzun tek blok.
- Son cümle («dosya yap») sohbete özel bir talimat; başka bir yapay zekâya verilince anlamsız kalır.

## İki sürümde de net olmayanlar
- **Başlangıç ve yön:** Ankara'dan başlıyorsun ama «batıdan başlayacağız» deniyor. İlk şehir hangisi, hangi yöne gidilecek belli değil.
- **«Tek ve hızlı»:** «Tek» ne demek: tek başına mı, tek hat mı, tek rota mı?
- **Ulaşım:** Otobüs, tren, uçak, kendi araç. Hangileri serbest?
- **Bilindik yerler:** «Çok bilindik sade yerleri es geçelim» ifadesi hem bilindik hem sade mi, yoksa ikisinden biri mi?
- **Kişi sayısı, mevsim, konaklama tarzı** yok.

## Önerilen birleşik prompt
```
Yeni bir seyahat planı yapacağız. En az maliyetli, en hızlı ve dolu dolu geçecek bir program istiyorum.

- Başlangıç: Ankara. Rota: batıdan başlayarak sırayla 10 şehir. Dönüş planı yok, sonraki şehirleri ben sonra planlayacağım.
- Tarz: Çok bilindik, sade yerleri atla; görünüş ve estetiğe önem ver.
- Yol maliyeti ve süresinde esnek olabilirim ama mümkün olduğunca kısa ve az tut.
- Gün ve bütçeyi sonra belirleyeceğiz.

Çıktı (md dosyası):
1. Her şehir için gezilecek yerler ve ünlü oldukları şeyler (küçük tablo).
2. Şehirler arası ulaşım tablosu: nereden hangi araca binilecek, fiyat, süre (dk), nerede inilecek.

Netleştirmek için sor: kişi sayısı, mevsim, ulaşım tercihi (otobüs/tren/uçak/araç), ilk şehir.
```
