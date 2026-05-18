[README_Eğitim_Kurumu.md](https://github.com/user-attachments/files/27961440/README_Egitim_Kurumu.md)
# 🏫 Dershane Yönetim Sistemi

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![PyQt5](https://img.shields.io/badge/PyQt5-GUI-green.svg)](https://pypi.org/project/PyQt5/)
[![SQLite](https://img.shields.io/badge/SQLite-Veritabanı-lightgrey.svg)](https://www.sqlite.org/)

#### Python ve PyQt5 ile geliştirilmiş, SQLite tabanlı masaüstü dershane yönetim uygulaması. Öğrenci ve eğitmen yönetiminden kurs takibine, not girişinden deneme sınavı analizine kadar kapsamlı bir eğitim kurumu platformu.

---

## 🚀 Özellikler

### 👨‍🏫 Eğitmen Paneli

- **Rol Tabanlı Giriş:** Eğitmenler kendi kullanıcı adı ve şifresiyle sisteme giriş yapar.
- **Kurs Yönetimi:** 20 farklı ders alanında (TYT/AYT) kurs oluşturma ve yönetme.
- **Öğrenci Takibi:** Kursa kayıtlı öğrencilerin listesini görüntüleme ve not girişi yapma.
- **Özel Ders Planlama:** Öğrencilerle birebir özel ders randevusu oluşturma.

### 🎓 Öğrenci Paneli

- **Kurs Kaydı:** Müsait kontenjanı olan kurslara kolayca kayıt olma.
- **Not Takibi:** Derse göre notların listelenmesi ve ortalama hesaplama.
- **Deneme Sınavları:** TYT/AYT deneme sınavı sonuçlarını kaydetme ve geçmiş performansı görüntüleme.
- **Özel Ders Görüntüleme:** Eğitmen tarafından atanan özel ders programını takip etme.

### 📚 Kurs ve Ders Yönetimi

- **20 Farklı Ders:** Matematik, Türkçe, Fizik, Kimya, Biyoloji, Tarih, Coğrafya ve AYT dersleri dahil geniş müfredat.
- **Kontenjan Takibi:** Her kurs için kayıtlı öğrenci sayısı ve doluluk oranı.
- **Program Yönetimi:** Kurs haftalık ders programının düzenlenmesi.

### 🔔 Bildirim Sistemi

- **Toast Bildirimleri:** İşlem başarılarında animasyonlu bildirim mesajları.
- **Fade In/Out Animasyonu:** Pürüzsüz görsel geçiş efektleri.

### 💾 Veri Yönetimi

- **SQLite Veritabanı:** Tüm veriler `dershane.db` dosyasında güvenle saklanır.
- **Kalıcı Kayıt:** Uygulama kapatılıp açıldığında tüm veriler korunur.

---

## 🛠️ Kurulum

### Gereksinimler

```
Python 3.8+
PyQt5
```

### Bağımlılıkları Yükle

```bash
pip install PyQt5
```

### Uygulamayı Çalıştır

```bash
python dershane_29.py
```

---

## 👤 Varsayılan Kullanıcılar

| Rol | Kullanıcı Adı | Şifre |
|-----|--------------|-------|
| Eğitmen | emre.yilmaz | 1234 |
| Eğitmen | selin.demir | 1234 |
| Öğrenci | Kayıt ekranından oluşturulur | — |

---

## 📁 Proje Yapısı

```
📦 Dershane-Yonetim-Sistemi
 ├── dershane_29.py     # Ana uygulama dosyası
 └── dershane.db        # SQLite veritabanı
```

---

## 🗄️ Veri Modelleri

| Sınıf | Açıklama |
|-------|----------|
| `Egitmen` | Eğitmen kullanıcı bilgileri ve uzmanlık alanı |
| `Ogrenci` | Öğrenci profili, notlar ve deneme sonuçları |
| `Kurs` | Ders bilgisi, eğitmen ve kayıtlı öğrenciler |

---

## 💻 Kullanılan Teknolojiler

- **Python** — Uygulama dili
- **PyQt5** — Masaüstü GUI çerçevesi
- **SQLite** — Yerel veritabanı
