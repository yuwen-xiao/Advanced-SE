<style id="print-last-page-fix">
@media print {
  html.print-pdf .reveal .slides .pdf-page:last-child {
    page-break-after: auto !important;
    break-after: auto !important;
  }
}
</style>

<style id="unified-typography">
.deck-heading { font-family: 'Lato','SimHei','STXihei',sans-serif !important; font-size: 30px !important; line-height: 1.25 !important; }
.deck-body { font-family: 'Lato','STHeiti','SimHei',sans-serif !important; font-size: 26px !important; line-height: 1.45 !important; }
.deck-emphasis { font-family: 'Lato','STHeiti','SimHei',sans-serif !important; font-size: 28px !important; line-height: 1.4 !important; }
.deck-note { font-family: 'Lato','STHeiti','SimHei',sans-serif !important; font-size: 20px !important; line-height: 1.4 !important; }
.deck-quote { font-family: 'Lato','STKaiti','KaiTi',serif !important; font-size: 32px !important; line-height: 1.45 !important; font-weight: 300 !important; }
.deck-number { font-family: 'Lato',sans-serif !important; }
.deck-formula { font-family: 'Lato',sans-serif !important; font-size: 28px !important; line-height: 1.35 !important; }
</style>

<div style="max-width:1080px;margin:0 auto;text-align:center;">
<h1 style="font-size:78px;line-height:1.04;font-weight:500;text-align:center;margin:0 0 24px;">The End of<br>Software Engineering</h1>
<p style="font-size:19px;line-height:1.3;margin:22px auto 0;"><a href="https://arxiv.org/abs/2606.05608" style="color:#6a005f;text-decoration:none;">arXiv:2606.05608（v1题→v2改名）↗</a></p>
<div style="width:90px;height:3px;background:#6a005f;margin:18px auto 0;"></div>
</div>

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>论文的激进主张

<div style="margin:18px 0 22px;padding:20px 28px;background:#faf5fb;border-left:9px solid #6a005f;">
<p style="font-size:28px;line-height:1.4;margin:0;">“The End of Software Engineering:<br>How AI Agents Are Fundamentally Restructuring the Software Paradigm”</p>
</div>

<div style="font-size:28px;line-height:1.65;">
<p>① Agent 不是工具升级，而是软件范式变化</p>
<p>② 代码从“系统本身”变成“运行时工具”</p>
<p>③ 人的角色从代码作者变成意图架构师</p>
</div>

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>作者的核心判断：决策逻辑迁出静态代码

<div style="margin:8px 0 15px;padding:11px 20px;background:#faf5fb;border-left:8px solid #6a005f;font-size:24px;">
作者认为：<strong>“静态代码承载全部决策”的时代正在结束。</strong>
</div>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:28px;">
<div style="padding:15px 20px;background:#f8fafc;border:1px dashed #c2410c;border-radius:9px;">
<h3 style="font-size:27px;">会被生成，也会被丢弃</h3>
<div style="font-size:21px;line-height:1.5;">
<p>• 临时适配器</p>
<p>• 一次性脚本</p>
<p>• 胶水代码</p>
<p>• 原型实现</p>
<p>• 局部数据转换</p>
</div>
</div>
<div style="padding:15px 20px;background:#f0fdf4;border:2px solid #16a34a;border-radius:9px;">
<h3 style="font-size:27px;"><span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>必须保留的工程承重墙</h3>
<div style="font-size:21px;line-height:1.5;">
<p>• API 契约与数据模型</p>
<p>• 系统不变量与安全边界</p>
<p>• 测试、验收与可观测性</p>
<p>• 权限、部署与回滚机制</p>
</div>
</div>
</div>

<div style="margin-top:18px;padding:10px 18px;background:white;border:1px solid #e2e8f0;text-align:center;font-size:25px;color:#6a005f;">
代码可以临时，<strong>系统约束不能临时。</strong>
</div>

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>旧范式：代码就是系统

<div style="display:flex;align-items:center;justify-content:center;gap:14px;margin:42px 0;flex-wrap:wrap;">
<span style="padding:18px 20px;background:#f1f5f9;border:1px solid #cbd5e1;border-radius:8px;">人的理解</span>
<span style="font-size:34px;">→</span>
<span style="padding:18px 20px;background:#172033;color:white;border-radius:8px;">静态代码</span>
<span style="font-size:34px;">→</span>
<span style="padding:18px 20px;background:#f1f5f9;border:1px solid #cbd5e1;border-radius:8px;">确定性结果</span>
</div>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:36px;">
<div style="padding:24px 28px;background:#f8fafc;">
<h3>代码承载什么？</h3>
<p>所有业务规则、边界条件和异常处理，都必须提前写进程序。</p>
</div>
<div style="padding:24px 28px;background:#fff7ed;">
<h3>瓶颈在哪里？</h3>
<p>系统越复杂，人类需要预先枚举的决策组合越多。</p>
</div>
</div>

