# Proje Planı — Akıllı Trafik ve Otopark Yönetim Simülatörü

Bu belge projenin teknik yol haritasıdır. Proje **kademeler** halinde ilerler. Her kademe bir **güvenli durak** ile biter.

## 1. Temel İlkeler

### 1.1 Güvenli Durak Nedir?

Güvenli durak, projenin o noktada **durdurulsa bile teslim edilebilir** olduğu ara hedeftir. Bir kademe ancak aşağıdaki maddelerin hepsi sağlandığında biter:

- [ ] `mvn clean package` hatasız çalışıyor
- [ ] Uygulama `mvn javafx:run` ile açılıyor ve o kademenin özelliği gösterilebiliyor
- [ ] O kademe için yazılan birim testleri (JUnit 5) geçiyor
- [ ] `main` dalına birleştirildi ve sürüm etiketi atıldı (`git tag gd-1`, `gd-2` …)
- [ ] README'deki "Neler Çalışıyor" listesi güncellendi
- [ ] 1–2 dakikalık demo senaryosu yazıldı (sunumda ne gösterileceği)

> Kural: Bir kademe bitmeden bir sonrakine geçilmez. Zaman biterse son güvenli durak teslim edilir.

### 1.2 Kapsamı Küçük Tut

Her kademede önce **en basit çalışan sürüm** yapılır. Süslemeler kademe sonundaki "opsiyonel" maddelere bırakılır.

## 2. Teknoloji Seçimleri

| Alan | Seçim | Neden |
|---|---|---|
| Dil | **Java 21 (LTS)** | Uzun destekli sürüm; `record`, `switch` desenleri, `sealed` sınıflar kullanılabilir |
| Arayüz | **JavaFX 21** | Ana dille aynı ekosistem; `Canvas` + `AnimationTimer` simülasyon çizimi için yeterli |
| Derleme | **Maven** | `javafx-maven-plugin` ile tek komutla çalıştırma, bağımlılık yönetimi |
| Veritabanı | **SQLite** (JDBC, `org.xerial:sqlite-jdbc`) | Kurulum gerektirmez, tek dosya, her ekip üyesinde aynı şekilde çalışır |
| Test | **JUnit 5** | Standart Java test çatısı |
| Sürüm kontrolü | Git + GitHub (PR ile birleştirme) | Kod incelemesi ve güvenli durak etiketleri |

> **Veritabanı notu:** SQLite yeterlidir ve standart SQL kullanır. Hoca sunucu tabanlı bir veritabanı (MySQL/PostgreSQL) isterse, DAO katmanı sayesinde yalnızca bağlantı sınıfı ve JDBC sürücüsü değişir (bkz. §5).

## 3. Mimari

Katmanlı yapı (MVC benzeri) kullanılır. Katmanlar birbirine yalnızca yukarıdan aşağıya bağımlıdır:

```
ui (JavaFX)  ──►  motor (simülasyon döngüsü)  ──►  model (araçlar, yol, otopark)
     │                    │                              ▲
     │                    └──►  yz (yapay zekâ)  ────────┘
     └──►  veri (DAO + SQLite)  ──►  model
```

### 3.1 Paket Yapısı

```
src/main/java/tr/edu/marmara/trafik/
├── App.java                     # JavaFX giriş noktası
├── model/
│   ├── arac/                    # Arac (abstract), Otomobil, Motosiklet, Kamyon, Tir, AracTipi (enum)
│   ├── yol/                     # Yol, Serit, Kavsak, TrafikIsigi
│   └── otopark/                 # Otopark, ParkYeri, ParkYeriBoyutu (enum), ParkKaydi
├── kontrol/                     # AracKontrolcusu (interface), KullaniciKontrolcusu, YzKontrolcusu
├── yz/                          # YzDavranisi (interface), Seviye1Davranis, Seviye2Davranis, ...
├── motor/                       # Simulasyon, SimulasyonSaati, CarpismaDenetleyici, OlayYayini
├── veri/                        # Veritabani (bağlantı), Dao<T,ID>, ParkKaydiDao, OturumDao, ...
├── ui/                          # AnaPencere, SimulasyonCizici, KontrolPaneli, IstatistikEkrani
└── hata/                        # OtoparkDoluException, UygunsuzParkYeriException, ...
src/main/resources/
├── db/schema.sql                # Tablo tanımları
└── css/stil.css
src/test/java/...                # JUnit testleri (model ve yz öncelikli)
```

