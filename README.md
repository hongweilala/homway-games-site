# Homway Games 个人作品公开官网（SSOT）

这是一个纯静态、零外部依赖的个人独立游戏与像素开发工具展示官网，面向 Cloudflare Pages 与 GitHub Pages 一键托管，同时为搜索引擎与 AI 检索工具提供结构化接口。

## 收录范围

全站共收录 60 款个人原创作品，全部采用本地高清封面与双语简介：

- H5 小游戏：32 款（含经典 H5、竖屏互动微游与单文件离线手账；《言出法随·诗词破军》已更新至 V7.1 真机防卡死版、《天降眼药水》已更新至 V2.4 四十种落点版、《深井极速坠》已更新至 V2.1 纯无尽版、《各省陀螺大乱斗》V6）
- Wave 5–8 新品：22 款（含最新 Wave 8 新增《刀神切豆腐 3D》《魔鬼侧方停车 3D》《深夜自动贩卖机》《拆快递盲盒模拟器 3D》《极限叠叠乐：工地吊塔 3D》《极速贴标机 3D》《雨夜猫猫拉面摊》《深按大脸盆 3D》《鲸上夜航》《纸机逃票》，以及 Wave 6D/7《百吨液压机：万物爆浆 3D》《刚好接满 99.9%：强迫症倒冰茶》《如果你是一只深圳流浪猫能活几周》）
- 桌面宠物：2 款（贴边微鱼缸 PocketTank v1.3、贴边微蚁巢 DeskAntFarm v1.3，支持 25 分钟静音番茄钟跨宠烟花联动与免费试玩/专业/合集包）
- 独立游戏：1 款（喜剧派对 Comedy Party Slice 6.1 满血三图版：老街 + 夜市 + 老式大澡堂 + 2–4 人手柄同屏开黑与 6 组 Steam 卖点短片）
- 开源工具：3 款（SpriteNudge v2.0、PaletteSnap v2.0、NineSliceLab v2.0）

## 目录结构

- `index.html`：作品目录首页，支持中英切换、品类筛选、即时搜索与作品详情弹窗
- `press-kit.html`：一页式媒体与平台上架资料包，支持品牌色卡复制、三档中英文简介一键复制与双尺寸本地封面下载
- `api/v1/games.json`：全量 60 款作品结构化 JSON 数据
- `openapi.json`：OpenAPI 3.1.0 数据契约
- `.well-known/api-catalog`：RFC 9727 `application/linkset+json` 服务发现清单
- `llms.txt`：供大模型直接读取的站点与作品稳定 ID 目录
- `robots.txt`、`sitemap.xml`、`_headers`：搜索引擎索引与 Cloudflare Pages 响应头配置
- `build_site.py`、`catalog_source.py`：只读读取同级作品目录封面并重新生成全站静态文件
- `scripts/audit_site.py`：隔离防泄漏、零外域资源与数据结构自检脚本
- `scripts/qa_playwright.py`：无头浏览器实机渲染验收与四宫格预览合成脚本

## 本地重建与校验

在站点根目录运行：

```bash
python build_site.py
python scripts/audit_site.py
python scripts/qa_playwright.py
```

如需更换线上域名，只需修改 `catalog_source.py` 中的 `SITE_ORIGIN` 后重新执行 `python build_site.py`。

## Cloudflare Pages 一键部署

1. 登录 Cloudflare Pages，选择「上传静态资源（Direct Upload）」或连接只包含本目录的独立 Git 仓库。
2. 如果连接 Git 仓库，构建命令留空（本仓库已预生成全部静态文件），输出目录填 `.`。
3. 仓库根目录自带 `_headers`，部署后会自动为 `.well-known/api-catalog`、`openapi.json`、`api/v1/games.json` 与 `llms.txt` 附带正确的 `Content-Type` 与跨域允许头。

## GitHub Pages 一键部署

1. 将本目录作为独立公开仓库推送到 GitHub。
2. 在仓库 Settings 的 Pages 页面，将 Source 设为 Deploy from a branch，分支选择 `main`，目录选择 `/ (root)` 并保存。
3. 如使用自定义域名，可在根目录添加 `CNAME` 文件并更新 `SITE_ORIGIN` 后重建一次站点。

## 设计与隔离约定

- 零外域资源请求：不使用 Google Fonts、外部 CDN 脚本或第三方统计代码，中文字体直接走系统字体栈。
- 公私严格隔离：只收录个人独立原创公开作品，不含任何非公开项目信息、本机绝对路径或个人隐私联系方式。
