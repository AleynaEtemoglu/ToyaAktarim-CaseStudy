# 📊 ToyaAktarım — Excel'den SQL Server'a Veri Aktarım Sihirbazı

> **Not:** Bu proje, **Toya Yazılım** bünyesinde gerçekleştirilen 40 günlük Bilgisayar Mühendisliği yaz stajı kapsamında geliştirilmiştir. Kurumsal gizlilik gereği kaynak kodları paylaşılmamaktadır; bu depo projenin mimarisini, teknik özelliklerini ve veri güvenliği yaklaşımını sergilemek amacıyla oluşturulmuştur.

## 🎯 Projenin Amacı ve Çözülen Problem
İşletmelerin dış kaynaklardan aldığı Excel dosyaları genellikle standart dışı sütun başlıkları, eksik/bozuk hücreler, ondalık ayraç (nokta/virgül) karmaşası ve metin-sayı uyuşmazlıkları içerir. Bu verilerin doğrudan veritabanına yazılması yabancı anahtar (Foreign Key) hatalarına, veri kirliliğine ve sistem çökmelerine yol açar.

**ToyaAktarım**, bu süreci güvenli hale getirmek için geliştirilmiş, **ToyaPos** (Satış Noktası & Otomasyon) ve **ToyaPlus** (ERP) sistemlerinin ikisini de tek bir arayüzden destekleyen **4 adımlı bir masaüstü aktarım sihirbazıdır**.

## 🛠️ Kullanılan Teknolojiler ve Mimari
* **Dil & Arayüz:** C# Windows Forms (.NET)
* **ORM & Veri Erişimi:** Entity Framework (`AktarimDbContext`)
* **Veritabanı:** Microsoft SQL Server (MS SQL)
* **Servis Katmanı:** `StokService`, `CariService`
* **Veri Güvenliği:** `DbContextTransaction` (Atomik işlem ve Rollback)

## 🔄 4 Adımlı Sihirbaz (Wizard) Akışı

### 1. Bağlantı ve Hedef Seçimi
* Hedef uygulama (**ToyaPos** veya **ToyaPlus**) ve aktarım türü (**Stok Kartı** veya **Cari Kartı**) seçilir.
* Sunucu (Server) ve veritabanı (Database) bağlantısı anlık olarak test edilir.

### 2. Excel Yükleme ve Ön İzleme
* `.xlsx` / `.xls` dosyaları sürükle-bırak veya dosya seçiciyle yüklenir.
* Veriler veritabanına yazılmadan önce bellekte (`DataTable`) tutulur ve toplam kayıt sayısı anında gösterilir.

### 3. Akıllı Alan Eşleştirme (Smart Column Mapping)
* Önce birebir sütun eşleşmeleri, ardından metin temizleme/benzerlik algoritmalarıyla otomatik eşleştirme yapılır.
* Zorunlu alanlar `(*)` ile işaretlenir; eksik bırakıldığında kullanıcıyı uyararak hatalı ilerlemeyi engeller.
* İlişkisel alanlar (Departman / KDV oranı, Birim, Grup vb.) için açılır seçim pencereleri (Popup) ve varsayılan değer atama desteği sunulur.

### 4. Doğrulama, Canlı Düzeltme ve Çift Kilitli Güvenli Aktarım
* **Doğrulama Kuralları:** Zorunlu alan kontrolü, sayısal tip denetimi, nokta/virgül normalizasyonu, barkod için `VARCHAR(50)` sınır ve gizli karakter kontrolü uygulanır.
* **Canlı Düzeltme:** Hatalı satırlar kırmızı renkle listenin en üstüne taşınır; kullanıcı hücreleri doğrudan arayüz üzerinde düzeltip tekrar tarama yapabilir.
* **Çift Kilitli Güvenlik:** **Tara** işlemi yapılıp **hata sayısı 0** olmadan aktarım butonu aktifleşmez.

## 🛡️ Transaction, Audit Trail ve Geri Alma (Rollback)
* **Transaction Koruması:** Aktarım sırasında tek bir satır bile hata verirse tüm işlem geri alınır; veritabanında yarım veya bozuk kayıt kalmaz.
* **Benzersiz İşlem Kodu (`batchId`):** Her aktarım `SYM-20261007...` gibi benzersiz bir kodla etiketlenir.
* **Geri Çek (Undo Import):** Gerektiğinde yapılan aktarım Foreign Key bağımlılık sırasına göre (hareketler → barkodlar → fiyatlar → birimler → ana kartlar) güvenle geri alınabilir.

## 🗄️ Kullanılan Tablolar ve İşlem Sırası

<details>
<summary><b>ToyaPos — Stok ve Cari Aktarım Sırası</b></summary>

* **Stok Aktarımı (INSERT):** `Sayim*` → `StokKategoriler*` → `Stoklar` → `StokBirimler` → `StokBarkodlar` → `SayimDetaylar*`
* **Stok Geri Alma (ROLLBACK):** `SayimDetaylar` → `Sayimlar` → `StokBarkodlar` → `StokBirimler` → `Stoklar` → `StokKategoriler` *(yalnızca kullanılmayanlar)*
* **Cari Aktarımı (INSERT):** `Iller & Ilceler*` → `Cariler` → `CariHareketler*`
* **Cari Geri Alma (ROLLBACK):** `CariHareketler` *(batch etiketli)* → `Cariler` *(yalnızca yeni kartlar)*
</details>

<details>
<summary><b>ToyaPlus — Stok ve Cari Aktarım Sırası</b></summary>

* **Stok Aktarımı (INSERT):** `PlusStokSayimlar*` → `stok_grup, stok_marka, stok_model, stok_tnm_renk, ozel_kod, ozel_kod_detay*` → `PlusStok` → `PlusStokBirim` → `PlusStokBarkod` → `PlusStokFiyat` → `PlusStokSayimDetaylar*`
* **Stok Geri Alma (ROLLBACK):** `stok_sayimdetay` → `stok_sayim` → `stok_barkod` → `stok_fiyat` → `stok_birim` → `stok`
* **Cari Aktarımı (INSERT):** `aciklama, tnm_il, tnm_ilce, ozel_kod, ozel_kod_detay*` → `PlusCariler` →
