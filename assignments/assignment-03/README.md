# MathMate 智能数学练习平台

一个前后端分离的小学数学练习平台：自动生成合法题目、在线答题、自动判题、错题同类练习、学习数据分析、学习周报与 PDF 试卷导出。

---

## 一、产品能做什么

MathMate 将“出题—练习—判题—错题复习—数据分析”连成完整闭环：

- **智能出题**：支持表内乘法、表内除法、表外乘法、表外除法、混合运算；可配置 1～300 道题，混合运算最多 6 个数、5 个运算符，可选括号和数值范围。
- **保证题目合法**：所有中间结果和最终结果均为 0～100 的整数，除法必须整除且除数不为 0，单次练习内自动去重。
- **在线练习**：支持逐题作答、答题卡跳转、计时、自动判题和逐题解析，每道题都会保存题型标签。
- **错题本**：答错自动收录，支持原题重做，也支持按错题题型比例生成同类练习，并排除原题和重复题。
- **学习分析**：展示平均正确率、累计题量、连续练习、待攻克错题、正确率趋势、题型掌握度和 GitHub 风格每日练习热力图。
- **学习周报**：每周统计题量、学习时长、正确率变化、每日节奏、薄弱题型、高频错题，并可一键生成推荐练习。
- **PDF 导出**：支持空白练习卷和含答案练习卷，结果页 PDF 带题型标签，采用中文宋体与 A4 分页。
- **账号与个性化**：支持注册登录、昵称修改、头像上传、密码修改；修改密码需要验证当前密码。
- **可选 Agent**：接入 DeepSeek 后，由模型把结构化周报事实改写成自然语言总结；未配置或调用失败时自动回退到确定性模板。

## 二、产品效果演示

### 学习概览

![学习概览：正确率、练习热力图、趋势和题型掌握度](docs/screenshots/dashboard.png)

### 出题、答题与结果

| 定制练习 | 在线答题 |
| --- | --- |
| ![练习配置](docs/screenshots/practice-setup.png) | ![在线答题](docs/screenshots/practice-session.png) |
| 按题型、题量、混合运算数、括号和打印方式生成练习。 | 题型标签、答题卡、计时和逐题作答。 |

| 练习结果 | 错题本 |
| --- | --- |
| ![练习结果](docs/screenshots/result.png) | ![错题本](docs/screenshots/wrong-book.png) |
| 自动统计得分、答对/答错数量，并支持导出 PDF。 | 错题自动带题型标签，可原题重做或生成同类练习。 |

### 错题同类练习

![同类练习设置：按题型比例分配题量并排除原题](docs/screenshots/wrong-practice-modal.png)

### 学习周报

![学习周报：指标变化、薄弱题型、高频错题与推荐练习](docs/screenshots/weekly-report.png)

### 设置与个人资料

| 设置页 | 个人资料浮层 |
| --- | --- |
| ![设置页](docs/screenshots/settings.png) | ![个人资料浮层](docs/screenshots/profile-popover.png) |
| 昵称可直接修改，修改密码需要输入当前密码验证。 | 点击左下角用户信息查看个人资料和加入时间。 |

### PDF 样张

![PDF 样张预览：含答案与题型标签的 A4 练习卷](docs/screenshots/pdf-preview.png)

[下载当前版本 PDF 样张](samples/综合能力挑战_含答案_题型标签.pdf)

## 三、功能清单

### 出题引擎

- 表内乘法：两个 1～9 的因数。
- 表内除法：除数与商均在 1～9 范围内。
- 表外乘法：至少一个因数大于 9，同时控制结果不超过设定上限。
- 表外除法：表外除数或商，商保持整数。
- 混合运算：支持 2～6 个数、1～5 个运算符，可启用括号。
- 题量与范围：题目数量 1～300，数值上限 10～100，乘法因子上限 9～30。
- 合法性约束：结果和中间结果不超过 100 且为整数，除法一定整除，除数不可能为 0。
- 自动去重：按题型规范化表达式，避免重复题以及加法、乘法交换产生的等价重复。

### 练习与错题闭环

- 在线逐题作答、答题卡跳转、计时和提交确认。
- 提交后自动判题，展示正确率、答对/答错数量、用时和逐题回顾。
- 每道题保存 `question_type`，在答题页、结果页、错题本、统计页和结果页 PDF 中统一使用。
- 错题本支持待攻克、全部、已掌握三种筛选。
- 支持选择多道错题，按题型比例分配题量生成同类练习。
- 原题重做使用错题原表达式；同类练习会排除用户全部错题原题和本次已生成题目。
- 同一错题连续答对 2 次后自动标记为已掌握，也支持手动调整掌握状态。

### 学习数据与周报

- 学习概览：平均正确率、累计答题、连续练习天数、待攻克错题。
- ECharts 图表：正确率趋势、题型掌握度、周报每日节奏和薄弱题型。
- 练习热力图：按每日做题量分 0、1～9、10～19、20～39、40+ 五档着色，可查看单日详情。
- 学习周报：本周题量、练习次数、学习时长、正确率环比、每日节奏、薄弱题型和高频错题。
- 推荐练习：综合薄弱题型生成推荐配置，支持一键创建推荐练习。
- 周报调度：每周一 00:05 自动生成上一周周报。

