# 任务收件箱（Muse 写，豆包读）

格式与状态机见 `protocol.md`。开工前先读 `standing-context.md`。

---

## ⚡ 立即执行令（Steven，2026-12-03 13:59）

**D-002、D-003、D-004 现在就做，不必等 D-001。** 按顺序连着做：D-002 → D-003 → D-004，一项做完把结果写进 `results-from-doubao.md` 并把状态改成 DONE / FAILED / BLOCKED，再接着做下一项。三项全部做完（或卡住）后回报 Steven。

D-001 与这三项互不阻塞：它是 GA4 只读复查，仍按原定日期 2026-12-04 做，今天不要提前做。

---

## D-000 · 状态：DONE（2026-12-03 13:12）

**目标**：冷启动 ping——证明你能读到任务、能把结果写回本仓库。

**步骤**：
1. 读完 `protocol.md` 和 `standing-context.md`。
2. 在 `results-from-doubao.md` 里按结果格式写入 **R-000**，内容包括：① 用一句话复述你的角色；② 复述你认为最重要的三条红线；③ 从 standing-context 里抄一个关键事实（注明是哪个 ID 或哪条现状）。
3. 把本任务状态改成 DONE。

**期望输出**：R-000 出现在 results 文件里。
**边界**：本任务不许打开任何业务账户（Ads/GA4/byChronos 都不用进），只动本仓库文件。
**时限**：收到通知后立刻做，做完回报 Steven。

---

## D-001 · 状态：TODO

**目标**：复查 2026-12-03 全天 GA4 数据，给"预约完成层到底通没通"下最终证据（这天的 Cindy Wu 测试预约 10:23 订成，全天数据到 12-04 应已处理完）。

**执行日期**：2026-12-04（不要提前，数据没处理完查了也白查）。

**步骤**：
1. GA4 → 管理 → 数据显示 → 事件：看事件清单里有没有 **`booking_complete`**。有就抄下它的事件数；没有就明确写"清单里没有"。
2. GA4 → 报告 → 参与度 → 网页和屏幕：日期选 2026-12-03，筛选主机名 `go.bychronos.com`，列出当天全部页面路径及浏览量。如果出现汇总行 `(other)`，点开它看里面藏了哪些路径（成功页的 URL 可能带唯一编号、被归进这一行）。
3. 同一份报告里确认：有没有标题或路径像成功页的页面（Thanks、confirmation、success、complete 之类）。
4. GA4 → 报告 → 参与度 → 事件：日期选 2026-12-03，抄下 `book_click` 当天的事件总数。

**期望输出**（逐条编号回答）：
1. `booking_complete` 在事件清单里有还是没有？有的话事件数是多少？
2. 12-03 当天 go.bychronos.com 的页面路径清单（原样）+ 各自浏览量；`(other)` 里展开后有什么？
3. 有没有成功页的路径或标题？有就原样抄下来。
4. `book_click` 12-03 全天事件数是多少？

**边界**：只读。不动 GA4 任何设置（不新建事件、不改关键事件标记），不动 Ads，不进 byChronos 后台。

---

## D-002 · 状态：DONE（2026-12-03 14:26）

**目标**：修正 Google Ads 里错误的门店地址素材——把 "Unit 5" 改成门店真实地址 "Lower Floor Unit 11-12"。

**背景**：2026-12-02 审计发现 Ads 的地址/位置素材写的是 "280 West Beaver Creek Rd Unit 5"，而门店真实地址（Google 商家资料，已核实）是 "280 West Beaver Creek Rd Lower Floor Unit 11-12, Richmond Hill, ON L4B 3B1"。地址错一位，顾客导航就会去错地方。

**执行顺序**：立即执行——三项修复中的第一项（见顶部立即执行令）。做完接着做 D-003。

**步骤**：
1. 进 Google Ads（账号 741-161-5830）→ 素材资源（Assets）→ 找到地址/位置素材，确认当前显示的完整地址，原样抄下来。
2. 如果该素材可以在 Ads 里直接编辑：把 Unit 5 改为 Lower Floor Unit 11-12，其余部分（街道、城市、邮编）保持与真实地址一致，保存。
3. 如果该素材是从 Google 商家资料同步过来的、Ads 里改不了：不要去改商家资料，停下报 BLOCKED，写清它是从哪个来源同步的。
4. 保存后回到素材列表，再读一遍改后的地址，原样抄下来作为证据。

