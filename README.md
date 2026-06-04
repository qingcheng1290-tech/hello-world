# hello-world
# 在线医疗挂号与诊疗记录管理系统
## 课程设计报告

---

## 一、系统概述

### 1.1 项目背景
社区卫生服务中心需要管理医生排班、在线挂号、诊疗记录等业务。本系统基于 Java Web 技术，采用 B/S 架构，为管理员、医生、患者三类用户提供完整的医疗挂号与诊疗管理功能。

### 1.2 开发环境
- **开发工具**：IntelliJ IDEA 2025.1.3
- **数据库**：MySQL (Navicat Premium 17.1.5 管理)
- **Web 服务器**：Apache Tomcat 8.5
- **JDK 版本**：Java 1.8
- **前端技术**：HTML + CSS + JavaScript + jQuery 3.4.1
- **后端技术**：Java Servlet + JDBC + MySQL
- **第三方库**：fastjson 1.2.66, mysql-connector-java 8.0.16

---

## 二、系统设计

### 2.1 系统架构

采用三层架构设计：
1. **表现层**（Web层）：HTML + CSS + JS，通过 AJAX 与后端交互
2. **业务逻辑层**（Service层）：处理业务逻辑
3. **数据访问层**（DAO层）：通过 JDBC 操作数据库

架构层次：
```
┌─────────────────────────────────────┐
│  表现层: HTML / JS / CSS / jQuery   │
├─────────────────────────────────────┤
│  Servlet层: 接收请求，返回 JSON      │
├─────────────────────────────────────┤
│  Service层: 业务逻辑处理            │
├─────────────────────────────────────┤
│  DAO层: 数据库操作（JDBC）          │
├─────────────────────────────────────┤
│  数据库: MySQL (clinic_system)       │
└─────────────────────────────────────┘
```

### 2.2 角色设计

| 角色 | 权限 | 主要功能 |
|------|------|---------|
| 管理员 (roleId=1) | 最高权限 | 医生管理、排班管理、患者管理、工作量统计 |
| 医生 (roleId=2) | 中等 | 查看挂号列表、填写/编辑诊疗记录 |
| 患者 (roleId=3) | 最低 | 在线挂号、查询挂号记录、查看就诊历史、管理个人信息 |

### 2.3 数据表设计

#### 2.3.1 用户表 (users)
| 字段 | 类型 | 说明 |
|------|------|------|
| userId | INT (PK, AUTO_INCREMENT) | 用户ID |
| email | VARCHAR(100) (UNIQUE) | 登录邮箱 |
| password | VARCHAR(100) | 登录密码 |
| roleId | INT | 角色: 1=管理员, 2=医生, 3=患者 |
| status | INT | 状态: 1=启用, 0=禁用 |

#### 2.3.2 医生表 (doctors)
| 字段 | 类型 | 说明 |
|------|------|------|
| doctorId | INT (PK, AUTO_INCREMENT) | 医生ID |
| userId | INT (FK→users.userId) | 关联用户ID |
| name | VARCHAR(50) | 姓名 |
| department | VARCHAR(50) | 科室 |
| phone | VARCHAR(20) | 联系方式 |
| title | VARCHAR(50) | 职称 |

#### 2.3.3 患者表 (patients)
| 字段 | 类型 | 说明 |
|------|------|------|
| patientId | INT (PK, AUTO_INCREMENT) | 患者ID |
| userId | INT (FK→users.userId) | 关联用户ID |
| name | VARCHAR(50) | 姓名 |
| phone | VARCHAR(20) | 联系方式 |
| birthDate | DATE | 出生日期 |
| idNumber | VARCHAR(18) | 证件号 |

#### 2.3.4 排班表 (schedules)
| 字段 | 类型 | 说明 |
|------|------|------|
| scheduleId | INT (PK, AUTO_INCREMENT) | 排班ID |
| doctorId | INT (FK→doctors.doctorId) | 医生ID |
| scheduleDate | DATE | 日期 |
| timeSlot | VARCHAR(20) | 时段（上午/下午/晚班） |
| maxPatients | INT | 最大接诊人数 |
| bookedCount | INT | 已预约人数 |
| status | INT | 状态: 1=可用, 0=已满, -1=停诊 |

