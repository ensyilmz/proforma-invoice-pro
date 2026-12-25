# Proforma Studio v3

Masaüstü teklif çalışma alanı. Önceki giriş tasarımı korunur; e-posta/şifre girişi, kayıt ve şifre sıfırlama Firebase ile çalışır.

## Hesap ve kayıtlar

Mevcut Firebase projesi kullanılır. Aynı e-posta/şifreyle başka bilgisayarda giriş yapıldığında kaydedilmiş teklifler, firma ayarları ve standart maddeler yüklenir.
Kaydet düğmesi açık teklifi hesabınıza kaydeder; düzenlemeler aynı kaydı günceller. Kaydedilmemiş taslak yalnız bu tarayıcıda hesabınıza özel saklanır.
Eski Firebase arşivi korunur. Eski serbest metinler açıldığında ayrı alanlara aktarılır; tanınmayan satırlar Ek bilgi alanında korunur. Eski genel bilgilendirme kaybolmaz, ek bir madde olarak korunur.
Hesapsız sürümdeki tarayıcı kayıtları girişte onayınızla hesabınıza aktarılabilir. Geçmiş Teklifler > Tarayıcı Kayıtlarını Aktar ile sonradan da aktarabilirsiniz.
Geçmiş Teklifler > Yedek İndir/Yükle JSON yedekleme sağlar. İçe aktarmada aynı kayıt kimliği varsa birleştirme yapılır; sayaç geriye alınmaz.

## Teklif numarası

Yeni Oluştur ve arşivde Kopyala hesap bazlı PF-100001 biçiminde yeni numara ayırır. Sayaç Firebase işleminde güvenli şekilde artırılır; mevcut PF numaralarının üstünden devam eder.
Kaydet, yenileme ve arşiv açma yeni numara üretmez. Numara araç çubuğunda ve A4 sağ üstünde görünür. Eski teklifler yeniden numaralandırılmaz.

## Firma ve taraf bilgileri

Firma Ayarları satıcı, logo, banka ve iletişim bilgilerini saklar. Yeni teklifler bunları otomatik kullanır. Açık teklife uygulama seçeneği yeni taslaklarda başlangıçta açıktır; arşivden açılmış teklifler için kullanıcı seçer.
Logo yükleme sırasında kaydet devre dışıdır; hazır olduğunda önizleme görünür. Aktif teklifin logosu ayrıca değiştirilebilir.
Alıcı/satıcı alanları: ünvan, adres, ülke, numara türü ve numarası, vergi dairesi, ilgili kişi, telefon, e-posta, teslimat adresi ve ek bilgi. Boş alanlar basılmaz. Başlıklar belge diline göre çevrilir; girilen içerik kullanıcı tarafından yazılır.

## Dil ve genel bilgilendirme

Türkçe, İngilizce, Almanca ve Hollandaca desteklenir. Dil değişiminde para birimi varsayılanı TRY/USD/EUR/EUR seçilir; kullanıcı değiştirebilir. Tutarlar kurla çevrilmez.
Yedi standart madde dört dilde hazırdır. İlk maddede {days} alanı ayrı Üretim ve teslimat süresi (iş günü) girdisiyle doldurulur.
+ Madde Ekle ile madde eklenir. Maddelerin dil sekmeleri teklifin dilini değiştirmez. Özel maddelerin çevirisini kullanıcı girer; seçili belge dilinde eksik metin varsa kayıt/PDF uyarır.
Maddeleri Varsayılan Kaydet, düzenlenmiş maddeleri ve varsayılan süreyi hesabınıza saklar. Yeni teklifler bunları kullanır. Standartları Getir yalnız aktif teklifin maddelerini sıfırlar.
6. standart madde KDV ve nakliye tercihlerine göre otomatik uyarlanır; her ikisi kapalıysa özgün metin korunur. Yeni tekliflerde KDV başlangıçta kapalıdır.

## Fiyat ve çıktı