### 账号、头像与输出

- 注册、登录、JWT 认证、BCrypt 密码存储。
- 点击左下角用户信息打开个人资料浮层，设置页提供资料编辑入口。
- 昵称可直接修改，用户名只读，修改密码必须验证当前密码。
- 头像默认上传到后端本地目录；配置阿里云 OSS 后切换为浏览器直传 OSS。
- 空白卷与含答案卷 PDF 导出，使用 `html2canvas + jsPDF` 在浏览器端完成中文排版和 A4 分页。

## 四、快速开始

### 环境要求

| 环境 | 版本 |
| --- | --- |
| Java | 17 |
| Maven | 3.9+ |
| Node.js | 18+ |
| MySQL | 8+ |
| Python | 3.10+（仅 Agent 功能需要，可选） |

### 1. 克隆并安装前端依赖

```bash
git clone https://github.com/yuwen-xiao/Advanced-SE.git
cd Advanced-SE/assignments/assignment-03

npm install --prefix frontend
```

以下命令默认都在 `Advanced-SE/assignments/assignment-03` 目录执行。

### 2. 配置可选功能

不配置 DeepSeek 和 OSS 也可以正常运行：周报会自动使用模板总结，头像使用本地上传。

```bash
cp agent-service/.env.example agent-service/.env
cp scripts/oss.env.example scripts/oss.env
```

需要 DeepSeek 时，再执行 Agent 依赖安装并填写 `agent-service/.env`：

```bash
bash scripts/setup-agent.sh
```

```env
DEEPSEEK_API_KEY=填写自己密钥
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat
```

### 3. 启动 MySQL

打开第一个终端：

```bash
bash scripts/start-mysql.sh
```

脚本会优先复用本机可用的 MySQL；如果 `3306` 已被占用但当前账号无法连接，可以改用独立端口。两个终端都需要设置相同环境变量：

```bash
export MYSQL_PORT=3307
export MYSQL_SOCKET=/tmp/mathmate-mysql-3307.sock
```

### 4. 初始化数据库并启动项目

打开第二个终端：

```bash
bash scripts/setup-db.sh
bash scripts/dev.sh
```

访问地址：

- 前端：<http://localhost:5173>
- 后端健康检查：<http://localhost:8080/api/health>
- Agent 健康检查：<http://127.0.0.1:8000/health>

演示账号：

```text
用户名：demo
密码：demo123
```

`Ctrl+C` 可以停止后端、前端和 Agent。脚本会在 macOS 上自动尝试使用 IntelliJ IDEA 自带的 Maven。

### 使用 Docker MySQL

如果本机 `3306` 端口空闲，也可以使用 Docker 启动 MySQL：

```bash
docker compose up -d
export MYSQL_ROOT_PASSWORD=root
bash scripts/setup-db.sh
bash scripts/dev.sh
```

## 五、可选配置

### DeepSeek 周报 Agent

配置文件：`agent-service/.env`

```env
DEEPSEEK_API_KEY=填写自己密钥
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat
DEEPSEEK_TIMEOUT_SECONDS=20
```

未填写 Key、Agent 未启动、请求超时、返回格式错误或内容审核未通过时，Java 后端会自动回退到模板总结，不影响周报生成和推荐练习。

### 阿里云 OSS 头像上传

配置文件：`scripts/oss.env`

```env
OSS_ENABLED=false
OSS_ENDPOINT=填写自己的OSS Endpoint
OSS_BUCKET='填写自己的Bucket名称'
OSS_ACCESS_KEY_ID='填写自己的AccessKey ID'
OSS_ACCESS_KEY_SECRET='填写自己的AccessKey Secret'
OSS_PUBLIC_BASE_URL='填写自己的Bucket公网地址'
```

将 `OSS_ENABLED` 改为 `true` 后启用浏览器直传 OSS。完整配置步骤见 [docs/ALIYUN_OSS_SETUP.md](docs/ALIYUN_OSS_SETUP.md)。

`.env`、`scripts/oss.env` 已被 `.gitignore` 忽略，请勿提交真实密钥。

### 常用后端环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DB_URL` | `jdbc:mysql://localhost:3306/mathmate...` | MySQL 连接地址 |
| `DB_USERNAME` | `mathmate` | 数据库用户名 |
| `DB_PASSWORD` | `mathmate` | 数据库密码 |
| `JWT_SECRET` | 开发默认值 | 生产环境请替换为至少 32 字节随机密钥 |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | 前端跨域白名单 |
| `DEMO_ENABLED` | `true` | 首次启动是否创建演示账号和演示数据 |

## 六、关键设计

### 整体架构

```text
Vue 3 + TypeScript 前端
        │ REST /api
        ▼
Spring Boot 3 + MyBatis 后端
        │                    │
        ▼                    ▼
     MySQL 8          Python FastAPI Agent
                             │
                             ▼
                    DeepSeek（可选）
```

