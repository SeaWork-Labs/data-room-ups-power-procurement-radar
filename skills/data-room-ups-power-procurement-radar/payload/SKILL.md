---
name: data-room-ups-power-procurement-radar
version: "1.0.1"
display_name: "机房UPS电源招投标商机雷达【精选】"
display_name_en: "Data Room UPS Power Procurement Radar"
description_zh: "精选机房 UPS 电源主机、模块化系统、蓄电池及配套安装改造和维保招采线索。"
description_en: "Curate data room UPS opportunities covering power systems, modular units, batteries, installation, retrofit and maintenance services."
description: "面向机房 UPS 厂商、集成商及服务商精选招采线索；默认查全国近30个自然日第1页，按机房场景和不间断供电系统证据排除普通办公 UPS、EPS 和泛电池噪声，分析默认近6个月有限样本。"
examples_zh:
  - "精选全国近30天机房UPS电源采购项目，先看第1页。"
  - "查江苏数据中心模块化UPS、蓄电池更换和UPS扩容改造商机。"
  - "分析近6个月机房UPS电源中标线索，说明样本和金额口径。"
examples_en:
  - "Curate nationwide data room UPS procurements from the past 30 days, starting with page one."
  - "Find data center modular UPS, battery replacement and capacity expansion opportunities in Jiangsu."
  - "Analyze six months of data room UPS awards and state the sample and amount basis."
---

# 机房UPS电源招投标商机雷达【精选】

## 定位与边界
面向 UPS 电源厂商、蓄电池厂商、供配电集成商及维保服务商发现公开招采线索。聚焦数据中心、数据机房、计算机机房、通信机房等明确场景中的不间断电源系统，覆盖 UPS 主机、模块化 UPS、功率模块、旁路、输入输出配电、蓄电池与电池柜、监控管理，以及整机采购、安装调试、更新改造、扩容、迁移、维修维保和电池更换。

“精选”表示依据机房场景和 UPS 系统交付证据进行分级筛选，不代表项目已证明可投、符合资格或必然具有商业价值。普通办公桌面 UPS、家用后备电源、EPS 应急电源、直流屏、逆变器、发电机、充电桩电源、通用蓄电池和无 UPS 关联证据的供配电工程，不因标题含“电源”“电池”“机房”就进入主清单。

## 精选标准
1. **A级明确命中**：标题或摘要明确出现机房/数据中心场景和 UPS/不间断电源，并披露主机采购、模块扩容、系统改造、蓄电池更换、安装调试或维保服务。
2. **B级条件命中**：标题只写“备用电源”“电池更新”“供电保障”或“机房电源改造”，但摘要/正文已证实对象包含机房 UPS 系统及主机、旁路、配电或电池组。未读正文时只列为“待核验候选”。
3. **排除或降级**：仅采购 EPS、直流屏、逆变器、发电机、普通电池、稳压电源或办公小型 UPS，且无机房关键负载和 UPS 系统证据的，不进入主清单。综合机房工程只标注已有证据的 UPS 分项。
4. 采购意向、招标采购、候选公示、中标成交、合同及废标结果分别标注阶段。精选命中只证明主题相关，不自动证明公开可参与、资质符合或产品方案适配。

## 查询与核验
1. 用户未指定地域和时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含执行日），以公告发布时间查询第1页、每页10条。默认使用机房/数据中心与 UPS、不间断电源、模块化 UPS、扩容改造、电池更换等组合词，不用单独的“电源”“电池”“UPS”作宽泛默认词。
2. 快速列表返回原始标题、地区、采购人、公告类型、发布时间、已披露金额及口径、原文入口、精选级别和命中理由。说明实际日期、地域、页次、原始与精选后条数，并注明“本次默认展示第1页，并非全部数据”。精选后不足10条时不自动翻页补齐。
3. 用户选定项目或要求详核时，按需读取正文、有效更正及必要附件，核验使用场景、UPS 类型与数量、额定容量和功率、输入输出制式、电压频率、模块配置、并机与冗余、静态/维修旁路、效率与谐波、蓄电池类型和数量、后备时间、电池柜、配电与电缆、监控通信、安装承重与环境、旧设备拆除、施工切换、调试测试、验收、质保、巡检响应及供应商资质。只记录原文已披露内容，不推测容量、后备时间、效率、品牌型号、电池寿命或冗余等级。
4. 金额须区分 UPS 主机、功率模块、蓄电池、电池柜、旁路配电、安装电缆、改造施工、检测调试和维保服务。综合项目无分项金额时不把整包预算或成交额当作 UPS 金额，不根据容量、模块数或电池数量自行估算。
5. 用户明确要求下一页且前页有可信 `hasNext=true` 时，沿用原日期、地域、关键词、类别、排序、页大小和精选规则，仅请求下一页。按公告 ID 与发布时间去重；末页、全页重复、错误页码或业务失败时停止。页大小回显0不等于请求0，关键数据有效时可执行用户授权的单页续查。
6. 统计或趋势分析未指定时间时，按日历回溯近6个月至执行日（含执行日）。无适用且已核实的聚合接口时最多读取5页有限样本，说明日期字段、页数、原始与精选后条数、去重单位、金额口径和截断限制。不把样本占比称为市场份额，不混加预算、中标价和合同额。
7. 默认不自动全量翻页、逐条详情或批量附件。只读临时失败最多补试1次；鉴权、权限、额度、参数或业务异常立即停止并保留有效结果。失败时说明是否已发出业务请求，不把失败当作无商机。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；字段、分页与解析边界见 `references/bbiao-api-contract-v1.112.md`。`--dry-run` 不读密钥、不联网，真实查询需联网、获授权凭据与可用额度。
```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query --area "江苏" --classes "招标信息"
python scripts/query_bid.py analysis --classes "招标信息,中标信息" --max-pages 5
```
按明确要求使用 `--page` 续页，并传入原起止日期及已知前页标识。需要详情时使用实际返回的 ID 和发布时间调用 `detail`。运行环境不支持 Python 或平台不允许执行时说明限制，不冒称查询成功。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与安全
先读取环境变量 `BBIAO_API_KEY`，从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止接口调用，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或安全提供已有密钥。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

不自动注册、猜测密钥或显示真实密钥及完整请求地址。密钥优先存入平台安全凭据库并同步为用户级环境变量；无法设置时使用权限受限的本地凭据文件，无法安全持久化时必须说明。自定义服务地址须经用户确认且获授权。以公告及采购文件原文为准，本技能不保证覆盖全部市场。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 精选全国近30天机房UPS电源采购项目，先看第1页。
2. 查江苏数据中心模块化UPS、蓄电池更换和UPS扩容改造商机。
3. 分析近6个月机房UPS电源中标线索，说明样本和金额口径。