İskonto, kaparo ve ek giderin etkinleştirme seçeneği tutarın yanındadır. Pozitif tutar yazmak alanı otomatik etkinleştirir. Yüzde iskonto 0–100 arasındadır.
KDV ürünlerin iskonto sonrası bedeline uygulanır. Ek gider/nakliye ayrıca eklenir. Kaparo teklif toplamından ayrı, kalan ödemeyi azaltan satır olarak görünür.
Nakliye: alıcıya ait, dahil, ayrıca bildirilecek veya ayrı ücret. Boş tutar sıfır fiyat gibi basılmaz.
Banka başlıkları çevrilir ve kalındır. Tüm IBAN'lar üç sütunda, tek para birimi bir sütunda gösterilir.
A4 ekran genişliğine göre ölçeklenir; PDF gerçek A4 ölçüsünde kalır. Uzun ürün açıklamaları ve maddeler devam sayfalarına bölünür.
Görseller küçültülerek saklanır. Firestore belge boyutunu aşan teklif kaydedilmez; küçültme önerisi gösterilir.

## Teknik not

Kaydedilen teklifler mevcut users/{uid}/proformas yolunu kullanır. Firma/sayaç meta verileri aynı kullanıcı koleksiyonunda _studio_company ve _studio_counter belgeleridir; arşiv listesi bunları göstermez. Mevcut sahiplik tabanlı Firestore izinleri korunur.
Bulut işlemleri internet bağlantısı gerektirir. Firebase veya erişim hatası işlem mesajında gösterilir. Bu sürüm anonim Firebase verisi erişimi açmaz.
Firebase ve PDF kitaplıkları CDN'den yüklenir. GitHub Pages kökünden yayınlanır; CNAME korunur. Favicon artık assets/favicon.svg dosyasıdır.

## A4 belge ve ek gider güncellemesi
Nakliye ve ek gider ayrı göster/gizle seçeneklerine sahiptir. Her iki alana fiyat veya serbest metin (ör. Dahil) yazılabilir; yalnızca geçerli sayısal tutarlar toplamı etkiler. Önceki nakliye durumları ve tutarları açılışta korunur. Nakliye sonucu ticari şartlar yerine fiyat özetinde gösterilir. Kullanıcıya ait genel bilgilendirme metinleri otomatik değiştirilmez.
A4 taraf bilgileri etiketli satırlara ayrıldı; uzun adresler ve e-postalar satır kırar. Fiyat, şartlar ve banka alanları daha okunaklıdır.
QNB logo kaynağı: https://www.qnb.com.tr/qnbyi-taniyin/basin-odasi/logolar-ve-diger-gorseller (bankanın güncel kurumsal logosu).

## İsteğe bağlı ihracat alanları ve PDF kalitesi
Ürün başına GTİP, net/brüt ağırlık, koli/kasa adedi ve garanti; teklif genelinde müşteri referansı ve nakliye sigortası girilebilir. Belgede göster seçeneği kapalıyken alanlar saklanır fakat A4'e basılmaz; boş değerler görünmez. Sigorta metni toplamı değiştirmez, bedeli ayrıca ek gider olarak girilebilir. PDF çıktısı kayıpsız PNG ile masaüstünde 4x, mobilde 3x ölçekle hazırlanır; belge boyutu artabilir.


## Otomatik 6. standart madde
KDV ve nakliye kapalıyken özgün madde korunur. Fiyat tercihleri etkinleştirildiğinde KDV, nakliye durumu ve montaj şartı belge diline göre otomatik uyarlanır. Kullanıcının özelleştirdiği metinler değişmez. Fiyat hesaplaması değişmemiştir.

5. ve 6. standart maddeler yer değiştirdi. Mevcut taslak ve arşiv kayıtlarında sabit madde kimlikleri korunarak yeni sıra uygulanır. 6. ve 7. maddeler normal yazı boyutunu korur ve gerektiğinde satır kırar.
