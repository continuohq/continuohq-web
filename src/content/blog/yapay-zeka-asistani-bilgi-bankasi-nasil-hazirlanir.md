---
title: "Yapay zeka asistanınızın bilgi bankası nasıl hazırlanır?"
seoTitle: "Yapay Zeka Asistanı için Bilgi Bankası Hazırlama"
description: "Asistanınız ona verdiğiniz bilgi kadar doğru yanıt verir. Bilgi bankasına ne girmeli, nasıl yazılmalı, kim güncellemeli, nasıl test edilmeli?"
answer: "Bilgi bankası, asistanın yanıt verirken baktığı tek onaylı kaynaktır. İçine fiyatlar ve fiyata dahil olanlar, iptal ve kapora gibi politikalar, çalışma saatleri, gerçek mesajlardan derlenmiş sık sorular ve asistanın yanıtlamayıp ekibe devredeceği konular girer. Her madde kısa, tarihli ve tek anlamlı yazılmalı, yayından önce gerçek sorularla test edilmelidir."
date: 2026-11-23
draft: true
faqs:
  - q: "Bilgi bankası için ayrı bir yazılım gerekir mi?"
    a: "Başlangıç için gerekmez. Tek bir paylaşılan belge ya da tablo yeterlidir. Önemli olan, asistanın ve ekibinizin aynı dosyaya bakması ve dosyanın kimin sorumluluğunda olduğunun belli olmasıdır."
  - q: "Günlük değişen fiyat ve müsaitlik bilgisini bilgi bankasına yazmalı mıyım?"
    a: "Yazmayın. Anthropic'in müşteri desteği rehberi, anlık bilgi gerektiren sorularda asistanın ilgili sisteme bağlanıp veriyi oradan çekmesini öneriyor. Bilgi bankasına kuralı yazın, güncel rakamı rezervasyon veya randevu sisteminden alın."
  - q: "Bilgi bankasını ne sıklıkla güncellemek gerekir?"
    a: "Fiyat, politika ya da saat değiştiği gün güncellenmeli. Bunun dışında ayda bir, asistanın yanıt veremediği ya da ekibe devrettiği konuşmalara bakıp eksik maddeleri eklemek iyi bir düzen sağlar."
---

## Asistan, ona verdiğiniz bilgi kadar doğru yanıt verir

Bir yapay zeka asistanının müşterinize söylediği her şey, ya sizin verdiğiniz bilgiden ya da modelin genel bilgisinden gelir. İkincisi sizin işletmenizi tanımaz. Oda fiyatınızı, kapora kuralınızı ya da cumartesi kaçta kapandığınızı yalnızca sizin hazırladığınız bilgi bankasından öğrenebilir.

OpenAI'ın doğruluk rehberi bu durumu bir sınava benzetiyor: model ya bilgiyi önceden öğrenmiştir ya da önünde açık bir kitap vardır. İşletmeye özel bilgi için çözüm o kitabı, yani ilgili bilgiyi modelin önüne koymaktır. Aynı rehber iki tür hatayı da ayırıyor: modele yanlış bilgi verilirse doğru yanıt veremez, gereğinden fazla ve alakasız bilgi verilirse asıl bilgi kaybolur ve uydurma yanıtlar artar.

## Air Canada kararında asıl sorun neydi?

Moffatt v. Air Canada (2024 BCCRT 149) kararı genelde "şirket, botunun sözünden sorumlu tutuldu" diye anılır. Kararı okuyunca bilgi bankası açısından daha somut bir ders çıkıyor.

Kasım 2022'de bir müşteri, büyükannesinin ölümü üzerine uçuş ararken Air Canada'nın sitesindeki sohbet botuna yas indirimini sordu. Bot, bilet kesildikten sonraki 90 gün içinde indirim için başvurabileceğini söyledi. Botun yanıtındaki bağlantının açtığı "Bereavement travel" sayfasında ise politikanın seyahat tamamlandıktan sonraki taleplere uygulanmadığı yazıyordu. Aynı sitede, aynı konuda iki farklı bilgi vardı.

