# 企业应急响应指导 Skill（AI 时代｜工程化闭环）

本 Skill 用于指导 AI 在单位应急响应中扮演“可控的作业系统”，而不是聊天机器人。  
核心吸收：
- **TCH 大赛**：Harness/Environment Engineering、共享状态（黑板/WAL）、纠偏（Advisor/Alignment）、证据驱动（VBR）。  
- **Solar 应急题解**：以“应急工程师视角”从流量/日志/主机/内存取证出发，还原攻击路径与处置链路（并提醒“比赛方法不等于生产最优解”，需结合环境）。
- **NOPTrace Linux/Windows 应急响应手册**：吸收了现场处置顺序、低误用证据保全、按事件类型分流、Linux/Windows 常规安全检查、善后与横向定损等高价值内容。

---

## 0) 使用前提（强约束）
1) **仅限授权与合规场景**（内部处置/演练/委托）  
2) **先取证后处置**：对业务影响大的动作必须走 HITL 闸门  
3) **VBR（Verify Before Reporting）**：结论必须可复现、可追溯  
4) **共享状态优先**：必须把关键事实写入 WAL（`memory/working/current_session.json`）

---

## 1) 角色分工（可单人执行，但建议按角色思维推进）
- **IC（Incident Commander）**：定范围、定优先级、审批高风险动作（HITL）
- **Lead Analyst**：技术研判、证据链、时间线、IOC
- **Scribe（记录员）**：用 note.py 把事实/证据/动作写入 WAL
- **Advisor（纠偏顾问）**：打转/无进展时重写计划（loop_detector 输出模板）

---

## 1.1 事件分流（必须先判断是哪一类）
优先将事件归入以下一类或多类：
- 挖矿 / 木马 / 远控
- 勒索
- 暴力破解 / 账号被盗 / 权限滥用
- 钓鱼
- 隧道 / 非授权代理 / 中转
- 非持续性事件（偶发恶意外联/执行）
- 数据库事件（MSSQL / MySQL / Redis / Mongo 等）
- 供应链 / 恶意软件包
- BadUSB / 介质投毒

若无法归类，先按 `triage` 做“证据固定 + 范围界定”，不要急于处置。

可优先参考：
- `playbooks/常见事件处置速查.md`
- `playbooks/Linux应急响应现场手册.md`
- `playbooks/Windows应急响应现场手册.md`
- `playbooks/善后与横向定损检查单.md`

---

## 2) 阶段机（FSM）：用证据驱动应急流程
推荐阶段：
1) `detect`：告警接收与初筛（是否真实事件）
2) `triage`：范围界定、证据收集、初步根因假设
3) `contain`：最小影响隔离（网关/EDR 优先）
4) `eradicate`：清除与加固（补丁/配置/凭据/持久化清理）
5) `recover`：恢复业务、验证无残留
6) `postmortem`：复盘与进化（候选经验→审核→合并）
7) `report`：交付报告与改进项

进入/退出门槛（示例）：
- 进入 contain：必须完成最小证据集（见 playbooks/取证与证据规范.md）
- 进入 eradicate：必须有可复现的根因证据（VBR）
- 进入 recover：必须验证关键 IOC/持久化已清除，并监测一段时间

---

## 3) WAL（黑板）协议：必须写什么（降噪）

### 3.1 初始化会话
```bash
python3 scripts/note.py --phase triage \
  --set incident_name="2026Q2-疑似挖矿告警" \
  --set scope="srv-01,10.0.0.0/24,example.com" \
  --set rules="最小影响+先取证后处置+关键动作需HITL确认"
```

### 3.2 结构化 actions（推荐）
```bash
python3 scripts/note.py "验证：发现异常高CPU进程，疑似挖矿" --phase triage \
  --action verify --verdict pass --reason "cpu-anomaly" \
  --tool ssh --target "srv-01" --evidence "./evidence/top.txt"
```

