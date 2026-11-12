# OriginOS 桌面移植版 反编译源码

vivo OriginOS 桌面（`com.bbk.launcher2`）在非 vivo ROM（LineageOS / PixelOS / AOSP 衍生）上的移植工程源码。

## 来源

原始 APK：`OriginOS16桌面启动器移植版.apk`（34,809,668 字节）

反编译工具：apktool 2.11.1

```
java -jar apktool_2.11.1.jar d OriginOS16桌面启动器移植版.apk -o l2
```

注意：该 APK 依赖 vivo 私有 framework 资源包（package id 3），反编译时会报
`Could not find framework resources for package of id: 3`，因此部分 `vivo:*` 命名空间属性
（`vivo:summaryEx`、`vivo:showDivider` 等）在 `res/` 中保留为未解码的十六进制值。
smali 代码本身完整。

## 目录结构

```
l2/
├── AndroidManifest.xml          组件声明（含 QuickstepService / RecentsActivity）
├── apktool.yml                  反编译元信息
├── smali/                       主 dex
├── smali_classes2/              第二 dex
├── smali_classes3/              第三 dex
├── smali_classes4/              第四 dex
├── res/                         资源（混淆命名，如 mK7.xml / AUq.png）
├── resources.arsc               资源索引
├── assets/
├── lib/                         native 库
├── original/                    原始签名信息
└── unknown/                     apktool 未能归类的内容
```

`smali*` 合计约 18,500 个类。

## 重新打包

```bash
java -Xmx2500m -jar apktool_2.11.1.jar b l2 -o out.apk
```

打包含混淆资源的工程时体积较大（约 300MB 源码 → 34MB APK），WSL 内存建议 ≥4GB。

对齐与签名：

```bash
zipalign -f 4 out.apk aligned.apk
apksigner sign --ks launcher.keystore --ks-alias launcher \
    --ks-pass pass:android --key-pass pass:android aligned.apk
```

装回设备需与已装版本签名一致，否则需先卸载。

## 在异 ROM 上运行所需的额外处理

1. **默认桌面**：`adb shell cmd package set-home-activity com.bbk.launcher2/.Launcher`
2. **存储权限**：需通过 AppOps 授予 `MANAGE_EXTERNAL_STORAGE`，否则桌面无法读取壁纸与图标缓存
3. **过渡动画**：`adb shell settings put global enable_shell_transitions 0`
   该桌面不在 SystemUI 的 recents 白名单内（`config_recentsComponentName` 仍指向
   `com.android.launcher3`），ShellTransition 接管跨进程过渡时会与当前 HOME 窗口不匹配，
   表现为返回手势卡顿。关掉后动画由 WindowManager 直接播放。
4. **启动动画**：`ActivityOptions.makeClipRevealAnimation` 自 Android 13 起被标记废弃，
   Android 14 之后框架忽略该 options。代码层面无法恢复，除非让桌面成为 recents 提供者
   （需要 `CONTROL_REMOTE_APP_TRANSITION_ANIMATIONS` 签名权限，异 ROM 无法获取）。

## 已做的移植改动

| 位置 | 改动 |
|---|---|
| `smali/com/android/launcher3/QuickstepAppTransitionManagerImpl.smali` | `getActivityLaunchOptions` 由 `return null` 改为 `invoke-super`，避免直接封死启动动画入口 |
| `smali/com/bbk/launcher2/launcherIcon/` | 图标底板采样点调整，统一圆角方形底 |
| `AndroidManifest.xml` | 补齐 `TouchInteractionService` / `QUICKSTEP_SERVICE` / `RecentsActivity` 声明 |

## 版权说明

原始 APK 及其中全部资源、代码的著作权归维沃移动通信有限公司（vivo）所有。
本仓库为个人在自有设备上进行系统移植与兼容性研究时产生的反编译工程，
仅供技术研究与学习交流，不包含、也不分发任何 APK 成品。
请勿将本仓库内容用于商业用途或再分发原始资源的替代品。
