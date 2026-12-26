# hghubx-oldui

HGhubX「旧界面」iOS/Android/桌面客户端源码（版本 3.2.5），基于 Tauri 2 + React 19。

- 线路来源：运行时拉取 `https://y03110619.github.io/publish.js`（自维护中转发布页），换线路只需改发布页，无需重新编译。
- 自动构建：`.github/workflows/build-ios-oldui.yml` 在每次 push 到 `main` 或手动触发时，用 macOS runner 产出未签名 IPA（artifact 名称 `HGhubX-oldUI-ipa`）。

## 许可与署名

本项目为二次开发分叉，原始版权归 HGhubX / HGuoX 贡献者所有，详见 [LICENSE](./LICENSE) 与 [NOTICE.md](./NOTICE.md)。
**PolyForm Noncommercial License 1.0.0：仅限非商业用途**，分发时必须保留 LICENSE 与署名信息。