### 3.2 Simülasyon Döngüsü

- JavaFX `AnimationTimer` her karede çalışır. Simülasyon **sabit zaman adımıyla** (ör. `dt = 1/60 s`) güncellenir, çizim ayrı yapılır.
- Sıralama: `kontrolcüler karar verir → araçlar hareket eder → çarpışma/olay denetimi → çizim`.
- Veritabanı yazmaları **JavaFX iş parçacığında yapılmaz**. Olaylar kuyruğa atılır ve arka plandaki tek bir iş parçacığı (`ExecutorService`) yazar. Böylece arayüz donmaz.
- Birimler: mesafe **metre**, hız **m/s**, zaman **saniye**. Ekrana çizerken `piksel = metre × ölçek`.

## 4. Sınıf Tasarımı (OOP)

### 4.1 Araç Hiyerarşisi

```mermaid
classDiagram
    class Arac {
        <<abstract>>
        -String plaka
        -double konum
        -double hiz
        -Serit serit
        -AracKontrolcusu kontrolcu
        +guncelle(double dt)
        +getUzunluk()* double
        +getMaxHiz()* double
        +getIvme()* double
        +getFrenIvmesi()* double
        +getParkYeriBoyutu()* ParkYeriBoyutu
        +saatlikUcret()* double
    }
    class Otomobil
    class Motosiklet
    class Kamyon
    class Tir {
        -double dorseUzunlugu
    }
    Arac <|-- Otomobil
    Arac <|-- Motosiklet
    Arac <|-- AgirVasita
    class AgirVasita {
        <<abstract>>
        -double yukTon
    }
    AgirVasita <|-- Kamyon
    AgirVasita <|-- Tir

    class AracKontrolcusu {
        <<interface>>
        +kararVer(Arac a, SimulasyonDurumu d) Komut
    }
    AracKontrolcusu <|.. KullaniciKontrolcusu
    AracKontrolcusu <|.. YzKontrolcusu
    YzKontrolcusu --> YzDavranisi
    class YzDavranisi {
        <<interface>>
        +hesapla(Arac a, SimulasyonDurumu d) Komut
    }
    YzDavranisi <|.. Seviye1Davranis
    YzDavranisi <|.. Seviye2Davranis
    YzDavranisi <|.. Seviye3Davranis
    Arac --> AracKontrolcusu
```

Başlangıç değerleri (ayarlanabilir; ileride veritabanındaki `arac_tipi` tablosundan okunur):

| Araç | Uzunluk | Maks. hız | İvme | Fren | Park yeri |
|---|---|---|---|---|---|
| Otomobil | 4,5 m | 50 m/s (180 km/s) | 3,0 m/s² | 7,0 m/s² | STANDART |
| Motosiklet | 2,2 m | 55 m/s | 4,5 m/s² | 8,0 m/s² | KUCUK |
| Kamyon | 8,0 m | 25 m/s (90 km/s) | 1,5 m/s² | 5,0 m/s² | BUYUK |
| Tır | 16,5 m | 25 m/s | 1,0 m/s² | 4,0 m/s² | TIR |

**Kullanıcı kontrolünün çalışma şekli:** Kullanıcı bir araca tıkladığında o aracın `kontrolcu` alanı `KullaniciKontrolcusu` ile değiştirilir. Bırakınca tekrar `YzKontrolcusu` atanır. Araç sınıfı kimin sürdüğünü bilmez. Bu, projede **çok biçimliliğin (polymorphism)** en net örneğidir ve sunumda vurgulanmalıdır.

### 4.2 Puanlamaya Yönelik OOP Kontrol Listesi