<hr>

> Brooks 的“本质复杂性”：交互空间随组件数量组合爆炸，而人的认知容量基本恒定。

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>新范式：Agent 成为软件

<div style="position:relative;margin:28px auto;max-width:940px;height:410px;">
<div style="position:absolute;left:50%;top:120px;transform:translateX(-50%);width:285px;padding:26px;background:#6a005f;color:white;border-radius:16px;text-align:center;font-size:32px;box-shadow:0 14px 30px rgba(106,0,95,.18);">
LLM<br><span style="font-size:23px;">运行时推理核心</span>
</div>
<div style="position:absolute;left:22px;top:15px;width:240px;padding:18px;background:#f0fdfa;border:1px solid #99f6e4;border-radius:12px;text-align:center;">工具 Tool</div>
<div style="position:absolute;right:22px;top:15px;width:240px;padding:18px;background:#eff6ff;border:1px solid #bfdbfe;border-radius:12px;text-align:center;">记忆 Memory</div>
<div style="position:absolute;left:22px;bottom:10px;width:240px;padding:18px;background:#fefce8;border:1px solid #fde68a;border-radius:12px;text-align:center;">计划 Planner</div>
<div style="position:absolute;right:22px;bottom:10px;width:240px;padding:18px;background:#fff7ed;border:1px solid #fed7aa;border-radius:12px;text-align:center;">代码：按需生成</div>
</div>

<hr>

> 这里的软件不是一段代码，而是一个持续运行的推理与执行系统。

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>历史演进：复杂性不断被转移

<div style="display:flex;align-items:center;justify-content:center;gap:12px;margin:38px 0 30px;flex-wrap:wrap;">
<div style="width:260px;padding:24px;background:#f1f5f9;border-radius:12px;">
<h3>License</h3>
<p>用户自己安装、部署、维护</p>
</div>
<span style="font-size:38px;">→</span>
<div style="width:260px;padding:24px;background:#eff6ff;border-radius:12px;">
<h3>SaaS</h3>
<p>厂商承担基础设施与更新</p>
</div>
<span style="font-size:38px;">→</span>
<div style="width:260px;padding:24px;background:#faf5fb;border-radius:12px;border:2px solid #6a005f;">
<h3>AaaS</h3>
<p>Agent 承担理解、构建与运行</p>
</div>
</div>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:36px;">
<div style="padding:20px 26px;background:#f0fdf4;">
<h3>从“怎么做”到“要什么”</h3>
<p>用户不再需要描述完整实现路径。</p>
</div>
<div style="padding:20px 26px;background:#fff7ed;">
<h3>转移的不只是运维</h3>
<p>论文认为，决策复杂性本身也开始被外包。</p>
</div>
</div>

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>Agentic Engineering：不是“更快的编程”

| 维度 | 传统软件工程 | Agentic Engineering |
| :--: | :--: | :--: |
| 核心对象 | 静态源代码 | 运行时 Agent 系统 |
| 控制中心 | 人类工程师 | LLM 推理引擎 |
| 决策方式 | 预先编码 | 运行时生成 |
| 人的角色 | 代码作者 | 意图架构师 / 审计者 |

<hr>

> 核心问题从“代码写对了吗”，扩展到“系统在运行时是否仍然可控、可验证、可追责”。

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>证据的两面性：能力断崖

<div style="display:flex;align-items:flex-end;justify-content:center;gap:90px;height:330px;margin:20px auto 10px;max-width:900px;border-bottom:2px solid #cbd5e1;">
<div style="width:190px;height:280px;background:#0f766e;border-radius:12px 12px 0 0;display:flex;align-items:flex-start;justify-content:center;padding-top:24px;color:white;font-size:42px;">&gt;80%</div>
<div style="width:190px;height:133px;background:#c2410c;border-radius:12px 12px 0 0;display:flex;align-items:flex-start;justify-content:center;padding-top:24px;color:white;font-size:42px;">≤38%</div>
</div>