British Columbia Sivil Uyuşmazlık Kurulu, 14 Şubat 2024 tarihli kararında şirketin sitesindeki tüm bilgiden sorumlu olduğunu, bilginin sabit bir sayfadan ya da bir sohbet botundan gelmesinin fark yaratmadığını yazdı. Kurul, müşterinin sitenin bir bölümündeki bilgiyi başka bir bölümünden neden kontrol etmesi gerektiğinin de açıklanmadığını belirtti. Şirketin bir çalışanı yazışmalarda botun "yanıltıcı ifadeler" kullandığını kabul etmişti. Air Canada'nın toplam 812,02 Kanada doları ödemesine karar verildi.

Buradan çıkan ders şu: asistanın bilgisi ile sitenizdeki, broşürünüzdeki ve ekibinizin söylediği bilgi aynı kaynaktan beslenmeli.

## Bilgi bankasına neler girmeli?

| Başlık | Ne yazılır? | Kim onaylar? |
|---|---|---|
| Hizmetler ve fiyatlar | Hizmet adı, süresi, fiyatı ya da fiyat aralığı, fiyata dahil olanlar ve olmayanlar | İşletme sahibi |
| Politikalar | İptal, kapora, iade, geç kalma, giriş ve çıkış saatleri, çocuk ve evcil hayvan kuralları | İşletme sahibi |
| Pratik bilgiler | Çalışma saatleri, resmi tatiller, adres, ulaşım, otopark, ödeme yöntemleri | Operasyon sorumlusu |
| Sık sorular | Son aylarda gelen gerçek mesajlardan çıkan sorular ve onaylı yanıtları | Müşteriyle yazışan ekip |
| Yanıtlanmayacak konular | Asistanın cevap vermeyip ekibe devredeceği konular ve kime devredileceği | İşletme sahibi |

Son satır en az ilgi gören ama en önemli satırdır. Tanımlı politika dışındaki indirimler, şikâyetler, sağlık durumuna göre uygunluk soruları, fatura itirazları gibi konularda asistan konuşmayı ilgili kişiye aktarır. Anthropic'in müşteri desteği rehberi de asistanın yetkisi olmayan söz ve taahhütlerde bulunmamasını ayrıca öneriyor.

Günlük değişen bilgiler bu tablonun dışında kalmalı. Anthropic aynı rehberde, anlık bilgi gerektiren sorularda asistanın ilgili sisteme bağlanıp veriyi oradan almasını öneriyor. Oda müsaitliği veya boş randevu saati gibi bilgiler [rezervasyon ve randevu sisteminden](/ai-asistanlar/randevu-rezervasyon) gelmeli; bilgi bankasına yalnızca kural yazılmalı.

## Maddeler nasıl yazılmalı?

**Tek kaynak tutun.** Bilgi bankası, sitenizdeki metinlerin ve ekibinizin kullandığı hazır yanıtların da beslendiği tek dosya olmalı. Bir bilgi değiştiğinde önce bu dosya güncellenir, sonra diğerleri.

**Her maddeye tarih koyun.** "Geçerlilik: [tarih]" satırı, eski bir kampanyanın unutulup yanıtlarda kalmasını önler.

**Kısa ve tek anlamlı yazın.** Bir madde tek bir konuyu anlatmalı. "Genellikle", "duruma göre" gibi ifadeler asistanı tahmine iter; istisna varsa istisnayı açıkça yazın.

**Çelişkileri temizleyin.** İptal süresi bir yerde 48 saat, başka bir yerde 24 saat yazıyorsa asistan ikisinden birini seçer. Air Canada örneğindeki sorun da buydu.

**Örnek ekleyin.** Müşterinin soruyu nasıl sorduğunu ve sizin nasıl yanıtlamak istediğinizi bir iki örnekle gösterin.

Bir otel için örnek madde:

> **Erken giriş** (geçerlilik: [tarih])
> Standart giriş saati [saat]. Erken giriş müsaitliğe bağlıdır ve giriş günü sabah netleşir. Kesin söz verilmez. Ücreti: [tutar veya "ücretsiz"]. Misafir ısrar ederse ön büroya devret.

Bir güzellik salonu için örnek madde:

> **Randevu iptali** (geçerlilik: [tarih])
> Randevudan en az [saat] önce yapılan iptallerde kapora iade edilir ya da yeni randevuya aktarılır. Daha geç iptallerde kapora iade edilmez. İstisna talebi gelirse yanıt verme, salon sorumlusuna devret.