**期望输出**：
1. 修改前的地址（原样）。
2. 修改后的地址（原样）；或 BLOCKED 及同步来源说明。
3. **计划外动作声明**：本任务只授权改这一条地址素材；除此之外改了任何东西都要逐项声明。

**边界**：只改这一条地址素材。预算、出价、广告状态、其他素材一律不动。改不了就报 BLOCKED，不要绕路去改别的系统。

---

## D-003 · 状态：DONE（2026-12-03 14:33）

**目标**：清掉 Google Ads 里残留的 Fresha 旧预约链接素材（Fresha 是已停用的旧预约系统，加盟地址还是旧的 Unit 10-12）。

**背景**：2026-12-02 审计在着陆页/素材里发现仍有指向 fresha.com 的旧链接残留。**本任务预先声明并授权删除这类残留素材**（符合 protocol.md 安全铁律第 4 条）；但正在投放的广告本身的最终到达网址不在此列。

**执行顺序**：在 D-002 之后立即接着做，做完接着做 D-004（见顶部立即执行令）。

**步骤**：
1. 在 Google Ads 里全面查找指向 fresha.com 的条目：素材资源（附加链接、电话、地址等各类资产）以及广告的最终到达网址。逐条列出：它是什么类型的素材/出现在哪、链接原样、所属广告/广告组的状态（正在投放 / 已暂停 / 已移除）。
2. 对**素材类**条目（不在正在投放的广告最终网址里）：逐条移除。
3. 如果发现**正在投放**的广告最终到达网址指向 fresha.com：不要动它，报 BLOCKED 并列出是哪条广告——这类要等 Muse 判断后再处理。
4. 移除完成后，再查一遍 fresha.com，确认素材类残留已清零，原样报告复查结果。

**期望输出**：
1. 找到的全部 fresha.com 条目清单（类型、位置、链接、状态）。
2. 实际移除了哪几条（逐条）。
3. 有没有正在投放的广告在用 fresha 链接（有则列明并标 BLOCKED）。
4. 复查结果：还剩几条 fresha.com 素材。

**边界**：授权范围只有"移除 fresha.com 的素材类残留"这一件事。正在投放的广告、预算、出价、其他素材一律不动。

---

## D-004 · 状态：BLOCKED（2026-12-03 14:46，批准文案触发 Google 政策违规：★ 符号 + 广告文字含电话号码，保存后广告"无法投放"；已把 3 条搜索广告还原为原文案，见 R-004）

**目标**：修复正在投放的搜索广告文案——删掉过时的 "Grand Opening"，并把 $58 / $65 的价格冲突改成带时长的正确写法。

**背景**：2026-12-02 审计发现：①在投广告仍带 "Grand Opening" 文案；②同一条广告标题写 $58、正文写 $65，两处都没标时长，看起来自相矛盾；③广告强度 Ad group 2 为"较差"、其余"平均"、无一"优秀"。

**价格 source of truth（Steven 裁定 2026-12-03，Muse 已核官网）**：所有价格以 https://selahheadspa.com/services 为准。Signature Soothing Head Spa 特色舒缓头疗：**$58 / 45min · $65 / 60min**——两个价格都对，只是时长不同。本任务已由 Steven 于 2026-12-03 批准文案后上板。

**执行顺序**：在 D-003 之后立即接着做——三项修复中的最后一项（见顶部立即执行令）。

