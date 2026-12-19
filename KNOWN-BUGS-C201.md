# Z6III C2.01 已知问题与修复状态（公开协作版）

适用对象：**Nikon Z6III、C2.01、Fenestra**。本文不对其他机型作兼容声明。

源码基线：公开仓 `main` 的 `a5a5944`（对应 `r4f-integrity` 源码快照 `2633065`）。

证据口径：当前结论来自对该基线的静态源码核对及既有宿主测试边界；**本文不代表 QEMU、真机菜单、编码、显示、USB 或实体卡验收已经通过**。任何内容都不构成写卡、写 Flash/NVM 或启动 QEMU 的授权。

状态用语：

- **已合入**：已在当前公开基线中。
- **独立补丁已就绪**：有可审阅、可独立移植的补丁，但尚未合入当前基线，也尚未完成本文要求的 QEMU/真机验收。
- **草案**：根因和改动方向已明确，尚未形成可独立合入的完整补丁。
- **待决策**：存在不止一种合理产品语义，必须先确定契约再编码。

## 总览

| 项 | 现象 | 当前 `a5a5944` | 独立补丁状态 |
|---|---|---|---|
| A | 选择 S-Log3 / Log3G10 被静默拒绝或仍显示 N-Log | 未修复 | 核心迁移仅草案；显示部分有独立补丁，依赖 A |
| B | MiSans 能启用，但中文字形和行高约为预期的一半 | 未修复 | 外部已有修正生成器；公开仓缺少生成器、资产和字形度量验收 |
| C | 只打开“调试桥”后，WinUSB `0x95E0` 仍返回 `0x2005` | 未修复 | 有草案，需先决定 feature 开关是否等价于启用 USB endpoint |
| D | 父页/i-menu 或 LV 徽标仍显示 N-Log | 未修复 | 独立显示补丁已就绪但未合入；必须先完成 A |
| E | ProRes HQ / 422 / LT / Proxy 的文件页确认与原厂不一致 | 未修复 | 历史混合改动仍含无关内容且需重构，不能整包移植 |
| F | N-RAW 切画质后剩余录制时间不变 | 未修复 | 外部有实现和测试记录，但在当前公开仓不可解析，未达到可合入状态 |
| G | 选择 2.39:1 / 65:24 会写出非法 ImageFrame 并可能导致相机卡死 | 未修复 | fail-closed 止血方案简单明确；路线 B 仅有设计，无实现 |
| GATE | `GATE.CFG` 可能未落盘，重启后设置丢失或被错误恢复 | 未修复 | 持久化与失败关闭补丁为草案；具体失败系统调用尚待定位 |

---

## A. 选择 S-Log3 / Log3G10 被拒绝，或界面仍显示 N-Log

### 现象

在 `0x117` 选择 S-Log3 或 Log3G10 后，真机上选择可能被静默拒绝，菜单仍停在 N-Log；即使编码状态已写入，父页、文件摘要或 LV 徽标仍可能显示 N-Log。

### 根因与源码证据

1. 选择入口在应用失败时直接返回：
   - `src/platform/z63_c201/menu.c:396-411` 调用 `fx_z63_item51_apply_log_type()`，失败时不提交状态、不刷新页面。
2. Log 类型应用要求所有代码槽和两个 cave 页都可写：
   - `src/platform/z63_c201/item51_runtime.c:7-30` 先调用 `z63_log_type_apply_io()`；非零时在 `:23-24` 直接返回，尚未执行状态选择 `fx_z63_item51_select_log_type()`（`:25`）。
   - `src/platform/z63_c201/assets/log_preload.c:71-83` 列出 10 个代码槽，`:395-427` 在写入前检查 cave 和每个代码槽的 `writable()`。
   - `src/platform/z63_c201/resources.c:76-80` 将该检查委托给 `fx_card_boot_code_writable()`。
   - `src/card_boot_native.c:379-407` 要求页可 EL1 直写，或其只读物理地址位于 DDR；驻留 SPI NOR XIP 的代码页不满足该条件。
