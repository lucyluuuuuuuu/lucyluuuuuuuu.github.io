# 维护指南

## 修改现有页面

### Talkie Web 案例

入口为 `/work/Talkie-Web/`，在 `src/data/projects.json` 的第二位，紧接 MiniMax。三个断点共享 `src/content/talkie-web/` 的正文和图片配置：

- `00-overview.json`：标题、职责、团队、时间、封面和章节跳转。
- `01-challenge.json` 至 `09-reflection.json`：问题、改版、新功能、交付与反思。
- `src/design/pages/talkie-web/index.json`：三个断点的章节顺序与全站导航、页尾。
- `public/assets/images/talkie-web/`：Figma 原设计导出的本地 WebP 图片。

图片来源节点和事实边界见 `docs/TALKIE-CASE.md`。后续有用户反馈或结果数据时更新 `09-reflection.json`，并注明来源和统计口径。项目页底部的下一项目按已发布顺序生成，因此 MiniMax → Talkie → Espoirer 的跳转随项目配置自动更新。

### MiniMax 预演台案例

入口为 `/work/MiniMax-Previs/`，首页顺序由 `src/data/projects.json` 决定。这个新案例使用共享章节，桌面、平板和手机不需要分别修改正文：

- `src/content/minimax-previs/00-overview.json`：首屏标题、角色、团队、封面及章节跳转。
- `01-opportunity.json` 至 `05-simplify.json`：拍摄控制问题、模型机会与负责人质疑、两层结构、拍摄模型、Agent 与人工分工、界面迭代。
- `06-strategy.json`：Blender MCP 追问与继续投入的四项理由（站内流程、新手入口、建模演进、可复用资产）。
- `07-onboarding.json`、`06-making.json`、`08-delivery.json`、`09-reflection.json`：上手、个人交付职责、交付事实与反思；实际顺序以布局清单为准。
- `src/design/pages/minimax-previs/index.json`：三个断点的章节顺序；章节文件中的 `caseStudy` 对应正文文件名。
- `src/pages/case-study.mjs`：共用章节渲染器。支持文字、图片、左右排版、前后对照、关系图、步骤和职责说明。
- `src/styles/design/case-study.css`：仅作用于新案例的排版。导航、Logo、页尾沿用全站组件及动画。
- `public/assets/images/minimax-previs/`：公开素材。真实桌面截图已裁掉账号与无关对话；`prototype-workspace.webp` 是早期原型，须保留原型标注。

预演台本轮按已审阅的第 4 版故事线更新，公开正文与证据边界见 [叙事维护记录](MINIMAX-STORY.md)。独立审阅文件中的 GAP 编号、讨论索引和本机路径不进入网站正文。

新增章节：创建正文 JSON 和对应 `{ "caseStudy": "文件名（不含扩展名）" }` 的布局 JSON，再加入三个断点的顺序列表。章节 `id` 是稳定的跳转锚点；删除章节时同时更新首屏 `chapters`。图片需要 `src`、`alt`、`width`、`height`，可选 `caption`。图片点击后打开完整素材。

新案例底部的下一项目根据已发布项目顺序生成；返回作品区使用 `/#works`。隐藏或重新排列项目后会自动更新。项目结果目前使用交付事实和后续验证方向，不应把测试计划写成已获得的用户指标。

### 原有 Framer 还原页面

当前五个页面使用还原后的布局，不再读取首次迁移的扁平章节内容。旧内容已移到 `examples/initial-migration-content/`。

1. 在 `src/content/design-copy.json` 搜索页面上的原句，修改对应值。同一段文字被桌面、平板和手机共享。
2. 修改图片时，打开 `src/design/pages/<页面>/<断点>/` 中对应章节文件，修改 `image.src`、`image.alt`。图片放在 `public/assets/images/`。
3. 修改布局时，先看该页面 `index.json`。章节按显示顺序排列，断点为 desktop（1440px 起）、tablet（810–1439px）、phone（809px 以下）。
4. 章节内的 `label` 来自原图层名，`class` 对应 `src/styles/design/<页面>.css`，`children` 表示嵌套布局。`text` 引用正文文件的键；`include` 引用共用组件。
5. 原图层名相同或不清楚时，可以直接搜索页面原句、正文键或图片文件名定位。`docs/design-class-map.json` 保留原样式名与可读样式名的对应关系，便于继续核对原版。

例如 Conch.AI 的概述在 `src/design/pages/conch-ai/desktop/05-project-overview.json`；手机、平板的对应章节位于各自目录。字号、宽度、间距的调整应检查三个断点。

### 图片清晰度与替换

`src/design/image-sources.json` 集中记录原图对应的本地尺寸版本，文件放在 `public/assets/responsive/`。章节中的 `image.sizes` 表示原版在该布局下的图片显示尺寸。浏览器会按显示尺寸和屏幕像素密度选择资源，隐藏布局不会提前加载大图。

替换图片建议使用新文件名，再修改 `image.src` 或作品的 `cover`。新文件没有尺寸配置时会直接使用原图，不会误用旧封面的缩略图。若覆盖同名原图，请同时更新对应尺寸文件，或删除 `image-sources.json` 中该原图的记录。`image.fit` 的 `fit` 对应等比适配，`cover` 对应铺满并裁切。

### 增删章节