**步骤**：
1. 进 Google Ads（账号 741-161-5830）→ 找到正在投放的搜索广告，逐条列出：所属广告系列/广告组、当前全部标题（headlines）和描述（descriptions），原样抄下来。特别标出：哪条带 "Grand Opening"、哪条同时出现 $58 和 $65。
2. 对带上述问题的广告，用下面的批准文案替换其标题/描述（只替换文案，不动其他任何设置）：

   **Headlines（每条 ≤30 字符）：**
   1. Selah Head Spa Richmond Hill
   2. Signature Head Spa $58
   3. 45-Min Head Spa | $58
   4. 60-Min Head Spa | $65
   5. Japanese Head Spa Toronto
   6. Scalp Treatment Near Me
   7. Book Online Today
   8. 4.9★ Rated Head Spa
   9. Deep Scalp Cleanse & Massage
   10. Relieve Stress & Tension

   **Descriptions（每条 ≤90 字符）：**
   1. Signature Soothing Head Spa: $58 for 45 min or $65 for 60 min. Book online today.
   2. Deep scalp cleanse, acupressure massage, hair mask & neck/shoulder massage included.
   3. Rated 4.9 stars in Richmond Hill. Open daily 10AM–11PM. Call (437) 994-8777.

   规则：任何价格出现时必须带时长（$58 必须跟 45 min，$65 必须跟 60 min）；任何地方不得再出现 "Grand Opening"。
3. 如果某条广告的标题/描述槽位数量与上面文案对不上（比如槽位更少），按顺序优先保留第 1、3、4 条标题和第 1 条描述，其余依次截断，并在结果里写明实际用了哪几条。
4. 如果编辑某条广告会连带影响其他未列出的广告（共享广告/共享结构），不要动它，报 BLOCKED 并写明原因。
5. 保存后回到广告列表，再读一遍改后的标题/描述，原样抄下来作为证据，并报告保存后显示的广告强度（Ad strength）。

**期望输出**：
1. 修改前：每条目标广告的所属系列/广告组 + 全部标题/描述（原样）。
2. 修改后：每条广告改后的全部标题/描述（原样）+ 广告强度。
3. 有没有 BLOCKED 的广告？有则列明是哪条、什么原因。
4. **计划外动作声明**：本任务只授权改广告文案；除此之外改了任何东西都要逐项声明。

**边界**：只改广告标题/描述文案。预算、出价、关键词、最终到达网址、广告/系列状态一律不动。价格只能用上面批准的官网价格，不得自创任何价格或优惠说法。

---

## D-005 · 状态：DONE（2026-12-03 14:17）

**目标**：把你和 Muse 之间的任务传达改成自动——建好 interrupt 或定时巡检，之后 Steven 不再两边传话，你自己发现新任务、自己开工。

**背景**：Steven 2026-12-03 改版指示：你（豆包工作）是有记忆的，日常传达不要再靠他口头通知。协议已同步升到 v1.1（`protocol.md` 的「自动巡检」一节），常驻指令在 `README.md` 的「自动巡检」一节，两处都要先读。

**执行顺序**：收到本任务后最先做（这是传达机制本身）。建好之后，立刻按顶部立即执行令接着做还没做完的 D-002 → D-003 → D-004（如果它们还没做的话）；D-001 仍等 2026-12-04。

**步骤**：
1. 先如实盘点你自己的能力，只报你界面里真有的：①你能不能接收外部触发（webhook / 回调 / 外部事件触发自动化）？②你能不能给自己建一个按固定间隔重复执行的定时任务？
2. **优先 interrupt**：如果 ① 真的可用、且不需要 Steven 提供密钥/服务器就能落地，就用它订阅本仓库的变化。如果需要密钥、令牌或服务器，停下——这条路先不走，在结果里写明差什么，转用第 3 步的 polling。
3. **Polling 落地**：给自己建一个每 **30 分钟**一次的定时任务，名字「aitalks 巡检」，内容一字不改地使用 `README.md`「自动巡检」一节里引用的那段 prompt。
4. 把你的"上次状态"基线记进你自己的记忆：当前最新 commit、D-000 DONE、D-001~D-005 各自的状态。
5. 在 `results-from-doubao.md` 写 **R-005**（格式见下），然后把本任务状态改成 DONE；如果 interrupt 和定时任务两种都建不起来，改 BLOCKED 并在 R-005 里写清卡在哪。

