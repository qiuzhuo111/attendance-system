# 基于 Spring Boot 与 Vue 3 的企业智能考勤管理系统

一个前后端分离的公司考勤管理系统，覆盖员工打卡、补卡/请假/出差/调休/加班申请、两级审批、考勤统计、Excel 报表和基础数据管理。

## 技术栈

- 后端：Java 17、Spring Boot 3.5.16、Spring MVC、Spring Data JPA、Spring Security、JWT、MySQL 8、Apache POI、Maven
- 前端：Vue 3、Vite 5、Element Plus、Pinia、Vue Router、Axios、ECharts
- 部署：Docker Compose、Nginx；也支持前后端单独启动

## 已实现功能

- 三种角色：员工、部门管理员、系统管理员；JWT 无状态认证和接口级权限控制
- 上/下班定位打卡，服务端时间偏差校验、Haversine 距离校验
- 并发安全：员工记录行锁、员工行锁、`员工 + 工作日` 唯一约束、请求 ID 幂等、乐观锁版本号
- 补卡、请假、出差、调休、加班申请；员工申请依次由部门管理员和系统管理员审批
- 自动计算迟到、早退和加班分钟；工作日 23:55 自动结算缺勤，并排除已批准的请假/出差/调休
- 员工/部门/时间段的考勤明细、员工汇总、Excel 导出
- 部门、职位、员工、考勤规则完整增删改查
- 深浅色主题、响应式 PC/移动端布局、加载与错误状态、动态仪表盘图表

## 目录

```text
attendance-system/
├─ backend/             Spring Boot API
├─ frontend/            Vue 3 单页应用
├─ database/
│  ├─ schema.sql        完整 DDL
│  └─ data.sql          演示初始数据
├─ docker-compose.yml   一键部署
└─ .env.example         部署环境变量示例
```

## 快速启动（Docker，推荐）

要求：Docker 24+ 与 Docker Compose v2。

1. 复制 `.env.example` 为 `.env`，务必修改数据库密码和 `JWT_SECRET`。
2. 在项目根目录执行：

```bash
docker compose up --build -d
```

3. 浏览器访问 `http://localhost`。首次启动会自动执行 `database/schema.sql` 与 `database/data.sql`。

停止服务：

```bash
docker compose down
```

如需连同数据库数据卷一起清除，可在确认不再需要数据后执行 `docker compose down -v`。

## 本地开发启动

要求：JDK 17、Maven 3.9+、Node.js 20+、MySQL 8.x。

### 1. 数据库

在 MySQL 中按顺序执行：

```text
database/schema.sql
database/data.sql
```

也可以只创建空的 `attendance_db`。`dev` 配置会让 JPA 更新表结构，并在库中没有 `admin` 时写入演示数据。

### 2. 后端

PowerShell 示例：

```powershell
cd backend
$env:DB_URL='jdbc:mysql://localhost:3306/attendance_db?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true&useSSL=false'
$env:DB_USERNAME='root'
$env:DB_PASSWORD='你的数据库密码'
$env:JWT_SECRET='至少32个随机字符的开发密钥'
mvn spring-boot:run
```

后端监听 `http://localhost:8080`。

### 3. 前端

```powershell
cd frontend
npm install
npm run dev
```

前端开发服务器为 `http://localhost:5173`，Vite 会将 `/api` 代理到后端。

## 演示账号

| 角色 | 用户名 | 密码 |
|---|---|---|
| 系统管理员 | `admin` | `Admin@123` |
| 部门管理员 | `manager` | `Admin@123` |
| 员工 | `employee` | `Admin@123` |

这些密码仅用于演示。生产环境必须在首次登录后修改，并建议接入密码复杂度、登录限流和审计策略。

## 关键配置

后端配置位于 `backend/src/main/resources/`：

- `DB_URL`、`DB_USERNAME`、`DB_PASSWORD`：MySQL 连接
- `JWT_SECRET`：JWT HMAC 密钥，生产环境必须使用至少 32 字节的高熵随机值
- `JWT_EXPIRATION_MINUTES`：令牌有效期，默认 480 分钟
- `CORS_ALLOWED_ORIGINS`：逗号分隔的前端来源，生产环境不要使用通配符
- `app.attendance.clock-skew-minutes`：客户端打卡时间允许偏差，默认 5 分钟

演示考勤规则的定位中心为上海市中心坐标。请以系统管理员身份进入“系统管理 → 考勤规则”，修改为公司真实经纬度与允许半径。浏览器定位在非 `localhost` 环境通常要求 HTTPS。

## 主要 API

| 方法 | 地址 | 说明 |
|---|---|---|
| POST | `/api/auth/login` | 登录并获取 JWT |
| GET | `/api/auth/me` | 当前用户信息 |
| POST | `/api/attendance/clock-in` | 上班打卡 |
| POST | `/api/attendance/clock-out` | 下班打卡 |
| GET | `/api/attendance/today` | 今日打卡状态 |
| GET | `/api/attendance/mine` | 我的考勤记录 |
| POST | `/api/applications` | 提交申请 |
| GET | `/api/applications/pending` | 待我审批 |
| POST | `/api/applications/{id}/approve` | 审批 |
| GET | `/api/reports/details` | 考勤明细 |
| GET | `/api/reports/summary` | 汇总报表 |
| GET | `/api/reports/export` | 导出 Excel |
| CRUD | `/api/admin/{users\|departments\|positions\|rules}` | 基础数据维护 |

除登录外，请求需携带 `Authorization: Bearer <token>`。

打卡请求示例：

```json
{
  "requestId": "9d0de8f4-7ec1-4a0f-9b5c-2c5d8c7515e0",
  "timestamp": "2026-09-18T09:00:00",
  "latitude": 31.2304160,
  "longitude": 121.4737010,
  "address": "办公园区 A 座"
}
```

同一次操作重试时必须复用 `requestId`，服务端会返回第一次操作结果，不会重复写入。

## 测试与构建

```powershell
cd backend
mvn test
mvn clean package

cd ../frontend
npm run build
```

后端测试使用 H2 的 MySQL 兼容模式，不依赖本地 MySQL。前端产物输出到 `frontend/dist/`。

## 安全说明

- 密码仅以 BCrypt（cost 12）哈希保存；接口不会返回密码字段。
- 所有 DTO 均有基础参数校验；JPA 使用参数绑定，避免 SQL 拼接注入。
- 部门管理员只能审批和查看本部门范围；系统管理接口仅系统管理员可访问。
- 生产环境应在反向代理层启用 HTTPS、登录限流、安全响应头、集中日志与数据库备份。
