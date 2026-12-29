# sidestore-sidesign-fix

魔改 SideStore 的 SideSign 认证层，修复苹果 2026-12-25 前后收紧 gsa.apple.com 登录校验后 LiveContainer+SideStore 的登录报错，并重新打包 LiveContainer+SideStore。

## 状态（2026-12-29）

- 项目已立项并上 Git（joexuyi 名下，**公开开源** — 皇上 2026-12-29 定：走开源，不然私有仓 Actions 又要收费），与以往 iOS 项目同规格管理；仓库 https://github.com/joexuyi/sidestore-sidesign-fix
- 源码基线：SideStore 0.7.0，commit 6c257acf（即现用 v3 包内的 0.7.0-ultimate+6c257acf；2026-12-29 云端实物核验其二进制无本项目任何修复标志）
- 目标版本：0.7.0-20261227.2+6c257acf
- 构建：等 Mac mini 到货部署后在本机 xcodebuild 构建（Mac 部署清单签名线第一个任务）；源码就位后也可评估 GitHub Actions 云构建
- 现用包：LiveContainer-SideStore-DevSigned-1yr-v3.ipa（一年开发签，容器和访客应用正常，唯 SideStore 登录未通）

## 要修的 4 个错误 / 5 项修复

| 错误 | 修复 |
| --- | --- |
| -20970 假密码错误 | ① 登录请求补 Xcode 身份头 + cpd 里 "capp": "Xcode" |
| -29004 环境不匹配 | ② 登录与 2FA 的 HTTP Header 写非零序列号 C02000000000（"0"/空兜底替换） |
| -29004（Provisioning 阶段） | ③ SideSign 接管 V3/本机 ODA 的 Provisioning 请求头，全流程统一 Xcode 身份 + 同一序列号 |
| -45061 reprovision required | ④ 遇 -45061 自动作废旧 adi.pb 并重做 Provisioning |
| HTTP 503 | ⑤ 默认客户端档案升级为 <MacBookPro17,1> <Mac OS X;27.2.1;26B131> + akd/1.0 CFNetwork/3896.200.61 Darwin/27.2.0 + Xcode 27.0 (27A5218g)，且自动把 <macOS; 转 <Mac OS X; |

全文见 `docs/报错解决方法.md`，执行工单见 `docs/重编工单.md`。

## 打包与签名

1. xcodebuild 编译改完的 SideStore
2. LiveContainer CI 同款流程转 dylib（dylibify + ldid 重签，更新小组件和 AppIntents 元数据），塞回原版 LiveContainer+SideStore 壳
3. 团队开发证书整包重签（沿用 v3 验通签法：主 App ID com.kdt.livecontainer.8R2K9JBA5Z 不变保数据、128 条 keychain-access-groups 保留、LC 内证书与签宿主证书同一张）

## 验收

- 包内 SideStore 版本 = 0.7.0-20261227.2+6c257acf
- 二进制实查命中 C02000000000、MacBookPro17,1、com.apple.gs.xcode.auth
- 整包签名核验同 v3 验收单，SHA-256 归档
- 真机覆盖安装（绝不先卸载）→ SideStore 登录成功 → Refresh All

## 红线

- 仓库不放任何证书、私钥、密码、token
- 登录不反复重试抽奖，防 Apple ID 临时锁定
