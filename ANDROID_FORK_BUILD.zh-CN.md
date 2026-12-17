# HAPI 自编译 Android 包与私有 FCM 推送

这份说明对应 `omaler886/hapi` 的 [`android-fork-build.yml`](.github/workflows/android-fork-build.yml)。
它只构建本 Fork 的 `main`，不修改上游的官方发布工作流，也不使用官方推送中继。

## 构建模式

| 已配置的 GitHub Actions Secrets | 产物 | 原生 FCM 推送 |
|---|---|---|
| 无 | `debug-no-push` 调试 APK | 不可用 |
| 签名密钥完整 | `signed-no-push` 稳定签名 Release APK | 不可用 |
| 签名密钥完整，并有 Firebase 客户端配置 | `signed-fcm` 稳定签名 Release APK | 已编入私有 Firebase 配置 |

签名必填的是 `HAPI_UPLOAD_KEYSTORE_BASE64` 和 `HAPI_UPLOAD_KEYSTORE_PASSWORD`。
`HAPI_UPLOAD_KEY_ALIAS` 可选，默认 `upload`；`HAPI_UPLOAD_KEY_PASSWORD` 可选，默认使用 keystore 密码。
只填了部分签名密钥，或只配置了 Firebase 而没有签名，工作流会直接失败，避免悄悄产出功能不完整的包。

工作流在推送到 `main`、每周定时任务和手动触发时运行。APK、签名信息和 `SHA256SUMS.txt` 在 Actions 的 Artifacts 中保留 30 天。
`build-info.txt` 的 `device_delivery_tested=no` 是固定声明：CI 能验证编译与签名，不能代替真机收信测试。

## 先验证免密钥 APK

