# 素材·FDA 小白扫盲（化妆品线 + 器械线）v1

> **用途**：给完全不懂 FDA 的合伙人扫盲。读完能自己讲清"这条线 FDA 到底管什么、流程怎么走、客户会卡在哪"。用来扩充 `build/FDA美代服务-合伙人销售手册-2026版.pdf`（原手册只教报价，不教产品与流程）。
>
> **核实日期**：2026-11-18｜访问日期：全部 2026-11-18
>
> **来源纪律**：判据仅用 `plan/法规依据库-v0.5-红线版.md`、`plan/化妆品SAER-处罚条文核实-v1.md`、`plan/化妆品SAER-§302§304与执法先例-核实-v1.md`、`plan/香精致敏原-规则状态核实-v1.md`；补充核实只认 fda.gov / ecfr.gov。黑名单（律所、咨询公司、协会、媒体、公众号、AI 摘要）零引用。法规表述中英对照，引文逐字。
>
> **级别标注**：A = fda.gov｜B = ecfr.gov｜C = 其他 .gov（标"非 FDA 发布"，金额/日期/时限不取 C 级）。

---

# 第一部分 · 化妆品线（MoCRA）

## ① 这条线管什么（小白版）

一句话：**化妆品在美国不需要上市前批准，但 MoCRA 之后，工厂和责任人必须在 FDA 登记造册、标签上留一个美国联系方式、出了严重不良事件要在 15 个工作日内报 FDA，而且每两年要把登记续一次期。** 管的是"谁做的、在哪做、出了事找谁、有没有按时报"，不管"产品好不好用、能不能卖"。

---

## ② 完整流程时间轴

| # | 步骤 | 谁做 | 什么时候 | 哪个系统 / 表格 | 产物 |
|---|---|---|---|---|---|
| 1 | 判断产品是不是化妆品、是否触及豁免 | 品牌方 / 我方诊断 | 决定出口美国的第一步 | 依据 MoCRA 定义 + 小企业豁免规则 | 品类判定结论（是否属化妆品、是否豁免） |
| 2 | 指定美国代理人（US Agent） | 境外工厂 | 注册前 | Form FDA 5066 第三节（必填姓名/邮箱/电话） | 美代信息 |
| 3 | 设施注册 | 工厂业主/运营者（美代代办） | 上市前后，越早越好 | **Cosmetics Direct** / **Form FDA 5066** | 设施注册号（FEI） |
| 4 | 产品列名 | **责任人 RP** | 上市后，每年更新 | Cosmetics Direct / Form FDA 5067 | 产品列名记录 |
| 5 | 标签合规：责任人名称 + 美国联系方式 + 成分 | 责任人 RP | 上市前印标签 | 标签实物；§609(a) 三选一 | 合规标签 |
| 6 | 建立 SAER 接收与报告机制 | 责任人 RP | 持续，收到报告即启动 | SRP / ESG / Form FDA 3500A | 15 个工作日报告 + 6 年记录 |
| 7 | 设施注册续期（两年一次） | 工厂（美代收提醒） | 自初始注册日起每 2 年 | Cosmetics Direct，看 `RENEWAL DATE` 字段 | 续期确认 |
| 8 | 产品列名年度更新 | 责任人 RP | 每年 | Cosmetics Direct | 更新确认 |

> **责任人（RP）不是工厂的另一种说法。** FDA 原文："*Responsible person* means the manufacturer, packer, or distributor of a cosmetic product whose name appears on the label..."。**谁的名字在标签上，谁就是责任人。** 中国工厂若只做代工、标签上是美国品牌方，那责任人就是品牌方，不是工厂。
> 【A 级】https://www.fda.gov/cosmetics/registration-listing-cosmetic-product-facilities-and-products

---

## ③ 关键数字表（带出处）

