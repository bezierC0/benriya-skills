# Benriya Skills

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

**Benriya**（便利屋）の AI 版です。日本での暮らしで困ったことがあれば、まずここで聞いてみてください。

**日本**と**中国**で暮らし・働く人のための、個人用 AI エージェント・スキル集です。
各スキルは `SKILL.md`（指示とメタデータ）と任意の `references/` からなる独立したフォルダで、[Agent Skills](https://github.com/anthropics/skills) の形式に準拠しています。Claude（Claude Code・claude.ai・Claude Desktop）でそのまま使えるほか、ChatGPT や Gemini などにも流用できます。

## スキル一覧

### 🇯🇵 日本向け（`jp-*`）

| スキル | 概要 |
| --- | --- |
| [jp-legal-assistant](skills/jp-legal-assistant) | 弁護士に相談する前の、日本法に基づく自己チェック。契約書レビュー、労働問題、不動産、内容証明、訴状への対応、本人訴訟における答弁書・準備書面のドラフトと主張整理。 |
| [jp-shihoshoshi](skills/jp-shihoshoshi) | 司法書士の業務分野：不動産・相続登記（相続登記の義務化）、遺言、相続放棄、商業登記、成年後見、供託、簡易裁判所の手続。法令原文と公開裁判例を根拠に回答。 |
| [jp-sharoshi](skills/jp-sharoshi) | 社労士の業務分野：労働時間・残業代、有給休暇、解雇、同一労働同一賃金、ハラスメント、就業規則、労災、雇用保険、健康保険・年金。法令原文と最高裁判例を根拠に回答。 |
| [jp-gyoseishoshi](skills/jp-gyoseishoshi) | 行政書士の業務分野：在留資格（ビザ）、永住、帰化、許認可、定款、内容証明。法令原文・入管庁のガイドライン・公開事例を根拠に回答。 |
| [jp-fudosan](skills/jp-fudosan) | 不動産（賃貸・売買）を仲介任せにしないための自己チェック：初期費用の分解と交渉、賃貸の特約、敷金・原状回復、住宅ローンの予算、価格の妥当性、重説・売買契約、仲介手数料。法令原文・判例・国交省ガイドラインを根拠に回答。 |
| [jp-zeimu](skills/jp-zeimu) | 個人の税金（所得税・住民税）を自分で申告するための自己チェック：確定申告の要否、年末調整の書き方、令和8年分の控除額、還付の自己チェック、医療費控除・ふるさと納税・住宅ローン控除・扶養控除、副業、開業・青色申告、インボイス・消費税、株・NISA・暗号資産、e-Tax の手順、修正。法令原文・国税庁資料・公表裁決を根拠に回答。 |
| [jp-hoken](skills/jp-hoken) | 保険（生命・医療・がん・貯蓄型/外貨建て・火災・地震・自動車）を営業任せにしないための自己チェック：公的保障から必要保障額を計算、保険証券の棚卸し、提案書のチェック、告知義務、クーリング・オフ、解約、請求・支払拒否。法令原文・判例・金融庁や業界 ADR の資料を根拠に回答。 |
| [jp-kuruma](skills/jp-kuruma) | 車（購入・維持・売却）を販売店任せにしないための自己チェック：見積もりの分解と交渉、中古車の確認、ローン・残クレ・リースの総額比較、注文のキャンセル、不具合、車検見積もり、税と登録、事故の初動、売却と契約後の減額。法令原文・判例・公的資料を根拠に回答。 |
| [jp-kaigo](skills/jp-kaigo) | 介護（介護保険・介護サービス・高齢者施設・仕事との両立）をケアマネや施設任せにしないための自己チェック：認定の申請と不服、ケアプランと限度額、負担軽減制度、施設の比較と契約・前払金の返還、事故・虐待、介護休業と給付、認知症と成年後見。法令原文・判例・厚労省や自治体の資料を根拠に回答。 |
| [jp-kosodate](skills/jp-kosodate) | 子育てと教育を保活コンサルや塾任せにしないための自己チェック：出産のお金、産休・育休と給付、マタハラ、保育園の指数と申込み戦略、保育料と無償化、児童手当、就学援助、塾の費用と契約、高校・大学の学費支援と奨学金。法令原文・判例・公的資料を根拠に回答。 |
| [jp-kazoku](skills/jp-kazoku) | 夫婦・家族の法律問題を弁護士任せにしないための自己チェック：別居中の婚姻費用、協議・調停・裁判離婚の選択、親権（2024 年改正の共同親権を含む）、養育費と強制執行、面会交流、財産分与と住宅ローン、年金分割、慰謝料、離婚協議書・公正証書、DV の保護命令。法令原文・判例・裁判所の資料を根拠に回答。 |
| [jp-souzoku](skills/jp-souzoku) | 相続と終活を葬儀社・相続コンサル任せにしないための自己チェック：亡くなった後の手続きと期限、葬儀の見積もり、遺族の給付、相続人と法定相続分、相続放棄、遺産分割協議書、遺留分、相続税がかかるかの判定、遺言、生前贈与、任意後見、死後事務委任、墓じまい。法令原文・判例・公的資料を根拠に回答。 |
| [jp-saimu](skills/jp-saimu) | 借金・滞納を広告の事務所任せにしないための自己チェック：借入一覧と返済計画、利息の上限と過払い金、取立ての規制、消滅時効、闇金、支払督促と差押え、任意整理・個人再生・自己破産の比較、費用と信用情報、税金・年金・国保の滞納、奨学金、公的支援。法令原文・判例・公的資料を根拠に回答。 |
| [jp-kakei](skills/jp-kakei) | 家計と資産形成を営業目的の「無料相談」任せにしないための自己チェック：固定費、生活防衛資金、ライフプラン表、教育費・住宅費、NISA、iDeCo、勧められた商品の確認、投資詐欺、年金の受け取り時期、退職金。個別銘柄は勧めない。法令原文・判例・公的資料を根拠に回答。 |
| [jp-keitai](skills/jp-keitai) | 携帯料金プランの比較：大手キャリア・サブブランド・格安 SIM（MVNO）を同じ条件に並べ、容量別の早見表と、本人が使える割引だけを引いた 2 年総額で選ぶ。回線品質、「実質 1 円」端末、海外利用、乗り換え、解約。料金は調査日つきの控えで、回答時に公式で確認。 |
| [jp-kounetsu](skills/jp-kounetsu) | 毎月の固定費を下げる：電気・ガス（都市ガス／LP ガス）・自宅インターネット。検針票を読み取り、単価だけでなく燃料費調整まで含めた年間総額で比較。LP ガスの平均との比較、光回線とホームルーターの 2 年総額、キャッシュバックの落とし穴、引っ越し、勧誘後の取消し。料金は調査日つきの控えで、回答時に公式で確認。 |
| [jp-iryouhi](skills/jp-iryouhi) | 公的制度を使い切って医療費の自己負担を減らす：2026 年 8 月改定の高額療養費の上限と新設の年間上限、2 年以内の請求漏れ、入院費の見積り、払わなくてよい差額ベッド代、先発医薬品・OTC 類似薬の特別の料金、医療費控除、助成、払えないときの方法。診断・治療の判断はしない。法令原文と公的資料を根拠として示す。 |
| [jp-tenshoku](skills/jp-tenshoku) | 日本での転職支援。キャリアの棚卸し、履歴書・職務経歴書の添削、求人票の評価、スカウト返信、面接対策、年収交渉、退職交渉、退職後の手続き（健康保険・年金・住民税・雇用保険）。 |
| [jp-tenshoku-it](skills/jp-tenshoku-it) | 業界別：IT・Web。SIer／自社開発／SES の見分け方、スキルシート・技術スタックの書き方、コーディングテスト・技術面接、未経験からの IT 転職。 |
| [jp-tenshoku-manufacturing](skills/jp-tenshoku-manufacturing) | 業界別：製造業（メーカー）。設計・生産技術・品質保証・生産管理などの職種、交替勤務と勤務地、資格。 |
| [jp-tenshoku-service](skills/jp-tenshoku-service) | 業界別：サービス業（小売・飲食・ホテル・接客）。店長からのキャリアパス、接客実績の数値化、異業種への転職。 |
| [jp-tenshoku-medical-care](skills/jp-tenshoku-medical-care) | 業界別：医療・介護・福祉。施設の種類、資格とキャリアパス、夜勤と手当、施設見学のポイント。 |

### 🇨🇳 中国人向け（`cn-*`）

在日中国人などの中国人ユーザー向けの中国語スキル。対応する `jp-*` スキルをもとに作成し、相互に参照しています。

| スキル | 概要 |
| --- | --- |
| [cn-gyoseishoshi](skills/cn-gyoseishoshi) | jp-gyoseishoshi の中国語版（在日中国人向け）。就労ビザ、永住、帰化と中国国籍、中国の公証書・アポスティーユ、会社設立・許認可。 |
| [cn-shihoshoshi](skills/cn-shihoshoshi) | jp-shihoshoshi の中国語版（在日中国人向け）。外国人の不動産取得と登記、国際相続（準拠法・戸籍がない場合の相続人の証明）、会社設立、少額訴訟。 |
| [cn-sharoshi](skills/cn-sharoshi) | jp-sharoshi の中国語版（在日中国人・中国人経営者向け）。残業代、解雇と在留資格、社会保険、脱退一時金、日中社会保障協定。 |
| [cn-fudosan](skills/cn-fudosan) | jp-fudosan の中国語版（在日中国人向け）。外国人の部屋探し、永住権なしでの購入とローン、投資用マンションの勧誘、帰国後の海外からの売却。 |
| [cn-zeimu](skills/cn-zeimu) | jp-zeimu の中国語版（在日中国人向け）。中国に住む親族の扶養控除、非永住者の課税範囲（中国の所得・資産）、日中租税協定、帰国時の手続き、在留期間更新・永住申請と納税。 |
| [cn-hoken](skills/cn-hoken) | jp-hoken の中国語版（在日中国人向け）。外国人の保険加入、帰国後の契約の扱い、香港の保険の勧誘、中国での病歴の告知。 |
| [cn-kuruma](skills/cn-kuruma) | jp-kuruma の中国語版（在日中国人向け）。中国の運転免許の外免切替、日中の交通ルールの違い、外国人のカーローン、帰国前の売却・抹消登録。 |
| [cn-kaigo](skills/cn-kaigo) | jp-kaigo の中国語版（在日中国人向け）。外国人の介護保険、親を日本に呼ぶ場合、中国に住む親の遠距離介護、中国語対応のサービス、低年金と生活保護。 |
| [cn-kosodate](skills/cn-kosodate) | jp-kosodate の中国語版（在日中国人向け）。日本で生まれた子の在留資格・国籍・旅券、中国での出産、祖父母の来日、児童手当の居住要件、日本の学校・中華学校・インターの選択、外国籍の奨学金資格。 |
| [cn-kazoku](skills/cn-kazoku) | jp-kazoku の中国語版（在日中国人向け）。日中の婚姻手続き、夫婦とも中国籍の場合の準拠法、日本での離婚の中国での承認、離婚後の在留資格、子の連れ去りリスク（中国本土はハーグ条約非締約国）、中国にいる相手からの養育費回収。 |
| [cn-souzoku](skills/cn-souzoku) | jp-souzoku の中国語版（在日中国人向け）。相続の準拠法（反致）、在留カードの返納、遺体・遺骨の帰国、中国にいる相続人の書類、中国の財産、外国人の相続税の課税範囲、国際的な遺言。 |
| [cn-saimu](skills/cn-saimu) | jp-saimu の中国語版（在日中国人向け）。破産・滞納が在留資格の更新・永住申請・永住取消しに与える影響、借金を残した帰国、中国の借入、地下銀行・口座売買、外国人と生活保護。 |
| [cn-kakei](skills/cn-kakei) | jp-kakei の中国語版（在日中国人向け）。出国時の NISA・iDeCo・証券口座、脱退一時金と年金の選択、日中間の正規の送金、中国の資産の申告、円と人民元の配分、老後を日本と中国のどちらで過ごすか。 |
| [cn-keitai](skills/cn-keitai) | jp-keitai の中国語版（在日中国人向け）。在留カードでの契約、端末の分割払いと在留期間、中国でのデータローミング、中国で買った端末、長期帰国中の番号維持、出国前の解約。 |
| [cn-kounetsu](skills/cn-kounetsu) | jp-kounetsu の中国語版（在日中国人向け）。日本語の検針票の読み方、来日直後の開通、電話で使う日本語、在留期限と回線契約、長期帰国と出国、220V の家電、ルームシェアの分担。 |
| [cn-iryouhi](skills/cn-iryouhi) | jp-iryouhi の中国語版（在日中国人向け）。受診の流れと日本語、一時帰国中の受診と海外療養費、保険料・医療費の未払いと在留資格、短期滞在の親の病気、中国に住む家族の扶養。 |

## ディレクトリ構成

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
    ├── jp-tenshoku/                 # 汎用（業界共通）
    │   ├── SKILL.md
    │   └── references/
    ├── jp-tenshoku-it/
    ├── jp-tenshoku-manufacturing/
    ├── jp-tenshoku-service/
    └── jp-tenshoku-medical-care/
```

命名ルール：`jp-` は日本での生活・仕事向けのスキル（日本語）、`cn-` は在日中国人などの中国人ユーザー向けの中国語スキルです。`jp-` スキルをもとにした `cn-` スキルは同じ名前を使います（例：`jp-gyoseishoshi` ↔ `cn-gyoseishoshi`）。

## インストール

### Claude Code

スキルのフォルダを個人用スキルディレクトリ（またはプロジェクトの `.claude/skills/`）にコピーします。

```bash
git clone https://github.com/bezierC0/benriya-skills.git
cp -r benriya-skills/skills/jp-tenshoku ~/.claude/skills/
```

Windows（PowerShell）の場合：

```powershell
Copy-Item -Recurse benriya-skills\skills\jp-tenshoku "$env:USERPROFILE\.claude\skills\"
```

### claude.ai / Claude Desktop

スキルのフォルダを zip 化（または同梱の `.skill` ファイルを使用）し、**Settings → Capabilities → Skills** からアップロードします。

### ChatGPT / Gemini / その他

スクリプトや外部 API に依存しないため、どの AI でも使えます。

1. `SKILL.md` の本文（先頭の `---` で囲まれた部分を除く）をカスタム指示（カスタム GPT、Projects、Gem など）に貼り付けます。
2. `references/` 内のファイルをナレッジとしてアップロードします。
3. ファイル添付ができない場合は、関係する reference を会話の最初に貼り付けてください。

## 使い方

インストール後は普段どおり話しかけるだけで、description に基づいてスキルが自動で呼び出されます。例：

- 「この業務委託契約書をレビューして」 → `jp-legal-assistant`
- 「職務経歴書を添削してほしい」「この求人、応募する価値ある？」 → `jp-tenshoku`

## 免責事項

本リポジトリのスキルの出力は、一般的な情報提供と文書作成の補助に過ぎず、法律・税務その他の専門的助言では**ありません**。法令・制度・各サイトの仕様は頻繁に変わります。必ず公式情報で確認し、個別の事案については弁護士・社会保険労務士・税理士などの専門家にご相談ください。

## コントリビュート

Issue・Pull Request を歓迎します。スキルを追加する際は：

- 対象ユーザーを `jp-` / `cn-` の接頭辞で示してください（命名ルール参照）。
- `SKILL.md` は簡潔に保ち、長い参考資料は `references/` に分けてください。
- 条文・判例・数値を捏造しないこと。不確かな点は「要確認」と明記してください。

## ライセンス

[MIT](LICENSE) © 2026 littleCatBaby