| Kavram | Projede nerede? |
|---|---|
| Soyut sınıf | `Arac`, `AgirVasita` |
| Kalıtım (çok seviyeli) | `Arac → AgirVasita → Tir` |
| Arayüz (interface) | `AracKontrolcusu`, `YzDavranisi`, `Dao<T,ID>` |
| Çok biçimlilik | Kontrolcü değişimi; `saatlikUcret()` ve `getParkYeriBoyutu()` her araçta farklı |
| Kapsülleme | Alanlar `private`, değişiklik yalnızca metotlarla (`hizlan()`, `frenYap()`) |
| Enum | `AracTipi`, `ParkYeriBoyutu`, `IsikDurumu` |
| Özel istisna (exception) | `OtoparkDoluException`, `UygunsuzParkYeriException` |
| Generic | `Dao<T, ID>` arayüzü |
| Koleksiyonlar | `List<Arac>`, `Map<String, ParkYeri>`, `PriorityQueue` (yol bulma) |
| Tasarım desenleri | **Strategy** (YZ davranışları), **Factory** (`AracFabrikasi`), **Observer** (`OlayYayini` → istatistik ve DB), **DAO**, **Singleton** (`Veritabani` bağlantısı), **MVC** |
| `record` (Java 16+) | `Komut(double ivme, SeritDegisimi serit)`, `ParkKaydi` |

## 5. Veritabanı

### 5.1 Ne Saklanacak?

1. **Araç tipleri ve parametreleri:** Simülasyon ayarları koddan değil tablodan okunur.
2. **Simülasyon oturumları:** Ne zaman başladı, hangi senaryo, kaç araç.
3. **Park kayıtları:** Giriş/çıkış zamanı, park yeri, ücret. Asıl iş verisi budur.
4. **Olay günlüğü:** Çarpışma, kırmızıda geçme, kullanıcı aracına yapılan tepkiler.
5. **Senaryolar:** Yol/otopark düzeni ve araç sayıları; kaydedip tekrar yüklemek için.

### 5.2 İlk Şema (`src/main/resources/db/schema.sql`)

```sql
CREATE TABLE IF NOT EXISTS arac_tipi (
    id            INTEGER PRIMARY KEY,
    ad            TEXT    NOT NULL UNIQUE,          -- OTOMOBIL, MOTOSIKLET, KAMYON, TIR
    uzunluk_m     REAL    NOT NULL,
    max_hiz_ms    REAL    NOT NULL,
    ivme_ms2      REAL    NOT NULL,
    fren_ms2      REAL    NOT NULL,
    park_boyutu   TEXT    NOT NULL,
    saatlik_ucret REAL    NOT NULL
);

CREATE TABLE IF NOT EXISTS senaryo (
    id        INTEGER PRIMARY KEY,
    ad        TEXT NOT NULL UNIQUE,
    tanim     TEXT NOT NULL                          -- JSON: yol, kavşak, otopark düzeni
);

CREATE TABLE IF NOT EXISTS oturum (
    id          INTEGER PRIMARY KEY,
    senaryo_id  INTEGER REFERENCES senaryo(id),
    baslangic   TEXT NOT NULL,                       -- ISO-8601
    bitis       TEXT,
    yz_seviyesi INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS otopark (
    id        INTEGER PRIMARY KEY,
    senaryo_id INTEGER NOT NULL REFERENCES senaryo(id),
    ad        TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS park_yeri (
    id         INTEGER PRIMARY KEY,
    otopark_id INTEGER NOT NULL REFERENCES otopark(id),
    kod        TEXT    NOT NULL,                     -- A-01, B-12 ...
    boyut      TEXT    NOT NULL,
    UNIQUE (otopark_id, kod)
);

CREATE TABLE IF NOT EXISTS park_kaydi (
    id           INTEGER PRIMARY KEY,
    oturum_id    INTEGER NOT NULL REFERENCES oturum(id),
    park_yeri_id INTEGER NOT NULL REFERENCES park_yeri(id),
    arac_tipi_id INTEGER NOT NULL REFERENCES arac_tipi(id),
    plaka        TEXT    NOT NULL,
    giris_sn     REAL    NOT NULL,                   -- simülasyon saati (saniye)
    cikis_sn     REAL,
    ucret        REAL
);

CREATE TABLE IF NOT EXISTS olay (
    id        INTEGER PRIMARY KEY,
    oturum_id INTEGER NOT NULL REFERENCES oturum(id),
    zaman_sn  REAL    NOT NULL,
    tur       TEXT    NOT NULL,                      -- CARPISMA, KIRMIZI_IHLAL, KULLANICIYA_TEPKI ...
    plaka     TEXT,
    detay     TEXT
);

CREATE INDEX IF NOT EXISTS ix_park_kaydi_oturum ON park_kaydi(oturum_id);
CREATE INDEX IF NOT EXISTS ix_olay_oturum ON olay(oturum_id, tur);
```