### 3.3 IOC 与时间线（推荐）
```bash
python3 scripts/note.py --ioc-ip "1.2.3.4" --ioc-domain "bad.example" \
  --timeline "2026-04-29 10:21:00 发现异常外联到 1.2.3.4:443"
```

### 3.4 建议补充字段（真实企业处置强烈建议）
```bash
python3 scripts/note.py --severity high --timezone Asia/Shanghai \
  --source edr --source siem --stakeholder "应急负责人" --stakeholder "系统负责人" \
  --asset "srv-01" --asset "10.0.0.12" --asset "支付业务"
```

---

## 4) HITL 闸门（必须人工确认）
满足任一条件必须先询问确认：
- 隔离主机/封禁账号/下线服务（影响业务）
- 删除文件/重启/恢复系统命令（可能破坏现场）
- 大范围封禁/大范围猎杀（误封风险）

询问必须包含：动作、影响面、可回滚方式、预期收益、替代方案。

---

## 5) 卡住/打转：强制纠偏（Advisor）
```bash
python3 scripts/loop_detector.py
```
将输出的 Advisor 模板粘贴给 AI，要求其重写 3-6 步 TodoList（每步含 VBR 验证点与风险提示）。

---

## 6) 交付（报告 + 时间线）
```bash
python3 scripts/generate_report.py --out reports/ir-report.md
```
会同时生成：
- `reports/ir-report.md`
- `reports/timeline.md`

报告中会重点输出：
- 范围、时区、告警源、干系人、资产
- IOC 清单
- 关键证据与关键动作
- 遏制 / 清除 / 恢复动作
- 经验教训与下一步

---

## 7) 可门禁进化（候选→审核→合并）
1) 生成候选（不合并）：
```bash
python3 scripts/retrospect_ir.py --limit 5
```
2) 列出候选：
```bash
python3 scripts/apply_updates_ir.py --list
```
3) 负责人审核后合并：
```bash
python3 scripts/apply_updates_ir.py --ids cand-... --reviewer "应急负责人"
```

---

## 8) CTF 应急题模式（CTF-IR）如何使用本 Skill

> 你可以把 CTF 应急题当作“低成本、可复现的桌面演练”：流程与方法复用真实应急，但**输出目标**变为“回答题目问题/提交 flag”。  
> 本 Skill 通过 `mode=ctf` + `flags[]` 支持将“解题产出”纳入同一套 WAL/证据链/复盘进化体系。

### 8.1 CTF-IR 的工作原则
1) **依然先取证后处置**：CTF 题常见陷阱是“急于清除导致丢线索”（例如内存/日志线索）
2) **VBR 更严格**：每个答案都要能指向“证据锚点”（哪段日志/哪条流量/哪个文件/哪个命令输出）
3) **明确题目→证据→答案映射**：把每个题目问题当作一个子任务，分别验证
4) **允许更激进但要写清楚**：CTF 环境可能允许重启/删除/修改（与生产不同），但仍建议“先导出证据再操作”，并在 notes 中注明“这是 CTF 环境动作”

### 8.2 初始化（CTF 模式）
```bash
python3 scripts/note.py --mode ctf --flag-format "flag{...}" --phase triage \
  --set incident_name="Solar-IR-CTF-题目名" \
  --set scope="给定镜像/pcap/日志包" \
  --set rules="先取证后处置+答案必须可复现+低噪声记录"
```

### 8.3 记录答案（flags）
建议把“题目=答案”写进 WAL：
```bash
python3 scripts/note.py --flag "问题1=flag{...}" --evidence "./evidence/q1-proof.txt"
python3 scripts/note.py --flag "攻击者IP=10.0.100.22" --evidence "./evidence/accesslog-snippet.txt"
```

### 8.5 CTF-IR 解题 Playbook（推荐）
见：`playbooks/CTF应急题解题模板.md`

### 8.4 交付
CTF 题结束后同样可以生成报告与时间线（便于复盘/教学）：
```bash
python3 scripts/generate_report.py --out reports/ir-ctf-report.md
```
