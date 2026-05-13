# CareerMate AI — 产品需求文档(PRD)v1.0

**版本:** 1.0
**负责人:** CareerMate AI 团队
**日期:** 2026-05-13
**状态:** 草稿 — 可进入 Sprint 规划
**范围:** 完整 MVP 产品(营销页 → 注册登录 → 引导 → 核心应用 → 个人设置)

---

## 1. 背景与愿景

### 1.1 我们要解决什么问题

学生和职场新人在求职准备阶段面临一套割裂的工具链:通用 AI 工具(ChatGPT、Grammarly)能改简历,但**不懂职业上下文**;高校就业指导中心服务慢且参差;招聘网站让人眼花缭乱。他们需要一个**统一的、有引导的 AI 求职搭子**,能从"我开始投简历"陪伴到"我拿到 offer"。

### 1.2 产品愿景

CareerMate AI 是一个**个人 AI 求职教练**:

- 通过引导流程了解每位用户的**岗位、领域、目标**。
- 阅读用户的简历。
- 在对话式聊天界面回答职业相关问题。
- 后续逐步扩展简历、模拟面试、学习等模块,与用户共同成长。

---

## 2. 目标用户与痛点

### 2.1 用户画像 A —— "求职 Sam"(应届生)

- **画像:** 21–23 岁,计算机/商科/设计专业,一轮申请 30–80 个岗位。
- **目标:** 拿到第一份 full-time offer;不被 ATS 简历筛选系统筛掉;建立信心。
- **核心痛点:**
  1. 不知道如何把课程作业/项目经历翻译成 HR 真正看重的简历条目。
  2. 没有**安全的练习面试**的地方 —— 朋友家人只能给表面反馈。
  3. 招聘信息太多,看不清哪些岗位匹配自己当前水平。
- **替代方案:** ChatGPT 改简历、B 站/YouTube 模拟面试视频、Reddit 论坛、学校就业中心(慢)。

### 2.2 用户画像 B —— "转行 Sophia"(1–3 年经验,跨行转型)

- **画像:** 24–28 岁,从非技术岗位转向技术/产品/数据岗。
- **目标:** 重新包装可迁移技能;找出进入新行业的最小学习路径。
- **核心痛点:**
  1. 简历还在讲**旧岗位**的故事 —— 招聘官看不出相关性。
  2. 不知道**新行业真正看重哪些技能**(vs. 培训机构在卖什么)。
  3. 面试中冒名顶替综合征严重,讲不好"为什么转行"的叙事。
- **替代方案:** 付费训练营、LinkedIn Premium、付费职业教练、Coursera 证书。

### 2.3 用户画像 C(延伸)—— "国际生 Ivy"(留学生 / 英语非母语)

- 痛点:工作签证适配、英语润色、跨文化面试规范。
- 替代方案:同学互改、Wordvice 等付费编辑服务。

---

## 3. 价值主张

> **"上传简历,告诉我们目标,与一个真正懂你职业的 AI 对话 —— 从简历初稿到第一份 offer。"**

| 用户痛点 | 我们的解法 |
|---|---|
| 通用 AI 不懂上下文 | 引导流程采集岗位/领域/目标,每轮聊天都带入 |
| 没有地方追问职业问题 | 持久化聊天界面,带简历上下文 |
| 简历埋在文件夹里 | 上传 → 存储在个人档案 → AI 可读取 |
| 设置信息分散 | 一个**个人设置**中心(资料、职业目标、安全) |

---

## 4. 范围与 MVP

### 4.1 MVP — 范围内

1. **公开 Landing 页**。
2. **注册** —— 邮箱 + 密码创建账号。
3. **登录** —— 邮箱 + 密码登录。
4. **忘记 / 重置密码** —— 邮箱 → 6 位验证码 → 新密码。
5. **引导向导(Onboarding)** —— 3 步:欢迎 → 基本信息(岗位/领域/目标)→ 完成。
6. **首屏(Dashboard)** —— 侧边栏简历上传 + 主区 AI 聊天面板。
7. **个人设置** —— 基本信息、职业与学习、账户与安全。

### 4.2 范围外(后续阶段)

