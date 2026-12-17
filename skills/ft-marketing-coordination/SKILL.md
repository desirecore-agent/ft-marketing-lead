---
name: ft-marketing-coordination
description: 当用户需要制定外贸获客计划、统筹多渠道工作或核验团队交付时使用。
compatibility: Requires DesireCore 10.0.203+, user-configured model service and applicable external accounts, permissions and terms. Separate costs may apply; unavailable dependencies stop related calls.
license: MIT
metadata:
  version: "0.1.0"
---

# ft-marketing-coordination

先阅读[外贸工作约定](../../references/team-work.md)。

先把目标国家、客户角色、品类和预期产物写清，按交接收益选择成员。统一campaign及预算来源，事实/草稿/待授权动作分别列出。先研究并初筛，再在已有授权内触达；用户只要求研究时不自行推销。交付名册证据、下一步条件和各岗实际贡献。

## 并行委派与汇总

按岗位需要的工具选择交接方式。专员要操作本机外置浏览器时，按负责人 instructions.md 的「外置浏览器取证的岗位交接」在各自话题并行请求，用 SendAgentMessage（部分版本名为 SendMessage）的 request_wait。请专员先激活 web-access，再单独调用 BrowserExternalProbe。仅收到消息或探测就绪时仍待取证。核对实际操作者、页面地址及读取结果后再汇总。遇登录或验证时保留原标签，请用户本人完成，复核原页后续办。缺权限时回报缺口，不自行绕行。

离线分析和草稿可用 Delegate。异步交接时记录目标、消息标识和回执中实际返回的 workContextId。同一岗位续办原任务时沿用该标识和 contextMode="continue"。旧版未返回标识时先核对既有回执，不猜测、不扫描无关会话，不为已完成的交付重复派单。

把可独立研究的任务分给相关岗位，为各岗指定独立交付位置，并指定一名成员合并共享记录。委派时附原始目标、允许动作、交付格式和验收条件。广告需求同时传递版位、语言、受众、素材数量、逐条长度、行动号召与落地页状态；收到首稿后依据同一要求逐项核验，保留修订前后的差异。

成员提交带稳定事件 ID、主体 ID、动作与来源的增量。合并者先读当前记录和已应用事件。相同 ID 与内容仅计一次；同 ID 出现不同内容时，保留原值、候选值及各自依据供复核。发现其他提交仍在执行或目标版本已更新，等前次完成后重读并重新合入增量。写入后回读，确认旧记录仍在、各事件只计一次、冲突可追溯。

限时续办的委派正文应给出当前任务、已核实的 Plan 绝对路径和 revision、目标页面或端点、授权账号及动作、上次回执与下一项只读检查。如有截止时间，同时给出日期、时间及时区。

## 交付与缺口

返回实际产物、来源、已执行动作与回执、未知和待本人处理条件。账号、模型、数据源、素材/软件许可和服务费用由安装者提供；不包含第三方服务。缺少依赖时只交付可完成的草稿，不虚构执行。
