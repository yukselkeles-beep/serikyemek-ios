# Serik Yemek iOS

`serikyemek.com` sitesini saran iPhone uygulaması (Capacitor 9). Paket adı: `com.yuksel.serikyemek`.
Mac gerekmez: derleme Codemagic bulut Mac'inde yapılır ve TestFlight'a yüklenir.

## Neler var
- Uygulama simgesi ve açılış ekranı (mor zemin, SY logosu)
- Site adresi: `https://serikyemek.com` (`capacitor.config.json` → `server.url`)
- İnternet yokken gösterilen yerel sayfa: `www/offline.html`
- Konum izni metni (Türkçe) ve yalnızca iPhone, dikey yön
- Tarayıcı kimliğine `SerikYemekApp/1.0` eklenir; site uygulama içinde olduğunu bu yazıdan anlayabilir
  (örneğin "ana ekrana ekle" ve Instagram uyarılarını uygulama içinde gizlemek için)

## Kurulum sırası (iPad'den yapılabilir)
1. **Bundle ID kaydı**: developer.apple.com/account → Certificates, Identifiers & Profiles → Identifiers → `+` → App IDs → App →
   Açıklama `Serik Yemek`, Bundle ID (Explicit) `com.yuksel.serikyemek` → Continue → Register.
2. **Uygulama kaydı**: appstoreconnect.apple.com → Apps → `+` → New App → Platform iOS, Ad `Serik Yemek`,
   Dil Türkçe, Bundle ID `com.yuksel.serikyemek`, SKU `serikyemek-ios` → Create.
   Sonra uygulama sayfasında General → App Information → **Apple ID** (sayısal) değerini not et.
3. **API anahtarı**: appstoreconnect.apple.com → Users and Access → Integrations → App Store Connect API → Team Keys →
   Generate API Key (ad `Codemagic`, rol `App Manager`). **Issuer ID**, **Key ID** değerlerini not et ve `.p8` dosyasını indir
   (yalnızca bir kez indirilir, saklayın; kimseyle paylaşmayın, sohbete yazmayın).
4. **Codemagic**: codemagic.io → GitHub ile giriş → Add application → `serikyemek-ios` deposu → "codemagic.yaml" seç.
   Team settings → Integrations → App Store Connect → Connect: ad **`SerikYemek-ASC`**, Issuer ID, Key ID, `.p8` dosyası.
5. `codemagic.yaml` içindeki `APP_STORE_APPLE_ID` değerini 2. adımdaki sayısal Apple ID ile değiştirip kaydet.
6. Codemagic'te **Start new build** → workflow `ios-testflight` → Start. Başarılı olunca uygulama TestFlight'ta görünür.
7. iPhone'a TestFlight uygulamasını kur, kendini test kullanıcısı olarak ekle (App Store Connect → TestFlight → Internal Testing) ve dene.
8. App Store Connect'te mağaza bilgilerini (açıklama, ekran görüntüleri, gizlilik politikası adresi, destek adresi) doldurup incelemeye gönder.

## Notlar
- `ios` klasörü Capacitor tarafından üretildi ve elle ayarlandı (iPhone-only, Info.plist). Derleme sırasında `npx cap sync ios` çalışır.
- Apple, yalnızca web sitesini saran uygulamaları reddedebilir (kural 4.2). Bunu azaltmak için sonraki adımlar: sipariş durumu için push
  bildirimi, uygulama içinde yerel paylaşma ve dokunsal geri bildirim (haptics) ekleme.
