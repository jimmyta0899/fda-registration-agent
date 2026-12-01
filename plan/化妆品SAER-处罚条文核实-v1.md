# 化妆品 SAER 未报送 · 法定后果条文核实 v1

> **用途**：确认"责任人未按 FD&C Act §605 报送严重不良事件"到底有什么法定后果，据此确定对外话术能说到哪一步。
>
> **核实日期**：2026-11-17
>
> **执行说明**：原派给 reg-researcher，该 worker 运行 8 分钟后被网关 429 限流打断、零产出。本文件由 PM 直接核实撰写。
>
> **来源分级**：A 级 `fda.gov`｜B 级 `ecfr.gov`｜**C 级 govinfo.gov（USCODE）—— 全部标注"非 FDA 发布"**。律所、咨询公司、协会、媒体、公众号、AI 摘要零引用。
>
> **一个前提**：本文件只核**处罚**条文。SAER 义务本身的条文（§605 / 21 U.S.C. §364a）已核于 `plan/化妆品不良事件报告-条文核实-v1.md`，不重复。

---

## 结论速览

| # | 问 | 结论 | 取到/取不到 |
|---|---|---|---|
| 1 | 未报 SAER 是否属 prohibited act | **是。** 钩子是 **§301(e)**（21 U.S.C. §331(e)）——该款明文把 `the failure to ... make any report, required under ... 364a ...` 列为禁止行为 | ✅ 取到逐字原文 |
| 2 | §301 里有没有直接写 "section 605" 的专门条款 | **没有。** 无任何小项直接引用 §605／§609；§605 是以法典编号 `364a` 出现在 §301(e) 与 §301(ii) 里的 | ✅ 取到（反向证实） |
| 3 | 刑事处罚是否适用 | **适用。** §303(a)（21 U.S.C. §333(a)）：违反 §301 任一条即处监禁/罚金 | ✅ 取到逐字原文（金额见 §四 说明，不引用） |
| 4 | 民事罚款（CMP）是否适用化妆品 | **不适用。** §303(f) 各项分别限定 device／food／drug／tobacco，**通篇无 "cosmetic"，也无兜底表述** | ✅ 取到逐字原文（反向证实） |
| 4b | 罚款金额（21 CFR Part 17，仅 B级 ecfr.gov 可用） | **取不到。** Part 17 不覆盖化妆品 §605，且 Part 17 本身不列金额（金额在 45 CFR Part 102/102.3，但与化妆品 §605 无关） | ❌ 取不到 |
| 5 | 禁令／扣押是否适用 | **适用。** §302（禁令）、§304（扣押）为针对违反本法的一般救济手段 | ✅ 取到（结构性结论，见 §五） |

**一句话**：未报 SAER **是**违法行为，可以追究刑事责任，但**没有民事罚款授权**——所以"会被罚款"这句话是错的，"会被起诉/被判刑"这句话有依据。

---

## 一、核心钩子：§301(e) —— 这一款把 364a 列进去了

**【EN 逐字原文】**（21 U.S.C. §331(e) / FD&C Act §301(e)，节引）
> (e) The refusal to permit access to or copying of any record as required by section 350a, 350c, 350f(j), 350e, 354, 360bbb–3, **364a**, 373, 374(a), 379aa, or 379aa–1 of this title; or **the failure to establish or maintain any record, or make any report, required under** section 350a, 350c(b), 350f, 350e, 354, 355(i) or (k), 360b(a)(4)(C), 360b(j), (l) or (m), 360ccc–1(i), 360e(f), 360i, 360bbb–3, **364a**, 364g, 379aa, 379aa–1, 387i, or 387t of this title or the refusal to permit access to or verification or copying of any such required record; or the violation of any recordkeeping requirement under section 2223 of this title (except when such violation is committed by a farm).

