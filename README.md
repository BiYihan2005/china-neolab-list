# 中国 NeoLab 榜单

**[在线浏览榜单](https://biyihan2005.github.io/china-neolab-list/)**　　**[打开投资图谱](https://biyihan2005.github.io/china-neolab-list/investment-map.html)**

围绕中国 NeoLab 的公开资料研究与交互式展示，覆盖 26 家 AI 初创公司。

## 中国 NeoLab 投资图谱

图谱展示 4 家大模型公司、52 个投资方和 22 家 NeoLab 之间的 153 条关系记录，其中 2 条为拟投资，用虚线标出。同一投资方与同一公司的多轮融资合并展示。

搜索公司或投资方，点击节点查看共同投资方，点击连线核对交易详情与资料出处。投资关系核对至 2026 年 12 月 4 日，具体范围与估值口径见图谱说明。

## 榜单内容

- 公司榜单、赛道筛选与详情
- 估值与技术水平矩阵
- 投资机构与资本关系
- 创始人背景与人才流向
- 六个技术赛道与 AI4AI 进展
- 纳入标准、评分方法和来源链接

## 本地查看

用浏览器打开 `index.html` 查看榜单，或打开 `investment-map.html` 查看图谱。也可以在仓库目录启动本地服务。

```bash
python3 -m http.server 8000
```

随后访问 `http://localhost:8000/` 或 `http://localhost:8000/investment-map.html`。两个页面均为独立的静态 HTML 文件，无需安装依赖或构建。

## 数据与维护

榜单与图谱分别保留各自的研究快照，覆盖范围、时间和估值口径以各页面说明为准。数据直接保存在相应的 HTML 文件中，不会自动刷新。更新文件并提交至 `main` 后，GitHub Pages 会重新发布。

根据公开资料整理，具体事实和估值请结合页面所列原始来源核对。榜单体例参考 Deedy Das 的 The Ultimate Neolab List。

## 许可

本项目原创代码采用 [MIT License](LICENSE)。引用的第三方资料、商标及其他第三方内容仍归各自权利人所有。