添加一个章节文件，并在该页面 `index.json` 的三个断点列表中加入它；删除时从对应列表移除。章节的 `anchor` 是稳定跳转名，不随标题变化。通过 `#anchor` 或 `/work/Conch.AI/#anchor` 跳转。浏览器会将锚点绑定到当前可见的布局。

### 共用样式和动画

- `src/styles/design/work-card.css`：作品卡片尺寸、圆角、各断点布局和悬停状态。
- `src/styles/design/button.css`、`social.css`：按钮和社交图标。
- `src/styles/design.css`：基础排版、字体、滚动组件、键盘焦点、减少动态效果和共用过渡。
- `src/scripts/design.js`：连续滚动、滚动入场、菜单、锚点与轮播。
- `src/pages/design.mjs`：将布局、正文、路线组合成静态 HTML。

每个 `appear` 存储入场起止状态及时间参数；`motion` 描述 ticker 或 slideshow。首页职业标签 speed=55，图片 ticker speed=100，单位为像素/秒。轮播默认手动切换，可用箭头、圆点或拖动。减少动态效果偏好会关闭连续滚动和入场动画。

`appear.threshold` 是元素垂直方向的可见比例阈值，分母取元素高度与视口高度中较小者；省略时为 0。`appear.trigger: "works"` 表示按作品区的滚动位置触发。首页第一个已发布作品使用 0.5，其余作品使用 0；新增、隐藏或重排作品后，生成器会根据实际顺序重新分配。不要通过把正文设为永久透明来模拟入场状态。

弹簧动画同时检查剩余位移和速度，达到稳定状态后才结束，避免在第一次经过终点时丢失回弹。最终变换保留原版文字渲染效果，百分比居中的布局仍由 CSS 随窗口尺寸重新计算。

轮播的箭头、圆点和弹簧参数读取对应章节的 `motion.arrows`、`motion.dots`、`motion.transition`，可以分别调整三个断点。Ticker 的 `fadeWidth` 是左右两侧渐隐宽度之和。

## 修改作品、导航和跳转

`src/data/projects.json` 决定首页作品的顺序、标题、说明、标签、封面、路径和发布状态。新增记录会生成首页入口；设为 `published: false` 会隐藏入口与已还原页面中的相关跳转。保持 `id` 稳定，修改 `path` 后站内原始链接也会解析到新路径。

`src/data/site.json` 管理导航名称、简历、邮箱和 Instagram。在 `navigation` 增加项目可添加顶部导航和手机菜单入口。新增导航对应的页面也必须发布。

## 新增案例

1. 在 `src/data/projects.json` 添加记录：

```json
{
  "id": "new-project",
  "path": "/work/New-Project/",
  "name": "NEW PROJECT",
  "published": true,
  "summary": "一句话描述项目",
  "status": "Concept project",
  "tags": ["Product Design", "B2B", "0 to 1", "Mobile"],
  "cover": "/assets/images/new-project/cover.png",
  "accent": "#8056cf"
}
```

2. 要延续某个案例的精确版式，复制 `src/design/pages/<已有案例>/` 为 `src/design/pages/new-project/`。复制需要修改的正文键并更新引用，避免改动旧案例共享文字。页面路径由项目记录提供。
3. 要使用简洁通用模板，创建 `src/content/new-project/index.json`，其 `sections` 为章节文件名数组。可参考 `examples/initial-migration-content/conch-ai/`。第一章节需包含 `heading` 和 `blocks`，其中一项为封面 image。没有 design 布局的项目会采用这个模板。
4. 新图片放在 `public/assets/images/new-project/`。检查图片、内容和链接后构建。

首页卡片沿用原版样式。原版卡片设计为四个主要标签；若要增加标签数量，需要同时调整卡片结构和各断点尺寸。案例底部的相关作品来自该案例的章节布局，可按需增加或改选；下线的目标会自动移除。

## 新增普通页面

在 `src/data/pages.json` 添加：

```json
{
  "id": "notes",
  "path": "/notes/",
  "template": "content",
  "published": true,
  "title": "Notes — Lucy Lu",
  "description": "Thoughts on design"
}
```

创建 `src/content/notes/index.json`：

```json
{ "sections": ["01-introduction.json"] }
```

创建 `01-introduction.json`：

```json
{
  "id": "introduction",
  "heading": "Notes & experiments",
  "blocks": [{ "type": "richText", "html": "<p>正文。</p>" }]
}
```

然后在 `site.json` 的 navigation 中添加 `{ "label": "Notes", "href": "/notes/" }`。这类新页面使用 `src/styles/site.css` 的通用样式；需要原版版式时可复制设计布局。

## 隐藏、删除和发布

临时隐藏优先用 `published: false`。永久删除前先移除配置记录，再删除对应内容、布局和不再使用的图片。首页必须保持发布。改网址后，已分享的旧网址不会自动重定向；需要时另加重定向页。

发布前运行 `npm run build` 与 `npm run check`，并预览桌面、平板和手机。向 main 提交后，GitHub Actions 自动发布。不要修改构建目录 dist。

## 后续连接 lucy-lu.com

当前域名仍由 Framer 提供。需要切换时，在 GitHub Pages 添加自定义域名、按域名服务商配置 DNS，再启用 HTTPS；同时更新 `site.json` 的 url 和 GitHub Actions 的 SITE_URL 变量。参考 [GitHub 自定义域名文档](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)。
