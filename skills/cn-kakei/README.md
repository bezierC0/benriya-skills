# cn-kakei

面向**在日中国人**的日本家庭理财 AI skill（中文版）。
帮助在日中国人不完全依赖银行窗口和"免费理财咨询"的推销，用自己的数字计算并判断家庭收支・人生规划・NISA・iDeCo・养老资金，以及回国时的账户处理和日中汇款。以**日本法令原文**（金融商品交易法・租税特别措置法・确定拠出年金法・年金法・所得税法等）和**公开判例・金融厅・厚生劳动省・日本年金机构・国税厅的公开资料**作为依据回答。

日文版：[jp-kakei](../jp-kakei)。两个版本相互对应，可以同时安装。

> 本 skill 的输出是一般性信息，不推荐具体的产品和买卖时机，不预测涨跌。投资可能亏损本金。限额和税制经常修改，以最新公开资料确认。中国的外汇・税・社保规定以中国的银行和主管机关确认。

## 能做什么

- **家庭收支**：整理收支、减少固定费、备用金
- **人生规划表**："留在日本"和"回国"两种情况分开做
- **教育费・住房**：倒推积立额、计算还得起的金额、浮动和固定利率
- **NISA・iDeCo・企业型 DC**：额度、比较、哪些人不适合
- **检查被推荐的产品**：费用・风险
- **投资诈骗**：微信群荐股・杀猪盘・冒充公安，以及汇款后的处理
- **养老**：需要额、年金领取方式、退职金
- **离开日本时**：NISA・iDeCo・证券账户的处理
- **脱退一时金还是保留年金**
- **日中汇款**：正规渠道、税务署的问询、私下换汇的风险
- **中国的资产和日本的税**：非永住者、国外财产调书、CRS
- **日元和人民币的分配、在日本养老还是回国养老**

## 结构

```
cn-kakei/
├── SKILL.md              # 基本原则・分工・流程・输出格式
└── references/
    ├── sources.md        # 法令原文・公开判例的引用规则（中文）
    ├── household.md      # 收支・固定费・备用金・人生规划・教育费・住房
    ├── investing.md      # NISA・iDeCo・基金・需要注意的产品・税・投资诈骗
    ├── retirement.md     # 养老资金・年金领取・退职金
    └── international.md  # 开户・离开日本・脱退一时金・汇款・海外资产・汇率・养老地点
```

不依赖脚本或外部 API，任何 AI 都可以使用。

## 使用方法

### Claude（claude.ai / Desktop）
把 `cn-kakei` 文件夹压缩成 zip，在 Settings > Capabilities（Skills）中上传。

### Claude Code
```
cp -r cn-kakei ~/.claude/skills/
```

### ChatGPT / Gemini / 其他
把 `SKILL.md` 正文（去掉开头 `---` 部分）粘贴到指令栏，`references/` 作为知识添加。

## 法令原文・资料的获取（推荐组合）

- 获取条文推荐同时使用 [jp-law-skill](https://github.com/HighBridgeDragon/jp-law-skill) 或 e-Gov 法令 API 的 MCP 服务器。
- 能联网时直接参照 [e-Gov 法令検索](https://laws.e-gov.go.jp/)、[金融庁](https://www.fsa.go.jp/)、[日本年金機構](https://www.nenkin.go.jp/)、[国税庁](https://www.nta.go.jp/)。

## 提问示例

- "我是工作签证，可能 5 年后回国，该不该做 iDeCo？"
- "NISA 里的基金，回国前要怎么处理？"
- "交了 8 年厚生年金，领脱退一时金还是留着？"
- "国内房子的租金，在日本要申报吗？"
- "爸妈从国内汇钱帮我买房，要注意什么？"
- "微信群里的老师让我买股票，可信吗？"

## 相关 skill
- 日文版：[jp-kakei](../jp-kakei)
- 补助金・给付金查找：[cn-hojokin](../cn-hojokin)
- 借款・欠缴・地下钱庄：[cn-saimu](../cn-saimu)
- 税・海外收入：[cn-zeimu](../cn-zeimu)
- 年金・脱退一时金的手续：[cn-sharoshi](../cn-sharoshi)
- 手机套餐比较：[cn-keitai](../cn-keitai)
- 电・燃气・宽带比较：[cn-kounetsu](../cn-kounetsu)
- 医疗费自付：[cn-iryouhi](../cn-iryouhi)
- 保险：[cn-hoken](../cn-hoken)
- 住房：[cn-fudosan](../cn-fudosan)
- 教育费的支援：[cn-kosodate](../cn-kosodate)
- 继承・赠与：[cn-souzoku](../cn-souzoku)
- 签证・永住：[cn-gyoseishoshi](../cn-gyoseishoshi)
- 先省哪一项（省钱体检）：[cn-setsuyaku](../cn-setsuyaku)
