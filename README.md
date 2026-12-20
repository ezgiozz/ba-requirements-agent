# BA Requirements Agent

**AI-powered requirements analysis agent that turns meeting notes into user stories, checks their quality and logs them to Google Sheets.**

Toplantı notlarından user story, kabul kriteri ve öncelik çıkaran, belirsiz gereksinimler için netleştirme soruları soran ve sonuçları Google Sheets'e aktaran kodsuz bir AI agent.

![Workflow](workflow.png)

---

## Problem

İş analistleri toplantı notlarını user story'ye çevirmek için çok zaman harcar. Bu süreçte iki hata sık görülür:

- **Belirsiz gereksinimler** ("sistem hızlı olmalı", "kullanıcı dostu olmalı") netleştirilmeden geliştirme ekibine gider.
- **İzlenebilirlik kaybolur.** Bir story'nin müşterinin hangi isteğinden çıktığı belli olmaz.

## Çözüm

Bu agent, bir iş analistinin gereksinim analizi adımlarını otomatikleştirir. Ancak kör ilerlemez: Tabloya yazmadan önce belirsiz noktalar için kullanıcıya soru sorar (**human-in-the-loop**).

## Nasıl Çalışır?

```mermaid
flowchart LR
    A[Toplantı notu] --> B[AI Agent]
    B --> C{Belirsizlik var mı?}
    C -- Evet --> D[Netleştirme soruları]
    D --> E[Kullanıcı cevabı]
    E --> B
    C -- Hayır / Onaylandı --> F[Google Sheets]
```

**1. Aşama – Analiz ve netleştirme**
- Fonksiyonel gereksinimleri tespit eder.
- Her birini *"Bir [rol] olarak, [amaç] istiyorum, böylece [fayda]"* formatında user story'ye çevirir.
- Her story için Given/When/Then formatında kabul kriterleri yazar.
- **MoSCoW** yöntemiyle önceliklendirir.
- Her story'yi **INVEST** kriterlerine göre puanlar (6 üzerinden) ve eksikleri açıklar.
- Belirsiz ifadeleri tespit edip netleştirme soruları sorar.

**2. Aşama – Tabloya yazma**
- Kullanıcının cevaplarına göre story'leri günceller.
- Her story'yi Google Sheets'e ayrı bir satır olarak ekler.
- Cevaplanmayan soruları "Açık Sorular" sütununa yazar.

## Öne Çıkan Özellikler

| Özellik | Neden önemli |
|---|---|
| **Human-in-the-loop** | Agent belirsiz gereksinimleri varsayımla doldurmaz, sorar. |
| **İzlenebilirlik** | Her story'nin yanında, notlardaki kaynak cümlesi yer alır. Uydurma gereksinim kontrol edilebilir. |
| **INVEST kalite kontrolü** | Zayıf story'ler otomatik olarak işaretlenir. |
| **MoSCoW önceliklendirme** | "Belki ileride..." gibi istekler doğru şekilde *Could* olarak sınıflanır. |

## Teknolojiler

