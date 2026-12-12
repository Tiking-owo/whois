# Whois 域名查询工具网站
一个现代化、响应式的 Whois 域名信息查询网站，通过 API 接口获取并展示域名注册信息。

## 功能特性

- 极简现代的开发者工具风格 UI，支持浅色 / 深色主题切换（零首屏闪白）
- 支持中文 / 英文 / 日语 / 韩语四语切换
- 实时 Whois 信息查询，支持中文 / 国际化域名（IDN）
- 响应式布局，适配桌面与移动端设备
- 支持查看及复制原始 Whois 数据、EPP 状态码多语解析
- 规范化 Cookie 偏好管理（主题、语言、最近 5 条查询历史）
- 内置查询频率限制（2 秒/次）
- 配套完整的交互式 API 文档页（`/docs/`）

## 技术栈

### 前端技术
- **HTML5** & **CSS3** - 原生语义化结构、CSS 变量主题与自定义滚动条
- **JavaScript (ES6+)** - 原生交互逻辑、i18n 多语与 Cookie 状态管理
- **Bootstrap Icons** - 本地化图标库

### 第三方服务
- **Whois API** - 域名查询服务https://api.tiking.top/
- **jsDelivr** - 此网页所需前端库已本地化

## 快速使用

1. 直接访问部署好的网站https://whois.tiking.top 
2. 在输入框中输入要查询的域名 (如 `example.com`)
3. 点击"查询"按钮获取信息
4. 若要快速查询在URL后面加上/?domain=[要查询的域名]

### 或自行部署：

```bash
git clone https://github.com/Tiking-owo/whois.git
cd whois
# 将文件放入您的 Web 服务器
