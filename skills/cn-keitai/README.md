# cn-keitai

面向**在日中国人**的日本手机套餐比较 AI skill（中文版）。
把大手运营商（docomo・au・SoftBank・乐天）、子品牌和线上专用（ahamo・UQ・povo・Y!mobile・LINEMO）、廉价 SIM（IIJmio・mineo・日本通信・HIS・NURO・AEON 等）放在同样条件下比较。不看广告上的"折后○日元起"，而是**只扣除自己真正能用的折扣，算两年总额**，筛选出 2〜3 个候选。

日文版：[jp-keitai](../jp-keitai)。两个版本相互对应，可以同时安装。

> 价格表是 **2026 年 12 月 23 日的记录**。各公司经常调价，请在能联网的环境使用，签约前以官网确认。不含广告和推荐码。

## 能做什么

- **按流量速查**：从 1GB 到无限，大手和廉价 SIM 一起比较
- **自己的总额**：折扣前价格・能用的折扣・通话・手机款・初期费用分开计算
- **折扣核对**：家庭・光纤・信用卡折扣是否真的划算
- **廉价 SIM 的速度**和试用方法
- **签约**：在留卡、姓名写法、没有信用卡时、线上签约的 IC 芯片验证
- **手机分期**和剩余在留期限、"一日元手机"的真实负担
- **回中国时的漫游**、打中国电话、收短信验证
- **从中国带来的手机**能不能用
- **携号转网・解约・保号**、离开日本前的手续
- **不要出卖 SIM 和手机合同**

## 结构

```
cn-keitai/
├── SKILL.md            # 基本原则・问询・流程・输出格式
└── references/
    ├── plans.md        # 价格记录（附调查日和可信度）
    ├── choose.md       # 计算・折扣・质量・手机・换网・合同规则
    └── china.md        # 在留卡・分期・回国漫游・中国手机・保号・解约
```

价格变化时只需更新 `plans.md`（日文版的也一起改）。

## 使用方法

### Claude（claude.ai / Desktop）
把 `cn-keitai` 文件夹压缩成 zip，在 Settings > Capabilities（Skills）中上传。

### Claude Code
```
cp -r cn-keitai ~/.claude/skills/
```

### ChatGPT / Gemini / 其他
把 `SKILL.md` 正文（去掉开头 `---` 部分）粘贴到指令栏，`references/` 作为知识添加。

## 提问示例

- "每月 20GB，基本不打电话，大手和廉价的都算上，哪个最便宜？"
- "一年回国两次，每次 10 天，哪家在国内能直接用？"
- "刚来日本，没有信用卡，能办哪家的手机卡？"
- "签证还剩 10 个月，能分期买 iPhone 吗？"
- "从 docomo 换到 LINEMO，号码不变，怎么办？"
- "要回国半年，怎么用最少的钱保住日本号码？"

## 相关 skill
- 日文版：[jp-keitai](../jp-keitai)
- 宽带・电・燃气：[cn-kounetsu](../cn-kounetsu)
- 家庭收支：[cn-kakei](../cn-kakei)
- 分期逾期・信用信息：[cn-saimu](../cn-saimu)
- 在留资格：[cn-gyoseishoshi](../cn-gyoseishoshi)
- 合同纠纷：[jp-legal-assistant](../jp-legal-assistant)
- 先省哪一项（省钱体检）：[cn-setsuyaku](../cn-setsuyaku)