<div style="display:flex;justify-content:center;gap:210px;font-size:27px;">
<span>孤立任务<br>Score（Precision/Recall 调和平均）</span>
<span>持续软件演化<br>Score 38.03%<br>Resolve Rate 13.37%</span>
</div>

<hr>

> 论文用 EvoClaw 的结果说明：会修一个 Bug，不等于会长期维护一个系统。

<p style="font-size:19px;color:#64748b;">注：Score=P/R 调和平均；连续演化 38.03%，Resolve 13.37%。30.20% 是 Lingma（2024）成绩，非当前水平。</p>

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>80% → 38%：断崖从哪里来？

<div style="display:grid;grid-template-columns:1fr 1fr;gap:22px;margin-top:24px;">
<div style="padding:22px 26px;background:#fff7ed;border-top:7px solid #c2410c;">
<h3>上下文漂移</h3>
<p>代码库超出有效上下文，系统不变量逐渐丢失。</p>
</div>
<div style="padding:22px 26px;background:#fff7ed;border-top:7px solid #c2410c;">
<h3>错误传播</h3>
<p>早期小错误进入后续提交，形成复利式失败。</p>
</div>
<div style="padding:22px 26px;background:#fff7ed;border-top:7px solid #c2410c;">
<h3>技术债盲区</h3>
<p>Agent 优化当前任务，却不为未来维护成本建模。</p>
</div>
<div style="padding:22px 26px;background:#fff7ed;border-top:7px solid #c2410c;">
<h3>验证失真</h3>
<p>nushell 删API后抑制错误，fallback过关</p>
</div>
</div>

<hr>

> 难点不只是“生成”，而是让系统在时间维度上保持连贯。

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#172033;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>论文的路线图：从工具到生态

<div style="display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-top:30px;">
<div style="padding:22px 16px;background:#f1f5f9;border-radius:10px;">
<h4>I · 工具增强</h4>
<p style="font-size:24px;">2023–2025</p>
<p>人主导，Agent 辅助</p>
</div>
<div style="padding:22px 16px;background:#eff6ff;border-radius:10px;">
<h4>II · 单任务自主</h4>
<p style="font-size:24px;">2025–2027</p>
<p>从规格到 PR</p>
</div>
<div style="padding:22px 16px;background:#faf5fb;border-radius:10px;">
<h4>III · 多 Agent 团队</h4>
<p style="font-size:24px;">2026–2029</p>
<p>角色分工与共享记忆</p>
</div>
<div style="padding:22px 16px;background:#fff7ed;border-radius:10px;">
<h4>IV · 自演化生态</h4>
<p style="font-size:24px;">2028+</p>
<p>自我改进与治理</p>
</div>
</div>

<hr>

> 这不是一条确定的时间线，而是一个能力逐步外移的方向。

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>软件工程不会结束

<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:16px;">
<div style="padding:17px 18px;background:#f8fafc;border-top:7px solid #64748b;">
<h3 class="deck-heading" style="font-size:26px;">演化性</h3>
<p class="deck-body" style="font-size:21px;">软件没有完成时刻；长期记忆、状态一致性与错误累积仍是难题。</p>
</div>
<div style="padding:17px 18px;background:#fff7ed;border-top:7px solid #c2410c;">
<h3 class="deck-heading" style="font-size:26px;">组织性</h3>
<p class="deck-body" style="font-size:21px;">需求经过客户、产品、设计、开发层层转述；信息失真与责任转移不会消失。</p>
</div>
<div style="padding:17px 18px;background:#eff6ff;border-top:7px solid #2563eb;">
<h3 class="deck-heading" style="font-size:26px;">复杂性</h3>
<p class="deck-body" style="font-size:21px;">几十万行代码、历史遗留、隐式契约与非局部副作用，无法靠局部生成保证一致。</p>
</div>
</div>

<div class="deck-body" style="margin-top:15px;padding:10px 18px;background:#172033;color:white;border-radius:8px;text-align:center;font-size:24px;">
地基：<strong>验证成本</strong> + <strong>责任归属</strong>，不会随生成成本一起归零。
</div>

<div class="deck-body" style="margin:0 0 14px;padding:10px 18px;background:#faf5fb;border-left:8px solid #6a005f;font-size:24px;">
我接受论文的<strong>瓶颈转移</strong>判断，但不接受<strong>工程终结</strong>的结论。
</div>

<div class="deck-emphasis" style="margin-top:12px;text-align:center;font-size:23px;">
许多执行可以交给 AI，我们需要更多的判断力。
</div>

