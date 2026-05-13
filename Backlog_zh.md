# CareerMate AI — 产品 Backlog v1.0

**对应 PRD:** [PRD_zh.md](./PRD_zh.md) v1.0
**日期:** 2026-05-13
**估算:** 斐波那契故事点(1、2、3、5、8)—— 1 ≈ 简单,8 ≈ 多日工作
**优先级:** P0 = MVP 必做,P1 = 重要,P2 = 锦上添花 / 打磨

---

## Epic 总览

| Epic | 模块 | 故事数 | 故事点 | Sprint |
|---|---|---|---|---|
| E1 | Landing 页 | 6 | 21 | 1、4 |
| E2 | 注册 | 3 | 8 | 1 |
| E3 | 登录 | 3 | 7 | 1 |
| E4 | 忘记 / 重置密码 | 4 | 13 | 2 |
| E5 | 引导 Onboarding | 3 | 8 | 2 |
| E6 | Dashboard + AI 聊天 | 5 | 21 | 3 |
| E7 | 个人设置 | 4 | 12 | 4 |
| E8 | 横切关注点(埋点、SEO、可访问性) | 3 | 8 | 4 |
| **总计** | | **31** | **98** | |

---

## Epic 1 — Landing 页(E1)

### LP-1 — 顶部导航 + 锚点链接(P0)— 3 点
**用户故事:** 作为访客,我希望看到吸顶的顶部导航,带 section 链接和主 CTA,以便我能快速浏览页面并开始注册。
**验收标准(AC):**
- ≥ 768px 屏幕显示:左侧 logo + 5 个导航链接(`Features`、`How It Works`、`Watch Demo`、`Testimonials`、`Contact`)+ 最右侧两个 CTA `Login` 与 `Start for Free`。
- 滚动时吸顶;当前 section 对应链接高亮。
- 点击链接平滑滚动到对应锚点。
- `Login` 跳转 `/login`;`Start for Free` 跳转 `/register`。
**完成标准(DoD):** 组件实现完成;键盘可达;页面 Lighthouse 可访问性 ≥ 90;合并并部署到 staging。
**任务拆分:** 布局壳 · 链接列表 · 吸顶 + 滚动阴影 · IntersectionObserver 高亮 · CTA 接线 · 可访问性走查。

### LP-2 — 移动端汉堡菜单(P1)— 5 点
**用户故事:** 作为手机访客,我希望有汉堡菜单,以便在小屏上也能方便导航。
**AC:**
- < 768px 时,导航链接收起为汉堡图标。
- 点击展开抽屉式菜单,包含全部链接 + CTA。
- Esc 关闭;打开时焦点陷阱在内部;锁定 body 滚动。
- 支持 `prefers-reduced-motion`。
**DoD:** 在 320 / 375 / 414 / 768px 下,iOS Safari + Android Chrome 验证通过。

### LP-3 — Hero 区(P0)— 3 点
**用户故事:** 作为访客,我希望首屏有清晰的标题 + CTA,以便我能在第一屏就理解价值主张。
**AC:**
- 主标题 "Your AI Career Practice Partner" + 副标题。
- 主 CTA `Start for Free` → 跳转 `/register`;次 CTA `Watch Demo` → 滚到 Demo section。
- 渲染吉祥物插画 + 浮动卡片;主图 < 150KB,优先 WebP/AVIF。
**DoD:** 4G 下 LCP < 2.5 秒;1440px 视觉对齐设计稿。

### LP-4 — 中段内容 Section(P1)— 5 点
**用户故事:** 作为访客,我希望看到问题陈述、功能特性、客户证言和技术信任,以便在注册前被说服。
**AC:**
- 问题 section("Still Struggling…"),含 3 个痛点 + 高亮卡片。
- Features 2×2 网格,使用可复用 `FeatureCard`。
- 信任 logo 条("Built with the Power of AI Engineering")。
- 2 张 Testimonial 卡片。
**DoD:** `FeatureCard` 和 `TestimonialCard` 可被后续页面复用。

### LP-5 — Contact 表单 + 最终 CTA + Footer(P1)— 3 点
**用户故事:** 作为访客,我希望看到联系表单、最终 CTA Banner 和页脚,以便我能联系或转化。
**AC:**
- 联系表单(姓名、邮箱、留言),含成功 + 失败状态,提交到后端。
- 蓝紫渐变最终 CTA Banner,带 `Start for Free` 按钮。
- Footer 含 logo + 链接列 + 版权信息。
**DoD:** 表单限流;邮件能送达 support 邮箱。

### LP-6 — 产品 Demo + Hero 打磨(P2)— 2 点
**用户故事:** 作为访客,我希望在落地页内预览聊天体验,以便我知道注册后能用到什么。
**AC:** 聊天风格的 Demo section,含 2–3 个示例气泡;入场动画响应 `prefers-reduced-motion`。
**DoD:** 不引入 CLS;移动端友好。