#### 2.3.5 挂号表 (appointments)
| 字段 | 类型 | 说明 |
|------|------|------|
| appointmentId | INT (PK, AUTO_INCREMENT) | 挂号ID |
| patientId | INT (FK→patients.patientId) | 患者ID |
| doctorId | INT (FK→doctors.doctorId) | 医生ID |
| scheduleId | INT (FK→schedules.scheduleId) | 排班ID |
| appointmentTime | DATETIME | 挂号时间 |
| status | VARCHAR(20) | 状态: 已预约/已就诊/已取消 |
| symptom | VARCHAR(500) | 病情描述 |

#### 2.3.6 诊疗记录表 (medical_records)
| 字段 | 类型 | 说明 |
|------|------|------|
| recordId | INT (PK, AUTO_INCREMENT) | 记录ID |
| appointmentId | INT (FK→appointments.appointmentId) | 挂号ID |
| diagnosis | TEXT | 诊断内容 |
| treatment | TEXT | 治疗方案 |
| medication | TEXT | 用药方案 |
| notes | TEXT | 备注 |

### 2.4 主外键关系

```
users ──→ doctors (userId)
users ──→ patients (userId)
doctors ──→ schedules (doctorId)
patients ──→ appointments (patientId)
doctors ──→ appointments (doctorId)
schedules ──→ appointments (scheduleId)
appointments ──→ medical_records (appointmentId)
```

所有外键均设置为 ON DELETE CASCADE ON UPDATE CASCADE，保证数据完整性。

---

## 三、系统实现

### 3.1 项目结构

```
OnlineClinic/
├── sql/init.sql                    # 数据库初始化脚本
├── src/edu/wtbu/
│   ├── pojo/
│   │   ├── Result.java             # 统一返回结果
│   │   └── Page.java              # 分页对象
│   ├── helper/
│   │   └── MySqlHelper.java       # JDBC 帮助类
│   ├── dao/
│   │   ├── UserDao.java           # 用户数据访问
│   │   ├── DoctorDao.java         # 医生数据访问
│   │   ├── PatientDao.java        # 患者数据访问
│   │   ├── ScheduleDao.java       # 排班数据访问
│   │   ├── AppointmentDao.java    # 挂号数据访问
│   │   └── MedicalRecordDao.java  # 诊疗记录数据访问
│   ├── service/
│   │   ├── UserService.java       # 用户业务逻辑
│   │   ├── DoctorService.java     # 医生业务逻辑
│   │   ├── PatientService.java    # 患者业务逻辑
│   │   ├── ScheduleService.java   # 排班业务逻辑
│   │   ├── AppointmentService.java# 挂号业务逻辑
│   │   └── MedicalRecordService.java# 诊疗记录业务逻辑
│   ├── servlet/ (20个 Servlet)     # 控制器层
│   └── filter/
│       └── EncodingFilter.java    # 字符编码过滤器
└── WebContent/
    ├── Login.html                  # 登录页面
    ├── Register.html               # 患者注册页面
    ├── Admin.html                  # 管理员控制台
    ├── Doctor.html                 # 医生工作台
    ├── Patient.html                # 患者门户
    ├── css/clinic.css              # 样式文件
    ├── js/*.js                     # JavaScript 文件
    └── WEB-INF/
        ├── web.xml                 # Web 配置
        └── lib/*.jar               # 依赖 JAR 包
```

### 3.2 关键功能实现

#### 3.2.1 用户登录与角色路由
- 用户输入邮箱密码，后端校验后返回角色信息
- 前端根据 roleId 自动跳转到对应页面
- 支持 7 天自动登录（localStorage）

#### 3.2.2 管理员功能
- **医生管理**：增删改查，创建医生时自动创建用户账号
- **排班管理**：设置医生门诊日期、时段、接诊人数上限
- **患者管理**：查看患者信息
- **工作量统计**：按时间段统计接诊人数（多表联查）

#### 3.2.3 医生功能
- **挂号管理**：查看分配给自己的挂号列表，按状态筛选
- **诊疗记录**：录入诊断内容、治疗方案、用药方案
- 录入诊疗记录后自动将挂号状态更新为"已就诊"