打开 [Android Fork Build](https://github.com/omaler886/hapi/actions/workflows/android-fork-build.yml)，选择最近一次成功运行，在 Artifacts 下载 `hapi-android-debug-no-push-<versionCode>.zip`，解压后安装 APK。

这个包可以配对 Hub、查看与新建会话、发送消息和审批，但设置里的推送不可用。GitHub 托管的临时运行器每次会生成不同的调试签名，因此新一次调试构建可能需要先卸载旧版才能安装。
需要保留数据的连续升级时，请使用固定签名的 Release 模式。

## 在 Firebase 中配置 Android 客户端

1. 在 [Firebase Console](https://console.firebase.google.com/) 建一个项目。FCM 在 Spark 免费计划可用，不需要付款方式。
2. 在项目设置中添加 Android 应用，包名必须是 `run.hapi.companion`，大小写也要一致。它对应 APK 的 `applicationId`，不是 Kotlin 的 `namespace`。
3. 从该 Android 应用的配置页下载 `google-services.json`。只做 HAPI 的直接 FCM 时不必为应用登记证书指纹；HAPI 文档中的指纹要求针对自建包的 passkey，这是另一项功能。
4. 保存到本机一个不进入 Git 的位置，例如 `D:\secure\hapi\google-services.json`。该文件是客户端配置，会被打包进 APK，不包含服务端私钥。

若 Firebase Console 提示启用 FCM API，在对应 Google Cloud 项目的 API 库中启用 **Firebase Cloud Messaging API (V1)**。

## 准备固定的发布签名

以下 PowerShell 命令需要本机有 JDK 的 `keytool`。keystore 和密码是长期凭据，请离线备份；丢失后不能给已安装的同包名应用签名升级，只能卸载重装。

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.hapi" | Out-Null
keytool -genkeypair -keystore "$HOME\.hapi\hapi-upload.keystore" `
  -storetype PKCS12 -alias upload -keyalg RSA -keysize 2048 -validity 10950
```

设置新密码并妥善保存。上面的命令使用默认别名 `upload`；使用不同的别名时才需要设置 `HAPI_UPLOAD_KEY_ALIAS`。PKCS12 通常使用同一个密码，因此未单独设置 key 密码时留空 `HAPI_UPLOAD_KEY_PASSWORD` 即可。

## 把文件放入 GitHub Actions Secrets

进入 [仓库 Actions Secrets](https://github.com/omaler886/hapi/settings/secrets/actions)，逐个添加下表的 Repository secrets。也可以在本机 PowerShell 中执行后面的命令。

| Secret 名称 | 内容 |
|---|---|
| `HAPI_GOOGLE_SERVICES_JSON` | Firebase 下载的 `google-services.json` 原始 JSON 全文，不是 Base64 |
| `HAPI_UPLOAD_KEYSTORE_BASE64` | keystore 二进制文件的标准 Base64，单行表示 |
| `HAPI_UPLOAD_KEYSTORE_PASSWORD` | keystore 密码 |
| `HAPI_UPLOAD_KEY_ALIAS` | 可选；仅在使用非 `upload` 别名时填写 |
| `HAPI_UPLOAD_KEY_PASSWORD` | 可选；仅在与 keystore 密码不同时填写 |

```powershell
# 把路径换成实际位置；管道传入，不需要把 JSON 或密钥写进命令参数。
Get-Content -Raw -LiteralPath 'D:\secure\hapi\google-services.json' |
  gh secret set HAPI_GOOGLE_SERVICES_JSON --repo omaler886/hapi

[Convert]::ToBase64String([IO.File]::ReadAllBytes("$HOME\.hapi\hapi-upload.keystore")) |
  gh secret set HAPI_UPLOAD_KEYSTORE_BASE64 --repo omaler886/hapi

# 交互式粘贴密码，命令行参数和仓库文件里不要出现密码。
gh secret set HAPI_UPLOAD_KEYSTORE_PASSWORD --repo omaler886/hapi
```

`gh secret list --repo omaler886/hapi` 只能核对名称和更新时间，不会显示内容。不要把 Firebase 服务账号私钥放进仓库 Secrets；Android 编译不需要它。

Secrets 齐全后手动触发一次：

```powershell
gh workflow run android-fork-build.yml --repo omaler886/hapi --ref main
gh run list --repo omaler886/hapi --workflow android-fork-build.yml --limit 3
```

成功的产物名为 `hapi-android-signed-fcm-<versionCode>.zip`。解压后核对 `SHA256SUMS.txt`，例如 `Get-FileHash -Algorithm SHA256 .\hapi-android-signed-fcm-*.apk`。`apk-signature.txt` 记录 CI 用 `apksigner` 验证的签名证书；以后每次都用同一个 keystore 才能直接覆盖升级。

## 在 HAPI Hub 配置发送端

Firebase Console 的 **Project settings → Service accounts → Firebase Admin SDK → Generate new private key** 下载的是服务账号私钥。它只能放在运行 Hub 的机器上，不能进 APK、GitHub、聊天记录或公开备份。

将上述项目设置与 Android 客户端 JSON 对照，只输出非秘密的项目标识：

```bash
jq '{project_id: .project_id}' /etc/hapi/firebase-service-account.json
jq '{project_id: .project_info.project_id,
     packages: [.client[].client_info.android_client_info.package_name]}' google-services.json
```

两边的项目 ID 必须属于同一个 Firebase 项目，客户端包列表必须包含 `run.hapi.companion`。给 Hub 服务设置以下环境变量，然后按其实际启动方式重启 Hub：

```bash
export HAPI_ANDROID_PUSH=fcm
export FCM_SERVICE_ACCOUNT_PATH=/etc/hapi/firebase-service-account.json
```

服务账号文件应由 Hub 运行用户可读且不对其他用户开放，例如 Linux 上 `chown` 给该用户后 `chmod 600`。若用 systemd、Docker 或 Compose，变量要进入 Hub 进程的环境；容器中的 `FCM_SERVICE_ACCOUNT_PATH` 必须是容器内挂载后的路径。Hub 首次读到这些变量会写入自己的设置；这里只说明配置位置，实际重启命令取决于 Hub 的部署方式。

`fcm` 是强制直接发送模式：凭据缺失或损坏时 Android 推送会关闭并留下诊断，不会转用官方中继。一个 Hub 只选择一个 Android 推送项目，不能同时服务官方项目与私人项目的 APK。生成的 Admin SDK 账号若缺少发送权限，可按 HAPI 官方 Firebase 文档授予 `Firebase Cloud Messaging API Admin`；不要把带该权限的账号放进客户端。

## 真机验收

1. 若手机已安装官方 Google Play 版，其签名与自编译版不同。卸载官方版后安装自己的签名 APK；卸载会清除该应用的本地凭据，需要重新配对。
2. 用 HTTPS Hub 地址和新 APK 配对，允许 Android 通知权限。Android 原生客户端会拒绝 `http://` Hub。
3. 让 HAPI 会话在后台触发一次审批或完成事件，分别验证亮屏后台、锁屏和划掉应用后的通知；点击通知进入对应会话，再按实际通知类型测试回复或审批。
4. 通知依赖设备上的 Google Play 服务与到 FCM 的网络连接。没有 GMS 或无法稳定连接 FCM 的设备不能把“已有 Firebase 配置”视为可送达；这些设备仍可使用免费 PWA，或另配 Web Push、Telegram、ServerChan 通知。

自编译包不会自动获得官方 `auth.hapi.run` 的通行密钥关联；需要 passkey 时要另行部署与自己的包名、签名指纹和 RP ID 匹配的方案。普通配对令牌登录不依赖该功能。

## 定时与同步上游

定时表达式 `37 19 * * 0` 是 UTC 的周日 19:37，即北京时间周一 03:37；GitHub 在高峰期可能延迟或丢弃排队任务，不保证准点。公开 Fork 连续 60 天没有仓库活动时可能被自动暂停定时工作流，届时在 Actions 页面重新启用或手动运行即可。

定时任务只重编当前 Fork 的 `main`，不会自动拉取上游新提交。你确认上游更新后，在 Fork 页面执行 **Sync fork**；同步带来 Android 源码改动时会由 `push` 自动触发，其他时候下一次周构建即可覆盖。签名密钥、Firebase 配置和 Hub 凭据无需因普通上游更新而更换。
