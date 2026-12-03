# 个人学术主页与简历（charleschenggithub.github.io）

单一数据源，同时生成中英文学术主页、公开版中英文简历与 `../cv_private/out/` 下的私密/定制投递版简历。

```text
data/profile.yaml        个人信息（公开）：教育、研究方向、简介、项目、开源软件、可承担课程
data/publications.yaml   论文与著作（公开，严禁写入论文 12）
templates/               网页与简历模板（site.html / cv_en.html / cv_zh.html）
assets/                  样式表与 4:5 肖像照 photo.jpg
build.py                 统一构建脚本（同时读取 ../cv_private/private.yaml 全部 cv_versions）
docs/                    GitHub Pages 发布目录（main 分支 /docs，每次构建覆盖，勿手改）
../cv_private/           私密信息与投递版简历，位于 Git 仓库之外，绝不会被推送
```

## 日常更新与构建

1. **改数据**：
   - 论文状态变化：改 `data/publications.yaml` 对应条目的 `group` / `stage` / `venue`（出版后补 `year`/`volume`/`pages`/`doi`；网页与简历仅显示“期刊, 年份”）。
   - 个人信息或简介变化：改 `data/profile.yaml`。
   - 手机号、出生年月、各岗位定制版本（`cv_versions`：`benke`/`gaozhi`/`jiaoyisuo` 及交易所版专属 `work`/`extra_pubs` 覆写）：改 `../cv_private/private.yaml`。
2. **统一构建**（在本目录运行）：
   ```bash
   ~/.venvs/research-tools/bin/python build.py
   ```
   - `build.py` 会通过 `render_cv_version()` 完整应用 `private.yaml` 中每个定制版本的 `order`、`summary_zh`、`teaching_zh`、`work` 与 `extra_pubs`（如交易所版的论文 12），**不会**覆盖破坏定制简历；同时确保公开 `docs/` 与通用学术简历严格隔离、绝不包含任何私密信息或论文 12。
   - 如只需重编某一个定制版并同步复制到投递目录，可调用 `../cv_private/build_one.py`（复用同一渲染函数）：
     ```bash
     ~/.venvs/research-tools/bin/python ../cv_private/build_one.py "$PWD" jiaoyisuo <目标PDF路径>
     ```
3. **检查与发布**：
   - 确认终端输出 `No [待填]/[待确认] markers left.`，且 `docs/` 无私密信息与论文 12。
   - 提交推送：`git add data templates assets README.md docs && git commit -m "<简述>" && git push`（线上地址：https://charleschenggithub.github.io）。

## 产出清单

| 文件 | 用途 | 照片 | 论文 12 |
|---|---|---|---|
| `docs/index.html`、`docs/zh/index.html` | 英文、中文主页 | 有 | 不含 |
| `docs/cv/Chao_Cheng_CV.pdf` | 英文公开版简历 | 无 | 不含 |
| `docs/cv/Chao_Cheng_CV_zh.pdf` | 中文公开版简历（不含电话与基本信息栏） | 有 | 不含 |
| `../cv_private/out/Chao_Cheng_CV_full.pdf` | 英文投递版简历（含电话） | 无 | 不含 |
| `../cv_private/out/程超_简历_应聘版.pdf` | 中文通用应聘版 | 有 | 不含 |
| `../cv_private/out/程超_简历_应用型本科版.pdf` | 中文应用型本科定制版 | 有 | 不含 |
| `../cv_private/out/程超_简历_高职版.pdf` | 中文高职定制版 | 有 | 不含 |
| `../cv_private/out/程超_简历_交易所版.pdf` | 中文交易所定制版（含 `extra_pubs` 与定制工作经历） | 有 | **含** |

## 本地预览与技术说明

- 本地预览：`python3 -m http.server 8765 --directory docs` → 打开 http://localhost:8765 。
- 仅使用系统字体，零境外 CDN 依赖；中文简历采用黑体避免 Chrome PDF 映射康熙部首乱码。
- 更换肖像照只需覆盖 `assets/photo.jpg`（480×600，4:5）并重跑 `build.py`。
- `show: false` 条目不展示，改为 `true` 即上线。
