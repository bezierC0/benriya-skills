# cn-setsuyaku

面向**在日中国人**的"省钱体检"AI skill（中文版）。贴上每月支出，选出**最该先省的 3 项**，再转到对应的 skill。不知道从哪里开始省时，先用这个。

日文版：[jp-setsuyaku](../jp-setsuyaku)。两个版本相互对应，可以同时安装。

> 金额是 **2026 年 12 月 25 日的记录**。价格会变，申请前以官网确认。不含广告和推荐码。

## 能做什么

- **整理支出**：把明细分成各费目，去掉重复计算，换算年付
- **选出 3 项**：按第一年能省的金额、更换费用、麻烦程度、期限排序
- **先提醒重要的事**：欠缴、循环还款（リボ）、疑似诈骗
- **转到对应 skill**：手机、电・燃气・宽带、保险、房租、汽车、医疗费、退税、补助金、借款
- **直接处理**：订阅盘点和解约、定期购买、银行手续费、循环还款利息、NHK、水费、伙食
- **在日中国人特有**：汇款的真实成本、中日两边的重复支出、在留期限和长合同、明细日文对照
- **说明哪些不该省**：包括会影响签证和永住的做法

## 结构

```
cn-setsuyaku/
├── SKILL.md            # 基本原则・问询・步骤・输出格式
└── references/
    ├── checkup.md      # 填写表・和平均值比较・对应 skill 表・排序方法・计算例
    ├── small-items.md  # 订阅・定期购买・手续费・循环还款・NHK・水费・伙食
    └── china.md        # 汇款・重复支出・不能用的省钱方法・在留期限・日文对照
```

可以单独使用。把下面的"相关 skill"也装上，就能接着做具体的比较和手续。

## 使用方法

### Claude（claude.ai / Desktop）
把 `cn-setsuyaku` 文件夹压缩成 zip，在 Settings > Capabilities（Skills）中上传。

### Claude Code
```
cp -r cn-setsuyaku ~/.claude/skills/
```

### ChatGPT / Gemini / 其他
把 `SKILL.md` 正文（去掉开头 `---` 部分）粘贴到指令栏，`references/` 作为知识添加。

## 提问示例

贴明细时，请**遮住卡号・账号・客户编号・姓名・住址・在留卡号**。

- "一个人住，到手 24 万。房租 7 万，手机 7,500，电 6,000，燃气 12,500，订阅 2,980，吃饭 5 万。先省哪个？"
- "我贴信用卡明细，帮我找出不需要的支出"
- "一家四口每月 35 万，算高吗？"
- "每月给家里汇 5 万，怎么汇最省？"
- "リボ还有 30 万，每月还 1 万，利息一共多少？"
- "签证还剩一年，这些合同要不要换？"

## 相关 skill
- 日文版：[jp-setsuyaku](../jp-setsuyaku)
- 存钱・投资・人生规划：[cn-kakei](../cn-kakei)
- 手机套餐：[cn-keitai](../cn-keitai)
- 电・燃气・宽带：[cn-kounetsu](../cn-kounetsu)
- 保险：[cn-hoken](../cn-hoken)
- 租房・住房：[cn-fudosan](../cn-fudosan)
- 汽车：[cn-kuruma](../cn-kuruma)
- 医疗费：[cn-iryouhi](../cn-iryouhi)
- 退税・扶养控除：[cn-zeimu](../cn-zeimu)
- 补助金・给付金：[cn-hojokin](../cn-hojokin)
- 借款・欠缴：[cn-saimu](../cn-saimu)
- 签证・永住：[cn-gyoseishoshi](../cn-gyoseishoshi)