- **n8n**: Workflow otomasyonu ve AI Agent node'u
- **Google Gemini API**: Dil modeli (Flash)
- **Google Sheets API**: Çıktı tablosu (agent'ın kullandığı araç)
- **Simple Memory**: Sohbet boyunca bağlamı korumak için

## Workflow Yapısı

```
When chat message received → AI Agent
                               ├── Chat Model: Google Gemini
                               ├── Memory: Simple Memory
                               └── Tool: Google Sheets (Append Row)
```

Google Sheets aracındaki her sütun değeri, *"Let the model define this parameter"* özelliğiyle agent tarafından belirlenir.

## Çıktı Tablosu

| ID | Kaynak Cümle | User Story | Kabul Kriterleri | Öncelik | INVEST Puanı | INVEST Notu | Açık Sorular |
|---|---|---|---|---|---|---|---|

## Örnek

**Girdi (kampüs kafesi toplantı notu):**
> Öğrenciler sıra beklemeden telefondan sipariş vermek istiyor. Sipariş hazır olunca bildirim gelmeli. Ödeme hem kartla hem öğrenci kartıyla yapılabilmeli. Kafe çalışanı gelen siparişleri tek ekranda görmeli. Uygulama hızlı olmalı. Müdür haftalık en çok satan ürünleri görmek istiyor. Belki ileride sadakat puanı da ekleriz.

**Agent'ın sorduğu netleştirme soruları (örnek):**
- "Hızlı" derken hangi işlem için kaç saniye kastediliyor?
- Öğrenci kartıyla ödeme nasıl doğrulanacak?

![Agent'ın netleştirme soruları](agent-questions.png)

**Çıktı:** 6 user story. "Belki ileride sadakat puanı" isteği *Could* önceliğiyle eklendi. Cevaplanmayan sorular "Açık Sorular" sütununa yazıldı.

![Tablo çıktısı](sheet-output.png)

## Test Sonuçları

Agent iki farklı senaryoyla test edildi:

| Senaryo | Sonuç |
|---|---|
| Kampüs kafesi sipariş sistemi | 6 user story; performans ve ödeme doğrulama için netleştirme soruları |
| Spor salonu rezervasyon sistemi | 8 user story. Birleşik bir cümleyi ("programı görebilmeli **ve** ders iptal edebilmeli") INVEST'in *Small* ilkesine uygun olarak iki ayrı story'ye böldü. "Henüz karar verilmedi" denen kişisel antrenman paketlerini *Won't* olarak sınıfladı. "Sistem güvenli olmalı" ifadesini sorduğu soruyla iki adımlı doğrulama story'sine dönüştürdü. |

**Testte karşılaşılan sorunlar ve çözümleri:**
- **Tarih dönüşümü:** Google Sheets, "6/6" formatındaki INVEST puanlarını otomatik olarak tarihe çeviriyordu. Sütun formatı "Düz metin" yapılarak çözüldü.
- **Fonksiyonel olmayan gereksinimler:** "Uygulama hızlı olmalı" gibi performans gereksinimleri ayrı bir story yerine ilgili fonksiyonel story'nin içine eklenebiliyor. Bir sonraki sürümde ayrı bir "Gereksinim Türü" sütunuyla ele alınacak.
- **Model değişikliği:** Kullanılan Gemini modeli yeni kullanıcılara kapatıldığı için güncel bir Flash modeline geçildi.

## Kurulum

1. [n8n](https://n8n.io) hesabı açın (Cloud deneme sürümü ya da self-hosted Community Edition).
2. Bu repodaki `BA_Requirements_Agent.json` dosyasını n8n'e import edin (**Workflows → Import from File**).
3. [Google AI Studio](https://aistudio.google.com/apikey) üzerinden bir Gemini API anahtarı alın ve Google Gemini Chat Model node'una ekleyin.
4. Google Sheets'te yukarıdaki 8 sütunlu bir tablo oluşturun. **INVEST Puanı** sütununu *Düz metin* formatına alın.
5. Google Sheets Tool node'unda Google hesabınızı bağlayın ve tabloyu seçin.
6. **Open chat** ile sohbeti açıp bir toplantı notu yapıştırın.

> ⚠️ Dışa aktarılan JSON dosyası API anahtarı içermez. Kendi bilgilerinizi n8n içinde tanımlamanız gerekir.

## Sınırlamalar

- Agent yalnızca fonksiyonel gereksinimlere odaklanır. Fonksiyonel olmayan gereksinimler (performans, güvenlik) henüz ayrı sınıflanmıyor.
- Çıktının kalitesi kullanılan dil modeline bağlıdır. Sonuçlar bir iş analisti tarafından gözden geçirilmelidir.
- Ücretsiz API katmanında istek limitleri vardır.

## Geliştirme Planı

- [ ] Fonksiyonel / fonksiyonel olmayan gereksinim ayrımı
- [ ] Trello ya da Jira'ya otomatik kart açma
- [ ] Elle yapılan analizle süre ve doğruluk karşılaştırması
- [ ] Aynı tabloda proje bazlı ayrım (proje adı sütunu)

---

**Geliştiren:** Ezgi Öz, Yönetim Bilişim Sistemleri, Yaşar Üniversitesi
[LinkedIn](https://www.linkedin.com/in/ezgi-oz-mis/)