#### 3.2.4 患者功能
- **在线挂号**：选择科室→选择医生时段→挂号
- **我的挂号**：查看挂号记录，可取消"已预约"状态的挂号
- **就诊历史**：查看历史诊疗记录（多表联查）
- **个人信息**：编辑个人资料

### 3.3 多表联查实现

系统多处使用多表联查，例如：
1. **挂号列表**：appointments LEFT JOIN doctors LEFT JOIN patients LEFT JOIN schedules
2. **诊疗记录**：medical_records LEFT JOIN appointments LEFT JOIN doctors LEFT JOIN patients
3. **工作量统计**：appointments LEFT JOIN doctors GROUP BY doctorId

### 3.4 挂号状态流转

```
已预约 ──→ (医生录入诊疗) ──→ 已就诊
已预约 ──→ (患者取消) ──→ 已取消
```
取消时减少对应排班的已预约人数。

---

## 四、测试用例

### 4.1 登录测试

| 测试项 | 输入 | 预期结果 | 实际结果 |
|--------|------|---------|---------|
| 管理员登录 | admin@clinic.com / 123456 | 跳转管理员页面 | ✅ |
| 医生登录 | zhangsan@clinic.com / 123456 | 跳转医生工作台 | ✅ |
| 患者登录 | patient1@test.com / 123456 | 跳转患者门户 | ✅ |
| 错误邮箱 | unknown@test.com / 123456 | 提示"邮箱不存在" | ✅ |
| 错误密码 | admin@clinic.com / wrong | 提示"密码错误" | ✅ |

### 4.2 功能测试

| 测试项 | 操作 | 预期结果 | 实际结果 |
|--------|------|---------|---------|
| 添加医生 | 填写医生信息 | 医生列表新增记录 | ✅ |
| 编辑医生 | 修改医生信息 | 信息更新 | ✅ |
| 删除医生 | 删除医生 | 医生和用户一起删除 | ✅ |
| 添加排班 | 选择医生、日期、时段 | 排班列表新增 | ✅ |
| 编辑排班 | 修改排班信息 | 排班更新 | ✅ |
| 删除排班 | 删除排班 | 排班删除 | ✅ |
| 在线挂号 | 选择科室、医生、时段 | 挂号成功 | ✅ |
| 取消挂号 | 取消已预约挂号 | 状态更新为"已取消" | ✅ |
| 填写诊疗记录 | 录入诊断、用药 | 记录保存，状态变为已就诊 | ✅ |
| 查询就诊历史 | 患者查看历史记录 | 显示所有诊疗记录 | ✅ |
| 工作量统计 | 按时间段查询 | 显示统计结果 | ✅ |

---

## 五、部署说明

### 5.1 数据库部署
1. 打开 Navicat Premium 17
2. 执行 `sql/init.sql` 创建数据库和表结构
3. 确认 root 用户密码，如需修改则在 `MySqlHelper.java` 中更新

### 5.2 项目部署（IntelliJ IDEA）
1. File → Open → 选择 `OnlineClinic` 目录
2. 配置 Tomcat Server（Run → Edit Configurations → Add New → Tomcat Server → Local）
3. Deployment 中添加 `OnlineClinic` Artifact
4. 启动 Tomcat，访问 `http://localhost:8080/OnlineClinic/`

### 5.3 测试账号

| 角色 | 邮箱 | 密码 |
|------|------|------|
| 管理员 | admin@clinic.com | 123456 |
| 医生（张三） | zhangsan@clinic.com | 123456 |
| 医生（李四） | lisi@clinic.com | 123456 |
| 医生（王五） | wangwu@clinic.com | 123456 |
| 患者（赵六） | patient1@test.com | 123456 |
| 患者（孙七） | patient2@test.com | 123456 |
| 患者（周八） | patient3@test.com | 123456 |

---

## 六、总结

本系统完整实现了在线医疗挂号与诊疗记录管理的基本功能：
- ✅ 三种角色区分（管理员/医生/患者）
- ✅ 医生排班管理
- ✅ 在线挂号功能
- ✅ 诊疗记录填写
- ✅ 历史记录查询
- ✅ 工作量统计
- ✅ 多表联查
- ✅ 增删查改完整 CRUD
- ✅ 主外键约束保证数据完整性

使用 JDBC + HTML + JS 的纯 Servlet 架构，结构清晰、易于理解和扩展。