| 数字 | EN 逐字原文 | CN 译文 | URL / 级别 / 访问日期 |
|---|---|---|---|
| **每 2 年续期；锚点=初始注册日** | "Every person who is required to register a facility must renew such registration biennially (i.e., every two years) (section 607(a)(2) of the FD&C Act)." / "A cosmetic product facility needs to renew its registration every two years from the date of initial registration." / "Renewal dates are based on the initial registration date. For example, if the FDA received your initial registration on February 20, 2024, then your renewal date would be by February 20, 2026." | 每一须注册者须每两年续期（FD&C Act §607(a)(2)）。化妆品设施须自初始注册日起每两年续期。续期日以初始注册日为准：例如 FDA 于 2024-02-20 收到初始注册，续期截止日为 2026-02-20。 | https://www.fda.gov/cosmetics/registration-listing-cosmetic-product-facilities-and-products ｜A 级｜2026-11-18 |
| **15 个工作日 SAER** | "Section 605 of the FD&C Act requires a responsible person ... to report serious adverse events ... to FDA, within 15 business days. ... If the responsible person receives medical or other information about the adverse event within 1 year of the initial report to FDA, they must submit this new information to FDA within 15 business days." | FD&C Act §605 要求责任人在 15 个工作日内向 FDA 报告严重不良事件；若在初次报告后 1 年内收到新医疗信息，须在 15 个工作日内补报。 | https://www.fda.gov/cosmetics/cosmetics-compliance-enforcement/how-report-cosmetic-product-related-complaint ｜A 级｜2026-11-18 |
| **标签联系方式三选一** | "Each cosmetic product shall bear a label that includes a domestic address, domestic phone number, or electronic contact information, which may include a website, through which the responsible person can receive adverse event reports with respect to such cosmetic product."（§364e(a)） | 每件化妆品标签须载明美国国内地址、美国国内电话或电子联系方式（可含网站），供责任人接收不良事件报告——**三选一**。 | https://www.govinfo.gov/content/pkg/USCODE-2023-title21/html/USCODE-2023-title21-chap9-subchapVI-sec364e.htm ｜C 级（非 FDA 发布）｜2026-11-18 |
| **§364e(a) 生效 2024-12-29** | "Section 609(a) ... shall take effect on the date that is 2 years after the date of enactment of this Act [Dec. 29, 2022]."（Pub. L. 117-328 §3503(b)(2)） | §609(a) 于本法制定日（2022-12-29）起 2 年后生效，即 2024-12-29。 | 同上 govinfo ｜C 级（非 FDA 发布）｜2026-11-18 |

> **关于 SAER 的两条红线（必须讲对）**：① 义务只能引 **FD&C Act §605**（21 U.S.C. §364a），**不能引 21 CFR**——21 CFR 化妆品分章 Parts 741–799 全部 Reserved，没有 SAER 条文。② 未报的钩子是 **§301(e)**（含 364a），可追刑责（§303(a)）+ 禁令（§302）；**无民事罚款**（§303(f) 不含化妆品），**不能说会被罚款/扣货/禁售**；§304 扣押对象是掺假或错标的产品，不是未报行为。
> 来源：`plan/化妆品SAER-处罚条文核实-v1.md`、`plan/化妆品SAER-§302§304与执法先例-核实-v1.md`

> **关于香精致敏原（不判）**：FD&C Act §609(b)/§364e(b) 已设立"标签标注香精致敏原"的义务，但法条明文 "Substances that are fragrance allergens ... shall be determined by the Secretary by regulation"，截至 2026-11-18 FDA 清单未出台，**执行前提未完成 → 本项不判、不作档位**。不得拿欧盟 26 种清单当美国要求。
> 来源：`plan/香精致敏原-规则状态核实-v1.md`

> **关于 DUNS**：DUNS 由邓白氏（D&B）分配管理，FDA 不规定办理周期。**任何"45 天/X 天办好"的说法禁用。**

---

## ④ 客户会面对的困难场景