<h3 class="deck-quote" style="margin:18px 0 0;padding:8px 18px;background:#faf5fb;border-left:7px solid #6a005f;text-align:center;font-size:40px;color:#8b1a7a;">判断力怎么来？</h3>

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>旧有答案

<div class="deck-emphasis" style="margin:0 0 8px;padding:9px 16px;background:#faf5fb;border-left:7px solid #6a005f;font-size:23px;">
判断力来自大量编码、项目经验和真实后果的累积。
</div>

<h3 class="deck-heading" style="font-size:26px;margin:7px 0 9px;color:#172033;">旧的成长阶梯，正在断裂</h3>

<div style="display:grid;grid-template-columns:1.15fr .85fr;gap:24px;align-items:stretch;">
<div style="position:relative;min-height:280px;padding:10px 12px 0;background:#f8fafc;border:1px solid #e2e8f0;border-radius:10px;">
<div class="deck-note" style="position:absolute;left:16px;top:18px;font-size:18px;color:#64748b;line-height:1.2;">责任范围<br><span style="font-size:30px;">↗</span></div>
<div style="display:flex;align-items:flex-end;gap:5px;height:250px;padding:0 4px 0;">
<div style="flex:1;height:76px;padding:10px 6px;background:#f8fafc;border:2px dashed #c2410c;border-bottom:none;border-radius:7px 7px 0 0;text-align:center;color:#c2410c;">
<p class="deck-number" style="font-size:28px;margin:0;"><strong>1</strong></p>
</div>
<div style="flex:1;height:119px;padding:10px 6px;background:#e2e8f0;border-radius:7px 7px 0 0;text-align:center;">
<p class="deck-number" style="font-size:28px;margin:0;"><strong>2</strong></p>
</div>
<div style="flex:1;height:162px;padding:10px 6px;background:#bfdbfe;border-radius:7px 7px 0 0;text-align:center;">
<p class="deck-number" style="font-size:28px;margin:0;"><strong>3</strong></p>
</div>
<div style="flex:1;height:205px;padding:10px 6px;background:#93c5fd;border-radius:7px 7px 0 0;text-align:center;">
<p class="deck-number" style="font-size:28px;margin:0;"><strong>4</strong></p>
</div>
<div style="flex:1;height:248px;padding:10px 6px;background:#6a005f;color:white;border-radius:7px 7px 0 0;text-align:center;">
<p class="deck-number" style="font-size:28px;margin:0;"><strong>5</strong></p>
</div>
</div>
<div class="deck-note" style="border-top:2px solid #cbd5e1;padding:8px 10px;text-align:center;font-size:17px;color:#c2410c;">
第 1 级正在被 AI 接管
</div>
</div>

<div style="padding:12px 18px;background:white;border:1px solid #e2e8f0;border-radius:9px;">
<h3 class="deck-heading" style="font-size:24px;margin-bottom:7px;">每一级，负责的范围不同</h3>
<div class="deck-note" style="font-size:18px;line-height:1.32;">
<p style="margin:3px 0;padding-left:9px;border-left:5px solid #c2410c;"><strong>1 · 完成任务</strong><br><span style="color:#64748b;">对局部实现负责</span></p>
<p style="margin:3px 0;padding-left:9px;border-left:5px solid #94a3b8;"><strong>2 · 模式识别</strong><br><span style="color:#64748b;">对一类问题负责</span></p>
<p style="margin:3px 0;padding-left:9px;border-left:5px solid #60a5fa;"><strong>3 · 边界判断</strong><br><span style="color:#64748b;white-space:nowrap;">对接口、失败与代价负责</span></p>
<p style="margin:3px 0;padding-left:9px;border-left:5px solid #3b82f6;"><strong>4 · 系统模型</strong><br><span style="color:#64748b;">对不变量与演化负责</span></p>
<p style="margin:3px 0;padding-left:9px;border-left:5px solid #6a005f;"><strong>5 · 架构取舍</strong><br><span style="color:#64748b;">对长期后果负责</span></p>
</div>
</div>
</div>

<div class="deck-emphasis" style="margin-top:8px;padding:6px 18px;background:#fff7ed;border-left:7px solid #c2410c;text-align:center;font-size:21px;">
第一级被 AI 抽走，但新人不能直接跳到第五级。
</div>

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>探索的新答案

<div class="deck-formula" style="margin:2px 0 14px;padding:10px 20px;background:#172033;color:white;border-radius:8px;text-align:center;font-size:23px;">
判断力 ≈ 任务难度 × 反馈质量 × 责任范围
</div>