---

## Epic 2 — 注册(E2)

### REG-1 — 注册主路径(P0)— 3 点
**用户故事:** 作为新访客,我希望能用姓名、邮箱、密码创建账号,以便使用 CareerMate AI。
**AC:**
- 表单:`姓名`、`邮箱`、`密码`,均必填。
- 邮箱 RFC-5322;密码 ≥ 8 位,字母 + 数字。
- 提交后端创建用户,返回会话,显示 "Registration successful! Logging you in…",自动跳 `/onboarding`。
- 已有账号链接 → `/login`。
**DoD:** 密码 bcrypt/argon2 哈希;接口限流;E2E 主路径用例通过。

### REG-2 — 聚焦 + 内联校验态(P0)— 2 点
**用户故事:** 作为新用户,我希望有清晰的聚焦与校验反馈,以便立刻修正输入错误。
**AC:**
- 聚焦时高亮当前字段(匹配设计稿)。
- 失焦或提交时,无效字段显示红边框 + 辅助文案。
- 表单结构无效时,`Submit` 禁用。
**DoD:** 错误字段设置 `aria-invalid`;键盘导航验证通过。

### REG-3 — 邮箱已存在失败态(P0)— 3 点
**用户故事:** 作为忘记自己已有账号的回访用户,我希望看到清晰的提示,以便我能去登录。
**AC:**
- 后端邮箱重复返回 409。
- 前端弹窗 "Email already registered, please log in instead",带 `Go to Login` 按钮。
- 弹窗可关闭;关闭时焦点回到邮箱字段。
**DoD:** 弹窗符合可访问性(焦点陷阱、Esc 关闭、`aria-modal`)。

---

## Epic 3 — 登录(E3)

### LOG-1 — 登录主路径(P0)— 2 点
**用户故事:** 作为回访用户,我希望能用邮箱 + 密码登录,以便进入 Dashboard。
**AC:**
- 表单:`邮箱`、`密码`,可选 `记住我`。
- 成功:显示 "Login successful! Redirecting…" 跳转 `/dashboard`(未完成引导则跳 `/onboarding`)。
- "Forgot password?" 链接 → `/forgot-password`。
**DoD:** 会话 Cookie httpOnly + Secure;JWT 签名;路由守卫强制鉴权。

### LOG-2 — 凭证错误(P0)— 2 点
**用户故事:** 作为输错密码的用户,我希望看到清晰的错误提示,以便重试。
**AC:** 红色横幅 "Incorrect email or password." 显示在表单上方;两个字段红边框;密码字段清空。
**DoD:** 不泄露具体哪个字段错;按 IP 限流。

### LOG-3 — 网络异常态(P1)— 3 点
**用户故事:** 作为网络不稳的用户,我希望看到清晰的失败 Toast,以便我知道要重试。
**AC:** Toast "Network error, please try again." 右上角显示,5 秒自动消失;提交按钮恢复可点。
**DoD:** 重试保留原输入;不会重复提交。

---

## Epic 4 — 忘记 / 重置密码(E4)

### FP-1 — 申请重置邮件(P0)— 3 点
**用户故事:** 作为忘记密码的用户,我希望输入邮箱后能收到验证码,以便开始重置。
**AC:**
- `Forgot password?` 页接受邮箱 + Send。
- 后端生成 6 位验证码(10 分钟过期)并通过邮件发送。
- 已存在/不存在邮箱响应保持一致(防枚举)。
**DoD:** 邮件服务配置完成(Resend/SES/Postmark);每邮箱每小时 ≤ 3 次发码限流。

### FP-2 — 验证码校验(P0)— 3 点
**用户故事:** 作为用户,我希望 6 位验证码输入框支持自动跳格 + 重发,以便快速完成验证。
**AC:**
- 6 格输入框,自动跳格,支持粘贴。
- `Click to resend`,60 秒冷却。
- 验证码错误 → 内联错误;5 次错误锁定。
**DoD:** 验证码服务端哈希存储;常量时间比较。

### FP-3 — 设置新密码 + 不一致错误(P0)— 3 点
**用户故事:** 作为用户,我希望设置新密码时立即看到不一致提示,以便不会因为打错字被锁。
**AC:**
- `Password` + `Confirm Password`;规则:≥ 8 位、字母 + 数字、不能与历史密码相同。
- 不一致 → 红色横幅 "Passwords don't match" + 两个字段红边框。
- 成功 → 对勾页 "Reset password successful!",带 `Go to login`。
**DoD:** 历史密码校验在服务端强制;重置后注销其他端会话。