**场景 1：续期提醒发到代办填的公共邮箱**
- 发生了什么：客户三年前找了一家代办注册，美代邮箱填的是代办的公共邮箱；两年后续期提醒发到那里，没人转给客户。
- 为什么发生：FDA 明确"续期提醒邮件会发给美国代理人"，而美妆**没有**"美代必须在场"的强制定义，挂名美代在化妆品线是合法的，代价就是提醒丢失。
- 后果：客户不知道哪天到期，系统里 `RENEWAL DATE` 过了，注册失效。
- 我们怎么帮：把美代联系人改成客户自己能收到信的邮箱；查系统 `RENEWAL DATE` 字段给出确切到期日；设内部日历提前提醒。

**场景 2：把"责任人"当"工厂"**
- 发生了什么：中国工厂以为自己是责任人，实际标签上是美国品牌方的名字。
- 为什么发生：责任人的锚点是"标签上出现的名称"，不是"谁生产"。
- 后果：品牌方没做产品列名、没建 SAER 机制，工厂干着急却无权代报。
- 我们怎么帮：拿标签实物逐字核 RP，明确谁承担列名与报告义务，再对应签服务范围。

**场景 3：以为"样品/小包装/非零售"豁免**
- 发生了什么：客户准备寄样品参展，问"样品是不是不用注册列名"。
- 为什么发生：把 MoCRA 之前的自愿注册旧制度（21 CFR §710.9）当现行规定。
- 后果：按旧制度放行，实际现行 MoCRA 官方只明确小企业豁免 + 4 类不适用产品 + 药品/器械豁免，**未规定样品/小包装/非零售豁免**。
- 我们怎么帮：用 §2.7 的禁用清单纠正，按小企业豁免条件重新判断。

**场景 4：出了过敏投诉，不知道算不算"严重"**
- 发生了什么：消费者用了面霜后严重持续红疹、脱发，客服当作普通投诉压着。
- 为什么发生：SAER 定义里 "significant disfigurement" 明列"严重且持续的红疹、显著脱发"，属于严重不良事件；且"感染"是独立一项，不要求住院。
- 后果：责任人在收到报告后 15 个工作日内未报 FDA。未报属 §301(e) 禁止行为，可追刑责+禁令。
- 我们怎么帮：建"投诉→严重性分级→15 工作日起算"台账；本项判级交技术口拍板（🔒），对外不说"会被罚款/扣货/禁售"。

**场景 5：平台要"FDA 证书"**
- 发生了什么：亚马逊或经销商要客户出具"FDA 注册证书"。
- 为什么发生：把"注册"理解成"FDA 批准/认证"。
- 后果：客户花钱买假证书。
- 我们怎么帮：用 FDA 原话回应——"FDA does not provide certificates or other documents to verify compliance for cosmetic product facility registration"，注册编号不等于 FDA 批准。【A 级】

**场景 6：把香精致敏原当"现在必须做"**
- 发生了什么：客户拿着欧盟 26 种清单问"我们标签要不要全列"。
- 为什么发生：混淆欧盟法规与美国 MoCRA。
- 后果：按不存在的美国清单改造标签、白白改版。
- 我们怎么帮：说明"法条已设定义务、但 FDA 清单未出台、目前无现行披露义务"，本项不判，只做提前盘点的准备建议。

**场景 7：美代 = 中国办公室的邮箱**
- 发生了什么：客户图省事，把美代填成自己国内公司的邮箱。
- 为什么发生：以为美代只是"填个联系方式"。
- 后果：续期提醒、FDA 联系全部进那个邮箱；虽然化妆品线没有"美代必须在场"的禁止条文，但联系不上会直接导致提醒与信息错失。
- 我们怎么帮：明确化妆品美代的真实边界——**必填、能被联系到**，不夸大"法规禁止挂名"，只讲"提醒丢失 + 联系不上"的实际风险。

---

# 第二部分 · 医疗器械线（注册列名 + 年费 + 美代）

## ① 这条线管什么（小白版）

一句话：**器械比化妆品严得多——不仅要给机构和设备"上户口"（每年一次），还要先交年费才能完成注册，出口美国的工厂必须在美国有一个真人美代，而产品上市前大多要先拿到 FDA 的"通行证"（510(k) 或 PMA）。** 三个字总结：**钱、时、人**——年费先交、窗口别错过、美代不能失联。