<div style="display:grid;grid-template-columns:1.15fr .85fr;gap:22px;align-items:stretch;">
<div style="min-height:340px;padding:14px 16px;background:#f8fafc;border:1px solid #e2e8f0;display:flex;flex-direction:column;justify-content:center;">
<h3 class="deck-heading" style="font-size:24px;margin-bottom:6px;">内循环：完成一次任务</h3>
<div style="display:grid;grid-template-columns:1fr 42px 1fr;grid-template-rows:92px 34px 92px;gap:5px;align-items:stretch;">
<div style="grid-column:1;grid-row:1;padding:10px 8px;background:#faf5fb;border-left:6px solid #6a005f;text-align:center;display:flex;flex-direction:column;justify-content:center;">
<p class="deck-body" style="font-size:23px;margin:0;white-space:nowrap;"><strong>① 先预测</strong></p>
<p class="deck-note" style="font-size:16px;margin:2px 0 0;white-space:nowrap;">人 · 哪里会坏？</p>
</div>
<div style="grid-column:2;grid-row:1;display:flex;align-items:center;justify-content:center;font-size:27px;">→</div>
<div style="grid-column:3;grid-row:1;padding:10px 8px;background:#eff6ff;border-left:6px solid #2563eb;text-align:center;display:flex;flex-direction:column;justify-content:center;">
<p class="deck-body" style="font-size:23px;margin:0;white-space:nowrap;"><strong>② Agent 执行</strong></p>
<p class="deck-note" style="font-size:16px;margin:2px 0 0;white-space:nowrap;">实现与运行</p>
</div>
<div style="grid-column:3;grid-row:2;display:flex;align-items:center;justify-content:center;font-size:25px;">↓</div>
<div style="grid-column:1;grid-row:3;padding:10px 8px;background:#f0fdfa;border-left:6px solid #0f766e;text-align:center;display:flex;flex-direction:column;justify-content:center;">
<p class="deck-body" style="font-size:23px;margin:0;white-space:nowrap;"><strong>④ 解释提炼</strong></p>
<p class="deck-note" style="font-size:16px;margin:2px 0 0;white-space:nowrap;">下次怎么判断？</p>
</div>
<div style="grid-column:2;grid-row:3;display:flex;align-items:center;justify-content:center;font-size:27px;">←</div>
<div style="grid-column:3;grid-row:3;padding:10px 8px;background:#fff7ed;border-left:6px solid #b45309;text-align:center;display:flex;flex-direction:column;justify-content:center;">
<p class="deck-body" style="font-size:23px;margin:0;white-space:nowrap;"><strong>③ 审查验证</strong></p>
<p class="deck-note" style="font-size:16px;margin:2px 0 0;white-space:nowrap;">测试与反例</p>
</div>
</div>
<div class="deck-note" style="margin-top:10px;text-align:center;font-size:19px;color:#6a005f;">↺ 下一轮从 ① 重新开始</div>
<div class="deck-note" style="margin-top:8px;text-align:center;font-size:17px;color:#64748b;">内循环产生一次经验；外循环决定它能否升级为判断。</div>
</div>

<div style="min-height:340px;padding:14px 18px;background:#faf5fb;border:1px solid #e9d5ff;display:flex;flex-direction:column;justify-content:center;">
<h3 class="deck-heading" style="font-size:24px;margin-bottom:7px;">外循环：扩大责任半径</h3>
<div style="font-size:19px;line-height:1.58;">
<p class="deck-body" style="white-space:nowrap;font-size:19px;">A 选择有后果的任务</p>
<p class="deck-body" style="white-space:nowrap;font-size:19px;">B 自己做决策</p>
<p class="deck-body" style="white-space:nowrap;font-size:19px;">C 接受真实反馈</p>
<p class="deck-body" style="white-space:nowrap;font-size:19px;">D 沉淀规则与测试</p>
<p class="deck-body" style="color:#6a005f;font-size:19px;"><strong>↻ 再承接更大的任务</strong></p>
</div>
</div>
</div>

<div class="deck-quote" style="margin-top:18px;padding:14px 24px;background:#172033;color:white;border-radius:9px;text-align:center;font-size:24px;">
判断力不是循环次数，而是任务难度、反馈质量和责任范围。
</div>

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>如何驾驭好 Agent？

