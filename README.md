# TDM Teklif — İndirmeler

Bu depo yalnız TDM Teklif'in kurulum paketlerini barındırır; kaynak kod özeldir.

## İndir

- **Windows:** [TDM-Teklif-Setup.exe](https://github.com/batualicii/tdm-teklif-releases/releases/latest/download/TDM-Teklif-Setup.exe)
- **macOS:** [TDM-Teklif.dmg](https://github.com/batualicii/tdm-teklif-releases/releases/latest/download/TDM-Teklif.dmg)

Tüm sürümler: [Releases](../../releases)

## Kurulum

**Windows:** Kurulum dosyasını çalıştırın; sihirbaz programı kurar.

**macOS:** dmg dosyasını açıp **TDM Teklif**'i **Applications** klasörüne sürükleyin.

Uyarı çıkarsa aşağıdaki "Kurulumda uyarı çıkarsa" bölümüne bakın.

## İlk açılış

Program ilk açılışta şifre sorar; şifreyi TDM'den alın.

## Kurulumda uyarı çıkarsa

Paketler imzasız olduğu için Windows ve macOS uyarı gösterebilir; program güvenlidir.

### Windows

1. Tarayıcı "yaygın olarak indirilmez / güvenli olmayabilir" derse: İndirilenler'de dosyanın yanındaki **⋯ → Sakla → Yine de sakla**.
2. "Windows bilgisayarınızı korudu" derse: **Ek bilgi → Yine de çalıştır**.
3. Virüs programı dosyayı silerse: **Windows Güvenliği → Virüs ve tehdit koruması → Koruma geçmişi → İzin ver**.

### macOS

1. "Açılamıyor / geliştirici doğrulanamadı" derse: **Sistem Ayarları → Gizlilik ve Güvenlik →** en altta **Yine de Aç** → Mac şifresi. (Sağ tık → Aç yeni macOS'ta işe yaramıyor.)
2. "Hasarlı, Çöp Sepeti'ne taşıyın" derse: Terminal'de şunu çalıştırın, sonra programı yeniden açın:
   ```
   xattr -cr "/Applications/TDM Teklif.app"
   ```
3. Programı dmg penceresinden değil, **Applications** klasöründen açın.

Hiçbiri olmadıysa uyarının ekran görüntüsünü Batu'ya gönderin.