Sektörünüze göre örnekler için [Konaklama ve Turizm](/sektorler/konaklama-turizm) ile [Güzellik ve Estetik](/sektorler/guzellik-estetik) sayfalarımıza bakabilirsiniz.

## Asistan bilmediğinde ne yapmalı?

Anthropic'in uydurma yanıtları azaltma rehberindeki ilk öneri, modele "bilmiyorum" deme izni vermek. Rehbere göre bu tek adım yanlış bilgiyi ciddi ölçüde azaltabiliyor. Aynı rehber, modelin yalnızca verilen belgelerdeki bilgiyi kullanması ve genel bilgisine başvurmaması yönünde açık talimat verilmesini de öneriyor.

İşletme diline çevirince: bilgi bankasında olmayan bir soru geldiğinde asistan tahmin yürütmemeli, bilmediğini söyleyip konuşmayı ekibinize aktarmalı. Rehber ayrıca bu yöntemlerin uydurmayı azalttığını ama tamamen ortadan kaldırmadığını, kritik bilgilerin doğrulanması gerektiğini hatırlatıyor. Devir yolu bu yüzden en baştan kurulur.

## Kim, ne sıklıkla güncelleyecek?

Bilgi bankasının bir sahibi olmalı. Fiyat, politika veya saat değiştiği gün dosyayı o kişi günceller. Her değişiklikte eski hâlin bir kopyası tarihle saklanır; bir yanıt sorun çıkardığında o gün asistanın hangi bilgiyle çalıştığını görebilirsiniz.

Ayda bir kez asistanın yanıt veremediği ve ekibe devrettiği konuşmalara bakın. Sık tekrar eden bir soru varsa bilgi bankasına yeni madde olarak eklenir.

## Yayından önce gerçek sorularla test edin

OpenAI'ın rehberi, gerçek sorulardan ve doğru yanıtlarından oluşan bir test setini işin temeli sayıyor ve 20'yi aşkın soruluk bir setin iyi bir başlangıç noktası olduğunu söylüyor. Bunun için son aylardaki mesajlarınızdan soruları seçin, her birinin doğru yanıtını yazın ve asistana sorun.

Test setine şunları mutlaka ekleyin:

- Aynı sorunun farklı ifadelerle sorulmuş hâlleri
- Politikanın sınırına denk gelen sorular, örneğin iptal süresinin son saatinde yapılan bir iptal
- Asistanın yanıtlamaması gereken sorular
- Bilgi bankasında hiç olmayan bir soru

Asistanın yanıtı bilgi bankanızla birebir örtüşmüyorsa sorun çoğu zaman eksik ya da belirsiz bir maddededir. Maddeyi düzeltip testi tekrarlayın.

## Kısa kontrol listesi

1. Bilgi bankası tek dosya mı, sahibi belli mi?
2. Her madde tarihli mi?
3. Sitenizdeki ve hazır yanıtlarınızdaki bilgilerle çelişen madde kaldı mı?
4. Yanıtlanmayacak konular ve devredilecek kişiler yazılı mı?
5. Asistanın bilmediğinde "bilmiyorum" deyip devretmesi tanımlı mı?
6. Gerçek mesajlardan en az 20 soruluk bir test seti hazır mı?

Bilgi bankası hazır olduğunda asistan [WhatsApp](/ai-asistanlar/whatsapp-asistani) ya da [web sitesi](/ai-asistanlar/web-sitesi-asistani) gibi farklı kanallarda aynı bilgiyle çalışabilir. Otellerde bunun nasıl işlediğini [yapay zeka resepsiyonist yazımızda](/blog/otel-yapay-zeka-resepsiyonist) anlattık.

## Kaynaklar

- Moffatt v. Air Canada, 2024 BCCRT 149, Civil Resolution Tribunal (British Columbia), 14 Şubat 2024: [decisions.civilresolutionbc.ca](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)
- Reduce hallucinations, Anthropic, Claude Platform belgeleri, erişim 23 Kasım 2026: [platform.claude.com](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- Customer support agent, Anthropic, Claude Platform belgeleri, erişim 23 Kasım 2026: [platform.claude.com](https://platform.claude.com/docs/en/about-claude/use-case-guides/customer-support-chat)
- Optimizing LLM Accuracy, OpenAI, API belgeleri, erişim 23 Kasım 2026: [developers.openai.com](https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy)
