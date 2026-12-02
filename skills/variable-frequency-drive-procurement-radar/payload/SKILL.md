---
name: variable-frequency-drive-procurement-radar
version: "1.0.0"
display_name: "变频器招投标商机查询"
display_name_en: "Variable Frequency Drive Tender Search"
description_zh: "查询变频器招投标线索，按公告区分变频器整机、配件和运维。"
description_en: "Find variable frequency drive tender leads and distinguish variable frequency drives, spare parts and maintenance using source notices."
description: "查询变频器招投标公告和结果，区分变频器整机、配件与加工服务；默认全国近30个自然日第1页，按需核验，分析默认近6个月有限样本。"
examples_zh:
  - "查全国近30天变频器采购公告，先看第1页。"
  - "查江苏变频器项目，区分变频器整机、配件和运维。"
  - "分析近6个月变频器采购公告的地区分布，说明样本范围和限制。"
examples_en:
  - "Find nationwide variable frequency drive procurement notices from the past 30 days, starting with page one."
  - "Find variable frequency drive projects in Jiangsu, distinguishing variable frequency drives, spare parts and maintenance."
  - "Analyze the regional distribution of variable frequency drive procurement notices over six months, stating sample limits."
---

# 变频器招投标商机查询

## 定位与边界
面向变频器制造、销售、配套及维修企业查询招采线索。依据公告区分变频器整机、系统或设备项目中的变频器分项、功率模块、控制板、散热风扇等单独部件，以及安装调试和维修服务；单独部件、服务或其他整套设备不能直接认定为变频器整机采购。变频控制柜、变频改造项目须核验是否包含变频器及实际采购范围；光伏逆变器等其他电力变换设备不能仅凭名称认定为目标，信息不足标待核验。综合项目整包金额不冒充分项金额。采购意向是早期线索，候选公示及成交结果不等于开放投标。

## 查询与核验
1. 优先处理用户指定材料或链接，不自动扩大检索。普通查询未指定地域、时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含当日），以公告发布时间查询第1页、每页10条。使用 `变频器` 初筛，按用户指定业务、地区及排除项调整；关键词不保证相关性或完整覆盖，未使用这些关键词的变频器项目可能遗漏，宽泛的设备名称也可能命中非目标项目，用户授权后调整关键词。依据已核实接口和任务选择公告类别，按接口实际支持和权限选择采购意向等分类，不默认拆分多次请求。
2. 先用列表已有字段呈现原始标题、地区、采购人、公告类型、发布时间、金额及其口径、原文链接、匹配依据、采购阶段及已证实的变频器整机、零部件、系统集成、研发、运维或综合项目设备分项标签。字段不足标“待核验”，未读正文不写“公告未披露”。说明实际地域、起止日期、日期字段、类别、页码、返回及筛选后条数，并说明“本次默认展示第1页，并非全部数据”，不为凑数自动续页。首页日期集中时说明其为窗口内最新记录，不代表窗口内只有当天数据。
3. 用户选定项目或要求资格、截止和范围核验时，按需读取正文、有效更正及必要附件，核对应用场景、采购范围、整机与部件类别、型号数量、输入电压和相数、输出功率及电流、频率范围、控制方式、通信接口、配套电机及兼容性、安装尺寸、防护和散热要求、技术标准、交付期限、验收、质保、预算口径、资质及关键节点。仅在原文披露且适用时记录，不自行预设品牌、性能参数、认证或资质。已读正文确未披露才写“公告未披露”，未读或有疑点写“待核验”。不得仅凭标题认定资格、技术匹配或有效报名；行动前重新核验最新公告。
4. 用户明确要求下一页且前页有效并有可信 `hasNext=true` 时，沿用原日期、地域、关键词、类别、排序、页大小及过滤规则，仅请求下一页；以公告 ID 和发布时间与已知记录去重，报告原始、重复及新增条数，无前页标识说明去重缺口。末页、全页重复、错误页码、无效记录或业务失败时停止。页大小回显0不等于请求0，关键数据有效时允许主动单页续查，但不代表自动批量完整性已确认。
5. 统计或趋势分析未指定时间时按日历回溯近6个月（含当日；目标月无对应日取月末），优先使用适用且已核实的聚合接口，否则最多读取5页有限样本。说明实际日期、日期字段、页数、条数、筛选、去重单位、金额口径及截断限制；只称样本分析，不将公告数当项目数、样本占比当市场份额或混加预算、中标额与合同额。本次默认分析近6个月，不代表平台只有6个月历史，覆盖、权限及额度以实际为准。
6. 默认不自动全量翻页、逐条详情或批量附件。只读临时失败最多补试一次；鉴权、权限、额度、参数或业务异常停止并保留有效结果。用户明确全量或扩展时说明额度与限制，再依授权执行；不自动联系、投标、订阅或购买。失败说明原因、是否发出业务请求与下一步，不把失败当空结果；最多给1—2项贴合任务的下一步。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；字段与限制见 `references/bbiao-api-contract-v1.112.md`。从技能目录运行示例并按实际条件替换；`--dry-run` 不读密钥、不联网，真实查询需要联网、获授权凭据与额度。
```text
python scripts/query_bid.py query --keyword "变频器" --classes 招标信息 --dry-run
python scripts/query_bid.py query --keyword "变频器" --classes 招标信息
python scripts/query_bid.py analysis --keyword "变频器" --classes 招标信息,中标信息 --max-pages 5
```
仅请求必要数据；按明确要求使用 `--page` 续页，按脚本帮助传入已知前页标识。需要详情时按实际返回的 ID 和发布时间调用 `detail`。组件直接读取进程环境变量及 Windows 用户环境变量，不直接读取凭据库或本地凭据文件；使用其他安全存储时须由运行平台安全注入进程环境变量，否则说明接入限制。运行环境不支持 Python 或平台不允许执行时说明限制，不冒称查询成功。深度核验时，原文有披露才记录变频器类型、型号数量、输入电压及相数、输出功率和电流、频率范围、控制方式、通信接口、配套电机兼容性及防护散热要求、配套设备、安装调试、培训、验收、质保及售后要求，不假定其适用于每个项目。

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
先读取环境变量 `BBIAO_API_KEY`，从 `BBIAO_SERVER_URL` 读取服务地址，默认 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止接口调用，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或安全提供已有密钥；可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不自动注册、猜测密钥或显示真实密钥及完整请求地址；优先安全凭据库并同步用户级环境变量，不能设置时用权限受限的本地凭据文件，无法安全持久化要说明。不可将普通会话记忆当安全存储。自定义服务地址须确认可信且获授权。以公告原文及采购文件为准，记录来源和链接，不保证覆盖全部市场。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天变频器采购公告，先看第1页。
2. 查江苏变频器项目，区分变频器整机、配件和运维。
3. 分析近6个月变频器采购公告的地区分布，说明样本范围和限制。
