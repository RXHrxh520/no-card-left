<p align="center">
  <img src="https://count.getloli.com/get/@RXHrxh520.no-card-left?theme=moebooru" alt="" height="72">
</p>

<h1 align="center">一张不落 · NoCardLeft</h1>

<p align="center">
  <b>把 55 张扑克牌的收集进度，装进一个网页</b><br>
  <sub>牌盒 · 大小王 · 梅花 · 方片 · 红桃 · 黑桃</sub><br>
  <sub>纯前端 · 浅色 / 深色 · 简体中文 / English · 数据只保存在你的浏览器里</sub>
</p>

<p align="center">
  🌐 <a href="https://rxhrxh520.github.io/no-card-left/"><b>GitHub Pages 在线体验</b></a>
  &nbsp;·&nbsp;
  🚀 <a href="https://www.rxh.asia/github/card/"><b>独立站点在线体验</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/RXHrxh520/no-card-left?style=social" alt="Stars">
  <img src="https://img.shields.io/github/last-commit/RXHrxh520/no-card-left?color=ff69b4" alt="Last Commit">
  <br>
  <img src="https://img.shields.io/github/license/RXHrxh520/no-card-left?color=brightgreen" alt="License">
  <img src="https://img.shields.io/badge/HTML-纯前端-ff69b4" alt="Vanilla HTML">
  <img src="https://img.shields.io/badge/主题-浅色%20%2F%20深色-blue" alt="Theme">
  <img src="https://img.shields.io/badge/语言-简体中文%20%2F%20English-8b5cf6" alt="Language">
  <img src="https://img.shields.io/badge/数据-仅本地存储-blue" alt="Local Only">
  <img src="https://img.shields.io/badge/项目-非官方粉丝工具-orange" alt="Unofficial">
</p>

---

> [!WARNING]
> **非官方粉丝工具说明**
>
> 本项目是**非官方、非商业的粉丝自制工具**，与腾讯、《三角洲行动》及其开发方、发行方没有任何隶属关系，也未获得其授权、赞助或背书。
>
> 本项目仅用于帮助玩家记录扑克牌收集进度，**不提供任何游戏内功能，不修改游戏数据，不代表官方立场**。游戏名称、扑克牌卡面图片、商标及相关美术素材的一切权利均归其各自权利人所有；如权利人认为本项目不妥，请通过 Issue 联系，我们会尽快处理。

## 界面预览

<p align="center">
  <img src="screenshots/github-social-preview-1280x640.png" alt="一张不落 NoCardLeft 界面预览" width="820">
</p>

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="screenshots/desktop-light-zh-1440x900.png" alt="桌面端 · 浅色 / 简体中文"><br>
      <sub>桌面端 · 浅色 / 简体中文</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <img src="screenshots/desktop-dark-en-1440x900.png" alt="桌面端 · 深色 / English"><br>
      <sub>桌面端 · 深色 / English</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="screenshots/mobile-light-zh-390x844.png" alt="手机端 · 浅色 / 简体中文" width="230"><br>
      <sub>手机端 · 浅色 / 简体中文</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <img src="screenshots/mobile-dark-en-390x844.png" alt="手机端 · 深色 / English" width="230"><br>
      <sub>手机端 · 深色 / English</sub>
    </td>
  </tr>
</table>

## 这是干什么用的

收集册里的牌一张张点亮很有成就感，但每次都要进游戏翻一遍才知道还差哪几张。

**一张不落**把全部 55 张卡面放进一个页面：已收集的点亮，未收集的显示为灰阶。点一下就能记录，进度、搜索、批量标记、备份恢复都在同一个界面里完成——它只做一件事：**帮你记清这套牌收集到哪儿了**。

## 功能亮点