### 5.3 Kurallar

- Tüm sorgular `PreparedStatement` ile yazılır. Kullanıcı girdisi (senaryo adı, plaka) asla SQL metnine eklenmez.
- `Veritabani` sınıfı uygulama açılışında `schema.sql` dosyasını çalıştırır (`IF NOT EXISTS` olduğu için tekrar çalışması zararsızdır) ve `PRAGMA foreign_keys = ON` komutunu verir.
- Veritabanı dosyası (`trafik.db`) `.gitignore` dosyasına eklenir. Repoya şema girer, veri girmez.
- Örnek istatistik sorguları (sunumda gösterilebilir):
  - Araç tipine göre ortalama park süresi ve toplam gelir
  - Saatlik otopark doluluk oranı
  - Oturum başına çarpışma sayısı ve YZ seviyesi karşılaştırması

## 6. Yapay Zekâ Seviyeleri

Her seviye bir `YzDavranisi` sınıfıdır. Seviye çalışma sırasında menüden değiştirilebilir (Strategy deseni). Yeni seviye eskisini silmez; karşılaştırma için hepsi kalır.

| Seviye | Davranış | Kullanıcı aracına tepkisi | Kademe |
|---|---|---|---|
| 0 | Sabit hızla düz gider | Yok (çarpışır) | 1 |
| 1 | **Takip mesafesi:** Öndeki araca `güvenli mesafe = hız × 2 s + 2 m` mesafeden yakınsa fren yapar | Kullanıcı önüne girerse fren yapar | 3 |
| 2 | **IDM (Intelligent Driver Model):** Yumuşak hızlanma/yavaşlama, trafik ışığına uyma, kavşakta yol verme | Kullanıcı aniden fren yaparsa güvenli şekilde durur; kullanıcı kırmızıda geçerse kavşakta bekler | 6 |
| 3 | **Şerit değiştirme ve sollama** (MOBIL kuralının basit hali); araç tipine göre farklılık (tır geç ve dikkatli şerit değiştirir) | Yavaş giden kullanıcıyı sollar; kullanıcı sürekli şerit değiştirirse mesafeyi açar | 7 |
| 4 | **Kişilikler:** sakin / normal / agresif sürücü (parametre setleri) + kullanıcı davranış puanı | Kullanıcının agresiflik puanı (ani fren, sık şerit değişimi, ihlal sayısı) arttıkça çevresindeki araçlar mesafeyi büyütür, korna çalar, gerekirse şerit değiştirip uzaklaşır | 8 |
| 5 (ops.) | **Akıllı park yönlendirme:** A* ile en yakın uygun boş park yerine rota | — | 9 |

## 7. Kademeler ve Güvenli Duraklar

Süreler yaklaşıktır ve ~14 haftalık bir dönem varsayar. Takvime göre esnetilebilir.

---

### Kademe 0 — Altyapı (Hafta 1)

**Hedef:** Herkesin bilgisayarında aynı proje açılıp çalışsın.

- Maven projesi, `pom.xml` (Java 21, JavaFX 21, SQLite JDBC, JUnit 5)
- Paket yapısının (§3.1) boş hali
- Boş JavaFX penceresi + `Canvas`
- `.gitignore` (target/, *.db, IDE dosyaları)
- Git akışı: `main` korumalı, her iş için ayrı dal açılır ve PR ile birleştirilir
- (Ops.) GitHub Actions ile her PR'da `mvn test` çalıştırma

**🟢 Güvenli Durak 0 (`gd-0`):** `mvn javafx:run` boş simülasyon penceresini açar. Her ekip üyesi bunu kendi bilgisayarında doğrulamıştır.

---

### Kademe 1 — Araç Modeli ve Düz Yol (Hafta 2–3)

**Hedef:** Dört araç tipi tek bir düz, çok şeritli yolda hareket etsin.

