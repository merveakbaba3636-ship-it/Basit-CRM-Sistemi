# 🏢 ProCRM Enterprise - Gelişmiş Müşteri İlişkileri Yönetimi

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white) ![GUI](https://img.shields.io/badge/GUI-PyQt6-darkblue) ![Database](https://img.shields.io/badge/Database-SQLite3-lightgrey) ![Security](https://img.shields.io/badge/Security-PBKDF2--SHA256-brightgreen)

ProCRM, işletmelerin müşteri portföylerini, satış kayıtlarını ve destek taleplerini tek bir merkezden, nesne tabanlı ve güvenli bir mimariyle yönetmelerini sağlayan kapsamlı bir CRM (Müşteri İlişkileri Yönetimi) masaüstü uygulamasıdır. PyQt6 ile geliştirilen modern arayüzü sayesinde kullanıcı dostu bir deneyim sunarken, arka plandaki gelişmiş şifreleme ve denetim kaydı (audit log) özellikleri ile kurumsal veri güvenliğini ön planda tutar.

---

## 📸 Uygulama İçi Görseller ve Modüller

### 1. Güvenli Giriş Paneli
> PBKDF2-HMAC-SHA256 algoritması ile salted password hashing kullanan, yönetici ve satıcı rollerine göre yetkilendirme yapan güvenli giriş ekranı.


### 2. Dinamik Yönetim Panosu (Dashboard)
> Toplam Ciro, Müşteri Sayısı, Ortalama Sepet Tutarı ve Açık Talepler gibi kritik finansal verilerin anlık olarak analiz edildiği ana gösterge paneli.


### 3. Müşteri Yönetimi
> Müşteri bilgilerinin, geçmişe dönük kayıtların ve iletişim detaylarının görüntülendiği, düzenlendiği ve kolayca filtrelendiği veri tablosu.


### 4. İşlem Merkezi (Satış ve Destek Talebi)
> Seçilen müşteriye hızlıca yeni bir satış kaydı oluşturma veya müşteri şikayetleri/istekleri için destek talebi (ticket) açma modülü.


### 5. Kapsamlı Satış Kayıtları
> Yapılan tüm satışların tarih, ürün/hizmet kategorisi, ödenen tutar ve işlemi yapan operatör detaylarıyla listelendiği geçmiş paneli.


### 6. Raporlar ve Analiz
> En çok harcama yapan "Top 10 Müşteri" listesi ve müşterilerin şehir bazlı dağılımı gibi işletme istatistiklerinin alındığı raporlama modülü.


### 7. Otomatik Ödül ve Sadakat Programı
> Müşterilerin harcamalarına göre (Standart, Gümüş, Altın, Platin) seviye atladığı, sepet indirimlerinin ve kazanılan puanların otomatik hesaplandığı akıllı algoritma.


### 8. Yönetici Paneli ve Denetim Kaydı (Audit Log)
> Sadece Yönetici rolüne sahip kullanıcıların erişebildiği, sisteme yeni personel ekleme ve tüm operatörlerin yaptığı kritik işlemleri (Satış, Silme, Güncelleme) tarihsel olarak izleme (Audit Log) ekranı.


---

## 🚀 Öne Çıkan Özellikler ve OOP Mimarisi

Proje, kodun okunabilirliğini ve güvenliğini artırmak için **Nesne Tabanlı Programlama (OOP)** prensipleriyle tasarlanmıştır:

* **Role-Based Access (Yetkilendirme):** Yönetici ve Satıcı rolleri ile farklı menü ve işlem yetkileri.
* **Kapsülleme (Encapsulation) & Sadakat Programı:** Harcanan tutara göre otomatik puan hesaplama ve dışarıdan müdahale edilemeyen indirim atamaları.
* **Gelişmiş Veritabanı Şeması:** SQLite3 ile müşteri-satış-talep ilişkisel veritabanı yapısı.
* **Schema Migration (Veri Göçü):** Uygulamanın eski sürümlerinden gelen veritabanlarını kod çökmelerine karşı otomatik olarak yeni şemaya yükseltme.

---

## ⚙️ Kurulum ve Çalıştırma

Projeyi bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyin:

1. Gerekli arayüz kütüphanesini yükleyin:
   ```bash
   pip install PyQt6
