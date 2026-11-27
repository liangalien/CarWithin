# 源码构建说明 / Build from source

本候选对应 CarWithin **1.0.6（18）**。应用版本与构建号仅来自 `App/Info.plist`。

需要 Xcode，最低部署目标为 iOS/iPadOS 16.0。项目包含中英文界面资源、浏览器接收页、支持名单资源及完整第三方许可。请从同一版本的标签或源码附件构建，不混用其他版本的 Swift 文件和资源。

```sh
python3 Tools/generate_project.py
xcodebuild -project TDSCarKit.xcodeproj -scheme TDSCarKit \
  -configuration Release -sdk iphoneos CODE_SIGNING_ALLOWED=NO \
  -derivedDataPath build/source
```

用于自己的设备时，在 Xcode 设置自己的开发团队与 Bundle ID 并签名。生成脚本保留本地选择，也可用 `TDS_DEVELOPMENT_TEAM` 与 `TDS_BUNDLE_IDENTIFIER` 配置。源码的开发团队为空，不包含 Apple 签名材料。

源码不包含配件认证身份、私钥或证书。没有身份仍可编译，但实际本机 CarPlay 连接需要有效身份。可把自己的 `certificate.p7b`、`leaf.cer`、`private.x963` 放到 `App/BundledIdentity/` 后重新生成工程，或通过 `Documents/IdentityImport` 导入 Keychain。安装包沿用先前公开 IPA 已有的认证资源；这些资源不包含在源码附件，也不属于代码许可证的授权范围。内置文件可以从安装包提取，不应视为不可导出的秘密。

English: use the same source revision and bundled resources. Run the commands above for an unsigned arm64 Release build, or configure your own team and bundle identifier for device signing. Accessory credentials and Apple signing material are excluded. The project can compile without credentials, but a working CarPlay session requires a valid accessory identity. Local identity resources can be staged before running the generator; they must not be committed to a public repository.

The combined distribution is AGPL-3.0-only. See `LICENSE`, `THIRD_PARTY_NOTICES.txt`, `LICENSES`, `ThirdParty`, `App/KCP-LICENSE.txt` and `App/ANTBMS-LICENSE.txt`.

Public unsigned builds must specify PRODUCT_BUNDLE_IDENTIFIER=com.hanlinzhou.SameDeviceCarPlayPoC. The maintainer device build uses com.xmz28.SameDeviceCarPlayPoC independently; App/Info.plist remains the sole version source.

## GitHub Actions 打包 / Packaging with GitHub Actions

`.github/workflows/ios-build.yml` 在 GitHub 托管的 `macos-15` runner 上执行与上面相同的两步
（`Tools/generate_project.py` → `xcodebuild ... CODE_SIGNING_ALLOWED=NO`），不需要本地有 Mac：

- push `v*` 标签，或在 Actions → **Build iOS** → Run workflow，产出未签名 IPA `CarWithin-<版本>-unsigned.ipa`，
  artifact 名为 `CarWithin-unsigned-ipa`；未签名 IPA 需用 Sideloadly / AltStore / TrollStore / ESign 等自签后安装。
- 手动触发时的 `build_number` 可临时覆盖 `CFBundleVersion`（只改 runner 上的 `App/Info.plist`，不写回仓库）。
- 配齐下面四项 Secrets 后，手动触发选 `development` / `ad-hoc` / `app-store-connect` 会额外产出已签名 IPA
  `CarWithin-<版本>-signed.ipa`；push 标签时只要 Secrets 齐全也会走签名导出，并把 IPA 自动附到同名 Release。
- 仓库变量 `TDS_BUNDLE_ID` 可覆盖默认的 `com.hanlinzhou.SameDeviceCarPlayPoC`，须与描述文件里的 App ID 一致。

| Secret | 内容 |
| --- | --- |
| `BUILD_CERTIFICATE_BASE64` | 开发者证书导出成 `.p12` 后的 base64 文本 |
| `P12_PASSWORD` | 导出 `.p12` 时设置的密码 |
| `PROVISIONING_PROFILE_BASE64` | `.mobileprovision` 的 base64 文本，App ID 须匹配 `TDS_BUNDLE_ID` |
| `DEVELOPMENT_TEAM` | Apple Developer Team ID（10 位） |

四项缺任意一项时只跑未签名编译，不会让流水线失败。Windows 下生成 base64：

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("cert.p12")) | Set-Clipboard
```

配件认证身份（`App/BundledIdentity/`）不在仓库里，CI 构建出的安装包需要在 App 内通过
`Documents/IdentityImport` 导入 `certificate.p7b`、`leaf.cer`、`private.x963` 后才能跑通本机 CarPlay。