- `Arac` soyut sınıfı ve `Otomobil`, `Motosiklet`, `AgirVasita`, `Kamyon`, `Tir` alt sınıfları
- `AracTipi` enum'u ve `AracFabrikasi` (rastgele tip ve plaka üretimi)
- `Yol` ve `Serit` sınıfları: 1 yön, 3 şerit, uzunluk ~500 m
- `Simulasyon` sınıfı: araç listesi ve sabit adımlı `guncelle(dt)`
- `SimulasyonCizici`: her araç tipi farklı renk ve uzunlukta dikdörtgen olarak çizilir
- YZ Seviye 0: sabit hız
- Yolun sonuna gelen araç silinir, başta belirli aralıklarla yeni araç oluşturulur
- Kontrol paneli: Başlat / Duraklat / Hız ×1 ×2 ×4

**Testler:** Her alt sınıfın parametreleri; `guncelle(dt)` sonrası konum doğru mu; fabrika geçerli araç üretiyor mu.

**🟢 Güvenli Durak 1 (`gd-1`):** Ekranda 4 farklı araç tipi şeritlerde akıyor. Sınıf hiyerarşisi tamam. Bu noktada bile proje "kalıtım + çok biçimlilik" puanını almaya hazırdır.

---

### Kademe 2 — Kullanıcı Kontrolü (Hafta 4)

**Hedef:** Kullanıcı istediği aracı seçip sürebilsin.

- `AracKontrolcusu` arayüzü ve `Komut` record'u
- `KullaniciKontrolcusu`: ↑ hızlan, ↓ fren, ← → şerit değiştir
- Fareyle araca tıklayınca seçilir, kontrolcüsü değişir ve araç vurgulanır (çerçeve/renk). `Esc` ile bırakılır
- Seçili aracın hız ve tip bilgisi panelde gösterilir
- `CarpismaDenetleyici`: aynı şeritte çakışan araçlar → çarpışma olayı, araçlar durur ve kırmızı çizilir

**Testler:** Kontrolcü değişiminden sonra aracın kullanıcı komutlarını uygulaması; çarpışma tespiti (çakışan/çakışmayan durumlar).

**🟢 Güvenli Durak 2 (`gd-2`):** Herhangi bir araç seçilip sürülebiliyor. Diğer araçlar henüz tepki vermiyor ama çarpışmalar tespit ediliyor.

---

### Kademe 3 — Basit Yapay Zekâ (Hafta 5)

**Hedef:** Araçlar önlerindeki araca ve kullanıcıya tepki versin.

- `YzDavranisi` arayüzü ve `YzKontrolcusu`
- `Seviye1Davranis`: takip mesafesi kuralı (§6)
- Araç tipine göre fark: ağır vasıtaların fren mesafesi daha uzundur, bu yüzden daha erken fren yaparlar
- Kullanıcı başka aracın önüne girerse o araç fren yapar
- Menüden YZ seviyesi seçimi (0 / 1)

**Testler:** Öndeki araç yakınsa negatif ivme, uzaksa pozitif ivme; tırın aynı durumda otomobilden daha erken fren yapması.

**🟢 Güvenli Durak 3 (`gd-3`):** Seviye 1'de kullanıcı dikkatsiz sürmedikçe çarpışma olmuyor. Seviye 0 ve 1 yan yana gösterilebiliyor.

---

### Kademe 4 — Otopark (Hafta 6–7)

**Hedef:** Yol kenarındaki bir otoparka araçlar girip park etsin ve çıksın.

- `Otopark`, `ParkYeri`, `ParkYeriBoyutu` (KUCUK, STANDART, BUYUK, TIR)
- Uygunluk kuralı: araç kendi boyutundaki ya da daha büyük bir yere park edebilir (motosiklet standart yere girebilir, tır yalnızca TIR yerine)
- `OtoparkDoluException` ve `UygunsuzParkYeriException`
- Rastgele araçların bir kısmı otoparka sapar, rastgele bir süre kalır, çıkar
- Ücret: `saatlikUcret()` araç tipine göre polimorfik; süre simülasyon saatinden hesaplanır
- Kullanıcı kendi aracını boş bir yere park edebilir
- Otopark doluluk göstergesi (ör. "Standart 12/20, Tır 1/2")