### FP-4 — 重置流程的布局壳(P1)— 2 点
**用户故事:** 作为用户,我希望重置流程每一步都有一致的头部和返回按钮,以便走错了能退回。
**AC:** 每一步左上角显示 logo、右上角显示 `Back`;`Back` 返回上一步且不丢失状态。
**DoD:** 浏览器 Back 路由有效;在第 3 步刷新会回到第 1 步。

---

## Epic 5 — 引导 Onboarding(E5)

### ONB-1 — 欢迎页 + 向导壳(P0)— 2 点
**用户故事:** 作为刚注册的新用户,我希望看到欢迎页和清晰的开始按钮,以便被引导进入设置。
**AC:**
- 左侧 3 步指示器(Welcome / Basic Information / Finish),当前步骤高亮。
- `Start Setup` CTA 进入第 2 步。
**DoD:** 向导状态通过 URL 管理(`/onboarding/welcome`、`/basic-info`、`/finish`)。

### ONB-2 — 基本信息采集(P0)— 3 点
**用户故事:** 作为新用户,我希望告诉 CareerMate 我的岗位、领域、目标,以便 AI 能个性化回答。
**AC:**
- 3 个必填下拉:`Your Role`、`Your Field`、`Your Goal`。
- 未全部选择时 `Next` 禁用;`Back` 返回 Welcome 且不丢失数据。
- 前进时选择持久化到用户档案。
**DoD:** 下拉选项来自配置文件(可扩展);Profile API 能返回所选值。

### ONB-3 — 完成页 + 中途续做(P1)— 3 点
**用户故事:** 作为用户,我希望看到清晰的"完成"页,且关闭页签后能续做,以便不会被卡住。
**AC:**
- 第 3 步显示 "Setup Complete!" + `Go to Dashboard`。
- 中途关闭页签的用户,下次登录回到最后已完成步骤。
- 用户档案上设置 onboarding-complete 标志。
**DoD:** `/dashboard` 路由守卫将未完成用户重定向回引导。

---

## Epic 6 — Dashboard + AI 聊天(E6)

### DASH-1 — Dashboard 框架 + 用户菜单(P0)— 3 点
**用户故事:** 作为已登录用户,我希望顶栏有邮箱菜单、侧边栏有简历区,以便快速定位。
**AC:**
- 顶栏:左侧 logo、右侧邮箱下拉(`Personal Settings` + `Logout`)。
- 左侧侧边栏:`My Resume` 区,`Upload Resume` 按钮。
- 主面板:问候 "Hi, {firstName} 👋" + 副文案。
**DoD:** Logout 清除会话 + 跳转 `/login`;路由守卫强制鉴权。

### DASH-2 — 简历上传主路径(P0)— 5 点
**用户故事:** 作为用户,我希望能上传 PDF 简历,以便 AI 能阅读。
**AC:**
- 仅接受 `.pdf`,最大 5MB。
- 上传成功显示文件名 + PDF 标签 + 可重新上传。
- 文件加密存储于对象存储;通过签名 URL 访问。
**DoD:** PDF 解析为文本并与元数据一起存储;解析失败有日志。

### DASH-3 — 简历上传错误态(P0)— 2 点
**用户故事:** 作为上传超大或错误类型文件的用户,我希望看到清晰的错误,以便修正。
**AC:**
- 超 5MB → "The file is too large. Please compress it before uploading."
- 非 PDF → "Support only PDF file."
- 上传中 → 加载态 + 可取消。
**DoD:** 错误不会跳离当前状态;重试保留上传入口。

### DASH-4 — AI 聊天核心(P0)— 8 点
**用户故事:** 作为用户,我希望能与 AI 聊天并看到流式回复,以便自然地提问职业问题。
**AC:**
- 聊天输入框固定底部;Enter 发送,Shift+Enter 换行。
- 用户消息右气泡;AI 回复左气泡 + 头像 + 流式打字指示器。
- 会话持久化,刷新可恢复。
**DoD:** 流式响应 1.5 秒内开始;后端使用选定 LLM 厂商(Sprint 3 Day 1 决定);聊天记录入库。

### DASH-5 — 基于简历的个性化回复(P1)— 3 点
**用户故事:** 作为已上传简历的用户,我希望 AI 引用我的简历,以便回答更个性化。
**AC:** 存在简历时,解析文本注入 system prompt;AI 可在合适时引用简历内容。
**DoD:** Prompt 模板文档化;Token 预算保护(过长简历截断 + 摘要)。

---

## Epic 7 — 个人设置(E7)

### SET-1 — 设置壳 + 标签页(P0)— 2 点
**用户故事:** 作为用户,我希望设置页有 Basic Info、Career & Learning、Account & Security 三个标签,以便管理资料。
**AC:**
- 左侧标签;当前标签高亮;URL 反映当前标签。
- 从 Dashboard 右上角用户菜单可进入。
**DoD:** 标签支持深链接(`/settings/basic-info` 等)。