---

## ② 完整流程时间轴

| # | 步骤 | 谁做 | 什么时候 | 哪个系统 / 表格 | 产物 |
|---|---|---|---|---|---|
| 1 | 判断器械分类（I/II/III）与上市路径 | 厂商 / 我方诊断 | 决定出口美国第一步 | FDA 分类数据库 / 21 CFR 862–892 | 路径判定：510(k) / PMA / De Novo / 豁免 |
| 2 | 上市前申报（510(k)/PMA）审评 | 申请人（制造商） | 上市前，须获 FDA 许可后才能注册列名 | FDA 电子申报 / CDRH Portal | 510(k) 实质等同（SE）许可函 / PMA 批准 |
| 3 | 指定美国代理人（US Agent） | 境外工厂 | 初始注册时 | 21 CFR §807.40(b)（名称/地址/电话） | 美代信息（只能一个，须在美国有居所或营业场所） |
| 4 | 缴年费 → 拿 PIN/PCN | 工厂 / 美代代办 | **完成注册之前** | Device Facility User Fee 网站 | 付款识别号 PIN + 付款确认号 PCN |
| 5 | 机构注册 + 器械列名 | 业主/运营者（美代代办） | 年度窗口 10/1–12/31；首次开展活动后 30 天内 | FDA 电子注册与列名系统（FURLS） | 注册成功、列名记录 |
| 6 | 注册信息变更更新 | 业主/运营者 | **变更后 30 天内** | FURLS，全年可更新 | 更新确认 |
| 7 | 美代名称/地址/电话变更 | 工厂或美代 | **变更后 10 个工作日内** | FDA 注册信息 | 变更报告 |
| 8 | 函件送达（联系不上工厂时） | FDA → 美代 | 触发式 | §807.40(b)(2) | 视为已送达工厂 |
| 9 | 每年复核注册与列名准确性 | 业主/运营者 | 每年 10/1–12/31，即使无变更 | FURLS | 年度确认 |

> **510(k) 是什么**：FDA 原话——"A 510(k) is a premarket submission made to FDA to demonstrate that the device to be marketed is as safe and effective, that is, substantially equivalent, to a legally marketed device (section 513(i)(1)(A) FD&C Act)."
> 【CN】510(k) 是向 FDA 提交的上市前申报，用以证明拟上市器械与合法上市器械同样安全有效，即"实质等同"（FD&C Act §513(i)(1)(A)）。
> 且 FDA 原话："The SE determination is usually made within 90 days and is made based on the information submitted by the submitter."
> 【CN】SE 判定通常在 90 天内作出，且基于提交人提交的信息。
> "Until the submitter receives an order declaring a device SE, the submitter may not proceed to market the device."——上市前必须拿到 FDA 的 SE 许可函，否则不得上市。【A 级】https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/premarket-notification-510k ｜访问日期 2026-11-18
> **审评中的补件**： FDA 用 "deficiency letter" 传达重大问题并使申报暂停，直到收到补充资料；时限以每封函件正文载明为准，**没有统一的 30 天/10 工作日**。【A 级】https://www.fda.gov/media/71735/download

---

## ③ 关键数字表（带出处）

