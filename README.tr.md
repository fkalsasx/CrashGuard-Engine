# CrashGuard Engine

[English](README.md) · [Türkçe](README.tr.md)

**Windows oyunları için bütünlük taraması, çökme analizi ve güvenli kurtarma merkezi.**  
**Integrity scanning, crash analysis, and safer recovery for Windows games.**

CrashGuard Engine; oyun kurulumlarını keşfetmek, dosya bütünlüğünü incelemek, çökme kanıtlarını anlaşılır hâle getirmek ve mod kaynaklı sorunları araştırmak için geliştirilmiş bir Windows masaüstü uygulamasıdır.

## Öne çıkan özellikler

- Steam, Epic, GOG, Xbox, EA ve Ubisoft kurulumlarını keşfeder; 16 büyük PC oyunu (GTA V, Cyberpunk 2077, Skyrim SE, Assetto Corsa, Baldur's Gate 3, ELDEN RING, Fallout 4, Red Dead Redemption 2, The Witcher 3, Starfield, Hogwarts Legacy, Stardew Valley, Counter-Strike 2, Palworld, Monster Hunter: World, No Man's Sky) için özel adaptörler içerir.
- Oyun dosyalarını **salt okunur** ve iptal edilebilir biçimde tarar.
- Windows `.dmp` (`MDMP`) çökme dökümlerini harici bağımlılık olmadan salt okunur ayrıştırarak arızalı modülü, adres sapmasını, Erişim İhlali (`READ`/`WRITE`/`DEP` ve NULL işaretçi) ayrıntılarını, OS/CPU bilgisini (`SystemInfoStream`) ve doğrudan aktif mod eşleşmesini tespit eder.
- GPU sürücüsü, DirectX/Vulkan, upscaler/frame-gen (DLSS/FSR/XeSS/Streamline), anti-cheat/DRM (EAC/BattlEye/Vanguard/FACEIT), katman (overlay), Visual C++ ve mod yükleyici (`UE4SS`, `SMAPI`, script extender) arızalarını sınıflandırır; genel sistem DLL'lerinde patlayan çökmelerde birlikte yüklü şüpheli modülleri de işaretler.
- Windows Event `1000` ve Event `1001` (WER `APPCRASH`/`BEX64`) çökme kayıtlarını, ana EXE bütünlüğünü ve mod eşleşmelerini kanıta göre sıralar.
- Önem düzeyi, çözüm güveni, risk ve doğrulama planını açıkça gösterir.
- Değişiklik gerektiren işlemlerden önce kullanıcı onayı ve geri dönüş noktası ister.
- Sonuç doğrulanmazsa güvenli geri alma yaklaşımını kullanır.
- Türkçe ve İngilizce arayüz sunar.
- Resmî Steam kapaklarını doğrular; geçersiz görseller yerine CrashGuard Engine kapağını kullanır.

## İndir

En güncel Windows 10/11 x64 sürümünü [GitHub Releases](https://github.com/fkalsasx/CrashGuard-Engine/releases/latest) sayfasından indirebilirsiniz.

1. `CrashGuardEngine-v1.2.0.exe` dosyasını indirin.
2. Sürüm sayfasındaki SHA-256 değeriyle dosyayı doğrulayın.
3. EXE dosyasını çalıştırın.

Uygulama tek dosyalı ve bağımsızdır; ayrıca .NET kurulumu gerektirmez.

## Güvenlik yaklaşımı

CrashGuard Engine, eksik kanıtı kesin sonuç gibi göstermez. Oyun yolları, hash sonuçları ve tanılama kayıtları varsayılan olarak bilgisayarınızda kalır. İnternet araştırması ve destek paketi dışa aktarma işlemleri yalnızca kullanıcı tarafından başlatılır. Güvenlik yazılımınızı kapatmanız önerilmez.

## Son doğrulama

9 Aralık 2026 (`v1.2.0`) sürümü:

- **181/181** otomatik test başarılı (56 baytlık MDMP Erişim İhlali & SystemInfo ayrıştırma, birlikte yüklü şüpheli modül tespiti, DLSS/FSR/Anti-Cheat sınıflandırması, Event `1001` WER XML güvenliği ve 16 oyun adaptörü dahil).
- Release derlemesi 0 hatayla tamamlandı.
- Paketlenmiş `CrashGuardEngine-v1.2.0.exe` başlangıç duman testi kararlı tamamlandı.

Ayrıntılar için [en güncel sürüm notlarına](https://github.com/fkalsasx/CrashGuard-Engine/releases/latest) bakın.

## Sorun bildirme

Tekrarlanabilir bir sorun bulursanız [Issues](https://github.com/fkalsasx/CrashGuard-Engine/issues) bölümünde oyun adı, uygulanan adımlar, beklenen sonuç ve görülen sonuçla birlikte bildirin. Parola, hesap bilgisi veya kişisel dosya içeriği paylaşmayın.

---

## English

CrashGuard Engine is a Windows desktop utility for discovering game installations, checking file integrity, organizing crash evidence, and investigating mod-related problems.

### Highlights

- Discovers installations from major PC game launchers.
- Performs read-only, cancellable integrity scans.
- Ranks crash evidence and recovery suggestions by confidence and risk.
- Requests approval before changes and favors reversible recovery steps.
- Supports Turkish and English.
- Ships as a standalone Windows x64 executable; no separate .NET installation is required.

Download the latest build from [GitHub Releases](https://github.com/fkalsasx/CrashGuard-Engine/releases/latest). For reproducible problems, open an [Issue](https://github.com/fkalsasx/CrashGuard-Engine/issues).