3. 安装器只迁移路由表中出现的代码页：
   - `src/card_port_install.c:105-134` 仅对 `fx_card_port_routes[]` 的页面执行 `fx_card_boot_ensure_ddr_copy()`。
   - `host/build_z63_card_port.py:188-193,513-521,626-646` 的运行时路由只包含 N-Log 降噪和 View Assist 四个目标，没有 `log.type` 页面。
   - `host/z63_item51_preimages.py:82-94` 只登记这些槽和 cave 的前像校验，不会迁移页面。因此全 RAM 的模拟环境不会暴露真机的 XIP 不可写问题。
4. 显示层还有独立缺口：
   - `src/platform/z63_c201/menu.c:365-387` 只是在扩展页内按 `item51.log_type` 选中自定义行；原厂 Log 文案 ID `0x30fc` / `0x30ff` 仍会落到 `:2190` 的原厂 N-Log 文本。
   - `src/platform/z63_c201/menu.c:2195-2201` 的字体路由只接管 Fenestra 自定义文本 ID，不接管上述原厂 ID。
   - 当前构建路由表没有 LV 徽标 producer、菜单标签替换或四种 Log 图标资源路由。

### 补丁就绪状态

- **核心路径未就绪**：当前公开基线没有可用补丁。最小改动是在安装路由页之前，把 Log 代码涉及的 6 个页面（8 个代码站点及 2 个 cave，共 24 KiB）迁移到 DDR，保持原有前像校验、TLB 失效和失败回滚语义。不要只放开可写检查。
- **显示路径部分就绪**：已有独立的 Log 标签与 LV 图标补丁，但尚未进入 `a5a5944`，也没有真机图形验收。它读取 `item51.log_type`，因此必须在 A 的值成功提交后才能生效。

### 验收重点

在 H.265 10-bit 与支持的 ProRes 路径分别验证 N-Log、S-Log3、Log3G10 的确认、关闭重开、父页/i-menu 摘要、LV fill/outline、失败回滚和 master off。先确认 `log_type` 已提交，再验证显示，避免把两个失败层混为一层。

---

## B. MiSans 中文字库能启用，但字形与行高偏小

### 现象

启用 MiSans 后菜单可正常进入，但汉字约为预期大小的 48.8%，基线和英文混排也随之缩小；图标字形没有同样缩小。

### 根因与源码证据

1. 已发布 HIF 的字形坐标和 advance 来自 `unitsPerEm=1000` 的 MiSans，却被没有按 `2048/1000` 归一化的旧转换器直接写入以 `em=2048` 解释的 HIF。结果是汉字 advance/bbox 约为基准的一半。
2. 当前公开基线没有可复现该转换过程的 `tools/ttf2hif.py` 或字体资产；本仓能核对的运行时缺口是：
   - `src/platform/z63_c201/assets/font_loader.c:124-179` 只检查 HIF 头、偏移、分段计数和范围，不校验 `unitsPerEm`、em、advance、bbox、基线或字高。
   - `src/platform/z63_c201/assets/font_loader.c:344-369` 将传入 HIF 原样放入持有块并发布指针/长度（`:355-356`），不做度量归一化。
   - `tests/check_zh_ui.py:114-137` 只检查 HIF 存在、大小上限、PUA 和码点覆盖，不检查字形尺寸、基线或英文混排宽度。

### 补丁就绪状态

- 外部修复线已有按目标 em 缩放 advance 与轮廓坐标的修正生成器，并用同一字体重新生成、核对字形尺寸的记录。
- 该修复**不在当前公开基线中**，且公开仓缺少转换器和字体资产，不能把“换一个 HIF 文件”当作公开源码补丁。
- 合格的独立补丁应同时包含：修正后的转换器、可重复生成的字体资产或生成步骤、字形度量断言，以及可选的运行时 HIF 度量校验。PUA 图标和既有码点覆盖必须保持不变。

