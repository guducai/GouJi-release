# 够级 · 安装包发布仓库

这里只放安装包，源码在 [guducai/GouJi](https://github.com/guducai/GouJi)。

## 下载

到 [Releases](https://github.com/guducai/GouJi-release/releases/latest) 下载最新的 `gouji-x.y.z.apk`，传到平板直接安装（首次需允许「未知来源」）。

- 支持：Android 平板（iPad 需自行用 Xcode 编译，暂未提供 ipa）
- 六人四副牌，1 个真人 + 5 个 AI，隔座对门，纯离线

## 版本

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| 0.1.1 | 2026-12-12 | 改用正式发布证书签名（0.1.0 是 debug 证书，装过 0.1.0 的必须先卸载） |
| 0.1.0 | 2026-12-12 | 首个可用版本：规则引擎、AI、牌桌 UI、跨把扣牌动画（debug 签名，已作废） |

## 发布方式

在源码仓库执行（需要环境变量 `GITHUB_TOKEN`）：

```bash
python tool/release.py --notes "本次改动说明"
```