| 数字 | EN 逐字原文 | CN 译文 | URL / 级别 / 访问日期 |
|---|---|---|---|
| **FY2027 年费 $13,785（2026-10-01 至 2027-09-30）** | "User Fees for FY 2027 — October 1, 2026, through September 30, 2027. / Annual Establishment Registration Fee: $13,785 / Most establishments must pay the establishment registration fee." | FY2027 使用费：2026-10-01 至 2027-09-30。年度机构注册费 13,785 美元。多数机构须缴。 | https://www.fda.gov/industry/fda-user-fee-programs/medical-device-user-fee-amendments-mdufa-fees ｜A 级｜2026-11-18 |
| **先付费才能完成注册** | "Effective October 1, 2012 all establishments required to register must pay the user fee prior to completing their registration. Proceed to the Device Facility User Fee website to pay and obtain your Payment Identification Number (PIN) and Payment Confirmation Number (PCN)" | 自 2012-10-01 起，所有须注册机构必须在完成注册前缴纳使用费，并取得 PIN 与 PCN。 | https://www.fda.gov/medical-devices/device-registration-and-listing/when-register-and-list ｜A 级｜2026-11-18 |
| **年度注册窗口 10/1–12/31** | "Registration information must be submitted each year between October 1 and December 31, even if no changes have occurred. Listing information must be reviewed each year between October 1 and December 31, at the same time you review your registration information." | 注册信息须每年 10/1–12/31 提交，即使无变更；列名信息同期审核。 | 同上 when-register-and-list ｜A 级｜2026-11-18 |
| **注册信息变更 30 天** | "Updates to the registration information as described in § 807.25(b) shall be made within 30 days of any change to such information;"（21 CFR §807.22(b)(2)） | §807.25(b) 所述注册信息，须在变更后 30 天内更新。 | https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-807/subpart-B/section-807.22 ｜B 级｜2026-11-18 |
| **美代名称/地址/电话变更 10 个工作日** | "The foreign establishment or the United States agent shall report changes in the United States agent's name, address, or phone number to FDA within 10-business days of the change."（21 CFR §807.40(b)(3)） | 外国机构或美代须在美代名称、地址、电话变更后 10 个工作日内向 FDA 报告。 | https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-807/subpart-B/section-807.40 ｜B 级｜2026-11-18 |
| **美代须在美国有居所/营业场所** | "The United States agent shall reside or maintain a place of business in the United States."（§807.40(b)(1)） | 美代须在美国境内居住或维持营业场所。 | 同上 §807.40 ｜B 级｜2026-11-18 |
| **函件视为送达** | "If the agency is unable to contact the foreign establishment directly or expeditiously, FDA may provide information or documents to the United States agent, and such an action shall be considered to be equivalent to providing the same information or documents to the foreign establishment."（§807.40(b)(2)） | 若 FDA 无法直接或迅速联系外国机构，可向美代提供信息或文件，该行为视为等同于向外国机构提供。 | 同上 §807.40 ｜B 级｜2026-11-18 |

> **年费每年 10/1 按财年调整**，写具体金额必须标财年并每财年初复核；凡材料中出现旧的 $11,423 一律作废。

---

## ④ 客户会面对的困难场景

**场景 1：年费没交，注册做不了**
- 发生了什么：客户准备好资料要在 10 月注册，被告知得先交 $13,785 拿 PIN/PCN。
- 为什么发生：器械是"交完钱才能注册"，与化妆品、食品完全不同。
- 后果：不缴费连注册流程都进不去；(window 10/1–12/31) 一拖就错过。
- 我们怎么帮：提前一个季度提醒备款，代走 Device Facility User Fee 缴费拿 PIN/PCN，卡进窗口。

**场景 2：错过 10/1–12/31 窗口**
- 发生了什么：客户以为"随时能补注册"，12 月底还没动。
- 为什么发生：把器械年度注册当"随时更新"。
- 后果：器械注册按财年进行，年度注册信息须于每年 10 月 1 日至 12 月 31 日提交，**即使信息无任何变更也要提交**（21 CFR §807.22(b)(1)；fda.gov "When to Register and List"）。错过窗口不能当作"随时补交"处理，应按未完成年度注册对待。fda.gov 原文写明 "FDA will continue to consider an establishment's registration active through the end of each calendar year."，故**不得**说"逾期即失效/从网站撤下"。
- 我们怎么帮：把窗口当硬截止日管，提前发提醒，绝不按"补交"处理。

**场景 3：工厂搬车间，美代地址没报**
- 发生了什么：工厂搬了车间/换了美代办公地址，没在 10 个工作日内报 FDA。
- 为什么发生：不知道 §807.40(b)(3) 有 10 个工作日的硬时限。
- 后果：系统挂旧地址后，一旦 **FDA 无法直接或迅速联系到该外国机构**，依据 21 CFR §807.40(b)(2)，FDA 可向美代提供信息或文件，**该行为视为等同于向该外国机构提供**——即法律上视为客户已收到，但客户可能根本不知道。
- 我们怎么帮：把美代信息变更列入 10 工作日监控清单，变更即报；定期核系统里的美代信息是否为最新。

