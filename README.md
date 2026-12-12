# Fangzhi Zhong — Academic Homepage

采用学术刊物式排版的个人主页，可直接发布到 GitHub Pages。纯 HTML + CSS，无需安装依赖或构建。

## 发布

1. 在 `fangzhi-zhong` 账号下新建公开仓库 `fangzhi-zhong.github.io`。
2. 上传本文件夹内的文件，保留目录结构。`index.html` 必须位于仓库根目录，而不是再套一层文件夹。
3. 仓库 **Settings → Pages → Build and deployment** 中选择 **Deploy from a branch**。
4. 选择 **main**、**/(root)**，点击 **Save**。
5. 在 Actions 中等待 Pages 部署成功，访问 https://fangzhi-zhong.github.io/ 。

GitHub 官方指南：https://docs.github.com/en/pages/quickstart

## 修改内容

- `index.html`：姓名、邮箱、个人简介、研究方向、论文、教育经历和两项荣誉。
- `assets/academic.css`：颜色、布局和手机适配。
- `assets/fonts/`：自托管 Crimson Pro 与 Ubuntu Mono 字体，包含原始许可证，网页无需访问外部字体服务。
- `assets/portrait.jpg`：用户提供的头像原图；直接替换同名文件即可更新。
- 教育经历和 About Me 按用户提供的简历整理。博士入学年份及专业未在简历中明确，因此只写 Present，不补造时间或专业；团队写作 Guoqi Li’s research group。
- 按用户要求不展示科研项目和实习经历，不提供完整简历下载。
- 页面没有单独的项目栏；论文的 Code 按钮指向该论文作者公开的官方代码仓库。
- 论文栏包含三篇进行中的稿件与一篇已发表 AAAI 论文。新稿件按用户提供的状态标记：FocusVTC 和 HyLin 为 Submitted to ICLR 2027；SpikingBrain2.0 为拟投 National Science Review，未标记为已投稿或已接收。
- 新稿件未提供公开论文、PDF 或代码链接，因此暂不显示对应按钮；作者列表按截图保留 et al.，不补造完整名单。FocusVTC 标记第一作者，HyLin 标记共同第一作者并保留第二位作者顺序。

## 内容来源

- 2026-12-12 新增的 FocusVTC、HyLin、SpikingBrain2.0：标题、作者顺序、贡献、投稿状态及指标均来自用户提供的论文成果截图。SpikingBrain2.0 的 DocVQA 指标属于视觉语言模型；4M 上下文下的首 token 加速指标属于语言模型，页面予以区分。
- 姓名及 GitHub：https://github.com/fangzhi-zhong
- 邮箱：用户提供的 zhongfangzhi2026@ia.ac.cn。
- 研究方向：用户提供的“多模态大模型”。
- 个人背景、教育经历、Agentic VLM 方向与 2023 ACM-ICPC 亚洲区域赛银奖：用户提供的个人简历。
- 2026 CCF 荣誉：用户提供，并核对官方《2026年度“CCF大学生启航计划”入选名单公示》，第 30 项为“钟芳梽，北京航空航天大学”。网页奖项链接直达该公告：https://www.ccf.org.cn/Awards/Awards/2026-07-31/919353.shtml 。英文名称 CCF Elite Collegiate Award 沿用 CCF 项目介绍 https://www.ccf.org.cn/Awardsnew/jlml/bz/yxdxsj/ 中的名称。
- 头像：用户提供的证件照，保持原图内容。
- 论文与作者顺序：https://ojs.aaai.org/index.php/AAAI/article/view/41238
- DOI：https://doi.org/10.1609/aaai.v40i45.41238
- 论文代码：https://github.com/JoFrc/ScenGE
- 论文方法图：作者项目页 https://scenge.github.io/static/images/framework.png （论文 Figure 2），保留原图内容。
- `AAAI 2026 / AISI / CCF-A`：按用户指定呈现；AAAI 官方论文页核实了年份与 AISI track，CCF-A 标记由用户提供。

## 设计参考

初始参考为用户指定的 [Xuerui Qiu 主页](https://bollossom.github.io/sherry.qiu/) 和 [Minimal Light](https://github.com/yaoyao-liu/minimal-light)。本版采用独立的学术刊物式排版：个人照片与衬线姓名、墨绿斜体姓氏、并排个人简介、宽幅论文图与文献，以及教育和荣誉栏。手机端改为单栏。HTML/CSS 重新编写，没有复制参考页面中的他人肖像或个人内容。