**【CN 对照（节引，非官方译文）】**
> (e) 拒绝按第 350a、350c、350f(j)、350e、354、360bbb–3、**364a**、373、374(a)、379aa 或 379aa–1 条之要求允许查阅或复制任何记录；或**未按**第 350a、350c(b)、350f、350e、354、355(i) 或 (k)、360b(a)(4)(C)、360b(j)、(l) 或 (m)、360ccc–1(i)、360e(f)、360i、360bbb–3、**364a**、364g、379aa、379aa–1、387i 或 387t 条之要求**建立或保存任何记录，或作出任何报告**；或拒绝允许查阅、核验或复制任何此类必需记录；或违反第 2223 条项下任何记录保存要求（农场违反者除外）。

**【出处】** https://www.govinfo.gov/content/pkg/USCODE-2023-title21/html/USCODE-2023-title21-chap9-subchapIII-sec331.htm ｜访问日期 2026-11-17
**⚠️ 来源级别：C 级 —— govinfo.gov（GPO 官方发布），非 FDA 发布。**

**为什么这一款是决定性证据**：
- `364a` 在 (e) 款中出现**两次**，第二次正是在 `the failure to ... make any report, required under ... 364a` 这一串里；
- `364a` = FD&C Act §605 = 化妆品严重不良事件报告义务（已核，见 `plan/化妆品不良事件报告-条文核实-v1.md`）；
- ⇒ **"未按 §605 提交严重不良事件报告"落入 §301(e) 的禁止范围**，构成 prohibited act。

**这条纠正了一个我们之前的过度保守判断**：此前 `build/化妆品全面体检加项包-v1.md` 的 S5 写"对外不得宣称未报即违法"，理由是 FDA 页面只写 "mandatory"。**那个理由不成立**——FDA 页面不是处罚条文的载体，处罚条文在 §301。现应改为"可以说未报属 prohibited act，钩子是 §301(e)"。

---

## 二、两个容易搞错、不能拿来当钩子的条款

### （1）§301(ii) —— 只罚"伪造"，不罚"不报"

**【EN 逐字原文】**
> (ii) The falsification of a report of a serious adverse event submitted to a responsible person (as defined under section 364, 379aa, or 379aa–1 of this title) or the falsification of a serious adverse event report (as defined under section 379aa or 379aa–1 of this title or required under section 364a(a) of this title) submitted to the Secretary.

**读点**：两个宾语的动词都只是 `falsification`（伪造）。**没有 "failure to submit" 这类表述。**
⇒ **不能**引 §301(ii) 来说"不报违法"。引错了会被同行当场指出。

### （2）§301(hhh) —— 只覆盖注册/列名，不覆盖 SAER

**【EN 逐字原文】**
> (hhh) The failure to register or submit listing information in accordance with **section 364c** of this title.

**读点**：指向 `364c`（设施注册与产品列名），**不是 `364a`**。
⇒ **不能**引 §301(hhh) 来说"不报 SAER 违法"。它管的是注册和列名。

**⚠️ 这两条是最常见的误引**。正确钩子只有一个：**§301(e)**。

---

## 三、§301 里有没有直接写 "section 605" 的专门条款

**没有。** 全表从 (a) 查到 (iii)，**没有任何一个小项直接写 "section 605" 或 "section 609"**。化妆品相关条款是以**法典编号** `364a`／`364c`／`364e`／`364g` 被并入既有小项的：
- `364a`（SAER）→ 进 §301(e) 与 §301(ii)
- `364c`（注册/列名）→ 进 §301(hhh)
- `364g`（召回令等命令）→ 进 §301(iii)
- `364e`（标签）→ **无独立小项**，标签违规通过 §301(a)/(b)/(k) 的"misbranding（错标）"一般条款规制

**【出处】** 同上 §331 URL ｜访问日期 2026-11-17（C 级）

---

## 四、刑事处罚：适用，但不引金额