**场景 4：美代是淘宝几百块的挂名**
- 发生了什么：客户买了廉价挂名美代，美代在美国没有实际居所或营业场所。
- 为什么发生：以为美代就是"挂个名"。
- 后果：§807.40(b)(1) 明文要求美代在美国居住或有营业场所；且 (b) 规定只能指定一个。法规原文就写着不合规。
- 我们怎么帮：核对美代是否满足在场要求、是否唯一；协助更换合规美代并报告变更。

**场景 5：以为"注册了就能卖"**
- 发生了什么：II 类器械客户做完注册列名就准备发货。
- 为什么发生：混淆"机构注册列名"与"上市前许可"。
- 后果：510(k) 产品未拿到 SE 许可函就上市，属违规；FDA 明确 "Until the submitter receives an order declaring a device SE, the submitter may not proceed to market the device."
- 我们怎么帮：先判路径（510(k)/PMA/De Novo/豁免），把上市前许可作为独立里程碑管理，拿不到许可不进注册上市环节。

**场景 6：收到 deficiency letter 当普通邮件**
- 发生了什么：申请人收到 FDA 的 deficiency letter，以为"补点资料就行"，拖了几周。
- 为什么发生：不知道这封函会使申报进入 hold（暂停）。
- 后果：FDA 原文——函件"place the marketing application on hold pending FDA's receipt of the requested additional information"，审评停摆。
- 我们怎么帮：明确"以函件载明时限为准，我们替您盯"；绝不笼统说"30 天不作复就终止"（无此统一规定）。

**场景 7：相信"Receipt Code 10 个工作日作废"**
- 发生了什么：客户转述行业说法，说注册后有个确认码 10 天内不确认就作废。
- 为什么发生：把 PIN/PCN 与美代变更 10 工作日时限拼凑成了谣言。
- 后果：21 CFR Part 807 全文无 "receipt code" 机制，按谣言操作徒劳且误事。
- 我们怎么帮：用依据库 §4.7 纠正——只有"美代信息变更 10 个工作日"和"缴费拿 PCN"两件真事，无"会过期的确认码"。

**场景 8：什么都没变，就不做年度复核**
- 发生了什么：客户认为"产品没变、地址没变，今年不用登录系统"。
- 为什么发生：不知道 §807.22(b)(3) 要求每年 10/1–12/31 复核全部列名信息，"regardless of whether any changes were made"。
- 后果：不做事本身即不合规；信息失准可能影响注册有效状态。
- 我们怎么帮：把"即使无变更也要年度确认"写进年度服务清单，按时登录 FURLS 完成确认。

---

## 五、本素材与话术的边界（速查）

| 可以说 | 不可以说 |
|---|---|
| 化妆品：美代是注册必填项、续期提醒发给美代 | 化妆品美代"法规要求必须在美国实际在场/不得为邮箱/函件等同送达"（那是食品 §1.227 与器械 §807.40） |
| 化妆品 SAER 引 FD&C Act §605，15 个工作日 | 引 21 CFR 讲 SAER（Part 741–799 全 Reserved）；说未报会被罚款/扣货/禁售 |
| 化妆品 SAER 未报钩子 §301(e)，可追刑责+禁令，无民事罚款 | "未报 SAER 即被罚款/即被禁售/即停注册" |
| 香精致敏原：法条已设定义务、FDA 清单未出、不判 | "美国已要求按欧盟 26 种清单逐项披露" |
| 器械：先缴费、10/1–12/31 窗口、30 天变更、美代 10 工作日 | "Receipt Code 10 个工作日作废"；"$11,423 年费"；"deficiency letter 统一 30 天不回复就终止" |
| DUNS 由 D&B 分配、FDA 不规定周期 | "DUNS 45 天/X 天办好" |
