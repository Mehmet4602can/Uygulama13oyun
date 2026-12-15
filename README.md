# Tank ve Topçu Savaşı: İki Kişilik Android Oyunu

İki oyuncunun sırayla tankçı ya da topçu ile birbirine ateş ettiği, can barlarının azaldığı bir Android oyunu.

## Oyun kuralları

- Her oyuncu 100 canla başlar.
- **Tankçı** ve **Topçu** farklı ateş gücü ve isabet şansına sahiptir (rastgele hasar).
- Topçu 3 atıştan sonra ısınır ve bir tur ateş edemez.
- Canı biten oyuncu kaybeder. **Reset** ile oyun yeniden başlar.

## Öğrenilenler

- Kalıtım ve override (`Asker` → `Tankci`, `Topcu`)
- `Random` ile şans mekaniği
- `ProgressBar` ile can göstergesi

## Teknolojiler

Java · Android SDK 34

## Çalıştırma

1. Depoyu klonla: `git clone https://github.com/Mehmet4602can/Uygulama13oyun.git`
2. Android Studio ile proje klasörünü aç, Gradle senkronizasyonunun bitmesini bekle.
3. Emülatörde ya da telefonda **Run** ile çalıştır (minSdk 34, yani Android 14 ve üstü).