**【EN 逐字原文】**（21 U.S.C. §333(a) / FD&C Act §303(a)）
> **(a) Violation of section 331 of this title; second violation; intent to defraud or mislead**
>
> (1) Any person who violates a provision of section 331 of this title shall be imprisoned for not more than one year or fined not more than $1,000, or both.
>
> (2) Notwithstanding the provisions of paragraph (1) of this section, if any person commits such a violation after a conviction of him under this section has become final, or commits such a violation with the intent to defraud or mislead, such person shall be imprisoned for not more than three years or fined not more than $10,000, or both.

**【出处】** https://www.govinfo.gov/content/pkg/USCODE-2023-title21/html/USCODE-2023-title21-chap9-subchapIII-sec333.htm ｜访问日期 2026-11-17（C 级，非 FDA 发布）

**⚠️ 金额：已核 18 U.S.C. §3571，但对外一个数字都不引。**

**【EN 逐字原文】**（18 U.S.C. §3571，节引）
> **(b) Fines for Individuals.**— Except as provided in subsection (e)..., an individual who has been found guilty of an offense may be fined not more than **the greatest of**—
> (1) the amount specified in the law setting forth the offense;
> (2) the applicable amount under subsection (d) of this section;
> (3) for a felony, not more than $250,000;
> (4) for a misdemeanor resulting in death, not more than $250,000;
> (5) for a Class A misdemeanor that does not result in death, not more than $100,000;
> (6) for a Class B or C misdemeanor that does not result in death, not more than $5,000; or
> (7) for an infraction, not more than $5,000.
>
> **(c) Fines for Organizations.**— Except as provided in subsection (e)..., an organization ... may be fined not more than **the greatest of**—
> (1) the amount specified in the law setting forth the offense;
> (2) the applicable amount under subsection (d) of this section;
> (3) for a felony, not more than $500,000;
> (4) for a misdemeanor resulting in death, not more than $500,000;
> (5) for a Class A misdemeanor that does not result in death, not more than $200,000;
> (6) for a Class B or C misdemeanor that does not result in death, not more than $10,000; and
> (7) for an infraction, not more than $10,000.

**【关键机制】§3571 是"取最大值"规则**（`the greatest of`），不是"以法条金额为准"。§333(a)(1) 处监禁不超过 1 年 —— 对应 **Class A 轻罪**；套入 §3571 后，个人罚金取"法条 $1,000"与"Class A 轻罪 $100,000"中的**较大者**；组织同构。⇒ **法条里那个 $1,000 不是实际上限**。

**§3571(e) 会不会把金额拉回 $1,000？不会。** 原文：
> **(e) Special Rule for Lower Fine Specified in Substantive Provision.**— If a law setting forth an offense specifies no fine or a fine that is lower than the fine otherwise applicable under this section **and such law, by specific reference, exempts the offense from the applicability of the fine otherwise applicable under this section**, the defendant may not be fined more than the amount specified in the law setting forth the offense.

读点：要拉回低额，必须同时满足① 法条规定较低罚金；② 法条**以具体引用方式明确豁免** §3571 的适用。**§333(a) 未作此豁免引用** ⇒ 不适用 (e) 款。

**另有 §3571(d)**：若犯罪人获得经济利益、或造成他人经济损失，可按**两倍获利或两倍损失**（取较大者）处罚。

**【出处】** https://www.govinfo.gov/content/pkg/USCODE-2023-title18/html/USCODE-2023-title18-partII-chap227-subchapC-sec3571.htm ｜访问日期 2026-11-17（**C 级，非 FDA 发布，且属刑法典不属 FDA 管辖法**）

**❌ 但对外仍一个数字都不说，理由三条：**
1. 上述金额均为 **C 级来源**（govinfo），按本项目来源规则，**金额类数字不得只靠 C 级**；
2. 实际量刑还受**联邦量刑指南（USSG）**影响，本次未核，单引一个上限会误导客户；
3. 引 1938 年的 "$1,000" 显得不专业（客户一查就知道不是实际水平），引 $100,000 又容易被当恐吓。

⇒ **对外只说"属刑事处罚范畴（监禁及/或罚金），罚金远高于法条字面数额"，不给具体数字。** 本节金额仅供内部有数。

---

