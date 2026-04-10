# 📄 Liman Radar – Gizlilik Politikası  
**Son Güncelleme:** 10 Nisan 2026  

Bu Gizlilik Politikası, Liman Radar (“Uygulama”) tarafından kullanıcı bilgilerinin nasıl işlendiğini, saklandığını ve korunduğunu açıklar. Uygulamayı kullanarak bu Gizlilik Politikası’nı kabul etmiş olursunuz.

---

## 📍 1. İzinler ve Kullanım Amaçları

Uygulama, temel işlevlerini (haritalama, liman analizi ve konum filtreleme) yerine getirmek için aşağıdaki izinleri kullanır.

### 1.1 Konum İzni (ACCESS_FINE_LOCATION & ACCESS_COARSE_LOCATION)
- Konum izni, yalnızca kullanıcı harita üzerinde kendi yerini görmek veya **"En Yakın Limanlar"** özelliğini kullanmak istediğinde istenir.  
- Konum verileri cihaz üzerinde **anlık olarak** harita merkezleme amacıyla kullanılır.  
- Bu veriler **sunucularımızda saklanmaz** ve **üçüncü taraflarla paylaşılmaz**.

### 1.2 İnternet Erişimi (INTERNET)
- Dünya çapındaki güncel liman verilerini (**PortWatch API**),  
- Harita katmanlarını,  
- Analitik raporları yüklemek için kullanılır.

### 1.3 Reklam Kimliği (AD_ID)
- Uygulama **Google Mobile Ads (AdMob)** kullanmaktadır.  
- Reklam Kimliği (AD_ID), kişiselleştirilmiş veya kişiselleştirilmemiş reklamlar göstermek amacıyla işlenebilir.  

🔗 AdMob Gizlilik Politikası: https://policies.google.com/privacy  

---

## 🖼️ 2. Toplanan Veriler ve Kullanım Amaçları

### 2.1 Liman ve Trafik Verileri
- Liman isimleri, koordinatlar ve gemi trafiği bilgileri **IMF PortWatch ArcGIS servislerinden** çekilir.  
- Bu veriler cihaz üzerinde yerel olarak önbelleğe alınabilir (`ports_cache.json`).  
- Yalnızca analiz ve performans amacıyla kullanılır.

### 2.2 Arama Geçmişi
- Kullanıcının yaptığı son aramalar, kolay erişim sağlamak amacıyla cihazda saklanır.  
- Depolama: **SharedPreferences (yerel depolama)**  
- Bu veriler **sunucuya gönderilmez**.

### 2.3 Anonim Cihaz Tanımlayıcı (UUID)
- Veri isteklerini optimize etmek ve kötüye kullanımı önlemek amacıyla cihazda anonim bir UUID oluşturulabilir.  
- Bu kimlik:
  - Kişisel bilgilerle eşleştirilmez  
  - Kullanıcıyı doğrudan tanımlamaz  

---

## 🔒 3. Veri Saklama ve Silme

- Uygulama verileri (arama geçmişi, önbellek) **yalnızca cihaz üzerinde saklanır**.  
- **Hesap gerekmez:** Kullanıcıdan kayıt veya giriş istenmez.  
- Sunucularımızda kullanıcıya ait profil verisi tutulmaz.  

🗑️ Uygulama kaldırıldığında:
- Tüm yerel veriler **otomatik olarak silinir**  

---

## 🔁 4. Veri Paylaşımı

Uygulama, verilerinizi pazarlama amacıyla **satmaz**.

Veriler yalnızca aşağıdaki servislerle, belirtilen amaçlar doğrultusunda paylaşılır:

- **ArcGIS / PortWatch**  
  - Liman verileri ve harita servisleri için anonim istekler gönderilir  

- **Google AdMob**  
  - Reklam gösterimi ve performans analizi  

---

## 🛡️ 5. Güvenlik

- Tüm veri alışverişi **HTTPS / TLS** ile şifrelenir  
- Veri güvenliği için teknik ve idari önlemler uygulanmaktadır  

---

## 👶 6. Çocukların Gizliliği

- Uygulama, **13 yaş altı çocuklardan bilerek kişisel veri toplamaz**  
- Böyle bir durum tespit edilirse ilgili veriler **derhal silinir**

---

## 📬 7. İletişim

Gizlilik Politikası ile ilgili her türlü soru ve talep için:

📧 **E-posta:** y.selimkart@gmail.com  

---

## ✏️ 8. Değişiklikler

- Bu Gizlilik Politikası zaman zaman güncellenebilir  
- Güncellemeler yayımlandığı anda yürürlüğe girer  
- En güncel tarih, belgenin en üst kısmında yer alır  

---