### 验收重点

默认关闭、启用、关闭、再启用；固定截图中的中文高度、基线、英文混排与空格宽度；全部 UI 码点、PUA 图标和 24 项长度表；长简繁文案不得裁切。不要把旧版 Latin 指标当作逐字节复制目标，应验证视觉和度量契约。

---

## C. 打开“调试桥”后，WinUSB `0x95E0` 仍返回 PTP `0x2005`

### 现象

在 Fenestra 菜单打开“调试桥”后，WinUSB 发 `0x95E0..0x95E3` 仍可能收到 `0x2005`。`0x2005` 同时代表“原厂 lookup 回退”和“已命中新描述符但端点未启用”，只看响应码不能区分。

### 根因与源码证据

1. “调试桥”菜单项只切换扩展 feature：
   - `src/platform/z63_c201/menu.c:583-587,618,646` 走 feature gate 切换。
   - `src/platform/z63_c201/fenestra_gate.c:82-123` 的 `host_feature_arm()` 没有 `Z63_FEATURE_DEBUG_BRIDGE` 分支，只记录 armed mask（`:121`），不会启用 PTP endpoint。
2. 模块绑定成功也不等于 endpoint 已启用：
   - `src/platform/z63_c201/debug_bridge.c:763-788` 的 ATTACH 成功后明确保持 `enabled = 0`（`:782`）。
   - 只有收到 `FX_Z63_DEBUG_BIND_ENABLE` 才调用 `fx_ptp_enable(..., 1)`（`src/platform/z63_c201/debug_bridge.c:815-833`）。
   - 但 C2.01 Port 没有模块 UI 分发和刷新：`src/platform/z63_c201/port.c:113` 的 dispatch profile 全零，`:122` 的 flush 固定返回 `FX_CAPABILITY`，模块内的 “Enable USB debug” 行不能依赖当前 C2.01 UI 路径完成显式启用。
3. PTP 两层门控会共同产生 `0x2005`：
   - `src/platform/z63_c201/ptp.c:25-40,62-80` 在 master、feature、runtime words 或 Port 状态不满足时回退原厂 lookup/operations。
   - `src/platform/z63_c201/debug_bridge.c:60-68,730-740` 再次检查 master、`debug_bridge` feature、runtime words 和 `fx_z63_ptp_ready()`。
   - `src/ptp.c:73-83,126-132` 在 `ptp.enabled == 0` 时返回 `FX_PTP_CLOSED`。
   - `src/native_ptp.c:10-13,52,62` 把 `FX_PTP_CLOSED` 和 `FX_PTP_UNSUPPORTED` 统一编码成 `0x2005`。

### 补丁就绪状态

- **未就绪，待产品决策**：需要明确“打开调试桥 feature”是否等价于“立即启用 USB endpoint”。
- 若采用两层语义，必须为 C2.01 提供可触达的显式 Enable/Disable/Status 路径，并在 `ptp.enabled` 确认成功后才显示 Enabled。
- 若采用单层语义，应在 `host_feature_arm()` 增加 DEBUG_BRIDGE 分支，通过一个集中 helper 检查 master、runtime words、preimage 和 `fx_z63_ptp_ready()`，成功启用后再置 feature 状态；关闭、回滚、panic、detach 必须统一撤销。
- 历史混合改动中出现过绕过双层设计的本地启用 helper，但它与多个无关修复混在一起，不能整包 cherry-pick，也不能在未解决语义前视为就绪补丁。
- 跨重启场景依赖 GATE 项先修好；否则保存的 master/feature 状态不可靠。

### 验收重点

WPD 与 WinUSB 分别验证：默认 OFF、只开 feature、显式 enable、`GetDeviceInfo` 操作列表、64 B HELLO、只读 STATUS、关闭、撤销、重新连接。保留 lookup/preflight/execute、`ptp_ready`、`attached`、`enabled` 的分支证据；对外仍兼容 `0x2005` 时，内部诊断必须区分 CLOSED 与 UNSUPPORTED。