## 五、民事罚款：不覆盖化妆品（这条最反直觉）

**【EN 逐字原文】**（21 U.S.C. §333(f)(1)(A)，开头界定适用范围的措辞）
> **(f) Violations related to devices**
>
> (1)(A) Except as provided in subparagraph (B), any person who violates a requirement of this chapter **which relates to devices** shall be liable to the United States for a civil penalty ... 

**§303(f) 各项适用对象一览**：

| 项 | 适用对象 |
|---|---|
| (f)(1) | **器械（devices）** —— 原文 "which relates to devices" |
| (f)(2) | **食品** —— 掺假食品、违反召回令 |
| (f)(3) | 违反 §331(jj)（临床试验信息申报） |
| (f)(4) | **药品** —— §355(o)、(p)、§355–1 上市后要求等 |
| (f)(8)、(9) | **烟草产品** |

**结论：§303(f) 通篇没有出现 "cosmetic"，也没有类似 "relates to devices" 那种可兜底的表述。化妆品不在民事罚款授权范围内。**

**【出处】** https://www.govinfo.gov/content/pkg/USCODE-2023-title21/html/USCODE-2023-title21-chap9-subchapIII-sec333.htm ｜访问日期 2026-11-17（C 级，非 FDA 发布）

### 21 CFR Part 17（民事罚款听证程序）B级 原文验证 —— 罚款金额"取不到"

**§17.1 Scope 逐字原文（B级）：**
> "This part sets forth practices and procedures for hearings concerning the administrative imposition of civil money penalties by FDA. Listed below are the statutory provisions that authorize civil money penalties that are governed by these procedures."

Part 17 §17.1(a)–(j) 列举的法定授权包括：§303(b)(2)/(b)(3)（处方药营销）、§303(f)(1)/(f)(2)（器械/农药残留）、§303(f)(3)/(f)(4)（临床试验/上市后研究/REMS）、§303(g)(1)（药品直销广告）、§307（ANDA/被排除人员）、§539(b)(1)（电子产品）、PHS Act §351(d)(2)（生物制品召回）、§354(h)(3)（乳腺X线摄影）、§2128(b)(1)（疫苗记录）、§303(f)（烟草产品）。**Part 17 中没有任何关于"化妆品"（cosmetics）的提及，也没有 FD&C Act 第 605 节。**

**§17.2 Maximum penalty amounts 逐字原文（B级）：**
> "The maximum civil money penalties associated with the statutory provisions authorizing civil money penalties under the Federal Food, Drug, and Cosmetic Act or the Public Health Service Act can be found at 45 CFR part 102. The table of these maximum civil money penalties can be found at 45 CFR 102.3."

Part 17 本身**不列出具体罚款金额**（金额在 45 CFR Part 102 / 102.3），而 45 CFR Part 102 的金额表亦基于 Part 17 列举的法定授权，**不覆盖化妆品 §605**。故按任务规则，未报 SAER 的民事罚款金额**取不到**。

**【出处】** https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-17 【B级】｜访问日期 2026-11-17

⇒ **"未报 SAER 会被 FDA 罚款"这句话没有依据，不能说。** 这是同业最爱说、也最容易说错的一句。

**⚠️ 不等号提醒**：民事罚款不适用 ≠ 化妆品违规没有其他民事救济。另两条救济手段已逐字核如下。**

### 5.1 §302 禁令（injunction）—— **适用，且已逐字核**

**【EN 逐字原文】**（21 U.S.C. §332(a) / FD&C Act §302(a)）
> **(a) Jurisdiction of courts**
>
> The district courts of the United States and the United States courts of the Territories shall have jurisdiction, for cause shown to restrain violations of **section 331** of this title, **except paragraphs (h), (i), and (j)**.

**【CN 对照】**
> **(a) 法院管辖**
>
> 美国联邦地区法院及各领地美国法院有权（经说明理由）制止违反本法第 **331** 条的行为，但 **(h)、(i)、(j)** 三项除外。