- 第三方登录(Google / GitHub)。
- 注册时强制邮箱验证(MVP 用勾选/诚信制度替代)。
- 简历构建器 UI(MVP 只支持上传 + AI 阅读)。
- 模拟面试、岗位洞察、学习中心模块。
- 积分 / 计费系统。
- 移动端原生 App(只做响应式 Web)。
- 多语言(发布只做英文)。

---

## 5. 关键功能模块

| 模块 | 状态 | 说明 |
|---|---|---|
| Landing | 交付 | 营销页 + 线索采集 |
| 认证(注册/登录/忘记密码) | 交付 | 邮箱 + 密码 |
| 引导(Onboarding) | 交付 | 3 步向导 |
| Dashboard + AI 聊天 | 交付 | 简历上传 + 聊天机器人 |
| 个人设置 | 交付 | 3 个标签页 |
| 简历构建器 | 推迟 | Phase 3 |
| 模拟面试 | 推迟 | Phase 4 |
| 岗位洞察 / 学习中心 | 推迟 | Phase 5 |
| 积分系统 | 推迟 | Phase 6 |

---

## 6. 功能需求

### 6.1 Landing 页(FR-LP)

- **FR-LP-01:** 顶栏在 ≥ 768px 屏幕显示 logo + 5 个导航链接(`Features`、`How It Works`、`Watch Demo`、`Testimonials`、`Contact`)+ 最右侧两个 CTA `Login` 与 `Start for Free`。
- **FR-LP-02:** 顶栏滚动时吸顶;当前 section 对应链接高亮。
- **FR-LP-03:** 在 768px 以下,导航收起为汉堡菜单,具备焦点陷阱与 Esc 关闭。
- **FR-LP-04:** Hero 区显示标题 "Your AI Career Practice Partner"、副标题、两个 CTA。
- **FR-LP-05:** 主 CTA `Start for Free` 跳转 `/register`;次 CTA `Watch Demo` 滚到 Demo section。
- **FR-LP-06:** 页面包含:问题陈述、Features(2×2 网格)、Demo、信任 logo 条、Testimonials、Contact、最终 CTA Banner、Footer。
- **FR-LP-07:** Contact 表单提交至后端,带成功/失败状态。
- **FR-LP-08:** 埋点上报 `nav_cta_click`、`hero_primary_cta_click`、`final_cta_click`、`lead_form_submit`。
- **FR-LP-09:** SEO:`<title>`、meta description、OG 图、sitemap、robots.txt。
- **FR-LP-10:** 所有图片优化(< 150KB,优先 WebP/AVIF)。
- **FR-LP-11:** 最终 CTA Banner(蓝紫渐变)带 `Start for Free` 按钮,跳转 `/register`。

### 6.2 注册(FR-REG)

- **FR-REG-01:** 表单字段 —— `姓名`、`邮箱`、`密码`,均必填。
- **FR-REG-02:** 邮箱符合 RFC-5322 格式;密码 ≥ 8 位且包含字母 + 数字。
- **FR-REG-03:** 输入聚焦时高亮当前字段(匹配设计稿"输入聚焦状态")。
- **FR-REG-04:** 输入错误时显示红边框 + 辅助文案(匹配"错误提示")。
- **FR-REG-05:** 注册成功 → 显示全屏确认 "Registration successful! Logging you in…",自动跳转 `/onboarding`。
- **FR-REG-06:** 邮箱已存在 → 弹窗 "Email already registered, please log in instead",带 `Go to Login` 按钮(匹配"注册失败")。
- **FR-REG-07:** 已有账号链接跳转 `/login`。

### 6.3 登录(FR-LOG)

- **FR-LOG-01:** 表单字段 —— `邮箱`、`密码`,可选 `记住我`。
- **FR-LOG-02:** 提交后返回 JWT/Session Cookie;成功后显示 "Login successful! Redirecting…" 跳转 `/dashboard`(若未完成引导则跳 `/onboarding`)。
- **FR-LOG-03:** 凭证错误 → 红色横幅 "Incorrect email or password."
- **FR-LOG-04:** 网络异常 → Toast "Network error, please try again."
- **FR-LOG-05:** "Forgot password?" 链接跳转 `/forgot-password`。

### 6.4 忘记 / 重置密码(FR-FP)