---

## D. 父页/i-menu 与 LV 徽标仍显示 N-Log

### 现象

H.265 或 ProRes 实际选择 S-Log3 / Log3G10 后，扩展页可能选中正确行，但返回父页、摘要或进入 LV 后仍看到 N-Log 文案/徽标。

### 根因与源码证据

- `src/platform/z63_c201/menu.c:365-387` 在自定义 `0x117` 页中用 `item51.log_type` 选择高亮行，但没有把当前 Log 类型投影到原厂文案。
- `src/platform/z63_c201/menu.c:2189-2201` 对原厂文本回退，并且字体 hook 只接管新增自定义 ID；原厂 N-Log 文本 ID 未替换。
- `host/build_z63_card_port.py:626-646` 的构建路由组装没有 Log 标签或 LV 徽标路由。
- 当前基线也没有把 `item51.log_type` 映射为 LV 图标资源 ID 的 producer。
- A 未修复时 `log_type_selected` 通常仍为 0，因此 D 的显示补丁单独合入只会读到 N-Log。

### 补丁就绪状态

- 独立 Log-HUD 补丁已就绪但未合入：增加菜单标签替换、LV producer、四种填充/轮廓 PNG 资源路由和 host 测试。
- 该补丁依赖 A 先让状态真正提交；在 A 合入前只能验证“能读取状态”，不能宣称真机选择流程已通过。
- 真机图形、外部预览路径和 i-menu 摘要归属仍待验收。

### 验收重点

在支持的 H.265/ProRes 路径切换三种 Log，检查父页/i-menu 文本和 LV 徽标；关闭、SDR/HLG、切照片、重开 gate 后恢复原厂。资源 ID、PNG 像素和真实显示需分开记录。

---

## E. ProRes 422 / LT / Proxy 文件页确认逻辑偏离原厂 `0x116`

### 现象

在 `0x116` 选择 ProRes HQ / 422 / LT / Proxy 后，确认动作被改道进入 `0x117` 色调页，而不是按原厂立即提交并返回；部分原厂行的独立确认/移动语义也被合并，导致档位看似选中但实际未生效，或不同档位行为互相污染。

### 根因与源码证据

1. `src/platform/z63_c201/video_native_menu.h:53-61` 把非 tone 页的 `0x2b8` / `0x2db` 事件从原厂直接确认改为 `0x403c2c5c` 并强制 `next = VIDEO_TONE (0x117)`，覆盖了原厂返回目标 `0x713`。
2. `src/platform/z63_c201/video_native_menu.h:63-76` 让 HQ 和新增 422/LT/Proxy 共用被改写的 action 表。
3. `src/platform/z63_c201/video_native_menu.h:82-89` 只保留两份 stock 事件模板，并把其他原厂行重绑到 `stock[0]` / `stock[1]`，丢失各行原本不同的 confirm/next 行为。
4. `src/platform/z63_c201/menu.c:1320` 给文件页传入的 pick 为 0；`video_file_entry()`（`:351-363`）只重画勾选，不提交。真正调用 `fx_z63_prores_apply()` 的只有 tone 页的 `video_pick()`（`:396-433`，应用在 `:415`）。
5. `src/platform/z63_c201/prores.c:70-117` 已有 apply/rollback/writer 切换逻辑；本次主因是 native 菜单事件的归属与确认，而不是 writer FourCC 表本身。

### 补丁就绪状态

- **有可提取草案，但不能整包合入**：历史提交混入 N-RAW、字体和调试桥改动。
- 独立补丁应只处理 `0x116`：恢复原厂 `0x2b8/0x2db` 直接确认和 `0x713` 返回，把文件页确认接到共享的 `video_confirm()`；保留 valid tone，提交 FileType=4 与 grade，并通知 stock UI。
- 不要继续把原厂 13 行折叠到两份事件模板；应为每一行复制各自的事件表，只重绑移动回调，保留各处独立 confirm/next。

