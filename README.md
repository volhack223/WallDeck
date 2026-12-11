<p align="center">
  <img src="docs/images/icon.png" alt="WallDeck Icon" width="108" />
</p>

<h1 align="center">WallDeck</h1>

<p align="center">
  面向 Android 的高帧率（120Hz）动态壁纸与 Steam 创意工坊独立客户端<br/>
  支持 <b>Web 互动壁纸 · 视频壁纸 · Scene 场景 · 本地图片动态化 · 桌面/锁屏独立轮播</b>
</p>

> [!IMPORTANT]
> **已打通国内网络直连 Steam 与创意工坊功能**（内置 CM 节点本地缓存 + 官方镜像双线路并发竞速，无需额外加速器即可稳定登录、浏览与 8 线程高速下载）。
>
> **使用前提**：
> 1. 需先在 App「账号」页登录并授权 WallDeck（凭证仅保存在本机，不上传任何第三方服务器）；
> 2. 所登录的 Steam 账号内需已拥有正版 **Wallpaper Engine** 官方壁纸软件。

> **免责声明**：本项目为非官方独立开源工具，仅限正版 Steam 用户自用，与 Valve、Steam 及 Wallpaper Engine 官方无任何隶属关系。本项目不提供任何壁纸资源分流或破解功能。

---

## 功能界面展示

### 1. 桌面壁纸效果与自适应构图
支持 120Hz 高帧率桌面/锁屏动态渲染，本地图片与视频支持双指自由缩放、平移、旋转构图，以及陀螺仪视差、轻柔呼吸缩放、桌面点击星芒涟漪与氛围粒子特效。

| 桌面壁纸设置与动态特效 | 自适应桌面与自由构图（双指缩放/旋转） |
| :---: | :---: |
| <img src="docs/images/01_desktop_effects.jpg" alt="桌面壁纸设置与特效" width="260" /> | <img src="docs/images/02_adaptive_composition.jpg" alt="自适应桌面与构图" width="260" /> |

### 2. 本地壁纸库与直连创意工坊
本地库与创意工坊均支持 **1 / 2 / 3 / 4 列** 自由切换视图，本地库支持全年龄/分类/排序筛选与快捷批量导入本地图片和视频；创意工坊支持国内直连、已下载绿色对勾角标、8 线程并发下载（支持暂停/续传/取消）与通知栏进度条。

| 本地壁纸库（多列视图与分类管理） | 国内直连 Steam 创意工坊（已下载角标） | 创意工坊多维筛选与排序 |
| :---: | :---: | :---: |
| <img src="docs/images/03_local_library.jpg" alt="本地壁纸库" width="240" /> | <img src="docs/images/04_workshop_direct.jpg" alt="直连创意工坊" width="240" /> | <img src="docs/images/07_workshop_filters.jpg" alt="创意工坊筛选功能" width="240" /> |

### 3. 壁纸轮播与省电功耗管理
支持多轮播清单、桌面/锁屏独立混搭、定时/随机切换与声音策略控制；内置实时功耗监控，支持 120Hz/60Hz/30Hz 帧率上限与渲染倍率调节，息屏或切入其他前台应用时自动深度休眠（0Hz 零功耗渲染）。

| 多清单壁纸轮播设置 | 省电功耗监控与帧率/清晰度管理 |
| :---: | :---: |
| <img src="docs/images/05_playlist_rotation.jpg" alt="壁纸轮播" width="260" /> | <img src="docs/images/06_power_management.jpg" alt="省电功耗设置" width="260" /> |

---

## 核心特性一览

- **国内直连 Steam 创意工坊**：基于原生 Steam CM 协议（`JavaSteam` + `DepotDownloader`），支持持久化登录、节点本地缓存秒连、双线路并发竞速与 **8 线程高速下载**（支持暂停/断点续传/取消及通知栏进度显示）。
- **全类型动态壁纸引擎**：完整支持 **Web 互动壁纸**、**视频壁纸**（横竖屏、进度拖拽、倍速、A-B 循环）、**Scene 场景壁纸** 与 **本地图片/视频动态化导入**（支持 WebP/GIF 等格式）。
- **多列高效浏览**：本地库与创意工坊同步支持 **1 列大图 / 2 列标准 / 3 列紧凑 / 4 列密集** 一键切换。
- **深度省电机制**：支持刷新率上限（120Hz / 60Hz / 30Hz）、Web 渲染倍率（2.0x / 1.5x / 1.0x）、低电量自动冻结，以及息屏/切后台自动休眠。

## 安装与使用

1. 前往本仓库 **Releases** 页面下载最新 `.apk` 安装包并安装。
2. 在 **「账号」** 页面登录已购买正版 **Wallpaper Engine** 的 Steam 账号并完成授权。
3. 在 **「创意工坊」** 直接搜索下载心仪壁纸，或在 **「本地库」** 点击 **「导入本地」** 批量导入手机相册图片、视频或 ZIP 包。
4. 点开任意壁纸自由调整构图与特效，点击应用即可设为桌面或锁屏动态壁纸。

## 环境要求

- Android 8.0（API 26）及以上（推荐 Android 12+）
- 编译环境：JDK 17、Android SDK 35、Gradle 8.11+

## 作者与开源

- 作者：[volhack223](https://github.com/volhack223)
- 欢迎通过 GitHub Issues 提交 Bug 反馈或功能建议。