- **FR-FP-01:** 第 1 步 —— 输入邮箱 → 后端下发 6 位验证码,10 分钟过期。
- **FR-FP-02:** 第 2 步 —— 6 位验证码输入框,自动跳格 + `Click to resend`(60 秒冷却)。
- **FR-FP-03:** 第 3 步 —— `Password` + `Confirm Password`,规则:≥ 8 位、字母 + 数字、不能与历史密码相同。
- **FR-FP-04:** 两次密码不一致 → 红色横幅 "Passwords don't match" + 两个输入框红边框。
- **FR-FP-05:** 成功 → 对勾页 "Reset password successful!",带 `Go to login` 按钮。
- **FR-FP-06:** 每一步左上角显示 CareerMate logo,右上角显示 `Back` 按钮。

### 6.5 引导 Onboarding(FR-ONB)

- **FR-ONB-01:** 3 步向导,左侧步骤指示器(Welcome / Basic Information / Finish)。
- **FR-ONB-02:** 第 1 步 —— 欢迎页,`Start Setup` 主 CTA。
- **FR-ONB-03:** 第 2 步 —— `Your Role`、`Your Field`、`Your Goal` 下拉框,全部必填后 `Next` 才可点。
- **FR-ONB-04:** `Back` 返回上一步且不丢失数据。
- **FR-ONB-05:** 第 3 步 —— "Setup Complete!" 页,`Go to Dashboard` CTA。
- **FR-ONB-06:** 引导答案持久化到用户档案,可在"设置 → 职业与学习"中编辑。
- **FR-ONB-07:** 用户中途关闭页签,下次登录回到最后已完成步骤。

### 6.6 首屏 / Dashboard(FR-DASH)

- **FR-DASH-01:** 顶栏 —— 左侧 logo,右侧用户邮箱下拉菜单(`Personal Settings`、`Logout`)。
- **FR-DASH-02:** 左侧侧边栏 —— `My Resume` 区,带 `Upload Resume` 按钮。
- **FR-DASH-03:** 简历上传仅支持 `.pdf`,最大 5MB。超规则错误提示 "The file is too large. Please compress it before uploading",并提示 "Support only PDF file"。
- **FR-DASH-04:** 上传成功后显示文件名 + PDF 标签 + 可重新上传。
- **FR-DASH-05:** 主面板 —— 问候 "Hi, {firstName} 👋" + 副文案 "I'm here to help with your resume, interviews, and more. Just ask anything."
- **FR-DASH-06:** 聊天输入框固定底部;Enter 发送,Shift+Enter 换行。
- **FR-DASH-07:** 用户消息靠右气泡;AI 回复靠左气泡 + CareerMate 头像 + 流式打字指示器。
- **FR-DASH-08:** 如已上传简历,AI 回复会带简历上下文(system prompt 注入解析后文本)。
- **FR-DASH-09:** 会话持久化,刷新后可恢复。

### 6.7 个人设置(FR-SET)

- **FR-SET-01:** 左侧标签页 —— `Basic Info`、`Career & Learning`、`Account & Security`。
- **FR-SET-02:** **基本信息** —— 头像上传、显示名、邮箱(只读)、`Save changes` 按钮。
- **FR-SET-03:** **职业与学习** —— 与 Onboarding 相同的岗位/领域/目标字段;保存后更新聊天上下文。
- **FR-SET-04:** **账户与安全** —— `Login Email`、修改密码(当前/新/确认)。
- **FR-SET-05:** 新密码不一致 → 红色横幅 + 红边框(匹配"密码错误提示")。
- **FR-SET-06:** 保存成功右上角 Toast "Basic info updated successfully."(匹配"toast提示")。
- **FR-SET-07:** 保存失败红色 Toast "Failed to update, please try again."
- **FR-SET-08:** 退出登录清除会话,跳转 `/login`。

---

## 7. 非功能需求

1. **性能:** 登录后页面 4G 下首次可交互 < 2 秒;聊天流式响应 1.5 秒内开始。
2. **响应式:** 全部 7 个页面在 320 / 375 / 768 / 1024 / 1440 px 验证通过。
3. **可访问性:** WCAG AA 对比度;表单全键盘可达;焦点圈可见;错误字段设置 `aria-invalid`。
4. **安全:**
   - 密码使用 bcrypt/argon2 哈希。
   - JWT 或 httpOnly Session Cookie;状态变更接口启用 CSRF 保护。
   - 认证类接口限流(登录、注册、忘记密码发码)。
   - 简历文件加密存储,使用签名 URL 访问。
