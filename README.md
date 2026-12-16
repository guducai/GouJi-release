<p align="center">
  <img src="docs/app-icon.png" alt="够级 App 图标" width="160">
</p>

# 够级 · 安装包发布仓库

这里只放安装包，源码在 [guducai/GouJi](https://github.com/guducai/GouJi)。

## 下载

到 [Releases](https://github.com/guducai/GouJi-release/releases/latest) 下载最新版本，传到设备直接安装（安卓首次需允许「未知来源」）。

- Android 平板：`gouji-x.y.z.apk`
- Mac（Intel 构建）：`gouji-x.y.z-macos-intel.zip`
- Mac（Apple Silicon 构建）：`gouji-x.y.z-macos-arm64.zip`
- iPad / iPhone：`gouji-x.y.z-unsigned.ipa`（**未签名**）

**关于 ipa**：仓库没有付费 Apple Developer 账号，故只能提供未签名 ipa，不能直接双击安装。可选：
用 [AltStore](https://altstore.io/) / [Sideloadly](https://sideloadly.io/) 配合自己的 Apple ID 签名安装（免费账号 7 天有效期，需每周重签）；
或用自己的开发者证书与描述文件重签。上架 App Store / TestFlight 需 $99/年 的 Apple Developer Program。

**关于 Mac 版**：两份 zip 实测都是 **universal 二进制**（`x86_64 + arm64`，`LSMinimumSystemVersion = 12.0`），
主程序与 FlutterMacOS/App 框架均含两种架构，**任选一份即可**，Intel 与 Apple Silicon Mac 都能原生运行，
macOS 12 及以上均可。zip 内是 ad-hoc 签名且已关闭沙盒的 `gouji.app`，解压后拖入「应用程序」即可。首次打开若被 Gatekeeper 拦截，
右键「打开」或在「系统设置 → 隐私与安全性」里点「仍要打开」（也可执行
`xattr -cr /Applications/gouji.app`）。

- 六人四副牌，1 个真人 + 5 个 AI，隔座对门，纯离线

## 版本

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| 0.2.26 | 2026-12-14 | AI/规则：本家强牌不压不烧、主动换牌型与封下家；设置新增过牌锁定开关。4 端齐全（APK + Mac ×2 + 未签名 ipa） |
| 0.2.25 | 2026-12-13 | 首次补齐 Apple 端：两份 universal Mac zip + 未签名 ipa（本机 macOS 12 跑不了 Flutter 3.50.3，改走 GitHub macOS runner） |
| 0.1.1 | 2026-12-12 | 改用正式发布证书签名（0.1.0 是 debug 证书，装过 0.1.0 的必须先卸载） |
| 0.1.0 | 2026-12-12 | 首个可用版本：规则引擎、AI、牌桌 UI、跨把扣牌动画（debug 签名，已作废） |

## 发布方式

在源码仓库执行（需要环境变量 `GITHUB_TOKEN`）：

```bash
python tool/release.py --notes "本次改动说明"          # Android APK
```

Apple 端由 `.github/workflows/build-apple.yml` 在 GitHub 托管 macOS runner 上构建（本机
macOS 12 / Xcode 14.2 跑不了 Flutter 3.50.3），推 `build-apple-*` 标签或手动 Run workflow 触发；
产物由各 build job 直接经 `tool/publish_apple.py` 追加到同一版本 Release，
需要 Secret `GOUJI_RELEASE_PAT`。

### ⚠️ 踩坑：Actions 制品配额（务必先看）

**报错原文**（搜 `quota has been hit` 就能找到本节）：

```
Failed to CreateArtifact: Artifact storage quota has been hit.
Unable to upload any new artifacts. Usage is recalculated
```

- **根因**：GitHub Free 私有仓 Actions 制品存储仅 **500 MB**（与 Packages 共享，与 10 GB 缓存分开）。
  每次 `upload-artifact` 上传几十 MB，反复重推 tag 触发多轮 run 就会打满 → `upload-artifact` 失败 →
  build job 变红 → 下游 publish 永远拿不到产物。**表象是"发布没动静"，真凶是制品配额，跟 PAT / Secret / 构建版本都无关。**
- **规避（已落地，别再改回去）**：
  1. `build-apple.yml` **不使用** `actions/upload-artifact` / `download-artifact`，各 build job 构建完
     直接调 `tool/publish_apple.py` 把产物传进公开仓 Release（Release 资产本身无容量限制）。
  2. `tool/cleanup_actions.py` 在每次 run 末尾清理私有仓旧制品，防止历史累积。
  3. **不要在 tag 上反复试**：Secret / 权限问题改用新建的一次性 tag 触发；连续两次发布没动静，
     先去 Secrets 页确认「确实存上了」+ 看 build job 是否因配额变红，而不是一遍遍删推同名 tag（每推一次就多占一份配额）。
- 参考：梅花麻将（`docs/梅花麻将-更新方法.md` 注意事项 27）踩过同类问题，结论一致。