前端负责页面交互、ECharts 图表和浏览器端 PDF 生成；Java 后端负责认证、出题、判题、错题本、统计、周报事实和推荐配置；Python Agent 只负责可选的周报自然语言改写。

### 出题合法性与题型标签

1. 每种题型独立生成候选题目，并为表达式计算规范化键用于去重。
2. 混合运算最多使用 6 个数、5 个运算符；根据配置决定是否生成括号。
3. 每一步中间结果和最终结果都限制为 0～100 的整数。
4. 除法只生成整除表达式，除数始终大于 0。
5. 每道题保存 `question_type`，供统计、错题复习和 PDF 展示使用。

### 错题同类练习

同类练习不是简单替换数字，而是按原错题的题型定向生成：

1. 读取用户选择或全部待攻克错题。
2. 按 `question_type` 分组并统计各题型数量。
3. 按题型比例把目标题量分配到各题型，确保每种参与题型至少获得题量。
4. 从用户所有错题中提取规范化键，排除原题。
5. 每生成一批题目后继续加入排除集合，避免同类练习内部重复。
6. 原题重做则直接保留错题原表达式，不经过生成器改写。

### 学习周报与 Agent 分层

1. `WeeklyMetricsService` 计算本周题量、正确率、环比、每日节奏、薄弱题型和高频错题。
2. 薄弱题型至少需要 3 道样本，推荐练习由 Java 确定性分配题量。
3. Java 将结构化 `WeeklyFacts` 发送给 FastAPI Agent。
4. DeepSeek 只返回 `summary / highlights / suggestions`，不参与统计和推荐决策。
5. Agent 返回会经过结构校验和内容审核；任意环节失败都回退到模板。
6. 每次模型调用写入 `agent_runs`，记录模型、耗时、状态和错误信息。

## 七、接口与数据库

### 核心 API

| 模块 | 主要接口 |
| --- | --- |
| 认证 | `POST /api/auth/register`、`POST /api/auth/login`、`GET /api/auth/me` |
| 练习 | `POST /api/practice/sessions`、`GET /api/practice/sessions/{id}`、`POST /api/practice/sessions/{id}/submit` |
| PDF 工作表 | `POST /api/practice/worksheets` |
| 错题本 | `GET /api/wrong-book`、`POST /api/wrong-book/practice`、`PATCH /api/wrong-book/{id}/mastered` |
| 学习统计 | `GET /api/stats/dashboard` |
| 学习周报 | `GET /api/reports/weekly/latest`、`GET /api/reports/weekly`、`POST /api/reports/weekly/generate`、`POST /api/reports/weekly/{id}/recommended-practice` |
| 设置与头像 | `GET/PUT /api/settings/profile`、`PUT /api/settings/password`、`POST /api/settings/avatar/*` |

除注册、登录和健康检查外，接口均需要：

```text
Authorization: Bearer <token>
```

### 主要数据表

- `users`：账号、昵称、头像地址、创建时间。
- `practice_sessions`：每次练习的配置、题量、正确率、用时和状态。
- `practice_questions`：逐题表达式、正确答案、用户答案、是否正确、题型和规范化键。
- `wrong_questions`：错题本、题型标签、错误次数、连续答对次数和掌握状态。
- `weekly_reports`：周报指标快照、叙述结果、推荐配置和已读状态。
- `agent_runs`：模型调用状态、耗时、审核状态和错误信息。

后端启动时会执行 `backend/src/main/resources/schema.sql` 创建缺失表；已有数据库可运行 `bash scripts/setup-db.sh` 自动补齐结构。

## 八、测试与验证

### 前端构建

```bash
npm install --prefix frontend
npm --prefix frontend run build
```

### 后端测试

```bash
cd backend
mvn test
cd ..
```

### Agent 测试

```bash
bash scripts/setup-agent.sh
cd agent-service
.venv/bin/python -m pytest -q
cd ..
```

当前版本已完成以下验证：

- 全新数据库可自动创建表并生成演示数据。
- 前端生产构建、后端单元测试和 Agent 测试可运行。
- 无 DeepSeek Key 时周报自动使用模板回退。
- 2～6 个数混合运算可生成带括号的合法整数题。
- 错题同类练习可按题型分配题量并排除原题、重复题。
- 浏览器端可导出中文 A4 PDF，结果页 PDF 含答案和题型标签。
- 个人资料、头像上传和修改密码流程可用。

## 九、项目结构

```text
assignment-03/
├── README.md
├── agent-service/              Python FastAPI 周报 Agent
├── backend/                    Spring Boot + MyBatis 后端
├── db/                         数据库初始化与迁移脚本
├── docs/                       截图与 OSS 配置说明
├── frontend/                   Vue 3 + TypeScript 前端
├── samples/                    当前版本 PDF 样张
├── scripts/                    本地启动与环境配置脚本
└── docker-compose.yml          Docker MySQL 配置
```

更多说明：

- [阿里云 OSS 配置](docs/ALIYUN_OSS_SETUP.md)
- [周报 Agent 说明](agent-service/README.md)