**读点**：排除项只有 (h)、(i)、(j) 三项，**§331(e)（未报 SAER）不在排除之列** ⇒ **禁令适用于未报 SAER 的情形**。这是本节最干净的一条钩子——比扣押干净得多（见 5.2）。

**【出处】** https://www.govinfo.gov/content/pkg/USCODE-2023-title21/html/USCODE-2023-title21-chap9-subchapIII-sec332.htm ｜访问日期 2026-11-17（C 级，非 FDA 发布）

### 5.2 §304 扣押（seizure）—— **适用范围要收窄，不能直接套在"未报"上**

**【EN 逐字原文】**（21 U.S.C. §334(a)(1) / FD&C Act §304(a)(1)）
> (1) Any **article of food, drug, or cosmetic that is adulterated or misbranded** when introduced into or while in interstate commerce or while held for sale (whether or not the first sale) after shipment in interstate commerce, or which may not, under the provisions of section 331(ll), 344, or 355 of this title, be introduced into interstate commerce, shall be liable to be proceeded against while in interstate commerce, or at any time thereafter, **on libel of information** and condemned in any district court of the United States or United States court of a Territory within the jurisdiction of which the article is found.

**【CN 对照】**
> (1) 任何在进入州际贸易时或处于州际贸易中、或在州际运输后为销售而持有（无论是否首次销售）时**属掺假或错标**的**食品、药品或化妆品物品**，或依本法第 331(ll)、344 或 355 条不得进入州际贸易的物品，均可在州际贸易中或此后任何时候被提起**告发书（libel of information）**程序，并在该物品被发现地所属的美国联邦地区法院或领地法院予以没收。

**⚠️ 必须收窄的两点（我之前笼统说"扣押适用"，不够准）：**
1. **扣押的对象是"物（article）"，不是"违规行为"**。触发要件是物品**掺假或错标**，**不是**"责任人未报 SAER"。⇒ **未报 SAER 本身不能直接成为扣押理由**。只有在产品同时构成掺假或错标（如标签违反 §609(a)、§609(b)）时，扣押才可能介入。
2. **(a)(1) 的产品范围是 "food, drug, or cosmetic"，不含 device 与 tobacco product**（后两者在 (a)(2)）。化妆品明确在内 —— 这点对我们要紧。
3. 程序性质：**对物诉讼（in rem）**，依告发书提起，在物品被发现地法院进行。

**【出处】** https://www.govinfo.gov/content/pkg/USCODE-2023-title21/html/USCODE-2023-title21-chap9-subchapIII-sec334.htm ｜访问日期 2026-11-17（C 级，非 FDA 发布）

**⇒ 正确表述**："FDA 可依 §302 制止未报 SAER 的违规；也可对掺假或错标的产品依 §304 提起对物没收——但后者针对的是产品状态，不是未报行为本身。"

---

## 六、一个必须分开的相邻概念：注册被暂停 ≠ 未报 SAER 的后果

很多人把这两件事混成一句"不报就会被停注册"。分开看：

| | 法定前提 | 依据 |
|---|---|---|
| **注册被暂停（suspension）** | FDA 认定该设施制造/加工并在美国分销的化妆品**有合理可能造成严重不良健康后果或死亡** | 已核，见 `plan/法规依据库-v0.5-红线版.md` §2.5 |
| **未报 SAER 的后果** | 违反 §301(e) → §303(a) 刑事处罚；§302 禁令（§331(e) 不在排除项内）。**§304 扣押不直接适用**——它针对的是掺假/错标的产品，不是未报行为 | 本文件 §一、§四、§五 |

⇒ **暂停注册的前提是"产品有风险"，不是"你没报"。** 把两者连成因果是错的，客户拿去问 FDA 或律师就会露。

---

## 七、对外话术边界

