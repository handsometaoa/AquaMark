<div align="center">

  <img src="public/icon/128.png" alt="AquaMark 图标" width="112" />

  <h1>AquaMark · 域名水印</h1>

  <p>按域名为网页自动添加水印，让生产与测试环境一眼可辨。</p>

  <p>
    <a href="https://github.com/handsometaoa/AquaMark/releases"><img src="https://img.shields.io/github/v/release/handsometaoa/AquaMark?label=release" alt="Latest release" /></a>
    <img src="https://img.shields.io/badge/platform-Chrome%20%7C%20Edge-blue" alt="Chrome and Edge" />
    <a href="https://wxt.dev"><img src="https://img.shields.io/badge/built%20with-WXT-4e8dff" alt="Built with WXT" /></a>
  </p>

  <p><strong>水印内容、颜色、深浅、密度、角度与字号均可自定义，修改后实时生效。</strong></p>

  <p>
    <a href="#功能">功能特性</a> ·
    <a href="#界面预览">界面预览</a> ·
    <a href="#使用场景">使用场景</a> ·
    <a href="#安装">下载安装</a> ·
    <a href="#开发">开发指南</a> ·
    <a href="https://github.com/handsometaoa/AquaMark/issues">问题反馈</a>
  </p>

</div>

## 📷 界面预览

| 弹窗主界面 | 网页实际水印效果 |
| --- | --- |
| ![弹窗主界面](docs/images/screenshot-popup.png) | ![网页水印效果](docs/images/screenshot-watermark.png) |

> 上图：GitHub 页面铺满「内部资料 · 禁止外传」水印的实际效果

## ✨ 功能

- **按域名动态生效**：添加 `example.com` 即覆盖其所有子域名；多条规则命中时展示列表第一条
- **水印完全可定制**：内容、颜色（8 色板 + 自定义取色）、深浅（1–100%）、密度（1–10 档）、角度（±90°）、字号（10–48px）
- **实时生效**：弹窗里改动任何配置，已打开的网页立即刷新水印，无需刷新页面
- **三态当前站点卡片**：未配置（虚线空预览）/ 水印生效中（完整预览 + 编辑）/ 水印未生效（半透明预览 + 一键启用）
- **实时预览**：编辑抽屉内所见即所得，与页面实际渲染共用同一套贴图生成逻辑
- **数据导入 / 导出**：规则一键备份为 JSON，导入时按域名去重合并、字段自动校验
- **备份提醒**：有改动未导出时，「导出」按钮亮橙色圆点；底部常驻卸载清数据提示
- **总开关 + 工具栏徽标**：一键暂停全部水印；命中规则时工具栏显示 `ON`
- **稳健渲染**：Shadow DOM 隔离 + 最高层级覆盖，不影响页面交互；节点被移除 1.2s 内自愈；SPA 切换域名自动重匹配

## 🎯 使用场景

### 生产 / 测试环境区分

给测试环境域名（如 `test.example.com`、`uat.example.com`）加一条醒目的红色「测试环境数据」水印，生产环境保持干净或不加。这样：

- 测试/演示截图一眼可辨，避免被误当成生产数据传播
- 防止把测试截图贴进生产事故单、客户沟通等正式场合
- 测试同学验证环境时无需反复口头确认“这是哪个环境”

## 📥 安装

### 方式一：下载安装包（推荐，无需 Node 环境）

