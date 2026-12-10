# 备份备注（esp32-c3-adblock）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 视频介绍请看同仓库的 `VIDEO-NOTES.md`。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/M-Abozaid/esp32-c3-adblock |
| 备份仓库 | https://github.com/cenjinqing/jscode_esp32-c3-adblock |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | 3,743（2026-12-11 查询） |
| 体积 | 1.0 MB |
| 语言 | C++ / PlatformIO |

## 视频中的位置

本条视频唯一的开源项目（视频未点名，按 #ESP32 #广告拦截 #家庭网络 三个标签定位）

## 用途

在约 2 美元的 ESP32-C3（无 PSRAM）上跑 Pi-hole 级 DNS 广告拦截：把 53.7 万个域名压成 40-bit FNV-1a 哈希存进 flash，二分查找；提供 UDP DNS sinkhole 与网页仪表盘。域名表由 CI 每周一（04:17 UTC）从 StevenBlack 与 Hagezi Light 重建，发布到 release 的固定 URL，设备可设「远程自动更新」保持最新。

## 审计结论

C++ / PlatformIO 项目，根目录无 `package.json`，**无 npm 安装钩子**、无 `install.sh`。目录结构：`src/`（main.cpp、page.h、prefs_shim.h、secrets.example.h 四个文件）、`tools/`（仅 build_blocklist.py 与 test_build_blocklist.py）、`data/`（空，只有 .gitkeep）、`hardware/`（3D 打印外壳的 STL/SCAD）、`docs/`。两个 workflow：`blocklist.yml` 定期重建域名表并发布，`build.yml` 编译固件。全部源码量级很小（1 MB 仓库），**未见遥测、外发上报或混淆代码**。

## 风险与注意事项

需要自备 ESP32-C3 开发板与 PlatformIO 环境，属硬件项目，不是装上就能用的软件。工具链被上游刻意锁定在 pioarduino 55.03.37（升级会撑爆 OTA 分区），自行升级需注意固件体积。局域网内它接管 DNS，需把路由器 DHCP 的 DNS 指向它才生效。MIT 许可，商用限制少。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/M-Abozaid/esp32-c3-adblock.git
git fetch upstream && git merge upstream/main
```
