# 🏢 Apartman Şikayet Yönetim Sistemi

![Python](https://img.shields.io/badge/Python-3.10-blue) ![Flask](https://img.shields.io/badge/Flask-2.x-green) ![SQLite](https://img.shields.io/badge/SQLite-3-lightgrey) ![HTML/CSS/JS](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-orange)

Apartman sakinlerinin şikayetlerini kolayca iletebileceği, yöneticinin bu şikayetleri takip edip çözüme kavuşturabileceği tam kapsamlı bir web uygulaması.

---

## ✨ Özellikler

- 🏠 **Sakin Paneli** — Ad, daire numarası ve iletişim bilgisiyle kolayca şikayet oluşturma
- 📋 **Kategori Sistemi** — Gürültü, temizlik, teknik arıza gibi kategorilerle şikayetleri sınıflandırma
- 🔐 **Yönetici Paneli** — Şifre korumalı admin girişi ile tüm şikayetlere erişim
- 🔄 **Durum Takibi** — Şikayetleri *Beklemede*, *İnceleniyor*, *Çözüldü* olarak güncelleme
- 🗑️ **Silme İşlemi** — Çözüme kavuşan şikayetleri sistemden kaldırma
- 📊 **İstatistikler** — Kategori ve durum bazlı özet istatistikler
- 🌐 **REST API** — JSON tabanlı endpoint'lerle frontend'e tam entegrasyon

---

## 🛠 Teknolojiler

| Katman | Teknoloji |
|--------|-----------|
| Backend | Python 3.x / Flask |
| Veritabanı | SQLite (sqlite3) |
| Frontend | HTML / CSS / JavaScript |
| Güvenlik | SHA-256 (şifre hashing) |

---

## 📁 Proje Yapısı

```
apartman-sikayet/
├── app.py               # Flask uygulaması ve API endpoint'leri
├── complaints.db        # SQLite veritabanı (otomatik oluşur)
└── static/
    └── index.html       # Sakin formu + yönetici paneli (tek sayfa uygulama)
```

---

## 🚀 Kurulum

```bash
# 1. Repoyu klonla
git clone https://github.com/AlperenTopcu-1/apartman-sikayet.git
cd apartman-sikayet

# 2. Gerekli kütüphaneleri yükle
pip install flask flask-cors

# 3. Uygulamayı başlat
python app.py
```

> 🌐 Tarayıcında aç: `http://localhost:5000`

---

## 🖼️ Projenin Görüntüsü

![apartman-sikayet-sistemi](apart1.png)
![apartman-sikayet-sistemi](apart.png)

---


## 🗄️ Veritabanı Şeması

| Tablo | Alanlar |
|-------|---------|
| `complaints` | id, name, apartment, contact, category, title, description, status, date, time, created_at |
| `admins` | id, username, password_hash |

---

## 🔌 API Endpoint'leri

| Metot | Endpoint | Açıklama |
|-------|----------|----------|
| `POST` | `/api/admin/login` | Yönetici girişi |
| `GET` | `/api/complaints` | Tüm şikayetleri listele |
| `POST` | `/api/complaints` | Yeni şikayet oluştur |
| `PUT` | `/api/complaints/<id>/status` | Şikayet durumunu güncelle |
| `DELETE` | `/api/complaints/<id>` | Şikayeti sil |
| `GET` | `/api/stats` | İstatistikleri getir |

---

## 🔐 Varsayılan Yönetici Bilgileri

```
Kullanıcı adı : admin
Şifre         : 123456
```

> ⚠️ Üretime almadan önce şifreyi değiştirmeniz önerilir.

---

## 👨‍💻 Geliştirici

Alperen Topcu — [@AlperenTopcu-1](https://github.com/AlperenTopcu-1)