### 验收重点

HQ、422、LT、Proxy 分类测试 `0x2b3/0x2cc` 与 `0x2b8/0x2db`，分别对比 stock/direct-confirm 与 tone 页；检查最终 FileType、grade、sample entry/FourCC、忙/未知 ID/writer 不可用时的拒绝和回滚，以及切换 codec 后是否残留上一档状态。

---

## F. N-RAW 切换画质后剩余录制时间不变

### 现象

切换 High/Fine/Normal/Basic 后，录制预算可能下降，但屏幕显示的剩余录制时间仍按原厂 High/Normal 常量计算。

### 根因与源码证据

- `src/platform/z63_c201/nraw.c:263-330` 只重写录制预算请求中的 factor index，并回写 stock budget 的字节数；没有重算剩余时间 UI 读取的行码率表。
- `host/build_z63_card_port.py:134-137` 的 `NRAW_ROUTES` 只有两个预算调用点，`:454-460` 也只校验这两个前像；`:687` 只注入预算函数 `0x40E67D0C`。
- 当前公开基线没有剩余时间行写点 `0x40D2225C` 的路由、没有 High/Normal 码率锚点缩放实现，也没有对应 host fixture。`docs/z63-nraw-tier.md:3-11,50-54` 明确该切片只覆盖预算门。

### 补丁就绪状态

- 外部实现线报告已包含 `0x40D2225C` 行存储门、N-RAW 30/20/15/10 档位映射、6K Open Gate 上限及多项宿主测试。
- 这些对象不在当前公开基线的可达历史内；公开仓无法解析或复现该补丁，且相关 R3D 分支尚未单独验收。因此状态记为**外部实现待复核，未合入，不能直接 cherry-pick**。
- 合格的独立补丁应只移植 N-RAW 所需行门：保留 46 行边界和原厂 fallback，按当前档位/租约/6K cap 重算 bps，仅重写该行 bps；非 N-RAW、master off、R3D 或未知类型保持 stock pass-through。若菜单选择回读不一致，还应同步原厂质量键。

### 验收重点

固定可用字节流分别测 6K/4K、各分辨率与帧率；验证 High/Fine/Normal/Basic 的可录时长顺序、达到 cap 时允许相等；记录实际行号、bps、budget、剩余秒数；测试 WLM SET/CLEAR、master off、切其他 codec 和 R3D 隔离。

---

## G. 选择 2.39:1 / 65:24 写出非法 ImageFrame 并可能导致卡死

### 现象

在照片画幅页选择 2.39:1 或 65:24 后，相机可能停在异常界面或死机；“选择值可回读”不能证明后续几何、预览、AF 或存储链路可用。

### 根因与源码证据

1. 原厂 `0x07000501 ImageFrame` 的合法值域是 `0/1/2/4/8`（FX、DX、4:3/5:4 槽、16:9、1:1），见 `src/platform/z63_c201/photo_tools.h:10-25` 的注释与枚举。
2. Port 又把不存在的 `3` 和 `6` 加入合法集合：
   - `src/platform/z63_c201/photo_tools.c:42-57` 的 `valid_area()` 接受 3/6，`custom_area()` 也包含它们。
   - `src/platform/z63_c201/photo_tools.c:153-161` 直接把值写入原厂设置并读回。
   - `src/platform/z63_c201/photo_tools.c:218-241` 接受 3/6 并最终调用 `write_verify_area()`。
3. 菜单把 3/6 暴露为新增行：
   - `src/platform/z63_c201/photo_menu.c:63-75,194-211` 绑定两个新增回调并把 descriptor 从 5 行扩为 7 行。
   - `src/platform/z63_c201/menu.c:1465-1468` 安装该扩展画幅页。
