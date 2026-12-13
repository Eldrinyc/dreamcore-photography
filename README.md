# 摄影师个人简历与作品集

这是一个可直接部署的静态个人简历网站，包含：

- 梦核 / 超现实摄影作品集版式
- 商业宣传片、产品、工厂、车辆、人像与航拍方向的能力描述
- 设备、后期工具、项目流程与经历模块
- 可直接修改文字的内容工作台
- 作品图片上传、压缩与浏览器本地保存
- 为每个作品填写百度网盘分享链接与提取码
- 四组作品位，其中包含独立的人像摄影分类
- 自动保存、强调色切换、颗粒强度调整
- 复制邮箱、作品放大预览、打印 / PDF 版式
- 一键导出移除工作台的独立发布版 HTML

## 文件位置

```text
E:\Codex\2026-12-13\ban\outputs
```

主要文件：

```text
index.html
README.md
assets/
  work-01.png
  work-02.png
  work-03.png
  work-04.png
```

`assets` 中是原创生成的梦核占位视觉，只用于展示版式，正式发布前请替换为你的真实作品。

## 如何修改

### 方式一：使用页面工作台

1. 通过本地网址打开 `index.html`。
2. 点击页面右下角的“工作台”。
3. 在“资料”中填写姓名、英文名、所在地、邮箱、电话、微信、网站等。
4. 在“作品”中上传四张代表作，并填写标题、类型、年份与项目说明。
5. 将百度网盘分享链接粘贴到对应作品的“百度网盘链接”字段，再把提取码单独填入下一行。链接中自带 `pwd` 参数时会自动拆分并填入提取码。
6. 页面上的百度网盘入口会自动携带提取码参数，方便打开后直接预填；点击时也会尝试复制提取码作为备用。
7. 标题、简介、能力描述等文字也可以进入编辑模式后直接在页面上点击修改。
8. 修改会自动保存在当前浏览器。
9. 完成内容后进入“发布”，点击“下载发布版 HTML”。

工作台里的编辑保存在浏览器本地，不会自动改写磁盘上的源文件。要交付或部署时，请先导出发布版。

### 方式二：直接编辑 HTML

用 VS Code 等编辑器打开 `index.html`，搜索对应中文或 `data-key` 字段进行修改。示例：

```text
identity.name
identity.email
work.0.title
work.0.desc
```

## 本地预览

直接双击 `index.html` 可以查看页面。为了完整测试图片保存和导出，建议用本地服务器：

```powershell
cd E:\Codex\2026-12-13\ban\outputs
python -m http.server 4174
```

然后打开：

```text
http://127.0.0.1:4174/
```

当前已经运行的本地预览地址：

```text
http://127.0.0.1:4174/
```

## 部署

### Cloudflare Pages

1. 登录 Cloudflare，进入 `Workers & Pages`。
2. 选择 `Pages` → `Upload assets`。
3. 上传整个 `outputs` 文件夹。
4. 等待部署完成，使用生成的 `*.pages.dev` 地址访问。
5. 可以在 `Custom domain` 中绑定自己的域名。

### GitHub Pages

1. 在 GitHub 创建公开仓库，例如 `photography-portfolio`。
2. 上传 `index.html`、`assets` 文件夹和 `README.md`。
3. 打开仓库 `Settings` → `Pages`。
4. 选择 `Deploy from a branch`。
5. 分支选择 `main`，目录选择 `/ (root)`，保存。
6. 地址为 `https://你的用户名.github.io/photography-portfolio/`。

### Netlify Drop

1. 打开 <https://app.netlify.com/drop>。
2. 将整个 `outputs` 文件夹拖入网页。
3. 等待生成公开网址。

## 上线前检查

- 将示例姓名、邮箱、电话、微信和社交链接替换为真实信息。
- 替换全部作品占位图。
- 优先补充商业人像、品牌人物或概念人像作品。
- 补齐实际公司、项目、时间和学校信息。
- 确认客户项目已获得公开授权，涉密工厂与商业项目需要做脱敏处理。
- 检查手机端作品图片、文字和工作台。
- 点击“打印简历”，在打印窗口中选择“另存为 PDF”。
- 不要在公开网站中填写身份证号、家庭住址等敏感信息。

## 设计参考

本设计参考了以下公开作品集的构图和浏览方式，但没有复制其图片、品牌或页面代码：

- Brooke Shaden：<https://brookeshaden.com/>
- Polina Washington：<https://www.polinawashington.com/>
- Kylli Sparre：<https://kyllisparre.com/>
- Recent design inspiration：<https://recent.design/>

采用的方向：

- 大幅全屏摄影首屏
- 杂志式留白与细线分隔
- 不对称作品网格
- 暗色影像与暖色联系区形成节奏
- 少量高亮色用于状态、交互和视觉定位