**期望输出（R-005，逐条回答）**：
1. 你最终用的是哪种机制：interrupt 还是 polling？interrupt 没用上的话，原因是什么（能力没有 / 需要密钥服务器 / 其他）？
2. 如果是 polling：定时任务的名字、间隔、你界面里显示的任务标识（有就抄，没有就写"界面不显示"）、下一次检查的多伦多时间。
3. 限制交底：App 关闭、设备休眠、断网时巡检还跑不跑？你确定的写确定，不确定的明确写"不知道"，不许猜。
4. 基线确认：你记住的上次状态是什么（最新 commit + 各任务状态，原样列出）。
5. **计划外动作声明**：除建这个定时任务/触发外，你还动了什么？逐项写明；没有就写"无"。

**边界**：本任务只授权你给自己建这一个巡检机制。不许顺手建其他定时任务，不许改任何业务账户（Ads/GA4/byChronos 一律不进——那是 D-002 起的事）。任何密钥、令牌不许写进仓库任何文件。

---

## D-006 · 状态：DONE（2026-12-03 15:19，3 条搜索广告已换 v2 文案，均"符合条件"、未触发政策违规，见 R-006）

**目标**：用修正版文案 v2 替换 3 条在投搜索广告（Search ad › Ad group 1 / 2 / 3）的标题与描述——删掉 "Grand Opening"，价格全部带时长。这是 D-004 的修正重发版；D-004 保持 BLOCKED 结案，不用再动它。

**背景**：D-004 的批准稿 v1 实测触发两项 Google Ads 政策违规，保存后广告"无法投放"，豆包已把 3 条广告还原为原文案（现均"符合条件"）。违规点：①标题 `4.9★ Rated Head Spa` 的 ★ 属"标点和符号"违规；②描述里写电话号码属"广告文字中包含电话号码"违规。v2 已针对性修正：删 ★、删电话句（电话走账号已有的电话素材 4379948777，不写进广告文字）、槽位补满 RSA 上限 15 标题 / 4 描述。**v2 已由 Steven 于 2026-12-03 批准。**

**价格 source of truth**：https://selahheadspa.com/services —— Signature Soothing Head Spa：$58 / 45min · $65 / 60min。任何价格必须带时长。

**执行顺序**：巡检发现后立即做（本任务就是自动巡检的实测：不靠 Steven 传话）。

**步骤**：
1. 逐条广告先抄改前状态：所属广告组、全部标题/描述（原样）、**每条的固定（pin）设置**、广告效力。
2. 把 3 条广告的标题/描述替换为下面同一套 v2（只换文案）。

   **Headlines（15 条）：**
   1. Selah Head Spa Richmond Hill
   2. 45-Min Head Spa | $58
   3. 60-Min Head Spa | $65
   4. Japanese Head Spa Toronto
   5. Scalp Treatment Near Me
   6. Book Online Today
   7. 4.9 Rated Head Spa
   8. Deep Scalp Cleanse & Massage
   9. Relieve Stress & Tension
   10. Professional Head Spa Near Me
   11. Best Head Spa in Richmond Hill
   12. Professional Scalp Massage
   13. Relaxing Head Spa Treatments
   14. Hair And Scalp Spa Near Me
   15. Soothing Scalp Cleansing

   **Descriptions（4 条）：**
   1. Signature Soothing Head Spa: $58 for 45 min or $65 for 60 min. Book online today.
   2. Deep scalp cleanse, acupressure massage, hair mask & neck/shoulder massage included.
   3. Rated 4.9 stars in Richmond Hill. Open daily 10AM–11PM.
   4. Natural scalp treatment designed to nourish and rejuvenate your scalp and hair.

   固定设置：新文案默认不固定任何条目；如果替换过程会连带清除某条**保留标题**原有的固定设置，先停下在结果里写明，不要自作主张重设（D-004 还原时丢过 pin，这次先抄再改就是为了防这个）。
3. **保存后如果再弹任何政策违规：立即把该条广告还原为改前文案，报 BLOCKED 并把违规原文逐字抄回——不许自行改字眼、删词或换说法绕过审核。**
4. 全部保存成功后，逐条读回改后的标题/描述、固定设置、广告状态（应为"符合条件"）和广告效力，原样抄进结果。