- **55 张完整牌册**：牌盒、大小王、梅花 / 方片 / 红桃 / 黑桃，按标准牌序排列，A 到 K 一目了然。
- **一点即记**：点击卡片即可切换已收集 / 未收集；已收集点亮，未收集灰阶。
- **进度看得见**：顶部环形进度与各花色独立进度条，还差几张随时知道。
- **深色 / 浅色模式**：右上角一键切换，首次打开跟随系统主题，并记住你的选择。
- **简体中文 / English**：右上角一键切换界面语言，牌名、搜索、弹窗与导出文件名同步切换。
- **搜索与筛选**：按名称搜索，按花色和收集状态快速定位。
- **批量管理**：长按卡片或进入批量模式，全选、批量标记已收集 / 未收集。
- **顺手撤销**：每次操作都有撤销提示；批量、导入、重置等覆盖型操作保留更长的撤销时间。
- **误触保护**：全部标记、重置、导入前会先二次确认，并自动保存一份误触前的安全快照。
- **备份与恢复**：支持导出 / 导入 JSON 备份文件、复制和粘贴进度码，也兼容 `{objectID: true}` 格式的存档。
- **纯本地、零依赖**：没有后端、没有账号、没有广告、没有统计，也不加载任何外部字体或脚本。

> [!NOTE]
> 收集记录仅保存在当前浏览器的本地存储（`localStorage`）中，不会上传到任何服务器，也不会跨设备自动同步。主题和语言选择也仅保存在当前浏览器。

## 怎么用

1. **打开**：直接访问 [GitHub Pages 在线版](https://rxhrxh520.github.io/no-card-left/) 或 [独立站点在线版](https://www.rxh.asia/github/card/)；也可以从 [Releases](https://github.com/RXHrxh520/no-card-left/releases) 下载 `no-card-left.html` 打开，或下载 `no-card-left.zip` 解压后打开其中的 `index.html`。
2. **记录**：点击卡片即可点亮，再点一次取消；长按卡片可进入批量模式。
3. **切换**：使用右上角按钮切换深色 / 浅色模式与简体中文 / English。
4. **备份**：换设备或清理浏览器数据前，到「备份 / 恢复」导出 JSON 文件或复制进度码。

> [!TIP]
> 建议收集一段时间后就导出一次备份。清理浏览器网站数据、更换浏览器或使用无痕模式，都可能导致本地进度丢失。

> [!CAUTION]
> 「全部标记为已收集」「重置收集记录」「导入进度」会覆盖当前收集记录。操作前请留意确认弹窗；如果误触，可以点击底部提示条的「撤销」，或到「备份 / 恢复」中使用自动保存的安全快照恢复。

## 隐私说明

- **不收集任何信息**：没有统计脚本、没有广告 SDK、没有用户系统。
- **不发起多余请求**：页面所需的图片与样式全部随项目提供，断网也能正常使用。
- **数据由你掌控**：所有进度只存在本机浏览器里，备份文件也只保存在你选择的位置。

## 开源协议

本项目**源代码**基于 **MIT License** 开源，详见 [LICENSE](LICENSE)。

> [!IMPORTANT]
> **素材版权不随代码许可一并授予**
>
> MIT 许可仅适用于本项目源代码。扑克牌卡面图片、游戏名称、商标及相关美术素材的版权归腾讯及《三角洲行动》相关权利方所有，**不在 MIT 许可范围内**。本项目仅以非官方、非商业的粉丝工具形式引用这些素材，不对其主张任何权利。

- 本项目代码永久免费开源；如你是通过付费渠道获取的，请向出售方申请退款。
- 代码许可允许的复用行为，不代表素材权利人允许将其素材用于商业用途；涉及游戏素材的使用请自行取得权利人许可。

## 免责声明

- 本项目仅供学习交流与个人收集记录使用，请勿用于任何违法或违规用途。
- 本项目与官方无关，不提供任何游戏内服务，也不保证与游戏版本永久同步；卡面与收集规则请以游戏内实际显示为准。
- 作者不对因使用本项目产生的任何直接或间接损失承担责任。
- 如权利人认为本项目侵犯了您的合法权益，请通过仓库 Issue 联系我们，我们会及时处理。

## 联系方式

- 项目仓库：<https://github.com/RXHrxh520/no-card-left>
- 反馈问题：欢迎通过仓库 Issue 提交

> 觉得有用的话，点个 Star 就是最大的支持 ⭐