4. 没有任何配套的传感器窗口、ISO 尺寸、平面 stride、JPEG/HEIF/NEF 提交、LV 或 AF/touch 映射；`docs/z63-item51-photo-tools.md:50-64` 将五项全部列为未实现，并明确禁止部署到真机。
5. 静态固件分析还显示几何查询的两个分支对槽 3/6 返回空指针，而多个调用点未判空就读取偏移 `+8` / `+C`；另有独立尺寸表在槽 3 为零、槽 6 可返回与几何不一致的尺寸。具体死机调用栈仍未实测，不能把候选 PC 当已证实故障点。

### 紧急止血与路线 B

**先止血，再谈真裁切。**

止血补丁（独立且应优先）：

1. `valid_area()` 只接受 `0/1/4/8`，在 `fx_z63_photo_tools_select_area()` 顶部拒绝 3/6 并返回能力错误。
2. `fx_z63_photo_area_layout()` 不再追加 3/6 两行，恢复原厂 5 行和原厂回调语义。
3. 启动/回滚同步时，如果盘上残留 3/6，则写回已记录的合法 stock area；无法写回时必须显式报错，不得把 3/6 当合法状态继续启动。
4. 测试断言：所有菜单入口和恢复路径都不会向 `0x07000501` 写 2/3/6，残留值会回到合法 stock 值。

```text
路线 B：2.39:1 / 65:24 的真裁切方向
```

- 禁止给空槽补一个表项，也禁止全局替换几何 getter。先保留原厂 FX 读出与合法四槽，再在易失 RAM 中单独保存自定义比例。
- 第一条像素链只接受已经在 FX 的单张 SDR JPEG L；HEIF、NEF、RAW、连拍、DX、视频、放大和重入暂时全部拒绝自定义请求。
- 用同一个纯函数生成不可变 ROI 快照：generation、shot、base、完整有效区、相对半开矩形、各平面布局、可见尺寸、编码填充、显示变换及逆变换。每次查询/提交读取同一代，禁止修改全局表。
- 候选 ROI（以 6064×4040 有效容器为基底）：
  - 2.39:1：`(x=0, y=752, w=6048, h=2528)`，实际比例 `2.392405`。
  - 65:24：`(x=0, y=900, w=6048, h=2232)`，实际比例 `2.709677`。
  - 若必须严格比例，可牺牲水平视角改用 2.39:1 的 `5736×2400` 或 65:24 的 `5720×2112`。
- 所有边界先验证非零、`x+w` 和 `y+h` 不越界，再用 64 位交叉乘法比较比例。保留 Bayer 起点偶对齐、4:2:0 双轴偶数和 4:2:2 横向偶数；编码器内部填充不得写入可见区。
- 拍到最后一帧前保持该代租约；忙时拒绝改比例，释放后清除。gate off、前像变化、切视频、镜头强制 DX 时停止新请求，已有帧按原代完成。提交前失败撤销全部覆盖，提交后失败走取消/回收，绝不可混用两代尺寸。
- LV 使用同一 ROI 投影到实际取景矩形；AF 可选域是原厂有效域与 ROI 的交集；触控用显示反变换映射回 ROI，黑边不得产生事件。投影经过横竖屏、EVF/LCD 和黑边测试后，才允许开放单张入口。

### 补丁就绪状态

- **G fail-closed：草案就绪，尚未合入**，改动面小，应最先处理。
- **路线 B：设计就绪，无实现**；在 Q01–Q14 全部通过、且 LV/AF/touch 各有归属前，不得重新暴露 2.39:1/65:24。

### 路线 B 复开后的 QEMU 矩阵