<div style="display:flex;align-items:center;justify-content:center;gap:9px;margin:18px 0 16px;flex-wrap:wrap;font-size:23px;">
<span style="padding:11px 15px;background:#172033;color:white;border-radius:7px;">需求分析</span>
<span>→</span>
<span style="padding:11px 15px;background:#6a005f;color:white;border-radius:7px;">上下文管理</span>
<span>→</span>
<span style="padding:11px 15px;background:#0f766e;color:white;border-radius:7px;">多 Agent 协同</span>
<span>→</span>
<span style="padding:11px 15px;background:#b45309;color:white;border-radius:7px;">验证与可观测性</span>
</div>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:20px;">
<div style="min-height:138px;padding:24px 28px;background:#f8fafc;border:1px solid #cbd5e1;border-top:7px solid #172033;display:flex;align-items:center;justify-content:center;gap:18px;">
<div style="font-size:40px;font-weight:600;color:#94a3b8;">01</div>
<div><h3 style="font-size:30px;margin-bottom:5px;">需求分析</h3><p style="font-size:25px;margin:0;">目标 · 边界 · 验收</p></div>
</div>
<div style="min-height:138px;padding:24px 28px;background:#faf5fb;border:1px solid #e9d5ff;border-top:7px solid #6a005f;display:flex;align-items:center;justify-content:center;gap:18px;">
<div style="font-size:40px;font-weight:600;color:#c084fc;">02</div>
<div><h3 style="font-size:30px;margin-bottom:5px;">上下文管理</h3><p style="font-size:25px;margin:0;">仓库地图 · 决策记忆</p></div>
</div>
<div style="min-height:138px;padding:24px 28px;background:#f0fdfa;border:1px solid #99f6e4;border-top:7px solid #0f766e;display:flex;align-items:center;justify-content:center;gap:18px;">
<div style="font-size:40px;font-weight:600;color:#2dd4bf;">03</div>
<div><h3 style="font-size:30px;margin-bottom:5px;">多 Agent 协同</h3><p style="font-size:25px;margin:0;">角色 · 权限 · 交付物</p></div>
</div>
<div style="min-height:138px;padding:24px 28px;background:#fff7ed;border:1px solid #fed7aa;border-top:7px solid #b45309;display:flex;align-items:center;justify-content:center;gap:18px;">
<div style="font-size:40px;font-weight:600;color:#fb923c;">04</div>
<div><h3 style="font-size:30px;margin-bottom:5px;">验证与可观测性</h3><p style="font-size:25px;margin:0;">测试 · 追踪 · 证据</p></div>
</div>
</div>

<div style="margin-top:18px;padding:12px 18px;background:#f1f5f9;text-align:center;font-size:25px;">
驾驭 Agent，不是不断改 Prompt，而是设计它工作的条件。
</div>

<div style="margin-top:12px;padding:9px 18px;background:#faf5fb;border-left:7px solid #6a005f;text-align:center;font-size:21px;color:#475569;">
责任与治理贯穿四项能力，而不是第五个并列项。
</div>

---


## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>能力一：需求分析与问题定义

<div style="margin-top:16px;font-size:32px;line-height:1.42;">
<div style="padding:7px 16px;background:#f8fafc;margin-bottom:5px;">模糊愿望：做一个好用的系统</div>
<div style="text-align:center;font-size:32px;line-height:1.25;">↓</div>
<div style="padding:7px 16px;background:#eff6ff;margin:5px 0;">任务定义：谁在什么场景下完成什么结果？</div>
<div style="text-align:center;font-size:32px;line-height:1.25;">↓</div>
<div style="padding:7px 16px;background:#f0fdfa;margin:5px 0;">验收标准：什么证据能证明它真的做到了？</div>
<div style="text-align:center;font-size:32px;line-height:1.25;">↓</div>
<div style="padding:7px 16px;background:#faf5fb;margin-top:5px;">可执行规格：约束、边界、失败方式和回退方案</div>
</div>

<hr>

> 好的需求不是“描述功能”，而是定义成功的证据。


---


## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>能力二：上下文管理

<div style="display:grid;grid-template-columns:1fr 1fr;gap:38px;margin-top:22px;">
<div style="padding:22px 26px;background:#f0fdfa;border-left:8px solid #0f766e;">
<h3 style="font-size:32px;">应该给什么</h3>
<ul>
<li>目标与非目标</li>
<li>相关文件与仓库地图</li>
<li>领域规则与接口契约</li>
<li>真实错误、样例与验收标准</li>
</ul>
</div>
<div style="padding:22px 26px;background:#fff7ed;border-left:8px solid #c2410c;">
<h3 style="font-size:32px;">如何管理</h3>
<ul>
<li>按需检索，而不是一次倾倒</li>
<li>压缩历史，保留决策与约束</li>
<li>区分事实、假设和指令</li>
<li>让上下文成为可审计的状态</li>
</ul>
</div>
</div>

