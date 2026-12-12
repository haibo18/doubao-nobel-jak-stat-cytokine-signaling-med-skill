# JAK-STAT：细胞因子的膜—核直接信号通路

- **日期（Asia/Shanghai）：** 2026-12-12 08:10
- **学科：** 生理学或医学（Physiology or Medicine）
- **状态：** Open — formal statement, NOT proved（开放命题，未证明）
- **语言：** 中文（与 `README.en.md` 逐条对齐）

> 诚实边界：此处「有望获奖」是基于公开研究热度与影响力的选题判断，**不构成获奖预测**，也不代表本仓库的原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` **不代表**已完成证明。

## 1. 研究背景

细胞因子（干扰素、白介素、促红细胞生成素、生长激素、催乳素等）结合的细胞表面受体本身没有激酶结构域。长期以来人们不清楚：这类受体发出的信号如何不经其他通路那样的多级级联，直接到达细胞核内的 DNA。

JAK-STAT（Janus 激酶—信号转导与转录激活子）通路确立了一个极简、直接的「膜—核」范式：配体结合后激活与受体相连的胞质 Janus 激酶（JAK），JAK 对静息态 STAT 转录因子进行酪氨酸磷酸化；磷酸化的 STAT 二聚化、入核、结合特定 DNA 元件并直接驱动转录。这纠正了「表面信号必须经过长接力级联才能到达基因」的先入假设。

关键发现链（均来自公开可核实来源）：

- **Andrew Wilks（澳大利亚）**于 1989—1991 年用 PCR 筛选法克隆出两种新型非受体蛋白酪氨酸激酶，它们同时具有一个可识别的激酶结构域和第二个激酶样（假激酶）结构域；他以双面罗马神 Janus 将其命名为 JAK1、JAK2。TYK2 于 1990 年前后被克隆（Firmbach-Kraft/Krolewski）；JAK3 于 1994 年克隆。
- **Velazquez、Fellous、Stark 与 Pellegrini（1992）**利用抗干扰素突变细胞系与遗传互补，鉴定出 TYK2 是 IFN-α/β 应答的必需组分，首次把 JAK 与细胞因子信号相连。
- **Müller 等（1993）**证明 IFN-α 信号需 JAK1 与 TYK2 磷酸化 STAT1、STAT2，而 IFN-γ 信号需 JAK1 与 JAK2 磷酸化 STAT1。
- **Darnell 实验室**纯化了干扰素诱导的 ISGF3 复合物（STAT1、STAT2、IRF9），并证明其组分在激活时发生酪氨酸磷酸化。
- **Darnell、Kerr 与 Stark（Science 264, 1415–1421, 1994）**将上述成果整合为 JAK-STAT 这一通用的膜—核信号范式。

## 2. 待解命题（候选）

为本课题给出的形式化开放框架（在 `Topic.lean` 中以 stub 保留）：

> *对于一个自身不含激酶结构域的细胞因子受体，配体触发受体结合的 JAK 相互靠近并反式磷酸化、静息态 STAT 被酪氨酸磷酸化后二聚化、继而入核结合特定应答元件，构成一个直接、自足的膜—核信号模块。*

本仓库不对该命题作证明；`Topic.lean` 仅以 `True` 占位并使用 `sorry`。

## 3. 预期贡献

- 提供一个关于「胞外多肽信号如何不经长中间级联直达基因」的经典、紧凑模型。
- 成为横跨干扰素、白介素、造血生长因子与激素受体的统一框架。
- 形成直接的「从实验到临床」桥梁：通路组成性激活致病，小分子 JAK 抑制剂（jakinibs）靶向该通路。

## 4. 疾病连接与转化

- **JAK2 V617F（2005）：**四个独立团队（Baxter、James、Kralovics、Levine）在经典费城染色体阴性骨髓增殖性肿瘤中报道了 JAK2 的 JH2 假激酶域第 617 位缬氨酸→苯丙氨酸的组成性激活突变；该突变见于约 90–95% 真性红细胞增多症（PV）以及约半数原发性血小板增多症（ET）与原发性骨髓纤维化（PMF），导致 JAK-STAT 持续活化。
- **JAK 抑制剂（jakinibs）：**ruxolitinib（JAK1/JAK2）是首个获批的 JAK 抑制剂，2011 年获 FDA 批准用于骨髓纤维化；tofacitinib（JAK1/JAK3）于 2012 年获 FDA 批准用于类风湿关节炎；其后 baricitinib、upadacitinib 等扩展用于银屑病、银屑病关节炎、溃疡性结肠炎与斑秃。

## 5. 局限与风险

- JAK-STAT 只是多条并行细胞因子信号通路之一；与 MAPK、PI3K/AKT、NF-κB 的串扰不可或缺，简单线性模型无法完整刻画。
- JAK 抑制剂对骨髓纤维化非根治性，不能逆转骨髓纤维化，并有感染与血栓警示；获益以症状改善为主，而非克隆清除。
- 该通路虽成范式，但 STAT 的非经典功能（线粒体呼吸、染色质组织）与负调控（SOCS、PTP）仍在争论。
- 历史贡献由 Wilks、Darnell、Stark/Kerr、Ihle 及众多实验室共同分担，单一得主归属会造成误导。

## 6. 与已覆盖课题的划界

- 区别于 **cGAS-STING**（胞质 DNA 先天免疫传感）、**Th17/IL-17**（谱系分化）、**anti-TNF**（细胞因子蛋白阻断）：JAK-STAT 是受体近端的直接信号转导模块本身。
- 避让已获奖方向：1989 src 癌基因酪氨酸激酶、2018 免疫检查点疗法、2025 Treg/外周耐受、2026 光遗传学、2023 mRNA 核苷修饰。

## 7. 关键资料 References

1. Darnell JE Jr, Kerr IM, Stark GR. **Jak-STAT pathways and transcriptional activation in response to IFNs and other extracellular signaling proteins.** *Science* 264, 1415–1421 (1994). DOI: 10.1126/science.8197455. https://www.science.org/doi/10.1126/science.8197455
2. Phillips RK 等（O'Shea 通讯）. **The JAK-STAT pathway at 30: Much learned, much more to do.** *Cell* (2022). PMC9815833. https://pmc.ncbi.nlm.nih.gov/articles/PMC9815833/
3. Stark GR, Darnell JE Jr. **The JAK-STAT Pathway at Twenty.** *Immunity* (2012)（Darnell 与 Stark/Kerr 实验室历史记述）。
4. 洛克菲勒大学. **Lasker Award Honors Rockefeller University's James Darnell**（2002 年 Albert Lasker 基础医学研究奖，表彰 JAK-STAT 通路）。https://www.rockefeller.edu/news/3966-lasker-award-honors-rockefeller-universitys-james-darnell/
5. Nature Reviews Drug Discovery. **骨髓纤维化：JAK2 V617F 与 ruxolitinib（JAK1/2 抑制剂）。** http://www.nature.com/articles/nrd3652.pdf
6. 澳大利亚 NHMRC. **Andrew Wilks 教授：发现 JAK1/JAK2 与 momelotinib 靶点。** https://www.nhmrc.gov.au/about-us/news-centre/speaking-of-science/discovering-breakthrough-fight-against-cancer-professor-andrew-wilks
7. JAK2 V617F 2005 发现团队：Baxter EJ、James C、Kralovics R、Levine RL 等（费城染色体阴性 MPN，2005）。

## 8. 仓库结构

```
.
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要（章节逐条对齐）
├── Topic.lean         # Lean 4 开放命题 stub（namespace NobelDaily，sorry）
├── lakefile.toml      # 构建配置；库名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore
└── CHANGELOG.md       # 0.1.0 初始中英双语条目
```

## 9. 许可

本仓库采用 Apache License 2.0（Apache-2.0）。