| 编号 | 必须验证 |
|---|---|
| Q01–Q03 | 原厂前像漂移零安装；四合法槽 × L/M/S 查询逐字节同原表；非法旧值、门控切换与回滚不调用非法 setter、不死锁 |
| Q04–Q06 | 只读查询槽 3/6 返回 NULL 时夹具停止；两比例边界（2.39 行 752..3279、65:24 行 900..3131）拒绝零值与越界；非紧密 pitch、奇相位、短一字节、UV 平面正确且哨兵不变 |
| Q07–Q09 | JPEG 解码尺寸/首尾行/缩略图/回放一致；HEIF 网格与尾块无填充泄漏；NEF/RAW 首片拒绝，CFA、边界、目录和策略一致 |
| Q10–Q12 | LV 横竖屏、EVF/LCD 投影误差 ≤1 显示像素；AF 四角及跨边界聚焦；触控中心/边缘/黑边往返误差 ≤1 像素 |
| Q13–Q14 | 连拍、DX、视频、放大、重入拒绝自定义请求；取消、超时、资源不足、快速切换时每帧仅一代、资源归零、无部分覆盖 |

---

## 8. `GATE.CFG` 未可靠落盘与加载失败后的门控语义

### 现象

菜单中切换 master 或 feature 后，`GATE.CFG` 可能仍保持旧内容；重启后状态回到默认，或被上次不完整操作污染。界面显示 ON 不能作为落盘证明。

### 根因与源码证据

1. 保存路径忽略 `close` 结果且没有读回校验：
   - `src/platform/z63_c201/fenestra_gate.c:338-355` 以 flags `0x101`、attr `0` 打开/创建记录，写 20 B 后调用 close。
   - `:353` 明确丢弃 close 返回值；最终返回值只检查 write 的 `rc` 和 `written`（`:354`），既不 reopen，也不验证 20 B 内容、magic、mask 或 CRC。
   - 当前没有按 open/write/close/readback/cleanup 分段的返回记录，因此静态代码只能证明错误被吞掉，不能单独锁定一次现场失败是在挂载、open、短写、close 刷新还是文件属性。
2. 加载失败没有 fail-closed 地清除 enabled mask：
   - `src/platform/z63_c201/fenestra_gate.c:323-333` 的 v1 记录直接把 `enabled_mask` 设为 `UINT32_MAX`。
   - `core/extension_gate/z63_extension_gate.c:337-352` 在 `state_load` 返回错误时只把 master 设为 0，未清空 `gate->enabled_mask`。
   - `core/extension_gate/z63_extension_gate.c:261-272` 下次打开 master 时会按旧 mask 重新 arm；`:307-320` 在注册 feature 时也会预置对应 bit。
3. UI 丢失具体持久化结果：
   - `src/platform/z63_c201/menu.c:566-573` 忽略 master setter 返回值并固定返回成功。
   - `src/platform/z63_c201/menu.c:583-587` 把 feature setter 结果折叠成一个事件码，无法显示 `ERR_STORE` 与能力/完整性的差别。
   - `core/extension_gate/z63_extension_gate.c:220-231` 已能记录存储错误，但上层没有形成可观察的“运行态已变 / 持久化失败”双状态。
4. `attr=0` 只是待验证假设：现有启动日志路径使用相同形态的 open/write/close，因此不能仅凭参数差异断言它必然是根因。

### 补丁就绪状态

- **草案就绪，尚未合入**：
  - `host_state_save()` 必须保留并获得 open/write/close 三步状态；任何短写或 close 非零都返回 `Z63_GATE_ERR_STORE`。
  - 保存后以只读方式重新打开，读取恰好 20 B，校验 magic、master、mask 与 CRC 后再返回成功；诊断应保留失败阶段和返回码，不输出实体卡转储。
  - `gate_boot()` 在加载失败时同时清空 master 与 enabled mask（并撤销 armed 状态），禁止上次未经验收的 feature 在下一次打开 master 时自动恢复。
  - 菜单把运行态与确认落盘态分开；保存失败时回滚或明确显示失败，不得只翻转 ON 标记。
- 先通过虚拟文件系统定位失败步骤；只有在诊断证明需要时，才评估创建属性 `0x20` 或同目录原子替换。不要把手工删除启动 journal 当作修复。

### 验收重点

用可弃用的 exFAT 与 FAT32 镜像分别验证：已有 20 B 文件、首次创建、短写、写返回错误、close 返回错误、读回不一致、正常重启、故障退出、启动 journal 的创建/替换/挂载/读回/清理。每步记录真实返回码；不得使用实体卡或真实卡转储。