1. 打开仓库的 [**Releases** 页面](https://github.com/handsometaoa/AquaMark/releases)
2. 下载最新版本的 `aquamark-domain-watermark-x.x.x-chrome.zip`
3. 将 zip **解压**到一个长期保留的目录（如 `D:\Extensions\AquaMark`）
4. 打开 Chrome / Edge，进入扩展管理页（`chrome://extensions` 或 `edge://extensions`）
5. 打开「**开发者模式**」开关
6. 点「**加载已解压的扩展程序**」→ 选择**解压出来的文件夹**（不是 zip 本身）
7. 工具栏出现蓝色水滴图标，固定后即可使用

> ⚠️ 浏览器会直接引用解压后的文件夹，之后**不要删除或移动**它；若扩展提示失效，重新指向一次即可。

### 方式二：从源码构建（开发者）

```bash
git clone https://github.com/handsometaoa/AquaMark.git
cd AquaMark
npm install
npm run build
```

构建产物输出到 `.output/chrome-mv3`，然后同样按方式一的第 4–6 步，选择该文件夹加载。改完代码 `npm run build` 后在扩展页点 ↻ 即可看到效果。

## 🚀 快速上手

1. 点击工具栏图标打开弹窗，当前网站卡片会显示站点状态
2. 点「**为当前网站添加水印**」→ 填写水印内容、挑颜色、调深浅/密度 → 保存
3. 切回网页，水印已铺满页面；在弹窗里改动会**实时刷新**，无需刷新网页
4. 规则列表里可随时**启用/停用**某条规则、点击行进入编辑、🗑 两次确认删除

## 💾 数据备份与恢复

- **导出**：「域名规则」卡片右上角 ⬇ 导出，得到 `aquamark-rules-日期.json`
- **导入**：⬆ 导入选择 JSON 文件，按域名去重合并（已存在的域名自动跳过）
- **备份提醒**：「导出」按钮亮橙色圆点 = 有改动未备份；熄灭 = 备份是最新的
- ⚠️ **卸载扩展会清除全部规则**，卸载前请先导出备份；重装后导入即可恢复

## 🛠 开发

```bash
npm install        # 安装依赖（自动执行 wxt prepare）
npm run dev        # 开发模式（Chrome，自动打开带扩展的浏览器）
npm run dev:firefox
npm run build      # 生产构建 → .output/chrome-mv3
npm run zip        # 构建并打包 zip（用于商店上传）
npm run compile    # TypeScript 类型检查
npm run icons      # 重新生成应用图标（纯 Node 绘制，无依赖）
npm run preview    # 本地静态服务器预览弹窗 UI（http://localhost:8137/popup.html）
npm run e2e        # 端到端冒烟测试：无头加载扩展，验证水印渲染并截图
```

## 📁 目录结构

```
├── src/
│   ├── entrypoints/
│   │   ├── background.ts      # 工具栏徽标（命中规则显示 ON）
│   │   ├── content.ts         # 内容脚本：水印渲染 + 实时更新 + 自愈
│   │   └── popup/             # 弹窗 UI（玻璃拟态，固定 600px 高）
│   │       ├── index.html
│   │       ├── main.ts        # 入口：初始化与全局事件绑定
│   │       ├── store.ts       # 共享状态
│   │       ├── render.ts      # 三态当前站点卡片 + 规则列表与行交互
│   │       ├── sheet.ts       # 编辑抽屉：表单、色板、实时预览
│   │       ├── io.ts          # 规则导入 / 导出
│   │       ├── ui.ts          # DOM 工具 / Toast / 滑杆填充
│   │       └── style.css
│   └── lib/
│       ├── types.ts           # 类型与默认常量
│       ├── rules.ts           # 域名匹配 / 规则归一化
│       ├── settings.ts        # 存储读写与变更监听（含非扩展环境演示数据）
│       └── watermark.ts       # Canvas 贴图生成（内容脚本与预览共用）
├── scripts/
│   ├── gen-icons.mjs          # 图标生成器（SDF 光栅化 + 手写 PNG 编码）
│   ├── preview.mjs            # 本地静态服务器，预览构建产物
│   └── e2e-test.mjs           # 端到端冒烟测试
├── docs/images/               # README 截图（待放置）
├── public/icon/               # 生成的扩展图标
└── wxt.config.ts
```

## ❓ 常见问题

**Q：水印会影响网页操作吗？**
不会。水印层 `pointer-events: none`，不拦截任何点击、输入、滚动。

**Q：网站把水印层删了怎么办？**
内容脚本每 1.2 秒自检一次，节点被移除会自动重建；页面用 Shadow DOM + 最高层级也无法用普通样式覆盖它。

**Q：换电脑 / 重装后规则怎么恢复？**
卸载会清空数据。只要之前「导出」过 JSON，重装扩展后「导入」该文件即可完整恢复。

**Q：`example.com` 会匹配 `www.example.com` 吗？**
会，所有子域名自动匹配；但不会误伤 `evil-example.com` 这类伪造域名。

## 👤 作者

**handsometaoa** · [GitHub 主页](https://github.com/handsometaoa) · [AquaMark 仓库](https://github.com/handsometaoa/AquaMark) · [问题反馈](https://github.com/handsometaoa/AquaMark/issues)

扩展弹窗底部点「关于」可查看版本号与作者信息。

## 📄 备注

水印为视觉威慑手段，不能阻止专业工具去除；敏感场景请配合权限系统 / DLP 等手段使用。
