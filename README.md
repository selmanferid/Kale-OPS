# KALE OPS

**Integrated Industrial Operations · ERP Data Exchange · Digital Transformation**

[English](#english) · [Türkçe](#türkçe)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kale-technology-family-v2-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/kale-technology-family-v2-en-light.svg">
  <img alt="KALE TECHNOLOGY project family: KALE AI, KALE OPS and KALE QMS" src="assets/kale-technology-family-v2-en-light.svg" width="800">
</picture>

[KALE AI](https://github.com/selmanferid/kale-ai-project) · **KALE OPS** · [KALE QMS](https://github.com/selmanferid/Kale-QMS)

---

## English

KALE OPS is an industrial operations and decision-support platform developed to complement existing enterprise resource planning (ERP) systems. It brings manufacturing records, inventory, internal logistics and quality workflows into a shared operational environment.

The project focuses on practical manufacturing needs: reliable records, traceability across operational stages, consistent material information and better visibility of day-to-day processes.

### Operational model

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/flow-en-light.svg">
  <img alt="From operational data to traceable decisions" src="assets/flow-en-light.svg" width="800">
</picture>

*Conceptual workflow, not an internal implementation or deployment diagram.*

KALE OPS works alongside the primary ERP system. Current ERP data exchange uses report or spreadsheet imports; the platform does not write directly to the primary ERP. It is not a replacement for financial, accounting or statutory ERP functions.

### Capabilities

**111 documented functions across 12 capability areas.**

| Capability area | Selected functions |
| --- | --- |
| **Production execution** | Draft and planned production records · Material requirements calculated per production record · Corrections preserve previous values and reverse prior movements |
| **Formulation lifecycle** | Recipe families and reusable shared recipes · Preferred approved version · Recipe-level and family-level printable technical sheets |
| **Multi-stage manufacturing** | Intermediate products as formulation inputs · Site-specific applicability of recipe versions · Unified family workspace with recipe, quality and rheometer records |
| **Inventory and reservations** | Opening balance selected from imported stock snapshots · Recalculation when batch or version changes · Authorized release of held output |
| **Material and location master data** | Raw material, intermediate and finished product cards · Multi-site and warehouse definitions · Search and filtering by material and location |
| **ERP data exchange and stock visibility** | Spreadsheet import of material lists and stock reports · Unit normalization for supported units · Warnings for incomplete stock coverage and problematic rows |
| **Internal logistics** | Draft dispatch preparation · Route-based weighing rules · Unique internal document numbering |
| **Weighbridge and transport documentation** | Vehicle entry and exit weighing · Duplicate or unusual weight review with reason · Reasoned unlinking and cancellation of weighing records |
| **Quality and technical evidence** | Configurable quality test definitions and limits · Reasoned corrections with historical results · Independent authorization for trial-material release |
| **Digital laboratory** | Shared spreadsheet-style laboratory workspace · Shift-aware editing and reasoned overrides · Shift reports distinguishing new tests from updates |
| **Operational reporting** | Date-range and date-basis shipment reporting · Pallet discrepancy summaries · Scheduled laboratory shift-report delivery |
| **Governance and work environment** | Configurable role and permission templates · Critical-operation audit history · Connection and application-update notifications |

**[Explore the full capability catalogue →](docs/capabilities-en.md)**

Internal transport documents are operational records, not statutory electronic dispatch documents.

### Illustrative operational scenario

Suppose a manufacturing site needs to transfer a batch of material to another internal location. The sender records the dispatch, links the relevant internal document and weighing information, and the receiving location confirms delivery. The records provide a basis for investigating discrepancies and reviewing the movement.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/example-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/example-en-light.svg">
  <img alt="Illustrative internal material transfer" src="assets/example-en-light.svg" width="800">
</picture>

*Illustrative scenario only; no actual production, shipment or company records are used.*

### Development journey

<!-- PUBLIC-STATUS:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/roadmap-en-light.svg">
  <img alt="Development journey" src="assets/roadmap-en-light.svg" width="800">
</picture>

**Current focus:** Consolidating operational workflows and extending material planning, stock reconciliation and cross-process controls.

**Project stage:** Active development, with operational modules already implemented.

### Capability landscape

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/status-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/status-en-light.svg">
  <img alt="Documented capability areas" src="assets/status-en-light.svg" width="800">
</picture>

The graphic counts individual documented functions, not modules or completion percentages. The detailed catalogue distinguishes available workflows from future objectives. Status is based on project and test documentation, not an independent acceptance or performance assessment.



#### Development objectives

| Area | Objective |
| --- | --- |
| Formulation expansion | Spreadsheet-based recipe import, variation and trial-session workflows, deeper multi-stage chain visualization. |
| Integrated inventory visibility | Complete the shared stock view and connect internal dispatch movements to the independent stock ledger. |
| Material requirements planning | Consolidate material demand across recipes, deduct usable local stock, estimate additional batch needs and propose transfers. |
| ERP reconciliation | Compare independent production and stock records with ERP snapshots; flag missing, duplicate or inconsistent records and consumption differences. |
| Enterprise reporting and alerts | Cross-process reports, configurable tolerances, exception review and consolidated operational alerts. |
| Future integration options | Assess automated read-only ERP synchronization if access becomes available; evaluate deeper field-device workflows. |

**Last reviewed:** December 13, 2026
<!-- PUBLIC-STATUS:END -->

### Technology stack

| Layer | Technology |
| --- | --- |
| Application interface | React · TypeScript |
| Backend | Python · FastAPI |
| Data | PostgreSQL |
| Packaging | Docker |
| Client experience | Responsive web application · PWA |

### Scope and principles

- Complement the primary ERP rather than duplicate its role.
- Maintain traceable operational records and reviewable corrections.
- Separate implemented capabilities from future development objectives.
- Protect proprietary information and restrict access to operational data.

---

## Türkçe

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kale-technology-family-v2-tr-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/kale-technology-family-v2-tr-light.svg">
  <img alt="KALE TECHNOLOGY proje ailesi: KALE AI, KALE OPS ve KALE QMS" src="assets/kale-technology-family-v2-tr-light.svg" width="800">
</picture>

[KALE AI](https://github.com/selmanferid/kale-ai-project) · **KALE OPS** · [KALE QMS](https://github.com/selmanferid/Kale-QMS)

KALE OPS, mevcut kurumsal kaynak planlama (ERP) sistemlerini tamamlamak amacıyla geliştirilen endüstriyel operasyon ve karar destek platformudur. Üretim kayıtlarını, stokları, iç lojistik süreçlerini ve kalite iş akışlarını ortak bir operasyon ortamında bir araya getirir.

Proje; güvenilir kayıtlar, operasyon aşamaları arasında izlenebilirlik, tutarlı malzeme bilgisi ve günlük süreçlerin daha görünür hale gelmesi gibi üretim ihtiyaçlarına odaklanır.

### Operasyon modeli

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-tr-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/flow-tr-light.svg">
  <img alt="Operasyonel veriden izlenebilir kararlara" src="assets/flow-tr-light.svg" width="800">
</picture>

*Kavramsal iş akışı; iç uygulama veya sunucu mimarisi değildir.*

KALE OPS ana ERP sisteminin yanında çalışır. Mevcut ERP veri alışverişi rapor veya tablo dosyası aktarımına dayanır; platform ana ERP sistemine doğrudan veri yazmaz. Finans, muhasebe veya yasal ERP işlevlerinin yerine geçmez.

### Yetenekler

**12 yetenek alanında 111 belgelenmiş işlev.**

| Yetenek alanı | Öne çıkan işlevler |
| --- | --- |
| **Üretim operasyonları** | Taslak ve planlı üretim kayıtları · Üretim kaydı bazında malzeme ihtiyacı hesabı · Önceki değerleri ve ters hareketleri koruyan düzeltmeler |
| **Reçete yaşam döngüsü** | Reçete aileleri ve ortak reçetelerin yeniden kullanımı · Tercih edilen onaylı versiyon · Reçete ve aile bazında yazdırılabilir teknik föyler |
| **Çok aşamalı üretim** | Yarı mamullerin reçete girdisi olarak kullanılması · Reçete versiyonlarının şube bazında uygulanabilirliği · Reçete, kalite ve reometre kayıtlarını birleştiren aile çalışma alanı |
| **Stok ve rezervasyon** | Aktarılan stok fotoğraflarından başlangıç bakiyesi seçimi · Batch veya versiyon değiştiğinde yeniden hesaplama · Yetkili kalite serbest bırakma |
| **Malzeme ve konum ana verileri** | Hammadde, yarı mamul ve mamul stok kartları · Çoklu şube ve depo tanımları · Malzeme ve konum bazlı arama ve filtreleme |
| **ERP veri aktarımı ve stok görünürlüğü** | Stok kartı listelerinin ve stok raporlarının tablo dosyasıyla aktarımı · Desteklenen birimlerde miktar standardizasyonu · Eksik stok kapsamı ve sorunlu satır uyarıları |
| **İç lojistik ve sevkiyat** | Taslak sevkiyat hazırlama · Güzergâh bazlı tartım kuralları · Benzersiz iç belge numaralandırma |
| **Kantar ve taşıma belgeleri** | Araç giriş ve çıkış tartımları · Mükerrer veya olağan dışı tartımın gerekçeli incelenmesi · Kantar bağlantısı kaldırma ve gerekçeli iptal |
| **Kalite ve teknik kanıtlar** | Tanımlanabilir kalite testleri ve limitler · Geçmiş sonuçları koruyan gerekçeli düzeltmeler · Deneme malzemesi için bağımsız serbest bırakma yetkisi |
| **Dijital laboratuvar** | Ortak tablo benzeri laboratuvar çalışma alanı · Vardiya bazlı düzenleme ve gerekçeli değişiklik · Yeni testleri güncellemelerden ayıran vardiya raporları |
| **Operasyonel raporlama** | Tarih aralığı ve tarih esası bazında sevkiyat raporu · Palet farkı özetleri · Laboratuvar vardiya raporlarının zamanlanmış gönderimi |
| **Yönetişim ve dijital çalışma ortamı** | Düzenlenebilir rol ve yetki şablonları · Kritik işlemler için denetim geçmişi · Bağlantı ve uygulama güncelleme bildirimleri |

**[Tüm yetenek kataloğunu incele →](docs/capabilities-tr.md)**

İç sevk belgeleri operasyonel kayıtlardır; resmî e-irsaliye niteliği taşımaz.

### Temsili operasyon senaryosu

Bir üretim tesisinin başka bir iç konuma malzeme aktarması gerektiğini varsayalım. Gönderen taraf sevkiyatı kaydeder, ilgili iç belge ve tartım bilgilerini ilişkilendirir. Teslim alan konum teslimi onaylar. Oluşan kayıtlar, farkların incelenmesi ve malzeme hareketinin değerlendirilmesi için temel sağlar.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/example-tr-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/example-tr-light.svg">
  <img alt="Temsili iç malzeme transferi" src="assets/example-tr-light.svg" width="800">
</picture>

*Tamamen temsili bir senaryodur; gerçek üretim, sevkiyat veya şirket kayıtları içermez.*

### Gelişim aşamaları

<!-- PUBLIC-STATUS-TR:START -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-tr-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/roadmap-tr-light.svg">
  <img alt="Gelişim aşamaları" src="assets/roadmap-tr-light.svg" width="800">
</picture>

**Mevcut odak:** Operasyonel iş akışlarının geliştirilmesi; malzeme planlama, stok mutabakatı ve süreçler arası kontrollerin genişletilmesi.

**Proje durumu:** Aktif geliştirme; operasyonel modüller uygulanmış durumda.

### Yetenek haritası

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/status-tr-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/status-tr-light.svg">
  <img alt="Belgelenmiş yetenek alanları" src="assets/status-tr-light.svg" width="800">
</picture>

Grafikte modül sayısı veya tamamlanma yüzdesi değil, belgelenmiş ayrı işlevlerin sayısı gösterilir. Ayrıntılı katalog mevcut iş akışlarını gelecek hedeflerinden ayırır. Durum, proje ve test dokümantasyonuna dayanır; bağımsız kabul veya performans testi değildir.



#### Geliştirme hedefleri

| Alan | Hedef |
| --- | --- |
| Reçete kapsamının genişletilmesi | Excel tabanlı reçete aktarımı, varyasyon ve deneme oturumları, daha kapsamlı çok aşamalı zincir görünümü. |
| Bütünleşik stok görünürlüğü | Ortak stok görünümünün tamamlanması ve iç sevkiyat hareketlerinin bağımsız stok defterine bağlanması. |
| Hammadde ihtiyaç planlama | Reçeteler arasında ihtiyacın konsolidasyonu, kullanılabilir yerel stokun düşülmesi, ek batch ihtiyacının hesaplanması ve transfer önerileri. |
| ERP mutabakatı | Bağımsız üretim ve stok kayıtlarını ERP fotoğraflarıyla karşılaştırma; eksik, mükerrer veya tutarsız kayıtları ve sarf farklarını işaretleme. |
| Kurumsal raporlama ve uyarılar | Süreçler arası raporlar, yapılandırılabilir toleranslar, istisna değerlendirmesi ve bütünleşik operasyon uyarıları. |
| İleri entegrasyon seçenekleri | Erişim imkânı oluşursa otomatik salt okunur ERP senkronizasyonunu değerlendirme; saha cihazı iş akışlarını genişletme. |

**Son inceleme:** 13 Aralık 2026
<!-- PUBLIC-STATUS-TR:END -->

### Teknoloji yığını

| Katman | Teknoloji |
| --- | --- |
| Uygulama arayüzü | React · TypeScript |
| Backend | Python · FastAPI |
| Veri | PostgreSQL |
| Paketleme | Docker |
| Kullanıcı deneyimi | Duyarlı web uygulaması · PWA |

### Kapsam ve ilkeler

- Ana ERP'nin rolünü tekrarlamak yerine onu tamamlamak.
- İzlenebilir operasyon kayıtları ve incelenebilir düzeltmeler sağlamak.
- Uygulanmış yetenekleri gelecekteki hedeflerden ayırmak.
- Özel bilgileri korumak ve operasyonel verilere erişimi sınırlandırmak.

---

## About this repository / Bu depo hakkında

KALE TECHNOLOGY is the shared project identity of [KALE AI](https://github.com/selmanferid/kale-ai-project), KALE OPS and [KALE QMS](https://github.com/selmanferid/Kale-QMS) (concept stage; scope under definition). This repository is a public project overview; it does not contain source code, internal implementation details, proprietary records or a live system link.

KALE TECHNOLOGY; [KALE AI](https://github.com/selmanferid/kale-ai-project), KALE OPS ve [KALE QMS](https://github.com/selmanferid/Kale-QMS) (kavramsal aşama; kapsamı belirleniyor) için ortak proje kimliğidir. Bu depo kamuya açık proje tanıtımıdır; kaynak kodları, iç uygulama ayrıntıları, özel kayıtlar veya canlı sistem bağlantısı içermez.