<hr>

> 上下文窗口是工作记忆，不是仓库垃圾桶。


---


## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>能力三：多 Agent 协同

<div style="display:flex;align-items:center;justify-content:center;gap:12px;margin:20px 0;flex-wrap:wrap;font-size:32px;">
<span style="padding:14px 18px;background:#172033;color:white;border-radius:8px;">Conductor</span>
<span style="font-size:32px;">→</span>
<span style="padding:14px 18px;background:#eff6ff;border-radius:8px;">Researcher</span>
<span style="padding:14px 18px;background:#f0fdfa;border-radius:8px;">Builder</span>
<span style="padding:14px 18px;background:#fff7ed;border-radius:8px;">Reviewer</span>
<span style="padding:14px 18px;background:#faf5fb;border-radius:8px;">Verifier</span>
</div>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:18px;font-size:32px;line-height:1.4;">
<div style="padding:14px 22px;background:#f8fafc;">共享什么：目标、约束、决策记录</div>
<div style="padding:14px 22px;background:#f8fafc;">隔离什么：写入范围、工具权限</div>
<div style="padding:14px 22px;background:#f8fafc;">如何协作：角色契约与交付物</div>
<div style="padding:14px 22px;background:#f8fafc;">如何收口：统一验收与可观测性</div>
</div>

<hr>

> Agent 不是越多越好；协同成本、冲突和失控会随角色数量增长。


---


## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>能力四：可观测性与验证

<div style="display:flex;align-items:center;justify-content:center;gap:10px;margin:34px 0;flex-wrap:wrap;">
<span style="padding:14px 16px;background:#f1f5f9;border-radius:7px;">行动日志</span>
<span>→</span>
<span style="padding:14px 16px;background:#eff6ff;border-radius:7px;">代码 diff</span>
<span>→</span>
<span style="padding:14px 16px;background:#f0fdfa;border-radius:7px;">自动化测试</span>
<span>→</span>
<span style="padding:14px 16px;background:#fff7ed;border-radius:7px;">独立审查</span>
<span>→</span>
<span style="padding:14px 16px;background:#faf5fb;border-radius:7px;">生产证据</span>
</div>

<div style="margin:20px auto;max-width:1000px;padding:22px 28px;background:#f8fafc;border:1px solid #e2e8f0;">
<p style="font-size:31px;">能看见 Agent <strong>做了什么</strong>，才能判断它<strong>是否值得信任</strong>。</p>
</div>

<hr>

> 信任不应该来自模型的自信，而应该来自可重复的证据。


---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">PAPER</span>新的工程师画像

<div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:20px;margin-top:30px;text-align:center;">
<div style="padding:28px 18px;background:#faf5fb;border-radius:12px;">
<h3>意图架构师</h3>
<p>把模糊愿望转成目标、约束和验收标准</p>
</div>
<div style="padding:28px 18px;background:#eff6ff;border-radius:12px;">
<h3>系统设计者</h3>
<p>设计 Agent 的角色、边界、记忆和协作方式</p>
</div>
<div style="padding:28px 18px;background:#f0fdfa;border-radius:12px;">
<h3>结果审计者</h3>
<p>用证据判断结果，承担最终责任</p>
</div>
</div>

<hr>

> 工具熟练度会贬值；问题定义、系统判断和验证能力会升值。

---

## <span style="display:inline-block;font-size:17px;line-height:1;vertical-align:middle;background:#6a005f;color:#fff;padding:5px 9px;border-radius:999px;letter-spacing:.08em;margin-right:10px;">MY TAKE</span>开放问题

<div class="deck-body" style="display:grid;grid-template-columns:1fr 1fr;gap:22px;margin-top:26px;font-size:26px;">
<div style="min-height:118px;padding:20px 24px;background:#faf5fb;border-left:7px solid #6a005f;display:flex;align-items:center;">AI 时代，我们应该培养什么不可外包的能力？</div>
<div style="min-height:118px;padding:20px 24px;background:#eff6ff;border-left:7px solid #2563eb;display:flex;align-items:center;">AI 在真实软件工程中到底提升了多少效率？自动化了什么程度？</div>
<div style="min-height:118px;padding:20px 24px;background:#fff7ed;border-left:7px solid #c2410c;display:flex;align-items:center;">AI 是否扼杀了人的主动思考与创新能力？</div>
<div style="min-height:118px;padding:20px 24px;background:#f0fdfa;border-left:7px solid #0f766e;display:flex;align-items:center;">AI 是否增加了我们的认知负担？</div>
</div>