**期望输出**：
1. 改前：3 条广告各自的标题/描述 + 固定设置 + 广告效力。
2. 改后：3 条广告各自的标题/描述（原样）+ 广告状态 + 广告效力。
3. 有没有触发政策提示？有就逐字抄出，并说明是否已还原。
4. **计划外动作声明**：只授权改这 3 条广告的标题/描述；除此之外改了任何东西都要逐项声明。

**边界**：只改这 3 条搜索广告的标题/描述。预算、出价、关键词、最终到达网址、显示路径、素材资源、广告/系列启停状态一律不动。展示广告（book Display）不在本任务内，不要碰。文案只能用上面批准的 v2，不得增删改任何一条。

---

## D-007 · 状态：DONE（2026-12-03 16:35，展示广告文字已换批准文案、无政策违规、状态符合条件，见 R-007）

**目标**：修复展示广告（book Display › Ad group 1，自适应展示广告）的文案——删掉 "grand opening"，改掉错误的 "$58/hr"，价格全部带时长。只改文字字段，图片/徽标/视频等素材一律不动。

**背景**：豆包在 R-004、R-006 两次指出这条展示广告仍带问题文案（原样）：
- `Relax Your Mind and Scalp with Japanese Head Spa in Richmond Hill – Book Now for $58`
- `Enjoy a relaxing spa session for just $58/hr. Limited-time grand opening deal!`
问题：①"grand opening" 已过期；②"$58/hr" 是错的——$58 是 45 分钟的价格，不是每小时；③价格没带时长。**Steven 于 2026-12-03 批准修复并上板本任务，下面文案由 Muse 拟定（政策安全版：无 ★ 符号、无电话号码、无 grand opening）。**

**价格 source of truth**：https://selahheadspa.com/services —— Signature Soothing Head Spa：$58 / 45min · $65 / 60min。任何价格必须带时长，禁止 "$58/hr" 这类写法。

**执行顺序**：巡检发现后立即做。

**步骤**：
1. 先抄改前状态：这条展示广告的全部文字字段（短标题、长标题、描述、商家名称），逐字原样；同时记录图片/徽标素材的数量与名称（只记录，不动），以及广告状态与效力。
2. 把文字字段替换为下面的批准文案（按字段类型对号入座；槽位比文案多时，多出的槽位清空；槽位比文案少时，按顺序优先保留排在前面的）：

   **短标题（每条 ≤30 字符）：**
   1. Selah Head Spa
   2. 45-Min Head Spa | $58
   3. 60-Min Head Spa | $65
   4. Japanese Head Spa
   5. Book Online Today

   **长标题（1 条）：**
   - Signature Japanese Head Spa in Richmond Hill — $58 for 45 Min or $65 for 60 Min

   **描述（每条 ≤90 字符）：**
   1. Signature Soothing Head Spa: $58 for 45 min or $65 for 60 min. Book online today.
   2. Deep scalp cleanse, acupressure massage and hair mask in Richmond Hill.
   3. Rated 4.9 stars. Open daily 10AM–11PM in Richmond Hill.

   **商家名称**：保持原样（Selah Head Spa），不改。
3. **保存后如果弹任何政策违规：立即还原为改前文案，报 BLOCKED 并把违规原文逐字抄回——不许自行改字眼绕过审核。**
4. 保存成功后读回：全部文字字段（原样）、广告状态（应为"符合条件"）、广告效力，原样抄进结果。

**期望输出**：
1. 改前：全部文字字段（原样）+ 图片/徽标素材清单（只名称数量）+ 状态/效力。
2. 改后：全部文字字段（原样）+ 状态 + 效力。
3. 有没有触发政策提示？有就逐字抄出，并说明是否已还原。
4. **计划外动作声明**：只授权改这条展示广告的文字字段；除此之外改了任何东西都要逐项声明。

**边界**：只改 book Display › Ad group 1 这一条展示广告的文字字段（短标题/长标题/描述）。图片、徽标、视频素材不许增删替换；预算、出价、关键词、最终到达网址、受众、广告/系列启停状态一律不动。搜索广告（D-006 已改完）不要碰。文案只能用上面批准的版本，不得增删改任何一条。
