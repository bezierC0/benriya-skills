# Benriya Skills

[English](README.md) | **简体中文** | [日本語](README.ja.md)

**Benriya**（便利屋）在日本指什么杂事都能帮忙的店。这里是它的 AI 版：在日本生活遇到什么事，都可以先来问一问。

面向在**日本**和**中国**生活、工作的人的个人 AI Agent Skill 合集。
每个 skill 是一个独立文件夹，包含 `SKILL.md`（指令 + 元数据）以及可选的 `references/`，遵循 [Agent Skills](https://github.com/anthropics/skills) 格式。可直接用于 Claude（Claude Code、claude.ai、Claude Desktop），也可以改用于 ChatGPT、Gemini 等其他 AI 助手。

## Skill 列表

### 🇯🇵 日本用（`jp-*`）

| Skill | 说明 |
| --- | --- |
| [jp-legal-assistant](skills/jp-legal-assistant) | 在咨询律师之前，基于日本法律进行自我检查：合同审查、劳动纠纷、不动产、内容证明（内容証明）、应诉，以及本人诉讼时答辩书・准备书面的起草与主张整理。 |
| [jp-shihoshoshi](skills/jp-shihoshoshi) | 司法书士业务：不动产・继承登记（继承登记义务化）、遗嘱、继承放弃、公司登记、成年监护、提存、简易法院程序。回答时引用法律原文和公开判例。 |
| [jp-sharoshi](skills/jp-sharoshi) | 社劳士业务：工时与加班费、带薪年假、解雇、同工同酬、职场骚扰、就业规则、工伤、雇佣保险、健康保险与年金。回答时引用法律原文和最高法院判例。 |
| [jp-gyoseishoshi](skills/jp-gyoseishoshi) | 行政书士业务：在留资格（签证）、永住、归化、营业许可、公司章程、内容证明。回答时引用法律原文、入管厅指南与公开案例。 |
| [jp-fudosan](skills/jp-fudosan) | 不动产（租房・买房・卖房）：不完全依赖中介，自己核对初期费用与交涉、租房特约、押金与原状恢复纠纷、房贷预算、价格判断、重要事项说明与合同、中介费。回答引用法律原文、判例和国交省指南。 |
| [jp-zeimu](skills/jp-zeimu) | 个人税务（所得税・住民税）自己申报：是否需要确定申告、年末调整填表、2026 年的控除额、退税自查、医疗费控除・故乡纳税・房贷减税・扶养控除、副业、个人事业和青色申告、インボイス和消费税、股票・NISA・虚拟货币、e-Tax 操作、错误的更正。回答引用法律原文、国税厅资料和公表裁决。 |
| [jp-hoken](skills/jp-hoken) | 保险（寿险・医疗・癌症・储蓄型/外币・火灾・地震・车险）：不完全依赖营业员，先看公的保障再算需要额，整理保单、检查提案书、告知义务、冷静期、退保、理赔与拒赔。回答引用法律原文、判例和金融厅・行业 ADR 资料。 |
| [jp-kuruma](skills/jp-kuruma) | 汽车（买车・养车・卖车）：不完全依赖经销商，拆解报价并砍价、二手车检查、车贷/残价贷款/租车的总成本比较、订单取消、交车后故障、车检报价、汽车税与登记、事故初期处理、卖车与签约后压价。回答引用法律原文、判例和官方资料。 |
| [jp-kaigo](skills/jp-kaigo) | 介护（介护保险・介护服务・养老设施・工作与介护兼顾）：不完全依赖介护经理和设施，申请认定与不服、护理计划和限度额检查、减轻负担的制度、养老设施比较与合同・入住费退还、事故与虐待、介护休业与给付、认知症与成年监护。回答引用法律原文、判例和厚生劳动省・自治体资料。 |
| [jp-kosodate](skills/jp-kosodate) | 育儿和教育：不完全依赖保育园咨询和补习班，生育的钱、产假和育休及给付、孕期歧视、入园指数和策略、保育费和无偿化、儿童补贴、就学援助、补习班费用和合同、高中和大学学费支援与奖学金。回答引用法律原文、判例和官方资料。 |
| [jp-kazoku](skills/jp-kazoku) | 婚姻家庭：不委托律师也能整理分居期间的生活费、协议・调停・诉讼离婚的选择、亲权（含 2024 年共同亲权修改）、抚养费和强制执行、探视、财产分割和有房贷的房子、年金分割、精神损害赔偿、离婚协议书和公证书、家暴保护令。回答引用法律原文、判例和法院资料。 |
| [jp-souzoku](skills/jp-souzoku) | 继承和终活：不完全依赖殡葬公司和继承咨询，去世后的手续和期限、葬礼报价、遗属的给付、继承人和法定份额、放弃继承债务、遗产分割协议书、特留份、是否要交继承税、遗嘱、生前赠与、任意后见、死后事务委任、撤墓。回答引用法律原文、判例和官方资料。 |
| [jp-saimu](skills/jp-saimu) | 借款和欠缴：在被债务整理广告吸引之前，整理借款和还款计划、利息上限和多付利息、催收规制、消灭时效、高利贷、支付督促和扣押、任意整理・个人再生・个人破产的比较、费用和征信、税金・年金・国保的欠缴、奖学金、公共支援。回答引用法律原文、判例和官方资料。 |
| [jp-kakei](skills/jp-kakei) | 家庭收支和理财：不依赖以推销为目的的"免费咨询"，减少固定费、备用金、人生规划表、教育费和住房、NISA、iDeCo、检查被推荐的产品、投资诈骗、年金领取时间、退职金。不推荐个股。回答引用法律原文、判例和官方资料。 |
| [jp-keitai](skills/jp-keitai) | 日本手机套餐比较：大手运营商・子品牌・廉价 SIM（MVNO）放在同样条件下，按流量速查，只扣除自己真正能用的折扣算两年总额，网络质量、"一日元手机"、漫游、携号转网和解约。价格附调查日期，使用时以官网重新确认。 |
| [jp-kounetsu](skills/jp-kounetsu) | 降低每月固定支出：电费・燃气费（城市燃气和 LP 燃气）・家庭宽带。读懂账单，不只看单价，连燃料费调整一起按全年总额比较；LP 燃气与平均价对比；光纤和家用路由器的两年总额、返现陷阱、搬家、上门推销后的取消。价格附调查日期，使用时以官网重新确认。 |
| [jp-iryouhi](skills/jp-iryouhi) | 用足公共制度减少医疗费：2026 年 8 月调整后的高额疗养费月上限和新设的年上限、2 年内补申请、住院费估算、不用付的差额床位费、原研药和 OTC 类似药的加收、医疗费控除、各种补助、付不起时的办法。不做诊断和治疗判断。附法令原文和官方资料依据。 |
| [jp-hojokin](skills/jp-hojokin) | 在期限前找到不申请就拿不到的钱：儿童津贴、单亲和残障津贴、生产和育儿休业给付、学费支援、房租补助、职业训练和课程补助、节能装修、结婚补助、2027 年度开始的就业者负担减轻支援金。说明怎么查自己的市区町村、购买前申请、要不要交税、不批准时怎么办、给付金诈骗。面向个人和家庭，不包括企业。 |
| [jp-setsuyaku](skills/jp-setsuyaku) | **想省钱先用这个。** 贴上每月支出，按第一年能省的金额（扣掉更换费用）、麻烦程度和期限，选出最该先省的 3 项，再转到对应的 skill。没有专门 skill 的订阅、定期购买、银行手续费、循环还款利息、NHK、水费、伙食由它直接处理，也说明哪些不该省。 |
| [jp-tenshoku](skills/jp-tenshoku) | 日本转职（転職）助手：职业经历盘点、履历书 / 职务经历书修改、招聘信息评估、スカウト回复、面试准备、年薪谈判、离职交涉及离职后手续（健康保险・年金・住民税・雇用保险）。 |
| [jp-tenshoku-it](skills/jp-tenshoku-it) | 行业补充：IT・Web。SIer／自社开发／SES 的区别、技能表和技术栈简历、编程测试与技术面试、从其他行业转入 IT。 |
| [jp-tenshoku-manufacturing](skills/jp-tenshoku-manufacturing) | 行业补充：制造业（メーカー）。设计、生产技术、品质、生产管理等岗位，倒班与工厂地点，相关资格。 |
| [jp-tenshoku-service](skills/jp-tenshoku-service) | 行业补充：服务业（零售・餐饮・酒店・接客）。店长职业路径、服务业成果的数字化、转往其他行业。 |
| [jp-tenshoku-medical-care](skills/jp-tenshoku-medical-care) | 行业补充：医疗・介护・福祉。设施类型、资格路线、夜班与补贴、设施参观要点。 |

### 🇨🇳 面向中国人（`cn-*`）

面向中国人（包括在日中国人）的中文 skill。以对应的 `jp-*` skill 为基础，两者相互引用。

| Skill | 说明 |
| --- | --- |
| [cn-gyoseishoshi](skills/cn-gyoseishoshi) | jp-gyoseishoshi 的中文版，面向在日中国人：工作签证、永住、归化与中国国籍、中国公证书与海牙认证、开公司与营业许可。 |
| [cn-shihoshoshi](skills/cn-shihoshoshi) | jp-shihoshoshi 的中文版，面向在日中国人：外国人买房登记、跨国继承（适用哪国法律、没有户籍时如何证明继承人）、在日本开公司、少额诉讼。 |
| [cn-sharoshi](skills/cn-sharoshi) | jp-sharoshi 的中文版，面向在日中国人和中国人雇主：加班费、解雇与签证、社保、年金脱退一时金、中日社会保障协定。 |
| [cn-fudosan](skills/cn-fudosan) | jp-fudosan 的中文版，面向在日中国人：外国人租房、没有永住时买房和房贷、投资公寓推销陷阱、回国后在海外卖日本的房子。 |
| [cn-zeimu](skills/cn-zeimu) | jp-zeimu 的中文版，面向在日中国人：扶养在中国的亲属、非永住者对中国收入和资产的课税、日中租税协定、回国时的手续、签证更新和永住申请需要的纳税记录。 |
| [cn-hoken](skills/cn-hoken) | jp-hoken 的中文版，面向在日中国人：外国人投保、回国后保单怎么办、香港保险的推销、在中国的病史告知。 |
| [cn-kuruma](skills/cn-kuruma) | jp-kuruma 的中文版，面向在日中国人：中国驾照换日本驾照（外免切替）、中日交通规则区别、外国人车贷、回国前卖车和注销。 |
| [cn-kaigo](skills/cn-kaigo) | jp-kaigo 的中文版，面向在日中国人：外国人的介护保险、接父母来日本、在中国的父母的远程介护、中文服务、低年金和生活保护。 |
| [cn-kosodate](skills/cn-kosodate) | jp-kosodate 的中文版，面向在日中国人：在日本出生孩子的在留资格・国籍・护照、回中国生孩子、父母来日帮忙、儿童补贴的居住要件、日本学校・中华学校・国际学校的选择、外国籍的奖学金资格。 |
| [cn-kazoku](skills/cn-kazoku) | jp-kazoku 的中文版，面向在日中国人：中日结婚登记、夫妻都是中国人时的准据法、日本离婚在中国的承认、离婚后的签证、把孩子带回中国的风险（中国大陆非海牙公约缔约国）、对方在中国时的抚养费追讨。 |
| [cn-souzoku](skills/cn-souzoku) | jp-souzoku 的中文版，面向在日中国人：适用哪国继承法（反致）、在留卡返还、遗体・遗骨运回中国、在中国的继承人需要的文件、中国的财产、外国人的继承税范围、跨国遗嘱。 |
| [cn-saimu](skills/cn-saimu) | jp-saimu 的中文版，面向在日中国人：破产和欠税对签证更新・永住申请・永住取消的影响、带着借款回国、中国的网贷、地下钱庄和出卖账户、外国人的生活保护。 |
| [cn-kakei](skills/cn-kakei) | jp-kakei 的中文版，面向在日中国人：离开日本时 NISA・iDeCo・证券账户的处理、脱退一时金还是保留年金、日中之间的正规汇款、中国资产的申报、日元和人民币的分配、在日本还是回国养老。 |
| [cn-keitai](skills/cn-keitai) | jp-keitai 的中文版，面向在日中国人：用在留卡签约、手机分期和剩余在留期限、回中国时的流量漫游、从中国带来的手机、长期回国的保号、离开日本前的解约。 |
| [cn-kounetsu](skills/cn-kounetsu) | jp-kounetsu 的中文版，面向在日中国人：看懂日文账单、刚来日本的开通顺序、打电话用的日语、在留期限和宽带合同、长期回国和离开日本、中国 220V 电器、合租分摊。 |
| [cn-iryouhi](skills/cn-iryouhi) | jp-iryouhi 的中文版，面向在日中国人：看病流程和日语用语、回国期间看病的海外疗养费、欠保险费和医疗费对在留资格的影响、父母短期来日生病、国内家属能否做被扶养人。 |
| [cn-hojokin](skills/cn-hojokin) | jp-hojokin 的中文版，面向在日中国人：哪些在留资格能申请、对签证更新和永住的影响、孩子在中国时的处理、高中和大学支援新增的在留资格条件、窗口日语。 |
| [cn-setsuyaku](skills/cn-setsuyaku) | jp-setsuyaku 的中文版，面向在日中国人：给家里汇款的真实成本、中日两边的重复支出、在留期限和长合同、会影响签证和永住的"省钱"做法、明细日文对照。 |

## 目录结构

```
benriya-skills/
├── README.md            # English
├── README.zh-CN.md      # 简体中文
├── README.ja.md         # 日本語
├── LICENSE
└── skills/
    ├── jp-legal-assistant/
    │   ├── SKILL.md
    │   └── references/
    ├── jp-shihoshoshi/
    ├── jp-sharoshi/
    ├── jp-gyoseishoshi/
    ├── jp-fudosan/
    ├── jp-zeimu/
    ├── jp-hoken/
    ├── jp-kuruma/
    ├── jp-kaigo/
    ├── jp-kosodate/
    ├── jp-kazoku/
    ├── jp-souzoku/
    ├── jp-saimu/
    ├── jp-kakei/
    ├── jp-keitai/
    ├── jp-kounetsu/
    ├── jp-iryouhi/
    ├── jp-hojokin/
    ├── jp-setsuyaku/
    ├── cn-gyoseishoshi/
    ├── cn-shihoshoshi/
    ├── cn-sharoshi/
    ├── cn-fudosan/
    ├── cn-zeimu/
    ├── cn-hoken/
    ├── cn-kuruma/
    ├── cn-kaigo/
    ├── cn-kosodate/
    ├── cn-kazoku/
    ├── cn-souzoku/
    ├── cn-saimu/
    ├── cn-kakei/
    ├── cn-keitai/
    ├── cn-kounetsu/
    ├── cn-iryouhi/
    ├── cn-hojokin/
    ├── cn-setsuyaku/
    ├── jp-tenshoku/                 # 通用（不分行业）
    │   ├── SKILL.md
    │   └── references/
    ├── jp-tenshoku-it/
    ├── jp-tenshoku-manufacturing/
    ├── jp-tenshoku-service/
    └── jp-tenshoku-medical-care/
```

命名规则：`jp-` = 在日本生活、工作用的 skill（日文）；`cn-` = 面向中国人（包括在日中国人）的中文 skill。基于 `jp-` skill 制作的 `cn-` skill 使用相同的后缀（例：`jp-gyoseishoshi` ↔ `cn-gyoseishoshi`）。

## 安装

### Claude Code

把 skill 文件夹复制到个人 skills 目录（或项目的 `.claude/skills/`）：

```bash
git clone https://github.com/bezierC0/benriya-skills.git
cp -r benriya-skills/skills/jp-tenshoku ~/.claude/skills/
```

Windows（PowerShell）：

```powershell
Copy-Item -Recurse benriya-skills\skills\jp-tenshoku "$env:USERPROFILE\.claude\skills\"
```

### claude.ai / Claude Desktop

将 skill 文件夹打包成 zip（或使用已提供的 `.skill` 文件），在 **Settings → Capabilities → Skills** 中上传。

### ChatGPT / Gemini / 其他

这些 skill 不含脚本、不依赖外部 API，因此在任何 AI 上都能用：

1. 将 `SKILL.md` 正文（去掉开头 `---` 包围的部分）粘贴到自定义指令中（Custom GPT、Project、Gem 等）。
2. 将 `references/` 下的文件作为知识库上传。
3. 如果不支持上传文件，在对话开头粘贴相关的 reference 文件。

## 使用方法

安装后直接自然对话即可，skill 会根据 description 自动触发。例如：

- 「帮我看看这份日本的业务委托合同有没有风险」 → `jp-legal-assistant`
- 「帮我改一下职务经历书」 / 「这个求人值得投吗」 → `jp-tenshoku`

## 免责声明

本仓库 skill 的输出仅为一般性信息与文书起草辅助，**不构成**法律、税务或其他专业意见。法律、制度和各网站功能经常变化，请务必以官方信息为准，并就具体情况咨询律师、社会保险劳务士、税理士等专业人士。

## 贡献

欢迎提交 Issue 和 Pull Request。新增 skill 时：

- 用 `jp-` / `cn-` 前缀标明目标用户（见上面的命名规则）。
- `SKILL.md` 保持精简，较长的参考资料放到 `references/`。
- 不要编造法条、判例或数字，不确定之处标注"待确认"。

## 许可证

[MIT](LICENSE) © 2026 littleCatBaby
