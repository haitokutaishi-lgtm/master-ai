# AUD基準対応表（趣旨ベース）

MODE C（監査）で使う資料。
- 配点・Content Group：AICPA公式ブループリント2026年版に基づく。
- 「趣旨ベースの解説補助」の基準番号とWhy：公式本文と未照合の補助資料。番号を断定しない。

## 前提：ブループリントの本当の構造

FARが「US GAAP＝FASB ASC」という単一データベースに集約されているのに対し、
AUDの公式ブループリントは **AU-Cのようなコード番号ではなく
「Content Area（大区分）→ Content Group（A, B, C…）→ Topic（1, 2, 3…）」**
という独自の分類で構成されている。出題は「AU-C 240を問う」という形ではなく
「Area II-E：不正または誤謬による重要な虚偽表示リスクの評価と対応」という
Group/Topic単位で作られる。

参照する基準体系そのものは以下（公式Referencesセクションより逐語訳）：

- AICPA Statements on Auditing Standards and Related Auditing Interpretations（＝AU-Cの元になるSAS）
- PCAOB Auditing Standards（SEC承認済み）, Auditing Interpretations, Ethics and Independence Rules
- U.S. GAO Government Auditing Standards（通称Yellow Book）
- Single Audit Act, as amended
- OMB Audit Requirements for Federal Awards（2 CFR 200, Uniform Guidance）
- AICPA Statements on Quality Management Standards（SQMS）
- AICPA Statements on Standards for Accounting and Review Services（SSARS）
- AICPA Statements on Standards for Attestation Engagements（SSAE）
- AICPA Audit and Accounting Guides
- AICPA Code of Professional Conduct
- Sarbanes-Oxley Act of 2002（Title III, IV）
- U.S. DOL Interpretive bulletins（ERISA監査人の独立性）
- U.S. SEC Independence Rules
- COSO Internal Control – Integrated Framework
- Current textbooks on auditing, attestation, economics, ethics/independence

---

## Content Allocation（公式配点、2026年版）

| Content Area | 配点 |
|---|---|
| I. Ethics, Professional Responsibilities and General Principles | 15–25% |
| II. Assessing Risk and Developing a Planned Response | **25–35%** |
| III. Performing Further Procedures and Obtaining Evidence | 30–40% |
| IV. Forming Conclusions and Reporting | 10–20% |

Skill配点（Bloomのタキソノミー準拠）：Evaluation 5–15% / Analysis 15–25% / Application 30–40% / Remembering and Understanding 30–40%。
Remembering & UnderstandingはArea I・IVに集中、Analysis & EvaluationはArea II・IIIに集中——
つまりArea II・IIIは「知識の暗記」より「評価したリスクにどう対応するか」の判断力が問われる。

---

## Area I：Ethics, Professional Responsibilities and General Principles（15–25%）

公式Content Group（A〜G）：

| Group | 内容 |
|---|---|
| A | Ethics, independence and professional responsibilities（AICPA/SEC/PCAOB/GAO/DOLの倫理・独立性要件） |
| B | Professional skepticism and professional judgment |
| C | Nature and scope（監査業務・その他の証明業務の性質と範囲） |
| D | Terms of engagement（契約条件・前提条件） |
| E | Requirements for engagement documentation |
| F | Communication with management and those charged with governance（内部統制不備の伝達を含む） |
| G | Audit and assurance quality（事務所レベルの品質管理） |

### 趣旨ベースの解説補助（未検証・要照合）

| 想定基準 | 論点名 | Why（存在理由） | ひっかけやすいポイント |
|---|---|---|---|
| AU-C 200 | 独立監査人の全体目的 | 監査全体の共通言語（合理的保証＝絶対的保証ではない、職業的懐疑心）を定義する土台 | 「絶対的保証」「100%の発見」を示唆する選択肢は誤り |
| AU-C 210 | 監査業務の契約条件 | 開始前に経営者責任と監査人責任を切り分ける（Group D対応） | 責任の主語の取り違え |
| AICPA Code of Professional Conduct（独立性） | 独立性 | 監査意見の価値＝利害関係のない第三者の判断という前提（Group A対応） | covered memberの範囲、issuerでの厳格化 |
| SQMS No.1/2 | 品質管理 | 個々の判断のばらつきを事務所レベルで抑える（Group G対応） | 「エンゲージメントごとの判断に任せればよい」は誤り |

---

## Area II：Assessing Risk and Developing a Planned Response（25–35%）

公式Content Group（A〜G）：

| Group | 内容 |
|---|---|
| A | Planning an engagement（overall engagement strategy／engagement plan） |
| B | Understanding an entity and its environment（external factors／internal factors） |
| C | Understanding an entity's control environment and business processes, including IT systems（COSO、entity-level controls、IT general controls） |
| D | Materiality（performance materiality／tolerable misstatement含む） |
| E | Assessing and responding to risks of material misstatement, whether due to fraud or error |
| F | Planning for and using the work of others（management's specialists／auditor's specialists） |
| G | Specific areas of engagement risk（法令遵守、会計上の見積り、関連当事者、**Single Auditsの要件**） |

### 趣旨ベースの解説補助（未検証・要照合）

