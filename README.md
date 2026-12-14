# ☁️ Bulut Tabanlı Kampüs Etkinlik ve Katılımcı Kayıt Sistemi

![Python](https://img.shields.io/badge/Python-3.11--slim-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose_v2-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2_t3.micro-FF9900?style=flat&logo=amazonaws&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite3-Named_Volume-003B57?style=flat&logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-Academic_Project-lightgrey?style=flat)

Üniversite bünyesindeki öğrenci kulüpleri ve akademik birimlerin etkinlik duyuru, kontenjan takibi ve katılımcı kayıt süreçlerini otomatikleştiren; **Amazon Web Services (AWS) EC2** bulut altyapısı üzerinde **Docker konteynerleri** ve **kalıcı veri hacmi (Docker Named Volume)** kullanılarak sanallaştırılmış dinamik web tabanlı yönetim sistemi.

---

## 🔗 Proje Bağlantıları ve Teslim Materyalleri

* **Canlı Uygulama (AWS EC2):** `http://13.62.103.114`
* **Proje Deposu & Sunum Videosu (Google Drive):** [Arşiv ve MP4 Sunumu Görüntüle](https://drive.google.com/file/d/1XWgh-B_rvgmeE-H9nWLWUMYz9SB5vSyl/view?usp=sharing)
* **Akademik Rapor:** `251307117_Rapor-v6.docx` (IEEE Çift Sütun Formatı)

---

## 📌 Problem Tanımı ve Çözüm Yaklaşımı

Kampüs içi seminer, çalıştay ve kulüp etkinliklerinde manuel liste tutma veya statik form kullanma yöntemleri eşzamanlı taleplerde kontenjan aşımına, mükerrer öğrenci kayıtlarına ve veri kaybına yol açmaktadır. Bu proje söz konusu sorunları bulut tabanlı izole bir mimariyle çözer:

* **Atomik Kontenjan Kontrolü:** Her kayıt isteğinde veritabanındaki kontenjan değeri kontrol edilir; kontenjan `0` ise yeni kayıt engellenir, uygunsa kayıt eklenip kontenjan `1` azaltılır.
* **Mükerrer Kayıt Koruması:** `ogrenci_no` ve `etkinlik_id` çifti sorgulanarak aynı öğrencinin aynı etkinliğe birden fazla kez kayıt olması arka uçta bloklanır.
* **Sıfır Yerel Donanım Yükü:** Tüm servisler yerel bilgisayar yerine AWS bulut sunucusu üzerinde 7/24 erişilebilir biçimde barındırılır.
* **Konteyner Bağımsız Veri Kalıcılığı:** Veritabanı dosyası konteynerin geçici katmanında değil, dışarıya bağlanan (mounted) kalıcı Docker Volume üzerinde saklanır.

---

## 🏗️ Sistem Mimarisi ve 4 Katmanlı Sanallaştırma

Sistem, bulut altyapısından uygulama katmanına kadar dört temel sanallaştırma sütunu üzerine inşa edilmiştir:

```text
[ İstemci / Web Tarayıcısı ]
             │  HTTP GET / POST (Port 80)
             ▼
┌─────────────────────────────────────────────────────────────────┐
│  AWS Cloud - EC2 t3.micro (Ubuntu 26.04.1 LTS / Kernel v6.8.0)  │
│  Security Group: Inbound TCP 80 (0.0.0.0/0) & TCP 22 (SSH)      │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Docker Engine & Compose v2                               │  │
│  │  Container: kampus_kayit_app (python:3.11-slim)           │  │
│  │  • Port Eşleme (Bridge Network): 0.0.0.0:80 ──► 8000/tcp  │  │
│  │  • ASGI Sunucusu: Uvicorn                                 │  │
│  │  • Arka Uç (Backend): Python FastAPI                      │  │
│  │  • Ön Yüz (Frontend): Jinja2 HTML5 / Responsive CSS       │  │
│  └──────────────────────────────┬────────────────────────────┘  │
│                                 │ Volume Mount (/data)          │
│                                 ▼                               │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Docker Named Volume: proje_kampus_db_data                │  │
│  │  • Kalıcı Veritabanı Dosyası: /data/kampus.db (SQLite3)   │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

1. **Sunucu Sanallaştırma (IaaS):** AWS Nitro/KVM Tip-1 hipervizörü üzerinde koşan `t3.micro` (1 vCPU, 1 GB RAM) Ubuntu 26.04 sanal makinesi.
2. **Uygulama Sanallaştırma:** `Dockerfile` ile bağımlılıkları izole edilmiş, hafif `python:3.11-slim` tabanlı konteyner imajı.
3. **Depolama Sanallaştırma:** Konteyner silinse veya yeniden derlense dahi verileri koruyan `proje_kampus_db_data` birimi.
4. **Ağ ve Web Katmanı Sanallaştırma:** Ek bir ters vekil (Nginx/Apache) yükü olmadan Docker köprü ağı üzerinden doğrudan `80:8000` port yönlendirmesi.

---

## 🗄️ Veritabanı Şeması (ERD) ve İş Mantığı

Veritabanı `/data/kampus.db` yolunda SQLite3 motoru üzerinde çalışır ve iki tablo arasında **1:N (Bire-Çok)** ilişkisel bütünlük sağlar:

```mermaid
erDiagram
    ETKINLIKLER ||--o{ KATILIMCILAR : "1:N (etkinlik_id)"
    ETKINLIKLER {
        int id PK "Birincil Anahtar (Otomatik Artan)"
        string baslik "Etkinlik Adı"
        string tarih "Etkinlik Tarihi"
        int kontenjan "Güncel Kalan Kontenjan"
    }
    KATILIMCILAR {
        int id PK "Birincil Anahtar (Otomatik Artan)"
        string ogrenci_no "Öğrenci Numarası"
        string ad_soyad "Katılımcı Adı Soyadı"
        int etkinlik_id FK "İlgili Etkinlik ID"
    }
```

### Arka Uç Kayıt Doğrulama Algoritması
1. Kullanıcıdan `ogrenci_no`, `ad_soyad` ve `etkinlik_id` parametreleri alınır.
2. `katilimcilar` tablosunda aynı öğrenci numarası ve etkinlik ID'si sorgulanır; kayıt varsa işlem reddedilir (`HATA: Zaten kayitlisiniz!`).
3. `etkinlikler` tablosundan ilgili etkinliğin `kontenjan` değeri okunur; `kontenjan <= 0` ise işlem reddedilir (`HATA: Kontenjan dolmuştur!`).
4. Koşullar sağlanıyorsa katılımcı tabloya eklenir, etkinlik kontenjanı `1` düşürülür ve işlem `commit` edilerek kullanıcıya başarı mesajı döndürülür.

---

## 🔌 Uygulama Rotaları (Endpoints)

| Metot | Uç Nokta (Route) | Açıklama |
| :--- | :--- | :--- |
| `GET` | `/` | Mevcut etkinlikleri, kalan kontenjanları ve katılımcı listesini veritabanından çekerek Jinja2 arayüzünü render eder. |
| `POST` | `/kayit` | Form verilerini doğrular, mükerrer kayıt ve kontenjan kontrolü yaparak yeni katılımcıyı veritabanına kaydeder. |

---

## 📊 Canlı Performans ve Kaynak Tüketimi (`docker stats`)

Canlı AWS EC2 `t3.micro` sunucusu üzerinde `sudo docker stats --no-stream kampus_kayit_app` ve yerel gecikme testleriyle (`curl -w '%{time_total}'`) ölçülen ampirik veriler:

| Ölçüm Metriği | Docker Konteyner Değeri | Geleneksel Sanal Makine (VM) Karşılaştırması |
| :--- | :--- | :--- |
| **CPU Kullanımı** | `%0.15` | Ayrı işletim sistemi çekirdeği nedeniyle belirgin daha yüksek |
| **Bellek (RAM) Tüketimi** | `36.58 MiB / 908.6 MiB (%4.03)` | ~600–800 MB (**%94 bellek tasarrufu**) |
| **Ağ G/Ç (Net I/O)** | `8.38 kB / 19.5 kB` | Hafif HTTP/ASGI paket yükü |
| **Blok G/Ç (Block I/O)** | `0 B / 209 kB` | Minimal disk okuma/yazma maliyeti |
| **Yanıt Gecikmesi (Latency)** | `5.03 ms` (`0.005035 sn`) | Asenkron Uvicorn ASGI çekirdeği ile yüksek hız |
| **Başlama Süresi (Boot)** | `~1.2 saniye` | `~55 saniye` |
| **Aktif İş Parçacığı (PIDS)** | `2` | Çoklu arka plan sistem servisleri |

---

## 🛠️ Geliştirme Sürecinde Karşılaşılan Zorluklar ve Çözümler

* **Docker Compose v1 / v2 Sözdizimi Farkı:** Ubuntu 26.04 üzerinde `docker-compose` paketinin bulunamaması üzerine `docker-compose-v2` kurularak orkestrasyon `docker compose` komut yapısına geçirildi.
* **Port Yönlendirme ve Güvenlik Grubu:** Konteynerin iç `8000` portuna dışarıdan erişilememesi sorunu, `docker-compose.yml` içinde `80:8000` eşlemesi ve AWS Security Group üzerinde TCP `80` portuna izin verilmesiyle çözüldü.
* **Starlette & Jinja2 Sürüm Uyumsuzluğu:** Güncel FastAPI/Starlette sürümünde `TemplateResponse` metodunun parametre sırası `TemplateResponse(request=request, name="index.html", context={...})` biçiminde güncellenerek `500 TypeError` hatası giderildi.

---

## 📂 Proje Dizin Yapısı

```text
├── app.py                   # FastAPI sunucu yapılandırması, SQLite bağlantısı ve iş mantığı
├── Dockerfile               # python:3.11-slim tabanlı konteyner imaj talimatları
├── docker-compose.yml       # Konteyner, 80:8000 port ve proje_kampus_db_data volume tanımı
├── templates/
│   └── index.html           # Jinja2 tabanlı etkinlik listeleme ve kayıt formu arayüzü
├── 251307117_Rapor-v6.docx  # IEEE formatlı akademik proje raporu (Mimari, Akış ve ERD dahil)
└── README.md                # Proje teknik dokümantasyonu
```

---

## 🚀 Kurulum, Çalıştırma ve Test Adımları

### 1. Sunucuda Projeyi Ayağa Kaldırma
```bash
# Depoyu klonlayın ve proje dizinine geçin
git clone [https://github.com/Fe4ry/bulut-kampus-etkinlik-sistemi.git](https://github.com/Fe4ry/bulut-kampus-etkinlik-sistemi.git)
cd bulut-kampus-etkinlik-sistemi

# İmajı derleyin ve konteyneri arka planda başlatın
sudo docker compose up -d --build
```

### 2. Durum ve Kaynak İzleme
```bash
# Çalışan konteynerleri listeleyin
sudo docker ps

# Anlık CPU ve RAM tüketimini görüntüleyin
sudo docker stats --no-stream kampus_kayit_app

# Uygulama loglarını inceleyin
sudo docker logs kampus_kayit_app
```

### 3. Veri Kalıcılığı (Persistence) Testi
Konteyner tamamen durdurulup silinse bile (`down`) `proje_kampus_db_data` hacmi korunduğu için sistem tekrar başlatıldığında (`up -d`) kayıtlı veriler eksiksiz geri yüklenir:
```bash
sudo docker compose down
sudo docker compose up -d
```

---

## 👨‍💻 Geliştirici ve Akademik Bilgiler

* **Geliştirici:** Burak Uçar (`251307117`)
* **Kurum:** Kocaeli Üniversitesi — Teknoloji Fakültesi, Bilişim Sistemleri Mühendisliği Bölümü
* **Ders:** TBL345 Bulut Bilişimde Sanallaştırma
