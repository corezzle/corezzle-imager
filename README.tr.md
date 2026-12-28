# Corezzle Imager

[English](README.md) | **Türkçe**

<p align="center">
  <img src="docs/imager.png" alt="Corezzle Imager: NAR-ESP32S3R16 kartı için NarRTOS seçimi" width="640">
</p>

Corezzle Imager, Corezzle kartlarını hazırlayan bir masaüstü uygulamasıdır. Kartınızı seçersiniz,
ne yükleneceğini seçersiniz, kartı ya da SD kartını bağlarsınız ve **FLASH!** düğmesine basarsınız.

> **Beta.** `-betaN` ile biten sürümler (örneğin `v0.1.0-beta1`) deneme sürümleridir.
> Releases sayfasında *Pre-release* olarak yayınlanırlar. Sorunları lütfen
> info@corezzle.com adresine bildirin.

## Nereden alınır

Corezzle kartları ve kitleri **[Corezzle Shop](https://shop.corezzle.com)** üzerinden satın alınabilir.

## Neler yapabilir

- SD karttan açılan Corezzle kartları için **SD kart imajları**.
- NAR-ESP32S3R16 kartı için USB üzerinden yazılan **NarRTOS yazılımı**. Sürümler
  [NarRTOS sürümlerinden](https://github.com/corezzle/NarRTOS-Wear/releases) gelir; indirilen her
  dosya, karta bir şey yazılmadan önce sürümün sağlama değerleriyle karşılaştırılır.
- Hücresel modüllü kartlar için **nRF9151 modem yazılımı** (Nordic modem çekirdek yazılımı 2.0.4).
- Operatörünüzden aldığınız etkinleştirme koduyla **eSIM profili indirme** (macOS ve Windows).

## İndirme

[Releases](https://github.com/corezzle/corezzle-imager/releases) sayfasını açın ve en yeni sürümden
bilgisayarınıza uygun dosyayı indirin:

| Bilgisayar | Dosya |
|---|---|
| Windows 10 / 11 (64 bit) | `Corezzle-Imager-<sürüm>-windows-x64-setup.exe` |
| Apple işlemcili Mac (M1, M2, M3, …) | `Corezzle-Imager-<sürüm>-macos-arm64.dmg` |
| Intel işlemcili Mac | `Corezzle-Imager-<sürüm>-macos-x64.dmg` |
| Linux: Ubuntu, Debian | `Corezzle-Imager-<sürüm>-linux-x64.deb` |
| Linux: Fedora, RHEL | `Corezzle-Imager-<sürüm>-linux-x64.rpm` |

Mac'inizin hangisi olduğundan emin değil misiniz? Apple menüsü → **Bu Mac Hakkında**: "Çip: Apple M…"
Apple işlemci, "İşlemci: Intel" Intel demektir.

## Kurulum

Kurulum dosyaları henüz ücretli bir kod imzalama sertifikasıyla imzalanmadığı için işletim sistemi
ilk seferde bir uyarı gösterir.

**Windows**
1. `.exe` dosyasını çalıştırın.
2. "Windows bilgisayarınızı korudu" uyarısını görürseniz **Ek bilgi** → **Yine de çalıştır**'a tıklayın.
3. Corezzle Imager kurulur ve açılır; bundan sonra Başlat menüsündedir.

**macOS**
1. `.dmg` dosyasını açın ve **Corezzle Imager**'ı **Uygulamalar** klasörüne sürükleyin.
2. Corezzle Imager'ı açın. İlk seferde macOS uygulamayı doğrulayamadığını söyler. **Bitti**'ye tıklayın.
   *Çöp Sepetine Taşı*'ya **tıklamayın**.
3. **Sistem Ayarları → Gizlilik ve Güvenlik**'i açın, aşağıda **Güvenlik** bölümüne inin ve
   "Corezzle Imager engellendi…" satırının yanındaki **Yine de Aç**'a tıklayın. Parolanız ya da Touch ID ile onaylayın.
4. Açılan pencerede yine **Yine de Aç**'a tıklayın.

Bu her sürümde yalnız bir kez gerekir. macOS 14 ve öncesinde uygulamaya sağ tıklayıp →
**Aç** → **Aç** da yapabilirsiniz.

**Linux**
```bash
sudo apt install ./Corezzle-Imager-<sürüm>-linux-x64.deb   # Ubuntu / Debian
sudo dnf install ./Corezzle-Imager-<sürüm>-linux-x64.rpm   # Fedora / RHEL
```
Kartlara USB ile yazmak için seri portlara erişim gerekir; çoğu dağıtımda kullanıcınızı
`dialout` grubuna ekleyin (`sudo usermod -aG dialout $USER`) ve oturumu kapatıp yeniden açın.

## İndirdiğiniz dosyayı doğrulama (isteğe bağlı)

Her sürümde bir `SHA256SUMS` dosyası vardır. Bir dosyayı doğrulamak için:

```bash
shasum -a 256 Corezzle-Imager-<sürüm>-macos-arm64.dmg      # macOS
sha256sum Corezzle-Imager-<sürüm>-linux-x64.deb             # Linux
certutil -hashfile Corezzle-Imager-<sürüm>-windows-x64-setup.exe SHA256   # Windows
```

Çıkan değer, `SHA256SUMS` içinde o dosyanın satırıyla aynı olmalıdır.

## Sürümler

- `vX.Y.Z-betaN`: deneme sürümleri, *Pre-release* olarak işaretlenir.
- `vX.Y.Z`: kararlı sürümler.

Sürüm numarası uygulamada, kurulum adımları listesinin altında görünür.

> **Yazmadan önce**
>
> Karta ya da SD karta yazmak, üzerindekilerin yerine geçer. Gerekli olan her şeyin bir kopyasını alın.
> Kartınız için önerilen kartı, kabloyu ve güç kaynağını kullanın; yazma sürerken kartı
> çıkarmayın. Corezzle Imager olduğu gibi, garanti verilmeden sunulur.

## Kaynak kod ve lisans

Corezzle Imager kapalı kaynak bir yazılımdır. Telif hakkı © 2026 Corezzle. Tüm hakları saklıdır.
Bu depo yalnız kurulum dosyalarını ve bu sayfayı barındırır.

Kurulum dosyalarına dahil üçüncü taraf yazılımlar ve lisansları:
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