**Testler:** Boyut uygunluk kuralları; dolu otoparkta istisna fırlatılması; ücret hesabı.

**🟢 Güvenli Durak 4 (`gd-4`):** Trafik ve otopark birlikte çalışıyor. Projenin adındaki iki ana özellik de mevcut.

---

### Kademe 5 — Veritabanı (Hafta 8)

**Hedef:** Veritabanı puanını erken güvenceye almak.

- `Veritabani` (Singleton bağlantı) ve açılışta `schema.sql` çalıştırma
- `Dao<T, ID>` generic arayüzü; `AracTipiDao`, `OturumDao`, `ParkKaydiDao`, `OlayDao`
- Araç parametreleri `arac_tipi` tablosundan okunur; ilk açılışta varsayılan değerler eklenir
- Her simülasyon başlatıldığında bir `oturum` kaydı açılır
- Park giriş/çıkışları ve çarpışmalar `OlayYayini` (Observer) üzerinden arka plan iş parçacığında kaydedilir
- Basit "Geçmiş Oturumlar" ekranı: tablo (`TableView`) + seçilen oturumun park kayıtları

**Testler:** DAO'lar için geçici (bellek içi `jdbc:sqlite::memory:`) veritabanıyla ekle/oku/güncelle testleri.

**🟢 Güvenli Durak 5 (`gd-5`):** Uygulama kapatılıp açıldığında geçmiş oturumlar ve park kayıtları görünüyor. **Buraya kadar olan kısım tek başına tam bir proje sayılır** (OOP + GUI + veritabanı).

---

### Kademe 6 — Kavşak ve Trafik Işıkları, YZ Seviye 2 (Hafta 9–10)

**Hedef:** Düz yoldan basit bir yol ağına geçmek.

- `Kavsak` ve `TrafikIsigi` (`IsikDurumu`: KIRMIZI, SARI, YESIL; süreli döngü)
- Yol ağı: 2 yolun kesiştiği bir kavşak (artı şekli); araçlar düz gider ya da döner
- `Seviye2Davranis`: IDM ile yumuşak hareket, ışığa uyma, kavşakta yol verme
- Kullanıcı kırmızıda geçerse `KIRMIZI_IHLAL` olayı kaydedilir
- Senaryo kaydet/yükle (`senaryo` tablosu)

**Testler:** Işık döngüsü; kırmızıda durma; IDM ivme formülü sınır değerleri.

**🟢 Güvenli Durak 6 (`gd-6`):** Kavşaklı bir harita üzerinde ışıklara uyan araçlar var, ihlaller kaydediliyor.

---

### Kademe 7 — Şerit Değiştirme ve Sollama, YZ Seviye 3 (Hafta 11)

- `Seviye3Davranis`: önündeki araç yavaşsa ve komşu şerit güvenliyse şerit değiştirir
- Araç tipine göre farklılık: motosiklet kolay şerit değiştirir, tır yalnızca geniş boşlukta değiştirir
- Kullanıcıya tepki: yavaş giden kullanıcıyı sollar, sürekli şerit değiştiren kullanıcıya mesafe bırakır

**🟢 Güvenli Durak 7 (`gd-7`):** Akan, sollayan, kullanıcıya göre davranan trafik.

---

### Kademe 8 — Kişilikler, İstatistik ve Arayüz Cilası, YZ Seviye 4 (Hafta 12–13)

- Sürücü kişilikleri (sakin / normal / agresif): her biri parametre seti, oranları ayarlardan seçilir
- Kullanıcı davranış puanı ve çevredeki YZ'nin bu puana göre tepki vermesi (§6)
- İstatistik ekranı: JavaFX `BarChart` / `LineChart` ile araç tipine göre gelir, doluluk zaman grafiği, YZ seviyelerine göre çarpışma sayısı (veriler SQL sorgularından)
- Ayarlar ekranı: araç yoğunluğu, tip oranları, ışık süreleri
- Arayüz düzenlemesi: CSS, ikonlar, kısayol yardımı

**🟢 Güvenli Durak 8 (`gd-8`) — Teslim sürümü:** Bütün özellikler, istatistikler ve kararlı arayüz hazır.