| # | 可以说（有依据） | 不可以说（无依据） | 依据来源 |
|---|---|---|---|
| 1 | "未按 §605 报送严重不良事件，属 FD&C Act 下的被禁止行为（prohibited act）" | — | §301(e) 含 `364a` |
| 2 | "该行为可导致刑事处罚（监禁及/或罚金）" | "会被罚 X 美元""罚款上限是 1000 美元" | §303(a)；金额不引（见 §四） |
| 3 | "FDA 可依 §302 申请禁令制止未报 SAER 的违规" | "FDA 会直接扣押你的货来惩你未报 SAER"（§304 针对的是掺假/错标产品，不是未报行为） | §302(a)：仅排除 §331(h)(i)(j)；§304(a)(1) |
| 4 | "**化妆品不在民事罚款（CMP）授权范围内**" | "不报会被 FDA 罚款""会被处以民事罚款" | §303(f) 无 cosmetic |
| 5 | "未报 SAER 本身不构成暂停注册的理由；暂停注册的前提是 FDA 认定产品有严重不良健康后果风险" | "不报就会被停注册/被禁售" | §2.5 + 本文件 §六 |
| 6 | "伪造不良事件报告另有一条更直接的禁止条款（§301(ii)）" | "不报就是伪造" | §301(ii) 仅 `falsification` |
| 7 | "注册/列名不做的钩子是 §301(hhh)" | "不报 SAER 适用 §301(hhh)" | §301(hhh) 指向 `364c` |

---

## 八、S5 处置建议（直接可替换的措辞）

**现状问题**：`build/化妆品全面体检加项包-v1.md` 的 S5 现在写着"对外不得宣称'未报即违法／即被禁售'"。**前半句过保守（可以宣称违法，只是钩子在 §301(e) 不在 §605 本身），后半句是对的（确实不能说禁售）。**

**建议替换为**：
> 未按 FD&C Act §605 在 15 个工作日内报送严重不良事件的，属 FD&C Act §301(e)（21 U.S.C. §331(e)）项下的**被禁止行为**，可依 §303(a) 追究刑事责任（监禁及/或罚金），FDA 也可依 §302（21 U.S.C. §332）申请禁令制止。**化妆品不在 §303(f) 民事罚款授权范围内，故不存在"FDA 罚款"这一后果**。**注意两件事不能混：**① 未报 SAER 本身**不是**暂停设施注册的法定理由——暂停注册的前提是 FDA 认定该设施产品有合理可能造成严重不良健康后果或死亡；② §304 对物没收针对的是**掺假或错标的产品**，不能直接拿来惩罚"未报"行为。

**档位建议不变**：无机制但从未发生 → 需整改；无机制且已发生 → 建议红线（🔒技术口确认）。**现在有了 §301(e) 这个钩子，"已发生未报"判红线比之前更有底气。**

---

## 九、本文件未覆盖

1. **未核联邦量刑指南（USSG）的具体量刑级** —— 因此本文件只给条文结构，不给对外可用的金额区间。
2. **未核 FDA 是否已有针对化妆品 SAER 未报的执法先例**（Warning Letter / 起诉案例）。已尝试三条路径均失败：① FDA Warning Letters 检索页为 JS 渲染，`?search_api_fulltext=cosmetic` 参数被忽略、仍返回默认最新列表；② `/cosmetics/compliance-enforcement/cosmetics-warning-letters` 返回 404；③ 无公开 API 可查 WL 全文。
   ⇒ **此项无法通过可抓取的公开渠道证实，只能人工在 FDA 站内检索框逐条筛。在拿到先例前，不得把未报 SAER 写成"必然被追责"。**
3. **§302 与 §304 正文已逐字核完**（见 §五 5.1 / 5.2）。结论：禁令适用（§331(e) 不在 §302 排除项内）；扣押**需收窄**——对象是"掺假或错标的产品"，不是"未报行为"。
4. 本文件核实基准日 2026-11-17，引用时须带此日期。
5. **来源级别提醒**：本文件所有法条原文均为 C 级（govinfo，非 FDA 发布）。**成文法原文用 C 级是可接受的**（法条不是 FDA 的政策口径），但对外材料若被追问，应说明"条文引自美国法典官方版本"。
