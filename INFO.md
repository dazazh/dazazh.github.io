# 个人主页信息填写表

请填写下面的字段。填完后可以直接告诉我 "已填好 INFO.md"，我会自动把它同步到 `index.html`。
也可以直接在 `index.html` 里搜索 `{{...}}` 占位符自行替换。

---

## 1. 基本信息

- **姓名（英文）**: {{Yuhao Zhang}}
- **姓名（中文，可选）**: {张钰浩}}
- **当前身份 / 头衔**: {{Master Student @ ScaleLab}}
  - 例：PhD Student / Research Scientist / Assistant Professor
- **所在机构**: {{Shanghai Jiao Tong University, Department of Computer Science}}
  - 例：University of Toronto, Department of Computer Science
- **导师 / 合作者（可选）**: {{Yao Mu}}
- **照片文件名**: images/{{PHOTO_FILE}}
  - 把照片放到 `images/` 目录，然后把文件名写在这里，例如 `me.jpg`

## 2. Bio（自我介绍段落）

用 1–2 段简要介绍自己：现在做什么、之前在哪里、研究方向。可写中文或英文。

{{BIO_PARAGRAPH}}

## 3. 研究兴趣

一句话概括自己感兴趣的方向（例如：computer vision, graphics, generative models）。

{{Embodied AI, especially Embodied World Model and VLA}}

## 4. 招生 / 合作说明（可选）

如果在招学生 / RA / 找合作者，可以填一句高亮说明；不需要就写 "无"。

{{无}}

## 5. 联系方式与外链

- **Email**: {{yuhao_zh@sjtu.edu.cn}}
- **CV 链接（PDF 路径或 URL）**: {{无}}
- **Google Scholar**: {{[https://scholar.google.com/citations?hl=en&user=oB5Ub0sAAAAJ](https://scholar.google.com/citations?hl=en&user=oB5Ub0sAAAAJ)}}
- **GitHub**: {{[https://github.com/dazazh](https://github.com/dazazh)}}
- **Twitter / X（可选）**: {{TWITTER_URL}}
- **LinkedIn（可选）**: {{LINKEDIN_URL}}



## 6. News（新闻动态，倒序）

按时间倒序列 3–10 条，每条一行，格式：`[日期] 事件描述`。

详细的论文及作者可以参见我的谷歌学术

- {{2026.7.24 我们的论文R3DP被ECCV2026接收为Oral}}
- {{2026.6.25 我拿到了上海创智学院的优秀营员}
- {{2026.6.20 我的两篇论文（R3DP和$\mathcal{M}^2$Tok: Multi-head Multi-codebook Discrete Action Tokenization for Vision-Language-Action Models）被ECCV2026接收}}
- {{2026.2.21 我的一篇论文（MM-ACT被CVPR2026接收）}}
- {{2026.1.26 我的一篇论文（SimpleVLA-RL被ICLR2026接收）}}



## 7. Publications（论文列表）

每篇论文按下面格式提供（可增删）：

这个直接从上面的google scholar上扒，对于共一的论文（SimpleVLA-RL，R3DP，Benchmarking...）这三篇高亮，另外R3DP显明标注Oral

### Paper 1

- **标题**: {{PAPER1_TITLE}}
- **作者**: {{PAPER1_AUTHORS}}
  - 用 `**你的名字**` 加粗自己
- **会议 / 期刊**: {{PAPER1_VENUE}}
- **年份**: {{PAPER1_YEAR}}
- **配图 / 视频文件**: images/{{PAPER1_TEASER}}
- **链接（可留空）**:
  - Project page: {{PAPER1_PROJECT}}
  - PDF: {{PAPER1_PDF}}
  - arXiv: {{PAPER1_ARXIV}}
  - Code: {{PAPER1_CODE}}
- **是否高亮 (selected)?**: {{PAPER1_HIGHLIGHT}} (yes/no)
- **奖项标签（可选，如 Best Paper）**: {{PAPER1_AWARD}}



### Paper 2

- **标题**: {{PAPER2_TITLE}}
- **作者**: {{PAPER2_AUTHORS}}
- **会议 / 期刊**: {{PAPER2_VENUE}}
- **年份**: {{PAPER2_YEAR}}
- **配图 / 视频文件**: images/{{PAPER2_TEASER}}
- Project / PDF / arXiv / Code: {{PAPER2_LINKS}}
- 高亮: {{PAPER2_HIGHLIGHT}}
- 奖项: {{PAPER2_AWARD}}

（如需更多论文，继续按 Paper 3、Paper 4… 格式追加）

## 8. Employment / Education（经历）

按时间倒序列出。格式：`[时间段] 职位, 机构`。

- {{EXP_1}}
- {{EXP_2}}
- {{EXP_3}}



## 9. Professional Service（可选）

Program committee / reviewer / area chair 等经历。没有就写 "无"。

- {{SERVICE_1}}
- {{SERVICE_2}}