---

### Kademe 9 — Opsiyonel Genişletmeler (Hafta 14 / zaman kalırsa)

Bunlar yalnızca `gd-8` etiketi atıldıktan sonra yapılır:

- Akıllı park yönlendirme: A* ile en yakın uygun boş yere rota (YZ Seviye 5)
- Uyarlanabilir trafik ışığı: kuyruk uzunluğuna göre yeşil süresi
- Birden fazla otopark ve yol ağı editörü (fareyle yol çizme)
- Hava durumu (yağmurda fren mesafesi artar)
- MySQL/PostgreSQL desteği (yalnızca bağlantı sınıfı değişir)

## 8. Takvim Özeti

| Hafta | Kademe | Güvenli Durak |
|---|---|---|
| 1 | 0 — Altyapı | gd-0 |
| 2–3 | 1 — Araçlar + düz yol | gd-1 |
| 4 | 2 — Kullanıcı kontrolü | gd-2 |
| 5 | 3 — YZ Seviye 1 | gd-3 |
| 6–7 | 4 — Otopark | gd-4 |
| 8 | 5 — Veritabanı | gd-5 ⭐ asgari tam proje |
| 9–10 | 6 — Kavşak + YZ Seviye 2 | gd-6 |
| 11 | 7 — Sollama + YZ Seviye 3 | gd-7 |
| 12–13 | 8 — Kişilikler + istatistik + cila | gd-8 ⭐ teslim |
| 14 | 9 — Opsiyonel | — |

## 9. Ekip Çalışması

Ekip büyüklüğüne göre uyarlanır. Önerilen sorumluluk alanları:

| Alan | Sorumluluk |
|---|---|
| Model & Motor | Araç hiyerarşisi, yol, simülasyon döngüsü, çarpışma |
| Yapay Zekâ | Davranış seviyeleri ve testleri |
| Otopark & Veritabanı | Otopark kuralları, şema, DAO'lar, istatistik sorguları |
| Arayüz | JavaFX ekranları, çizim, kontroller, grafikler |

Ortak kurallar:
- Her PR'ı en az bir kişi inceler. `main` dalına doğrudan push yapılmaz.
- Commit mesajları kısa ve açıklayıcı olur: `Otopark: tır park yeri uygunluk kuralı`.
- Kod içi adlandırma Türkçedir, ASCII harf kullanılır (`Arac`, `Tir`, `ParkYeri`). Türkçe karakter kullanılmaz (`ç, ğ, ı, ö, ş, ü` dosya adlarında ve sınıf adlarında sorun çıkarabilir).
- Her hafta sonunda kısa bir senkron yapılır: ne bitti, sırada ne var, hangi güvenli durağa ne kadar kaldı.

## 10. Riskler ve Önlemler

| Risk | Önlem |
|---|---|
| JavaFX kurulumu bilgisayardan bilgisayara farklı çalışabilir | JavaFX Maven bağımlılığı olarak gelir. Herkes Kademe 0'da `mvn javafx:run` komutunu doğrular |
| Kapsam büyümesi (her şeyi aynı anda yapmak) | Güvenli durak kuralı: kademe bitmeden yeni özelliğe başlanmaz |
| Arayüz donması (DB veya ağır hesap) | DB yazmaları arka plan iş parçacığında; simülasyon güncellemesi hafif tutulur |
| Fizik/YZ hataları (araçların iç içe geçmesi) | Model ve YZ için birim testleri; sabit zaman adımı |
| Son hafta birleştirme kaosu | Küçük ve sık PR'lar; her güvenli durakta etiket |
| Veritabanı dosyasının bozulması/çakışması | `.db` dosyası git'e girmez; şema her açılışta `IF NOT EXISTS` ile kurulur |

## 11. Sunum İçin Hazırlanacaklar

- Sınıf diyagramı (§4.1 güncel hali)
- Veritabanı ER diyagramı (§5.2 tablolarından)
- Demo akışı: araç seçip sürme → YZ seviyelerini karşılaştırma → otoparka park etme → geçmiş oturum ve istatistik ekranı
- OOP kontrol listesi (§4.2) için her maddenin kodda gösterilecek yeri
