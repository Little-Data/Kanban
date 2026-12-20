# 看板（Kanban）

基于 Markdown 的网页看板应用：数据以纯 md 文件保存，编辑在本机网页中进行，可一键导出为**纯查看**的静态站点部署到 GitHub Pages，并支持生成 iframe 嵌入到其它网站。

## 特性

- **Markdown 即数据**：每个看板是一个 `.md` 文件，人可读、可直接用编辑器修改
- **网页编辑**：拖拽卡片/列、卡片详情（预览与源码双模式）、子任务、描述编辑、图片上传与链接、整板源码模式
- **自动保存**：任何改动防抖写回 md 文件
- **纯查看导出**：导出产物不包含任何编辑代码（自动化测试保证），只有浏览、搜索、主题、灯箱等查看功能
- **嵌入分享**：可设置尺寸、隐藏顶栏，生成 iframe 代码并实时预览
- **搜索**：列表页与看板页均支持实时过滤
- **深浅色主题**：默认跟随系统，可手动切换并记忆
- **图片**：本地上传或粘贴链接，灯箱预览支持滚轮/双指缩放、拖动平移
- **移动端适配**：编辑页与预览页均适配窄屏与触摸设备
- **GitHub 工作流**：命令行参数化导出 + 现成的部署 workflow

## 快速开始

安装 node.js

下载仓库源代码。

```bash
npm install
npm start          # 打开 http://localhost:3000
```

浏览器中即可新建看板、编辑、导出。数据保存在 `data/boards/*.md`，设置在 `data/settings.json`。

## 目录结构

```
server.js            Node 原生 http 服务 + REST API + 导出逻辑
export.js            命令行导出脚本（供 GitHub 工作流调用）
public/              前端（无构建步骤）
  board-core.js      查看核心：渲染、搜索、灯箱、嵌入分享（开发与导出共用）
  board.js           开发页编辑入口（不随导出分发）
  board-view.js      导出页纯查看入口
  board-md.js        md 解析（查看侧）
  board-edit-md.js   md 序列化与改写（编辑侧，不随导出分发）
  list.js / list-view.js   列表页编辑 / 查看入口
  theme.js           主题切换
data/
  boards/*.md        看板数据
  settings.json      设置
  uploads/           上传的图片
output/              导出产物（纯查看，可直接部署）
test/                自动化测试
.github/workflows/   GitHub Pages 部署工作流
```

## Markdown 格式

```markdown
# 看板标题

描述文字（任意 Markdown）

## 列名
- [ ] 卡片标题
  缩进两格的卡片正文（任意 Markdown，含图片、列表等）
  - [ ] 子任务
- [x] 已完成的卡片
```

- `# 标题`、`## 列`、行首 `- [ ]` / `- [x]` 为结构元素
- 卡片正文整体缩进两格；卡片上只显示子任务进度（已完成/总数），正文在详情中查看

## 设置（data/settings.json）

```json
{
  "title": "看板",
  "defaultColumns": ["待办", "进行中", "已完成"],
  "siteUrl": ""
}
```

- `siteUrl`：站点根地址（如 `https://用户名.github.io/仓库名` 或自定义域名），用于生成嵌入代码
- 命令行/CI 可用环境变量 `SITE_URL` 在导出时覆盖该值（不写回文件），支持自定义域名

## 导出

三种方式，产物均为纯查看的 `output/` 目录：

```bash
# 1. 网页：列表页勾选看板（不勾选=全部）→「导出」按钮
# 2. 命令行
node export.js                 # 全部看板
node export.js 看板A 看板B      # 指定看板（不存在则报错退出）
# 3. npm 脚本
npm run export

# 环境变量覆盖站点地址（嵌入代码用）
SITE_URL=https://example.com node export.js
```

导出结构：

```
output/
├── index.html          看板列表
├── boards/<名称>.html   每个看板一个页面（纯查看）
├── uploads/            图片
└── app.css / *.js / vendor/   查看所需静态资源
```

## 部署到 GitHub Pages

仓库已含 `.github/workflows/deploy.yml`：推送到 `main` 自动执行 `npm ci && node export.js` 并部署 `output/`。

需两处设置：

1. 仓库 **Settings → Pages → Source** 选择 **GitHub Actions**
2. 生成嵌入代码需要站点地址，二选一：
   - **Settings → Secrets and variables → Actions → Variables** 新建 `SITE_URL`（支持自定义域名，如 `https://example.com`；未配置项目页默认 `https://用户名.github.io/仓库名`）
   - 或直接编辑仓库中的 `data/settings.json` 的 `siteUrl`

若默认分支不是 `main`，修改 workflow 中的 `branches`。

导出使用相对路径，部署在根域名或任意子路径均可正常访问。

## 嵌入分享

看板页点「嵌入分享」，设置宽高、是否隐藏顶栏，即可得到 iframe 代码并实时预览：

```html
<iframe src="https://你的站点/boards/看板名.html?embed=1" width="800" height="600"
        title="看板" loading="lazy" style="border:1px solid #ddd"></iframe>
```

- `embed=1`：**仅预览**，任何情况下页面都不出现编辑功能
- `showtopbar=1`：取消「隐藏顶栏」时附加，表示显示顶栏（其中的编辑按钮仍隐藏）

## 测试

```bash
npm test
```

覆盖：md 解析与序列化往返、子任务定位与进度、REST API（含路径穿越防护）、图片上传、导出产物纯净度（不含任何编辑代码）、CLI 导出、`SITE_URL` 覆盖等。

## 许可证

本项目采用 **GNU Affero General Public License v3.0（AGPL-3.0）** 发布，详见 [LICENSE](LICENSE)。

网络交互的服务端部分同样受 AGPL-3.0 约束：如果你修改本项目并通过网络对外提供服务，需要向用户提供对应的源代码。
