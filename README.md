# Akıllı Trafik ve Otopark Yönetim Simülatörü

Şehir içi trafik akışını ve otopark doluluğunu simüle ederek trafik ışığı zamanlaması ve park yeri yönlendirmesi gibi kararların etkisini ölçmeyi amaçlayan bir proje.

## Amaç

- Kavşaklardaki araç akışını ve bekleme sürelerini modellemek
- Otoparkların anlık doluluğunu takip etmek ve sürücüleri boş yerlere yönlendirmek
- Farklı yapay zekâ seviyelerini ve stratejileri aynı senaryo üzerinde karşılaştırmak

## Teknolojiler

- **Java 21** + **Maven**
- **JavaFX 21** (arayüz)
- **SQL** — SQLite (JDBC)
- **JUnit 5** (test)

## Yol Haritası

Proje kademeler halinde ilerler ve her kademe bir **güvenli durak** ile biter. Güvenli durak, projenin o noktada teslim edilebilir olduğu ara hedeftir. Simülasyon otomobil, motosiklet, kamyon ve tırın yer aldığı düz bir yol ile basit bir otoparkla başlar. Kullanıcı istediği aracı seçip sürebilir. Diğer araçların yapay zekâsı kademeler ilerledikçe kullanıcıya daha karmaşık tepkiler verir.

Ayrıntılı plan: [docs/PROJE_PLANI.md](docs/PROJE_PLANI.md)

## Durum

Proje başlangıç aşamasındadır (Kademe 0). Kurulum ve kullanım adımları kod eklendikçe bu dosyaya yazılacaktır.

## Katkı

1. Repoyu forklayın
2. Yeni bir dal açın: `git checkout -b ozellik/kisa-aciklama`
3. Değişikliklerinizi commit edip pull request açın
