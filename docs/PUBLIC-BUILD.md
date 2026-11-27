# Public build boundary

Only generic source, public dependencies, synthetic tests and reviewed decorative assets belong here. Never include old Git history, backups, diagnostic logs, screenshots of private pages, databases, credentials, API keys, cookies, private hostnames, signing profiles, certificates or private keys.

Public CI uses a configuration-required placeholder. Production URLs and signing stay in the private release environment. Replacing a Flutter JSON asset is a deployment step; inspect and sign the resulting artifact privately. Do not treat publicly visible client configuration as a secret. Keep actual upstream credentials on the authenticated backend.

Private authenticated file transfers enforce the configured HTTPS origin and reject redirects. External public links receive no application Bearer token. An unauthenticated generic build does not issue deployment requests.

Before publication review the complete exported tree, new Git index/history, resource metadata, workflows and artifacts. Keep source revision, package version, artifact hash and signing validation together in private release records. iOS TestFlight availability requires the intended App record, a matching profile and certificate, successful Apple processing and internal-group association.


# 2.12.0 (45)

Shared Flutter Android/iOS release. Adds a notification inbox and settings for low quota, low balance, confirmed quota resets/recovery and server incidents/recovery. Thresholds: CNY below 5, USD below 1, subscription remaining below 10%.

Android uses user-started foreground monitoring with a visible running notification and stop action. No vendor push account is required. Battery restrictions, force-stop and network loss can delay detection. Logout stops monitoring and erases its encrypted credentials. iOS uses APNs with private server credentials and a push-enabled signing profile. Permission, valid registration, backend acceptance and actual delivery are separate states.

The home page exposes the existing authorized server dashboard. MiMo uses readable Chinese plan/window labels; Cursor prioritizes the direct source while keeping distinct pushed accounts available. Historical usage and reset data remain intact in SQLite. Notification rules and events use a separate private SQLite database with online backups.

Validation: source commit `8b700ed29ada682aa2526e1ae2610b4693f78c80`, GitHub Actions run `41411512940` passed verification and both platform builds. Android QA verified upgrade from44, background ordinary notification, notification navigation, stop and logout cleanup. iOS signed entitlement and Apple internal availability were checked; physical-device push receipt requires installation and user notification permission.

Generic public CI artifacts contain placeholder endpoints and no private signing assets, server deployment credentials or APNs keys. Production signing and endpoint injection happen outside this repository.


# 2.13.0 (47) integrated candidate

Combines the daily digest inbox and switch, Android daily notification filtering, order product images with safe placeholders, and default collapsed quota platform/content cards. Reports expand without marking read; the read action remains explicit. Missing payment, refund, logistics and bill data remain unknown. Preserves the existing owner isolation, cached source freshness, notification permission and foreground monitoring behavior.

Local validation: 153 shared Flutter tests plus the integrated preview test, 14 Android release JVM tests, Dart analysis, Python tests and source export scan passed. Both Android release and unsigned iOS device builds succeeded locally with Xcode 27.2. Production configuration and signing were performed privately on the existing server. Signed candidates are distinct from public placeholder artifacts. No claim of TestFlight upload, update-feed publication, real-device installation or notification receipt is made by these build checks.

# 2.13.10 (58) 卡片内嵌二维码显示

插件页 items 支持内嵌 base64 图片：公众号发表卡在发码流程落图后直接在卡片渲染二维码大图（240px，便于另一设备扫屏识别），图片加载失败有占位提示；保留原下载打开方式作为兜底。清单与 OTA 语义未变，额度/隐私数据处理未改动。

验证：源码 commit `aecc6639016ac27c1668514bb2db1159ff30fa0e`，GitHub Actions run `45977992497` 通过 verify（dart analyze、flutter test 170 项、Python 测试、export_public 隐私扫描）与 Android/iOS 双平台构建。Android 产物在私有发布环境注入运行时配置（assets/flutter_assets/assets/runtime-config.json，与 2.13.9 (56) 相同的生产端点，非仓库占位配置）、zipalign 对齐并以 B5 家族钥匙（notesvault，证书 SHA-256 b5aaac0e…473e4，与线上 2.13.9 (56) 逐字节一致）签名；发布包 SHA-256 `562732c9f0f67f2d39e7d6fbc2dcace021e7ddf1f82ec978a4176c7e4da6297e`（44456421 字节）已登记 d.zhangyue.site/notesvault.json 与下载站清单并经 CDN 实测回读。Android 真机覆盖安装与卡片扫码显示待安装后验证；iOS 仅通用构建通过，未签名、未上 TestFlight、未真机验证。
