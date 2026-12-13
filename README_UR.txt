CUORE LUXURY COCKPIT — Android 8 / 1024x600
پروجیکٹ ورژن: 0.1.0 (ابتدائی قابلِ تعمیر Prototype)
Package: pk.cuore.cockpit
Minimum Android: 8.0 / API 26
Target SDK: 28
Orientation: Landscape

اہم وضاحت
یہ مکمل requested commercial-grade launcher نہیں بلکہ buildable starter prototype ہے۔
اس ورژن میں بنیادی dashboard، GPS speed، GPS trip distance، user-set average سے اندازاً fuel consumption،
fuel tank/rate/PKR-to-litres calculator، 20 theme names/color accents، music library picker،
navigation اور app shortcuts شامل ہیں۔
اس ورژن میں ابھی embedded video player، online/offline radio tuner، DSP limiter، true gapless playback،
speed-sensitive system volume, route history database، draggable calibrated physical fuel sender needle،
YouTube کے اندر audio control، اور 2x-10x custom video gestures شامل نہیں۔
GPS سے اصل fuel sender reading معلوم نہیں ہوتی۔ Fuel estimate صرف آپ کی manually entered km/L average پر ہے۔
آڈیو clipping protection کے لیے supported external DSP/amplifier یا compatible Android AudioEffect hardware درکار ہے۔
Zero lag/freeze کی ضمانت کسی 1GB RAM device پر نہیں دی جا سکتی۔

موبائل سے Build کرنے کا عمومی طریقہ
1) Xiaomi فون میں AndroidIDE یا ایسا Android Gradle IDE انسٹال کریں جو Android Gradle Plugin 8.2.2 اور JDK 17 support کرتا ہو۔
2) ZIP extract کریں۔
3) AndroidIDE میں extracted CuoreLuxuryCockpit فولڈر کھولیں۔
4) Gradle sync ہونے دیں۔ اگر IDE JDK 17 مانگے تو اس کا bundled JDK 17 منتخب کریں۔
5) :app > assembleDebug چلائیں۔
6) APK عموماً app/build/outputs/apk/debug/app-debug.apk میں بنے گی۔
7) APK کو USB یا SD card سے head unit میں منتقل کریں، Unknown apps installation اجازت دے کر install کریں۔
8) پہلی بار Location اور Storage permission دیں۔ Head unit کی GPS setting ON رکھیں۔

اگر Build fail ہو
- AndroidIDE میں JDK 17 منتخب کریں۔
- Internet آن رکھیں تاکہ Gradle dependencies ڈاؤن لوڈ ہو سکیں۔
- compileSdk 34 کے لیے Android SDK Platform 34 نصب ہونا چاہیے۔
- 1GB RAM والے head unit پر build نہ کریں؛ Build اپنے Xiaomi فون پر کریں۔
- Android 8 کے head unit پر installation کے بعد GPS permission اور GPS signal باہر کھلی جگہ چیک کریں۔

1024x600 UI
UI landscape کے لیے بنائی گئی ہے۔ مختلف head-unit density/overscan کی وجہ سے پہلی بار padding یا font size میں معمولی تبدیلی درکار ہو سکتی ہے۔

Safety
گاڑی چلاتے ہوئے settings یا fuel calculator استعمال نہ کریں۔ صرف کھڑی گاڑی میں تبدیلی کریں۔
