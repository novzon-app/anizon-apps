# AniZon — uygulamalar

Resmî AniZon uygulamalarının **yalnızca dağıtım** deposu (Android ve Windows). Kaynak kod burada değildir.

**Resmî indirme sayfası: https://novzon.net/apps/anizon/**

AniZon, NovZon ekosisteminin anime rehberidir: sezonlar, yayın takvimi, listeler, Türkçe altyazılı oynatıcı ve Birlikte İzle. Uygulamalar NovZon hesabıyla çalışır.

## Sürümler

| Sürüm | Dosya | SHA-256 |
|---|---|---|
| 0.1.1 (Android versionCode 1001) | `anizon-0.1.1-arm64.apk` | `f8a9de809706b514716166b40f1564cb4dcacd7c97064a89132359c486c48399` |
| 0.1.1 | `AniZon_0.1.1_x64-setup.exe` | `186e6d9ecaa7cd7b51e69fe10e584c4fde9e9b38823072869fe483946c385338` |

- Android paketi: `com.novzon.anizon` · arm64-v8a · Android 7.0+
- Android imza sertifikası SHA-256: `e644dc99892a8e469e441a565f7650b9cbf5c5b1b93842b0fceda8794476a674`
- Windows: 64 bit, Windows 10/11 (WebView2). Güncelleme paketleri minisign ile imzalıdır (`.sig`); Authenticode imzası henüz yok, SmartScreen uyarabilir.

## Doğrulama

Her sürümde `SHA256SUMS.txt` bulunur.

- macOS/Linux: `sha256sum -c SHA256SUMS.txt`
- Windows: `certutil -hashfile anizon-0.1.1-arm64.apk SHA256`

Çıkan değer yukarıdaki SHA-256 ile birebir aynı olmalı. Aynı değilse dosyayı kurma.

## Güncellemeler

Kurulu uygulama yeni sürümü kendisi bulur; Android'de kurulumdan önce paketin SHA-256'sı ve imza sertifikası, Windows'ta minisign imzası doğrulanır. Paketleri yalnızca novzon.net/apps/anizon/ veya bu deponun Releases bölümünden indir.

NovZon'un diğer uygulamaları: https://novzon.net/apps/
