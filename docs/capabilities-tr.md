# KALE OPS — Ayrıntılı yetenek kataloğu

[Ana proje sayfası](../README.md#türkçe) · [English](capabilities-en.md)

Bu katalog 13 Aralık 2026 tarihli proje ve test kapsamı belgelerinden türetilmiştir. İşlevler, ayrı yazılım modülleri veya bağımsız olarak doğrulanmış olgunluk puanları değil, belgelenmiş operasyonel yeteneklerdir.

## Belgelenmiş mevcut yetenekler

### Üretim operasyonları

- Taslak ve planlı üretim kayıtları
- Onaylı veya deneme reçete versiyonu seçimi
- Ondalıklı batch ve hedef ağırlıktan batch önerisi
- Ayrı tüketim ve çıktı konumları
- Üretim kaydı bazında malzeme ihtiyacı hesabı
- Tamamlamada sarf ve ürün giriş kaydı
- Stok yetersizliğinde gerekçeli tamamlama ve eksik kaydı
- İptalde rezervasyonun serbest bırakılması
- Önceki değerleri ve ters hareketleri koruyan düzeltmeler

### Reçete yaşam döngüsü

- Reçete aileleri ve ortak reçetelerin yeniden kullanımı
- Bir çıktı için birden fazla reçete
- Kalıcı reçete kimliği ve versiyon geçmişi
- Versiyon kopyalama ve değişen malzemelerin karşılaştırılması
- Taslak, deneme, onaylı ve arşiv durumları
- Tercih edilen onaylı versiyon
- Üretimde kullanılmadan önce gerekçeli onay geri alma
- Onaylı veya kullanılmış reçetelerin düzenlemeye karşı korunması
- Kanonik stok kartından malzeme seçimi
- Otomatik grup ağırlığı ve desteklenen birim dönüşümleri
- Reçete ve aile bazında yazdırılabilir teknik föyler

### Çok aşamalı üretim

- Yarı mamullerin reçete girdisi olarak kullanılması
- Yarı mamulü üreten reçetelerin bulunması
- Aileye özel sıralı üretim rotaları
- Reçete versiyonlarının şube bazında uygulanabilirliği
- Rota uyumluluğu uyarıları
- Reçete, kalite ve reometre kayıtlarını birleştiren aile çalışma alanı

### Stok ve rezervasyon

- Aktarılan stok fotoğraflarından başlangıç bakiyesi seçimi
- Hareket bazlı bağımsız stok hesabı
- Planlamada fiziksel sarf olmadan malzeme rezervasyonu
- Üretim ihtiyacında fiziksel, rezerve, bekleyen ve kullanılabilir miktarlar
- Eksik miktar ve diğer şubelerdeki stok bilgisi
- Batch veya versiyon değiştiğinde yeniden hesaplama
- Gerekçeli negatif stok bakiyelerinin kayıt altına alınması
- Geçmişi korunarak eklenen stok hareketleri
- Deneme çıktısının kalite blokajıyla kullanılabilir stoktan ayrılması
- Yetkili kalite serbest bırakma

### Malzeme ve konum ana verileri

- Hammadde, yarı mamul ve mamul stok kartları
- Kanonik malzeme adları ve alternatif ad eşleştirme
- Ad çakışmalarının incelenmesi ve yeniden eşleştirme
- Kaynak bilgisiyle malzeme kayıtları
- Çoklu şube ve depo tanımları
- Depo, üretim ve silo konumu tanımları
- Konumların aktif veya pasif yapılması
- Malzeme ve konum bazlı arama ve filtreleme

### ERP veri aktarımı ve stok görünürlüğü

- Stok kartı listelerinin ve stok raporlarının tablo dosyasıyla aktarımı
- Onay öncesi önizleme ve sorun çözümü
- Tekrarlanan dosya aktarımlarının kontrolü
- Belirsiz veya eşleşmeyen malzeme satırlarının incelenmesi
- Orijinal bilgi korunarak negatif değerlerin gerekçeli incelenmesi
- Desteklenen birimlerde miktar standardizasyonu
- Tam ve kısmi stok fotoğrafları
- Geçmiş stok fotoğrafı seçimi
- Satır bazında kaynak ve rapor tarihi
- Eksik stok kapsamı ve sorunlu satır uyarıları

### İç lojistik ve sevkiyat

- Taslak sevkiyat hazırlama
- Kaynak şubede gönderim ve hedef şubede teslim onayı
- Palet ve malzeme miktarlarının kaydı
- Teslimat farklarının açıklamayla kaydı
- Güzergâh bazlı tartım kuralları
- Sevkiyat tarihi farklılığında onay
- Standart ve test belgelerinin ayrılması
- Gerekçeli iptal
- Benzersiz iç belge numaralandırma

### Kantar ve taşıma belgeleri

- Araç giriş ve çıkış tartımları
- Yükleme veya boşaltmada ölçülen net yük
- Tek kantar fişine birden fazla sevk belgesi bağlama
- Çok duraklı sefer desteği
- Mükerrer veya olağan dışı tartımın gerekçeli incelenmesi
- Araç net yükünün sevkiyat kalem miktarlarından ayrı tutulması
- İç sevk belgesi yazdırma ve PDF
- Gerekçeli üst bilgi düzeltmesi ve revizyon geçmişi
- Kantar bağlantısı kaldırma ve gerekçeli iptal

### Kalite ve teknik kanıtlar

- Tanımlanabilir kalite testleri ve limitler
- Reçete versiyonu veya üretim kaydına bağlı sonuçlar
- Uygun, uygun değil ve değerlendirme bekliyor durumları
- Geçmiş sonuçları koruyan gerekçeli düzeltmeler
- Reometre grafiği veya raporunun kanıt olarak eklenmesi
- Kalite sonuçları ve eklerin teknik föyde gösterilmesi
- Deneme malzemesi için bağımsız serbest bırakma yetkisi

### Dijital laboratuvar

- Ortak tablo benzeri laboratuvar çalışma alanı
- Çok numuneli test kayıtları
- Otomatik sonuç, ortalama ve maksimum hesaplamaları
- Çakışma kontrollü çok cihazlı eş zamanlı veri girişi
- Otomatik kayıt ve klavye ile gezinme
- Tablo dosyalarından kopyalama ve yapıştırma
- Vardiya bazlı düzenleme ve gerekçeli değişiklik
- Ortak ve kişisel hesaplarda işlemi yapan personelin kaydı
- İptal talebi ve onay veya ret
- Filtrelenebilir değişiklik geçmişi
- Seçilen verilerden Excel ve PDF çıktısı
- Geçmiş Excel kayıtlarının aktarılması
- Yeni testleri güncellemelerden ayıran vardiya raporları

### Operasyonel raporlama

- Tarih aralığı ve tarih esası bazında sevkiyat raporu
- Şube ve güzergâh bazlı özetler
- Malzeme bazında konsolide toplamlar
- Kayıtlı, geçici ve bekleyen tartım ayrımı
- Palet farkı özetleri
- Taslak, iptal ve test sevkiyatlarının ayrılması
- Ekran filtreleriyle tutarlı Excel çıktıları
- Yazdırılabilir yönetici özet föyleri
- Laboratuvar vardiya raporlarının zamanlanmış gönderimi

### Yönetişim ve dijital çalışma ortamı

- Düzenlenebilir rol ve yetki şablonları
- Şube kapsamına bağlı veri ve işlem erişimi
- Yetkiye göre ekran ve işlem görünürlüğü
- Kullanıcı ve hesap yönetimi
- Salt okunur erişim rolleri
- Kritik işlemler için denetim geçmişi
- Denetim kayıtlarını filtreleme ve Excel çıktısı
- Role göre operasyon kısayolları
- Duyarlı web arayüzü ve kurulabilir PWA
- Bağlantı ve uygulama güncelleme bildirimleri

## Geliştirme hedefleri

| Alan | Hedef |
| --- | --- |
| Reçete kapsamının genişletilmesi | Excel tabanlı reçete aktarımı, varyasyon ve deneme oturumları, daha kapsamlı çok aşamalı zincir görünümü. |
| Bütünleşik stok görünürlüğü | Ortak stok görünümünün tamamlanması ve iç sevkiyat hareketlerinin bağımsız stok defterine bağlanması. |
| Hammadde ihtiyaç planlama | Reçeteler arasında ihtiyacın konsolidasyonu, kullanılabilir yerel stokun düşülmesi, ek batch ihtiyacının hesaplanması ve transfer önerileri. |
| ERP mutabakatı | Bağımsız üretim ve stok kayıtlarını ERP fotoğraflarıyla karşılaştırma; eksik, mükerrer veya tutarsız kayıtları ve sarf farklarını işaretleme. |
| Kurumsal raporlama ve uyarılar | Süreçler arası raporlar, yapılandırılabilir toleranslar, istisna değerlendirmesi ve bütünleşik operasyon uyarıları. |
| İleri entegrasyon seçenekleri | Erişim imkânı oluşursa otomatik salt okunur ERP senkronizasyonunu değerlendirme; saha cihazı iş akışlarını genişletme. |

Kapsam sınırları: Dosya tabanlı ERP veri alışverişi; ana ERP'ye doğrudan yazma yoktur. İç belgeler resmî e-irsaliye değildir. Planlanan işlevler yayımlanmış özellik olarak gösterilmez. Gerçek veriler, kaynak kodu, güvenlik yapılandırması ve iç uygulama ayrıntıları paylaşılmaz.