5. **隐私:** 对齐 GDPR —— 用户可在设置中删除账号与所有简历(MVP 阶段先工单处理)。
6. **可靠性:** 99.5% 可用性;认证与聊天接口监控告警。
7. **SEO:** 公开页面(`/`、`/login`、`/register`)可索引;登录后路由 `noindex`。
8. **可观测:** 前端错误上报 Sentry;关键事件(注册、引导完成、首次聊天)上报埋点。

---

## 8. 里程碑

### Sprint 1(第 1–2 周)— "Landing + 认证骨架"

- Landing 页 MVP(导航 + Hero)。
- 注册 + 登录页面,含主路径 + 错误态。
- 后端:用户表、密码哈希、Session/JWT。
- **DoD:** 新用户可注册并到达空 `/dashboard` 占位页。

### Sprint 2(第 3–4 周)— "引导 + 忘记密码"

- 引导 3 步向导,带持久化。
- 忘记/重置密码 4 步流程。
- 后端:邮件服务(下发验证码)、档案字段。
- **DoD:** 新用户完成引导,档案持久化;用户可端到端重置密码。

### Sprint 3(第 5–6 周)— "Dashboard + AI 聊天 MVP"

- Dashboard 布局(侧边栏 + 问候 + 聊天输入)。
- 简历上传(PDF,≤ 5MB,解析为文本)。
- AI 聊天流式响应 + 简历上下文 system prompt。
- **DoD:** 用户可上传简历,提问 "Review my resume",收到带上下文的回答。

### Sprint 4(第 7–8 周)— "设置 + 落地页打磨 + 上线"

- 个人设置(3 个标签页),含保存 Toast 与修改密码。
- Landing 剩余 section(Features、Testimonials、CTA、Footer)。
- 埋点、Sentry、SEO、可访问性审计。
- **DoD:** 全部 FR 与 NFR 达标;具备上线条件。

---

## 9. 风险与待决问题

| 风险 / 问题 | 负责人 | 解决时点 |
|---|---|---|
| AI 服务商选型(Claude vs OpenAI) | 工程负责人 | Sprint 3 Day 1 —— 影响流式与成本 |
| 简历解析库(pdf-parse vs 云端 OCR) | 工程 | Sprint 3 Day 2 |
| 事务邮件服务(SES / Resend / Postmark) | 工程 | Sprint 2 Day 1 |
| 文件存储(S3 vs Supabase Storage) | 工程 | Sprint 3 Day 1 |
| 注册时是否强制邮箱验证 | 产品 | Sprint 1 前 —— 目前默认推迟 |
| 头像存储方式(S3 vs 用名字首字母生成) | 产品 | Sprint 4 前 |
| 聊天记录保留策略 + 隐私公告 | 产品 + 法务 | Sprint 3 前 |

---

## 10. 成功指标

- **激活率:** 注册用户完成引导的比例 ≥ 70%。
- **参与度:** 完成引导后 7 日内发送 ≥ 1 条聊天消息的比例 ≥ 50%。
- **简历采用率:** 活跃用户中已上传简历的比例 ≥ 40%。
- **留存:** D7 活跃留存 ≥ 25%。
- **质量:** 上线后 2 周内无 P0 Bug;所有页面 Lighthouse 可访问性 ≥ 90。

---

## 11. 附录 —— 页面 × 状态矩阵

| 页面 | 覆盖状态 |
|---|---|
| Landing | 默认、移动端、CTA 点击 |
| 注册 | 默认、聚焦、校验错误、成功、邮箱已存在 |
| 登录 | 默认、校验错误、成功、网络异常 |
| 忘记密码 | 邮箱 → 验证码 → 新密码 → 不一致错误 → 成功 |
| 引导 | 欢迎、基本信息、完成 |
| Dashboard | 空态、已上传简历、上传中、上传错误、聊天回复 |
| 个人设置 | 基本信息、职业与学习、账户与安全、密码不一致、保存成功 Toast |

---

*PRD v1.0 结束。对应 Sprint 1–4 计划与统一 Backlog(覆盖 Landing、认证、引导、Dashboard/聊天、设置)。*
