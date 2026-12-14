# Visual Teacher · ilk sürüm

> Bu depo Visual Teacher'ın **ilk sürümüdür** (tek ajan + hazır animasyon motoru). Güncel sürüm: **[qDeizer/visual-teacher](https://github.com/qDeizer/visual-teacher)**.

**Teknik konuları ön bilgi gerektirmeden izlenebilen, etkileşimli görsel derslere dönüştüren yapay zekâ ajanı.**

*An AI agent skill that turns any technical topic into an interactive, step-by-step visual lesson.*

**[▶ Örnek dersleri tarayıcıda aç](https://qdeizer.github.io/visual-teacher-v1/demo/)**

![Yapay sinir ağında ileri yayılım dersi](media/mlp-10.jpg)

## Fikir

Yapay zekâya sıfırdan HTML ve animasyon kodu yazdırmak yerine ona hazır bir **sahne ve fiil kütüphanesi** verilir. Yapay zekâ yalnızca *neyin, hangi sırayla, hangi örnekle* anlatılacağını kurgular; sahneyi çizmek, canlandırmak, adım adım gezinme ve hız / detay kontrolü motorun işidir.

```js
const ag = sahne.sinirAgi({ katmanlar: [2, 3, 1] })
ag.girdi([0.5, 0.8])

await ag.dugumler().haric('h1').soldur()
await ag.dugum('h1').parlat()
await ag.ileriYayilim({ adimAdim: true })
```

| Katman | Kim yazar? |
|---|---|
| Ders içeriği: konu, sıra, anlatım, örnek veri | Yapay zekâ ajanı |
| Bileşenler: sinir ağı, tablo, grafik, durum makinesi… | Bu depo (motor) |
| Hareket dili: taşı, parlat, böl, soldur, uçur… | Bu depo (motor) |

## Bir dersin özellikleri

- **Sıfır ön bilgi.** Her terim kullanılmadan önce sözlükle tanıtılır.
- **Her sayının kaynağı görünür.** Formüller hem sembolle hem sözle yazılır, değerler formüle "uçarak" gelir.
- **Üç kademeli gezinme.** Bölüm, adım ve mikro adım; okla ilerleme, geri sarma.
- **Detay seviyesi.** Aynı süreç farklı derinlikte izlenebilir.
- **Doğrulanmış içerik.** Her ders, dış bir kaynağın çözülmüş örneğiyle otomatik kontrol edilir; kontrol geçmezse ders derlenmez.
- **Tek dosya.** Çıktı, internet gerektirmeyen tek bir HTML dosyası.

## Ekranlar

| | |
|---|---|
| ![tanh aktivasyonu](media/mlp-06.jpg) | ![TCP el sıkışma](media/tcp-05.jpg) |
| **MLP dersi.** tanh aktivasyonu ve örnek nöronun yeri. | **TCP dersi.** İstemci ve sunucunun durum makineleri. |

![Hareket dili](media/film-level.png)
**Hareket dili.** "Eşitleme" adımının animasyonundan kareler (%5 → %100): çubuklar, ortalamanın "hepsi eşit paylaşsaydı" sezgisini gösterecek şekilde eşitleniyor.

## Kullanım

Skill, Claude Code ve benzeri ajan araçlarına kurulur (`skill/`). Ajan yalnızca bir `lesson.js` yazar; derleme ve kalite kontrolü betiklerle yapılır:

```bash
npm run lesson -- playground/run-01/lesson.js   # lab.html üretir, doğrulama kontrollerini çalıştırır
npm run qa -- playground/run-01/lab.html        # görsel kalite kontrolü
```

## Klasörler

```
skill/        kurulacak ajan skill'i (SKILL.md, referanslar, motor, betikler)
engine/       motorun geliştirme kaynağı
playground/   örnek dersler (lesson.js)
demo/         derlenmiş örnek dersler (GitHub Pages)
docs/         istekler, mimari kararlar, araştırma ve test rehberi
```

---

Geliştiren: **Taha Arvas** · [LinkedIn](https://www.linkedin.com/in/taha-arvas/) · [GitHub](https://github.com/qDeizer)