---

## QEMU 串行准入矩阵

以下仅是**准入门槛**，当前均未执行、未通过。每项必须在协调方明确安排隔离环境后串行运行，并保留输入、日志、截图或样片以及完整分支记录。

| 项 | QEMU 通过条件 |
|---|---|
| A 色调状态 | H.265 10-bit 与支持的 ProRes 分别切换到 N-Log、S-Log3、Log3G10；状态提交、重开、父页/i-menu、失败回滚与 master off 均符合契约 |
| B 字体 | 默认关闭与启停恢复正常；固定文字的字号、基线、行高、英文混排、PUA 和长度表通过；长简繁文案无裁切 |
| C PTP | WPD 与 WinUSB 分别验证默认 OFF、只开 feature、显式 enable、操作列表、64 B HELLO、只读 STATUS、撤销与重连；保留 lookup/preflight/execute 分支 |
| D 显示 | H.265 与支持的 ProRes 切换三种 Log；菜单标签、LV fill/outline、外部预览、SDR/HLG/切照片/gate 切换后恢复 stock |
| E ProRes | HQ/422/LT/Proxy 两类确认事件、FileType=4、grade、writer/sample entry 行为、未知 ID、忙、回滚及跨 codec 无残留 |
| F N-RAW | 6K/4K、各分辨率/帧率下可录时长分级、cap 相等边界、实际行/bps/budget、WLM SET/CLEAR、master off、R3D/其他 codec 隔离 |
| G 照片画幅 | 止血版确认所有入口从不写 2/3/6，旧值恢复 stock；四合法槽拍摄、LV、AF、无 watchdog。路线 B 复开版另跑 Q01–Q14 |
| 持久化 | 可弃用 exFAT/FAT32 镜像中完成已有/新建/短写/close 错误/读回校验/重启/故障退出/journal cleanup，且加载错误始终 fail-closed |

QEMU 通过不替代真实传感器时序、DMA、编码质量、真实显示或合焦验证；硬件项必须在具备对应观测条件后另行验收。

## 认领与提交指引

1. 先在公开 issue 或 PR 描述中声明：`认领项：A–G / GATE`、修改范围、依赖、计划测试。开始前确认 `main` 未推进且没有重复分支/PR。
2. 一项一个可审阅提交，禁止把字体、N-RAW、ProRes、Log 和持久化混成一个补丁。推荐拆分为：
   - G fail-closed：可最先独立完成。
   - GATE：持久化并明确 fail-closed 语义，C 的重启验收依赖它。
   - A 与 D：A 先提交状态，D 再合入显示；不要用一个显示补丁掩盖 A 的写入失败。
   - C：先确定 feature 与 USB enable 的产品语义。
   - E：只提取并重构 `0x116` 确认路径。
   - B：同时提交转换器、可复现生成步骤和度量测试。
   - F：先重新移植、编译和 host 测试 N-RAW 子集；R3D 单独认领验收。
   - G 路线 B：独立设计分支，完成 Q01–Q14 前不开放菜单。
3. 每个补丁必须给出：改动文件、根因对应行、前像/回滚策略、host 测试、仍需 QEMU 和仍需真机的边界。未知结果写“未验证”，不得用模拟结果替代硬件结果。
4. 禁止提交或引用：本机绝对路径、个人路径/用户名、固件镜像或固件文件名、整机 SHA-256、实体卡转储/填充镜像、协作代理名称或内部对话记录、二进制构建产物。
5. 提交前运行：

   ```sh
   python -B tools/check_public_export.py
   ```

   并额外扫描本机路径、用户名、固件文件名、整机哈希、实体卡转储与内部标识。两项都必须为 0 命中。
6. 未经明确授权，不运行 QEMU、不操作实体卡、不写 Flash/NVM、不推送构建产物，也不修改其他协作项。
