# AI'Han BBY Ajan Laboratuvarı

**Kütüphanecilik, Bilgi ve Belge Yönetimi eğitimi ve araştırma hizmetleri için sürükle-bırak yapay zekâ ajanı laboratuvarı.**

AI'Han BBY Ajan Laboratuvarı; BBY öğrencilerinin, kütüphanecilerin ve araştırma destek uzmanlarının modüler iş akışları kurmasını, bu akışları adım adım çalıştırmasını ve her modülün ürettiği veriyi görünür biçimde incelemesini sağlayan tarayıcı tabanlı bir uygulamadır.

Uygulama yalnızca sonuç göstermez. Her çalışma sırasında **girdi → işlem → çıktı → sonraki modüle aktarılan veri** zincirini deney sahnesinde gösterir. Böylece kullanıcı, bir araştırma ajanının hangi aşamalardan geçtiğini ve kararların hangi verilere dayandığını izleyebilir.

> Proje tek bir HTML dosyasında çalışır. Haricî bir JavaScript çatısı, paket yöneticisi, derleme sistemi veya sunucu tarafı uygulama zorunlu değildir.

---

## İçindekiler

* [Başlıca özellikler](#başlıca-özellikler)
* [Çalışma kipleri](#çalışma-kipleri)
* [Canlı veri kaynakları](#canlı-veri-kaynakları)
* [Modül kütüphanesi](#modül-kütüphanesi)
* [Laboratuvar senaryoları](#laboratuvar-senaryoları)
* [Kurulum ve çalıştırma](#kurulum-ve-çalıştırma)
* [Kullanım](#kullanım)
* [Ayarlar](#ayarlar)
* [Çıktılar ve dışa aktarma](#çıktılar-ve-dışa-aktarma)
* [Yerel kayıt ve veri gizliliği](#yerel-kayıt-ve-veri-gizliliği)
* [Teknik yapı](#teknik-yapı)
* [GitHub Pages ile yayımlama](#github-pages-ile-yayımlama)
* [Sınırlılıklar](#sınırlılıklar)
* [Katkı](#katkı)
* [Lisans](#lisans)
* [Geliştirici](#geliştirici)

---

## Başlıca özellikler

* **Sürükle-bırak ajan tasarımı:** Modüller çalışma alanına eklenebilir ve yeniden sıralanabilir.
* **26 işlevsel BBY modülü:** Danışma, bilgi erişim, doğrulama, metadata, kataloglama, koleksiyon, açık bilim, etik, dijital koruma, arşiv, kullanıcı eğitimi ve raporlama işlemleri.
* **11 hazır laboratuvar senaryosu:** Başlangıçtan ileri düzeye farklı mesleki uygulamalar.
* **Eğitim koşusu:** Gerçek yayın gibi sunulmayan, açıkça etiketlenmiş öğretim kayıtlarıyla bütün sistemin denenmesi.
* **Canlı kaynak koşusu:** Crossref, OpenAlex, Europe PMC, Open Library ve yapılandırılabilir SRU katalog uç noktalarına bağlanma.
* **Adım adım yürütme:** Her tıklamada yalnızca bir modül çalıştırılabilir.
* **Otomatik yürütme:** Etkin modüller sırayla çalıştırılır.
* **Deney sahnesi:** Her modülün aldığı girdi, yaptığı işlem, ürettiği çıktı ve çalışma belleği görüntülenir.
* **İşlem izi ve ham günlük:** Başarı, hata, süre ve modül durumu izlenebilir.
* **Ajan olgunluk puanı:** İş akışındaki modül çeşitliliğine göre açıklayıcı bir yapı puanı oluşturulur.
* **Modül ayarları:** Her modülün sınırları, stratejisi ve hedefi ayrı ayrı düzenlenebilir.
* **Ajan kaydetme:** En fazla 30 ajan tarayıcıda saklanabilir.
* **JSON içe/dışa aktarma:** Ajan iş akışları başka cihazlara veya kullanıcılara taşınabilir.
* **Bibliyografik dışa aktarma:** RIS, BibTeX ve CSV çıktıları üretilebilir.
* **Markdown raporu:** Araştırma stratejisi, kaynak özeti, doğrulama, etik ve sınırlılıklar tek raporda birleştirilir.
* **Duyarlı tasarım:** Masaüstü, tablet ve mobil ekranlara uyum sağlar.
* **Klavye erişimi:** Modüller Enter veya boşluk tuşuyla eklenebilir; `Ctrl/⌘ + Enter` ile ajan çalıştırılabilir.

---

## Çalışma kipleri

### 1. Eğitim koşusu

Eğitim koşusu, sistemin bütün aşamalarını dış servislere bağlı kalmadan öğretmek için tasarlanmıştır.

Bu kipte üretilen bibliyografik kayıtlar:

* açıkça **“EĞİTİM KAYDI — GERÇEK YAYIN DEĞİL”** etiketi taşır,
* gerçek DOI veya yayın olarak sunulmaz,
* veri dönüşümünü ve modül davranışını göstermek için kullanılır,
* doğrulama sonuçlarını eğitim kararı olarak işaretler.

İlk kullanımda bu kip önerilir.

### 2. Canlı kaynaklar

Canlı kipte arama modülleri gerçek dış servislere HTTP istekleri gönderir. Sonuçlar ortak bir kayıt yapısına dönüştürülerek doğrulama, tekrar ayıklama, sıralama, metadata eşleme ve raporlama modüllerine aktarılır.

Canlı kip; ağ bağlantısına, ilgili servisin erişilebilirliğine, API koşullarına, tarayıcı güvenlik politikalarına ve kullanıcı tarafından girilen ayarlara bağlıdır.

### 3. Otomatik ve adım adım yürütme

* **Otomatik akış:** Bütün etkin modülleri sırayla çalıştırır.
* **Adım adım:** Her çalıştırma komutunda yalnızca sıradaki modülü işler. Eğitim ve sınıf içi gösterimler için uygundur.

---

## Canlı veri kaynakları

| Kaynak       | Kullanım amacı                                | Anahtar gereksinimi                          |
| ------------ | --------------------------------------------- | -------------------------------------------- |
| Crossref     | DOI ve yayın metadata araması, DOI doğrulama  | Yok                                          |
| OpenAlex     | Akademik yayın ve atıf metadata araması       | Uygulamadaki canlı modül API anahtarı bekler |
| Europe PMC   | Sağlık ve yaşam bilimleri literatürü          | Yok                                          |
| Open Library | Kitap ve baskı kayıtları                      | Yok                                          |
| SRU/SRW      | Yapılandırılabilir kütüphane kataloğu araması | Uç noktaya bağlı                             |

Crossref için isteğe bağlı bir **polite pool e-posta adresi** tanımlanabilir.

---

## Modül kütüphanesi

Uygulamada toplam **26 modül** bulunur.

### Danışma

* Danışma Görüşmesi
* Araştırma Kapsamı
* Konu Uzmanı Yorumu

### Bilgi erişim

* Terim ve Eş Anlamlı Üretici
* Boolean Sorgu Mimarı
* OpenAlex Araması
* Crossref Araması
* Europe PMC Araması
* Open Library Kitap Araması
* SRU Katalog Araması

### Doğrulama

* Yinelenen Kayıt Ayıklama
* DOI Doğrulayıcı
* Uygunluk Sıralayıcı

### Metadata ve kataloglama

* Metadata Eşleyici
* Katalog Kalite Denetimi

### Koleksiyon ve e-kaynaklar

* Koleksiyon Geliştirme Değerlendiricisi
* E-Kaynak Lisans Kontrolü

### Açık bilim ve etik

* Açık Bilim Denetimi
* Etik ve Mahremiyet Denetimi

### Koruma ve arşiv

* Dijital Koruma Planlayıcı
* Arşiv Düzenleme Planı

### Kullanıcı eğitimi ve yönetim

* Bilgi Okuryazarlığı Dersi
* Kütüphane Hizmet Tasarımı

### Raporlama

* Atıf Oluşturucu
* Kanıt Tablosu
* Araştırma Raporu

---

## Laboratuvar senaryoları

Uygulamada **11 hazır senaryo** yer alır:

1. **BBY Ajan Sistemi — Baştan Sona Deney**
   Bütün modülleri eğitim koşusunda çalıştırır.

2. **Belirsiz Sorudan Araştırma Planına**
   Geniş bir araştırma konusunu yapılandırılmış bilgi ihtiyacına dönüştürür.

3. **Kanıta Dayalı Literatür Taraması**
   Birden fazla akademik kaynağı tarar, tekrarları ayıklar ve DOI kontrolü yapar.

4. **Sağlık Bilimleri Konu Uzmanı**
   Europe PMC ve Crossref kayıtlarından doğrulanabilir bir kaynak dosyası oluşturur.

5. **Katalog ve Metadata Dönüştürme**
   Akademik ve kitap kayıtlarını Dublin Core ile temel MARC 21 alanlarına eşler.

6. **Koleksiyon Geliştirme Karar Desteği**
   Kaynakları güncellik, erişim, konu uyumu ve doğrulama göstergeleriyle değerlendirir.

7. **Dijital Koruma İş Akışı**
   Dosya biçimleri, bütünlük kontrolü, kopyalama ve arşiv düzenleme planı üretir.

8. **Bilgi Okuryazarlığı Atölyesi**
   Hayalet kaynak ve DOI doğrulama üzerine ölçülebilir ders planı hazırlar.

9. **Açık Bilim ve Akademik İletişim**
   DOI, açık erişim, lisans ve veri paylaşımı göstergelerini inceler.

10. **E-Kaynak Lisans Danışmanı**
    Eşzamanlı kullanıcı, uzaktan erişim, ILL, ders paketi ve kalıcı erişim koşullarını yapılandırır.

11. **Halk Kütüphanesi Hizmet Tasarımı**
    Genç yetişkinlere yönelik dijital beceri ve Yapay Zekâ okuryazarlığı hizmeti tasarlar.

Her senaryo üç biçimde kullanılabilir:

* **Yükle ve deney:** Senaryoyu yükler ve çalıştırır.
* **Yalnız yükle:** İş akışını çalışma masasına getirir.
* **Görev:** Senaryonun amacı ve araştırma sorusunu gösterir.

---

## Kurulum ve çalıştırma

### Seçenek 1 — Doğrudan açma

1. Projedeki HTML dosyasını `index.html` adıyla kaydedin.
2. Dosyaya çift tıklayın.
3. Tarayıcıda eğitim koşusunu kullanmaya başlayın.

Bazı tarayıcılar yerel `file://` adresinden yapılan dış API isteklerini sınırlayabilir. Canlı kaynaklarla çalışmak için yerel bir HTTP sunucusu kullanılması önerilir.

### Seçenek 2 — Python ile yerel sunucu

```bash
python3 -m http.server 8000
```

Ardından tarayıcıda şu adresi açın:

```text
http://localhost:8000
```

### Seçenek 3 — Node.js ile yerel sunucu

```bash
npx serve .
```

Komutun gösterdiği yerel adresi tarayıcıda açın.

---

## Kullanım

### Hazır bir senaryoyu çalıştırma

1. **Laboratuvar Senaryoları** sekmesini açın.
2. Bir senaryoda **Yükle ve deney** düğmesine basın.
3. Çalışma kipini seçin.
4. Otomatik veya adım adım yürütmeyi belirleyin.
5. **Koşuyu başlat** düğmesine basın.
6. Deney sahnesinde her modülün girdisini ve çıktısını inceleyin.

### Kendi ajanınızı oluşturma

1. Soldaki modül kütüphanesinden bir modülü çalışma alanına sürükleyin.
2. Başka modüller ekleyerek akışı tamamlayın.
3. Modülleri sürükleyerek yeniden sıralayın.
4. Gerekli modülleri etkinleştirin veya devre dışı bırakın.
5. Dişli simgesinden modül ayarlarını düzenleyin.
6. Ajan adı, uzmanlık alanı ve hedef kullanıcıyı seçin.
7. Araştırma görevinizi yazın.
8. Çalışma kipini ve yürütme biçimini belirleyin.
9. Ajanı çalıştırın.

### Çalışma sonuçlarını inceleme

* **Deney Sahnesi:** Modül bazında ayrıntılı yürütme görünümü.
* **Laboratuvar Senaryoları:** Hazır uygulamalar.
* **Ham Akış Günlüğü:** Başarı, hata ve işlem mesajları.
* **Kaynaklar:** Normalize edilmiş bibliyografik kayıtlar.
* **Rapor:** Markdown biçiminde bütünleşik sonuç.
* **Veri Belleği:** Modüller arasında taşınan yapılandırılmış çalışma bağlamı.

---

## Ayarlar

Sağ üstteki dişli simgesinden aşağıdaki ayarlar yapılabilir:

* OpenAlex API anahtarı
* Kaynak başına sonuç sayısı
* Crossref polite pool e-posta adresi
* Arayüz yoğunluğu
* Doğrulama yaklaşımı

Ayarlar tarayıcının `localStorage` alanında saklanır.

> OpenAlex anahtarı dışa aktarılan ajan JSON dosyasına eklenmez. Ancak anahtar tarayıcıda yerel olarak tutulduğu için ortak veya herkese açık bilgisayarlarda kullanılmamalıdır.

---

## Çıktılar ve dışa aktarma

### Ajan dosyası

Ajan yapısı JSON olarak dışa aktarılabilir. Dosya şunları içerir:

* ajan adı,
* uzmanlık alanı,
* hedef kullanıcı,
* araştırma görevi,
* modül sırası,
* modül etkinlik durumu,
* modül ayarları.

API anahtarları ajan dosyasına eklenmez.

### Deney kaydı

Çalışma sonunda deney izi JSON olarak indirilebilir. Kayıt; ajan yapısını, çalışma kipini, modül sürelerini, girdileri, çıktıları ve çalışma belleğini içerir.

### Bibliyografik çıktılar

* `kaynaklar.ris`
* `kaynaklar.bib`
* `kaynaklar.csv`

### Araştırma raporu

Rapor panoya kopyalanabilir veya `.md` dosyası olarak indirilebilir. Rapor içeriği, kullanılan modüllere göre değişir ve şu bölümleri içerebilir:

* görev ve kullanıcı bağlamı,
* danışma görüşmesi,
* araştırma kapsamı,
* kavram ve terimler,
* Boolean arama stratejisi,
* kaynak özeti,
* konu uzmanı yorumu,
* koleksiyon karar desteği,
* etik ve mahremiyet,
* dijital koruma,
* arşiv düzenleme,
* bilgi okuryazarlığı dersi,
* hizmet tasarımı,
* metadata notu,
* kanıt tablosu sınırlılığı,
* genel sınırlılıklar.

---

## Yerel kayıt ve veri gizliliği

Uygulamanın ajan tasarımları ve ayarları tarayıcıda yerel olarak saklanır.

Kullanılan yerel kayıt anahtarları:

```text
aihan-bby-agents
aihan-bby-settings
```

Dikkat edilmesi gerekenler:

* Tarayıcı verileri temizlenirse kayıtlı ajanlar ve ayarlar silinebilir.
* Aynı cihazı kullanan başka kişiler tarayıcı depolamasına erişebilir.
* Canlı kipte araştırma sorguları seçilen dış servislere gönderilir.
* Kişisel, gizli veya kurumsal olarak sınırlı veriler dış API sorgularında kullanılmamalıdır.
* Üretilen raporlar insan ve konu uzmanı denetiminden geçirilmelidir.

---

## Teknik yapı

### Kullanılan teknolojiler

* HTML5
* CSS3
* Vanilla JavaScript
* Fetch API
* DOMParser
* Web Storage / `localStorage`
* FileReader API
* Blob ve tarayıcı indirme API’leri

### Mimari özellikler

* Tek dosyalı istemci tarafı uygulama
* Haricî JavaScript bağımlılığı yok
* Derleme adımı yok
* Sunucu tarafı veritabanı yok
* Modül kataloğu üzerinden örneklenen iş akışı mimarisi
* Ortak çalışma bağlamı üzerinden modüller arası veri aktarımı
* Her modül için bağımsız yürütme işleyicisi
* Eğitim ve canlı kip için ayrılmış davranışlar
* Hata olsa bile sonraki modüllere geçebilen işlem izi
* Ham dış servis kayıtlarının rapor ve dışa aktarma aşamasında sadeleştirilmesi

### Önerilen proje yapısı

```text
aihan-bby-ajan-laboratuvari/
├── index.html
├── README.md
├── LICENSE
└── assets/
    └── screenshots/
```

Mevcut uygulama yalnızca `index.html` ile de çalışır.

---

## GitHub Pages ile yayımlama

1. Yeni bir GitHub deposu oluşturun.
2. HTML dosyasını `index.html` adıyla deponun kök dizinine ekleyin.
3. Bu dosyayı `README.md` adıyla ekleyin.
4. Depoda **Settings → Pages** bölümünü açın.
5. **Deploy from a branch** seçeneğini belirleyin.
6. Dal olarak `main`, klasör olarak `/root` seçin.
7. Kaydedin.

GitHub Pages adresi genellikle şu yapıda oluşur:

```text
https://KULLANICI-ADI.github.io/DEPO-ADI/
```

---

## Sınırlılıklar

* Dış API kayıtları eksik, gecikmiş veya çelişkili metadata içerebilir.
* DOI doğrulanamaması bir kaydın mutlaka sahte olduğu anlamına gelmez.
* Açık erişim bilgisinin bulunmaması yayının kapalı erişimli olduğunu kanıtlamaz.
* Tam metin incelenmediğinde yöntem ve bulgu çıkarımı yapılmamalıdır.
* Atıf çıktıları bibliyografik metadata kalitesiyle sınırlıdır.
* SRU desteği, kullanılan katalog uç noktasının CORS ve şema yapılandırmasına bağlıdır.
* Tarayıcı tabanlı yapı nedeniyle bazı servisler kurumsal ağ, tarayıcı eklentisi veya güvenlik politikası tarafından engellenebilir.
* Ajan çıktıları kütüphaneci, araştırmacı veya konu uzmanı değerlendirmesinin yerine geçmez.
* Eğitim kipindeki kayıtlar gerçek yayın, DOI veya bilimsel kanıt değildir.

---

## Katkı

Katkı yapmak için:

1. Depoyu çatallayın.
2. Yeni bir dal oluşturun.
3. Değişikliklerinizi uygulayın.
4. Eğitim ve canlı kipleri ayrı ayrı test edin.
5. Açıklayıcı bir commit mesajı yazın.
6. Pull request açın.

Özellikle şu katkılar değerlidir:

* yeni BBY modülleri,
* yeni laboratuvar senaryoları,
* erişilebilirlik geliştirmeleri,
* yeni SRU katalog örnekleri,
* bibliyografik biçim iyileştirmeleri,
* mobil kullanım geliştirmeleri,
* hata düzeltmeleri,
* Türkçe ve İngilizce arayüz desteği.

---

## Lisans

Bu depo için henüz açık kaynak lisansı tanımlanmamıştır. Yeniden kullanım, dağıtım veya türev çalışma koşullarını açıklamak için depoya ayrıca bir `LICENSE` dosyası eklenmelidir.

Bir lisans eklenene kadar içerik üzerinde otomatik olarak açık kaynak kullanım hakkı doğmaz.

---

## Geliştirici

**Ayhan Bozkurt — AI'Han Academy**

* Web: https://ayhanbzkrt.github.io/benaihan/

---

## Akademik ve mesleki kullanım notu

Bu uygulama; BBY eğitimi, kütüphanecilik laboratuvarları, hizmet içi eğitimler, bilgi okuryazarlığı çalışmaları ve araştırma destek süreçlerinde kullanılmak üzere tasarlanmıştır. Üretilen kayıtlar ve değerlendirmeler doğrudan karar yerine geçmez; kullanıcı tarafından doğrulanmalı, kaynakların özgün kayıtları incelenmeli ve gerekli durumlarda konu uzmanına danışılmalıdır.

---

<p align="center">
  <strong>Keşfet · Kur · Çalıştır · Doğrula</strong><br>
  AI'Han BBY Ajan Laboratuvarı
</p>