<hr>

> 这些问题不是附注，它们正在重新定义课程、团队和职业。

---

## 总结

<div style="display:grid;grid-template-columns:1fr 1fr;gap:18px;margin:24px 24px 0;">
<div style="min-height:120px;padding:22px 25px;background:#f8fafc;border-left:7px solid #64748b;">
<h3 class="deck-heading" style="font-size:25px;margin-bottom:4px;">工程不会消失</h3>
<p class="deck-body" style="font-size:22px;margin:0;">工程承载演化、组织、复杂性与责任。</p>
</div>
<div style="min-height:120px;padding:22px 25px;background:#faf5fb;border-left:7px solid #6a005f;">
<h3 class="deck-heading" style="font-size:25px;margin-bottom:4px;">瓶颈发生转移</h3>
<p class="deck-body" style="font-size:22px;margin:0;">Agent 放大生产杠杆，不替代工程判断。</p>
</div>
<div style="min-height:120px;padding:22px 25px;background:#f0fdfa;border-left:7px solid #0f766e;">
<h3 class="deck-heading" style="font-size:25px;margin-bottom:4px;">判断力来自实践</h3>
<p class="deck-body" style="font-size:22px;margin:0;">判断力来自高密度实践与反馈。</p>
</div>
<div style="min-height:120px;padding:22px 25px;background:#fff7ed;border-left:7px solid #b45309;">
<h3 class="deck-heading" style="font-size:25px;margin-bottom:4px;">角色发生迁移</h3>
<p class="deck-body" style="font-size:22px;margin:0;">工程师走向意图架构师。</p>
</div>
</div>

<div style="margin:26px 24px 0;padding:18px 24px;background:#fff;border:1px solid #e2e8f0;text-align:center;">
<p class="deck-quote" style="font-size:28px;margin:0;"><red>软件工程没有结束，少写代码不等于少做工程。</red></p>
</div>

---

## 参考文献与创作说明

<div style="line-height:1.35;">
<p style="font-size:18px;line-height:1.35;margin:3px 0;"><strong>[1]</strong> Zhenfeng Cao. <em>Agentic Software: How AI Agents Are Restructuring the Software Paradigm</em>. arXiv:2606.05608v2, 2026-06-10; preprint, 15 pp.</p>
<p style="font-size:18px;line-height:1.35;margin:3px 0;"><strong>[2]</strong> G. Deng et al <em>SWE-Milestone: Evaluating AI Agents on Continuous Software Evolution</em>. arXiv:2603.13428v4;ICML 2026</p>
<p style="font-size:18px;line-height:1.35;margin:3px 0;"><strong>[3]</strong> R. Kumar, P. Ramagopal. <em>Agentic Engineering: How Swarms of AI Agents Are Redefining Software Engineering</em>. LangChain Blog, 2026（厂商博客，非同行评审）.</p>
<p style="font-size:18px;line-height:1.35;margin:3px 0;"><strong>[4]</strong> Jimenez et al. <em>SWE-bench: Can Language Models Resolve Real-World GitHub Issues?</em> ICLR, 2024.</p>
<p style="font-size:18px;line-height:1.35;margin:3px 0;"><strong>[5]</strong> F. P. Brooks. <em>The Mythical Man-Month</em>. Addison-Wesley, 1975/1995 纪念版.</p>
</div>

<hr>

<h3>致谢</h3>
<p style="font-size:18px;line-height:1.35;margin:3px 0;">jyyslide-md slide template: <span style="font-family:monospace;">github.com/zweix123/jyyslide-md</span></p>

<div style="padding:16px 22px;background:#faf5fb;border-left:8px solid #6a005f;">
<p style="font-size:26px;margin:0;">本分享由 <strong>yuwen-xiao</strong> 与 <strong>DeepSeek-codex</strong> 共同创作。</p>
<p style="font-size:20px;margin:8px 0 0;color:#475569;">论文观点、个人判断与工程建议已在页面中通过 PAPER / MY TAKE 标签区分。</p>
</div>
