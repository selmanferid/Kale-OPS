# KALE OPS

**Industrial Operations · ERP Integration · Operational Traceability**

[English](#english) · [Türkçe](#türkçe)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ecosystem-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/ecosystem-en-light.svg">
  <img alt="KALE TECHNOLOGY project family: KALE OPS and KALE AI" src="assets/ecosystem-en-light.svg" width="800">
</picture>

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

| Area | Scope |
| --- | --- |
| Production | Production records, formulation versions, material reservations and consumption tracking |
| Inventory | Material master data, stock records and location-based visibility |
| Formulations | Versioned recipes, material lists and document preparation |
| Quality and laboratory | Test definitions, shared daily test records, result history and shift reporting |
| Internal logistics | Dispatch and receipt confirmation, internal transport documents and shipment reports |
| Weighing | Vehicle weighing records and links to internal shipments |
| ERP data exchange | File-based import and validation of master data and stock reports |
| Governance | Role-based access, scoped permissions and audit records |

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

### Capability status

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/status-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/status-en-light.svg">
  <img alt="Capability status" src="assets/status-en-light.svg" width="800">
</picture>

Implemented refers to features described as available in current project documentation. Development objectives are not released capabilities. This is not an independent acceptance or performance assessment.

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

| Alan | Kapsam |
| --- | --- |
| Üretim | Üretim kayıtları, reçete versiyonları, malzeme rezervasyonu ve tüketim takibi |
| Stok | Malzeme ana verileri, stok kayıtları ve konum bazlı görünürlük |
| Reçeteler | Versiyonlu reçeteler, malzeme listeleri ve belge hazırlama |
| Kalite ve laboratuvar | Test tanımları, ortak günlük test kayıtları, sonuç geçmişi ve vardiya raporları |
| İç lojistik | Gönderim ve teslim onayı, iç sevk belgeleri ve sevkiyat raporları |
| Tartım | Araç kantar kayıtları ve iç sevkiyatlarla ilişkilendirme |
| ERP veri alışverişi | Ana veri ve stok raporlarının dosya tabanlı aktarımı ve doğrulanması |
| Yönetişim | Rol bazlı erişim, kapsamlı yetkilendirme ve denetim kayıtları |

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

### Yetenek durumu

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/status-tr-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/status-tr-light.svg">
  <img alt="Yetenek durumu" src="assets/status-tr-light.svg" width="800">
</picture>

Uygulandı ifadesi, güncel proje dokümantasyonunda kullanılabilir olarak tanımlanan işlevleri belirtir. Geliştirme hedefleri yayımlanmış yetenek değildir. Bu değerlendirme bağımsız kabul veya performans testi değildir.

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

KALE TECHNOLOGY is the shared project identity of KALE OPS and [KALE AI](https://github.com/selmanferid/kale-ai-project). This repository is a public project overview; it does not contain source code, internal implementation details, proprietary records or a live system link.

KALE TECHNOLOGY, KALE OPS ve [KALE AI](https://github.com/selmanferid/kale-ai-project) için ortak proje kimliğidir. Bu depo kamuya açık proje tanıtımıdır; kaynak kodları, iç uygulama ayrıntıları, özel kayıtlar veya canlı sistem bağlantısı içermez.