| 想定基準 | 論点名 | Why（存在理由） | ひっかけやすいポイント |
|---|---|---|---|
| AU-C 300 | 監査の計画 | 場当たり的な監査を防ぎ、リスクに応じた手続配分を事前設計（Group A対応） | 計画は監査中も更新され続けるという理解 |
| AU-C 315 | リスク識別・評価（ROMM） | リスクアプローチの起点（Group B・C対応） | 固有リスクと統制リスクの混同、統制の「整備」と「運用」の区別漏れ |
| AU-C 320 | 重要性 | 「重要な虚偽表示」の基準線を先に決める（Group D対応） | planning materialityとperformance materialityの混同 |
| AU-C 330 | 評価したリスクへの対応 | リスク評価が高いほど実証手続の比重を上げる対応関係（Group E対応） | 統制リスクを高評価したのに実証手続を減らす矛盾 |
| AU-C 240 | 不正 | 不正は隠される前提。懐疑心の強化が必要（Group E対応） | fraud triangleの要素取り違え |
| AU-C 250 | 法令の考慮 | 直接的影響と間接的影響で対応範囲が変わる（Group G対応） | 「あらゆる法令違反を発見する責任」は誤り |
| AU-C 265 | 内部統制の不備 | 重要度に応じて伝達先が変わる（Area I・Group Fとも関連） | deficiency/significant deficiency/material weaknessの取り違え |
| Uniform Guidance（2 CFR 200） | Single Audit | 連邦補助金を受ける団体は財務諸表監査に加え補助金遵守の監査が必要（Group G対応、公式に明記） | 財務諸表監査と compliance監査は別軸 |

---

## Area III：Performing Further Procedures and Obtaining Evidence（30–40%）

出題比率最大。公式Content Group（A〜H）：

| Group | 内容 |
|---|---|
| A | Use of data and information（データ分析含む） |
| B | Sufficient appropriate evidence |
| C | Sampling techniques |
| D | Procedures to obtain sufficient appropriate evidence（分析的手続・外部確認を含む） |
| E | Specific matters requiring special consideration（会計上の見積り、有価証券投資、棚卸資産、訴訟・請求、継続企業の前提、**Single Auditsの取引テスト**） |
| F | Misstatements and internal control deficiencies |
| G | Written representations |
| H | Subsequent events and subsequently discovered facts |

### 趣旨ベースの解説補助（未検証・要照合）

| 想定基準 | 論点名 | Why（存在理由） | ひっかけやすいポイント |
|---|---|---|---|
| AU-C 500 | 監査証拠 | 証拠の質・量の判断基準（Group B対応） | 証拠の証明力の序列の取り違え |
| AU-C 505 | 確認 | 第三者直接回答は経営者経由より証明力が高い（Group D対応） | positive/negative confirmationの使い分け |
| AU-C 520 | 分析的手続 | 期待値とのズレで深掘り箇所を絞り込む（Group D対応） | 計画段階と結論段階の目的の混同 |
| AU-C 530 | 監査サンプリング | 全数検査が非現実的な場合の統計的推定（Group C対応） | サンプリングリスクとノンサンプリングリスクの混同 |
| AU-C 540 | 会計上の見積り | 経営者の主観が入りやすく不正の温床（Group E対応） | 「レンジの合理性」評価であって「点」の正確性ではない |
| AU-C 570 | 継続企業の前提 | 財務諸表全体の作成前提の包括的判断（Group E対応） | 「疑義」と「重大な疑義」の閾値混同 |
| AU-C 580 | 経営者確認書 | 証拠を補完するが単独では十分な証拠にならない（Group G対応） | 経営者確認書だけで実証手続を代替できない |
| AU-C 560 | 後発事象 | 財務諸表日と報告書日の間の時間軸対応（Group H対応） | Type I（修正要）とType II（開示要）の区分ミス |
| Uniform Guidance（2 CFR 200） | 連邦補助金取引のテスト | Single Auditでは通常の実証手続に加え補助金要件への準拠テストが必要（Group E対応） | 財務諸表監査だけで足りるという誤解 |

---

## Area IV：Forming Conclusions and Reporting（10–20%）

公式Content Group（A〜E）：

| Group | 内容 |
|---|---|
| A | Reporting on audit engagements |
| B | Reporting on attestation engagements |
| C | Accounting and review service engagements（preparation／compilation／review） |
| D | Reporting on compliance |
| E | Other reporting considerations（consistency、other information、interim review、supplementary information、special-purpose frameworks、**GAO Government Auditing Standards配下の追加報告要件**） |

### 趣旨ベースの解説補助（未検証・要照合）

| 想定基準 | 論点名 | Why（存在理由） | ひっかけやすいポイント |
|---|---|---|---|
| AU-C 700番台 | 意見形成と監査報告書 | 監査の結論を標準化された形式で伝える（Group A対応） | 標準文言構成の要素の抜け漏れ |
| AU-C 705 | 除外事項付意見 | 重要性×広範性の2軸で意見の種類が機械的に決まる | qualified/adverse/disclaimerの軸の取り違え |
| AU-C 706 | 強調事項区分 | 意見自体は無限定のまま読者の注意を促す手段 | 強調事項＝意見も自動的にqualifiedという誤解 |
| SSARS（AR-C 60/70/80/90） | Preparation/Compilation/Review | 監査ほどの保証水準を求めない業務でも保証水準を明示する必要（Group C対応） | レビューの限定的保証と監査の合理的保証の水準混同 |
| GAO Government Auditing Standards | Single Audit報告 | 連邦補助金受給団体は財務諸表監査意見に加え内部統制・法令遵守についても報告義務（Group D・E対応） | 財務諸表監査だけで足りるという誤解 |
| PCAOB AS 3101 / AS 2201 | issuer向け監査報告・ICFR監査 | 上場企業は投資家保護のためAU-Cより厳格（CAM等） | AU-CのKAM相当がPCAOBではCAM。ICFR監査は非公開企業に義務なし |