### SET-2 — 基本信息标签(P0)— 3 点
**用户故事:** 作为用户,我希望能编辑显示名和头像,以便资料更个人化。
**AC:**
- 头像上传(图片,≤ 2MB);显示名;邮箱只读。
- `Save changes` → 右上角绿色 Toast "Basic info updated successfully."
- 失败 → 红色 Toast "Failed to update, please try again."
**DoD:** 头像存储到对象存储;缺省时回退用名字首字母。

### SET-3 — 职业与学习标签(P0)— 2 点
**用户故事:** 作为目标发生变化的用户,我希望能更新岗位/领域/目标,以便 AI 跟得上。
**AC:** 复用 Onboarding 的下拉组件;保存后更新 AI system prompt 中的画像。
**DoD:** 与 Onboarding 共用同一下拉组件(无重复实现)。

### SET-4 — 账户与安全 / 修改密码(P0)— 5 点
**用户故事:** 作为用户,我希望在设置里改密码,以便定期轮换凭证。
**AC:**
- 字段:`Current Password`、`New Password`、`Confirm New Password`。
- 不一致 → 红色横幅 + 新密码与确认字段红边框。
- 当前密码错误 → 内联错误。
- 成功 → 绿色 Toast;可选注销其他端会话。
**DoD:** 服务端校验当前密码;限流;成功事件邮件通知。

---

## Epic 8 — 横切关注点(E8)

### CC-1 — 埋点事件(P1)— 3 点
**用户故事:** 作为产品经理,我希望关键事件被埋点,以便度量激活和参与度。
**AC:** 事件触发 —— `page_view`、`nav_cta_click`、`register_success`、`onboarding_complete`、`resume_uploaded`、`chat_message_sent`。
**DoD:** 选定分析工具(GA4 / PostHog),接入,事件在看板可见。

### CC-2 — SEO + OG(P1)— 2 点
**用户故事:** 作为市场运营,我希望分享链接有 OG 预览且能被索引,以便转化。
**AC:** `<title>`、meta description、OG 图、Twitter Card;sitemap.xml + robots.txt;登录后路由 `noindex`。
**DoD:** 在 LinkedIn、X、Slack 上验证预览效果。

### CC-3 — 可访问性 + 性能审计(P1)— 3 点
**用户故事:** 作为有障碍的用户,我希望键盘 + 屏幕阅读器能用,以便不被排除。
**AC:** 7 个页面 Lighthouse 可访问性 ≥ 90;公开页面移动端性能 ≥ 90;`prefers-reduced-motion` 生效。
**DoD:** 审计报告附在 PR;上线前修复所有 P0 问题。

---

## Sprint 排期

### Sprint 1(第 1–2 周)— "Landing + 认证骨架" — 18 点
- LP-1(3)、LP-3(3)
- REG-1(3)、REG-2(2)、REG-3(3)
- LOG-1(2)、LOG-2(2)

### Sprint 2(第 3–4 周)— "引导 + 密码找回" — 19 点
- ONB-1(2)、ONB-2(3)、ONB-3(3)
- FP-1(3)、FP-2(3)、FP-3(3)、FP-4(2)

### Sprint 3(第 5–6 周)— "Dashboard + AI 聊天 MVP" — 21 点
- DASH-1(3)、DASH-2(5)、DASH-3(2)、DASH-4(8)、DASH-5(3)

### Sprint 4(第 7–8 周)— "设置 + 落地页打磨 + 上线" — 30 点
- SET-1(2)、SET-2(3)、SET-3(2)、SET-4(5)
- LP-2(5)、LP-4(5)、LP-5(3)、LP-6(2)
- LOG-3(3)、CC-1(3)、CC-2(2)、CC-3(3)

---

## 通用 DoR(Definition of Ready)
故事**可开始**的标准:
1. 验收标准 AC 已写明并评审。
2. 设计稿(或设计 URL)已关联。
3. 外部依赖(API Key、第三方服务)已决定。
4. 估算由团队定(不是作者一人定)。
5. 故事已纳入当前或下个 Sprint。

## 通用 DoD(Definition of Done)
故事**完成**的标准:
1. 代码通过评审 PR 合并到 `main`。
2. 适用场景补齐单测 / 集成测试;CI 全绿。
3. 部署到 staging 并按 AC 验收通过。
4. 可访问性检查(键盘、焦点圈、对比度)。
5. 如有约定,接入埋点 / 分析事件。
6. 不引入新的 P0 / P1 Bug。

---

*Backlog v1.0 结束 —— 基于 PRD v1.0 拆分。每次 Sprint Planning 后更新排期。*
