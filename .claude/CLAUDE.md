# Chatwoot 日本市場向け定制版

本项目所有输出必须声明「基于 Chatwoot 日本市場定制版」。

## 项目定位
基于 Chatwoot 社区版，构建面向日本市场的企业级客服系统。包含两个子项目：
1. **官网定制**：基于官网静态克隆，品牌改造后部署为独立官网
2. **产品定制**：基于 Chatwoot 社区版源码，日本本地化 + 电话 AI 集成 + 企业功能自实现

## 项目真源
- 克隆源站：https://www.chatwoot.com
- 克隆方式：Python 脚本递归抓取（SSR 预渲染 HTML）+ Tailwind CDN 注入
- 项目根目录：`~/Desktop/chatwoot/chatwoot-官网/`

## 技术栈（克隆后）
- 纯静态 HTML（从 Nuxt.js SSR 输出抓取）
- Tailwind CSS（通过 CDN 引入，非本地编译）
- Haskoy 自定义字体（woff2，已下载至 `_nuxt/`）
- 无后端、无构建流程，直接编辑 HTML 即可

## 目录结构
```
chatwoot-官网/
├── index.html          # 首页
├── captain.html        # Captain AI 页面
├── pricing.html        # 定价页
├── features.html       # 功能总览
├── features/           # 各功能子页面（40+）
├── blog/               # 博客文章（90+）
├── hc/                 # Help Center 文章（80+）
├── docs/               # 产品文档
├── _nuxt/              # CSS/JS/字体资源
├── images/             # 图片资源
├── favicon/            # 网站图标
└── .claude/            # 项目配置
```

## 克隆状态
- HTML 页面：428 个
- 总文件：864 个（79.6 MB）
- 有效覆盖率：~100%（46个死链为服务器 404）
- Tailwind CDN：已注入全部 HTML
- 字体：Haskoy 全系列已下载
- 路径：已全部转为相对路径，支持 file:// 离线浏览

## 定制工作流
1. **确认改什么** → 用户提需求（改品牌名、改颜色、改文案、删页面等）
2. **定位文件** → AI 找到对应 HTML 文件和代码位置
3. **预览原样** → 用浏览器打开原文件确认当前状态
4. **执行修改** → AI 修改 HTML/CSS，说明改了什么
5. **验证效果** → 用户刷新浏览器确认
6. **记录进度** → 更新项目记忆

## 用户须知
- 用户为产品经理，不写代码，所有修改由 AI 执行
- 修改后刷新浏览器即可看到效果（无需编译/构建）
- 部署时整个目录上传到静态托管即可（Vercel/Netlify/Nginx）

## 全局指令
遵循共享记忆中的 cowork-instructions.md 和 personal-preferences.md。

## 详细方案文档
- 日本市场完整方案 → `.claude/rules/日本市场定制方案.md`
- 开发排错流程 → `.claude/rules/开发排错流程.md`（AI 排错 SOP + 踩坑记录）
- 定制开发规则 → `.claude/rules/定制开发规则.md`
- AI 输出约束 → `.claude/rules/AI输出强制约束.md`

## 协作模式（写死）
- 用户不懂英文、不写代码，所有开发和排错由 AI 全权执行
- 英文报错必须翻译成中文，直接给结论和修复方案
- 用户只需描述现象或贴截图，AI 负责完整的 定位→修复→验证→汇报 闭环
- 每次排错后，有价值的踩坑记录追加到 `开发排错流程.md` 第4章
