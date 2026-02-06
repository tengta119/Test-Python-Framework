# API 自动化测试框架

基于 pytest 的 YAML 驱动 API 自动化测试框架，支持 Mock 服务集成、数据链路追踪和全面测试报告生成。

## 功能特性

- **YAML 驱动测试** - 通过 YAML 文件定义测试用例，支持数据驱动测试
- **数据提取与关联** - 支持从响应中提取数据并传递给后续接口
- **动态参数替换** - 通过 `${function()}` 语法动态调用自定义函数
- **多格式断言** - 支持 contains、eq、ne、rv、db 等多种断言策略
- **Mock 服务** - 内置 Flask Mock 服务，支持 JWT 认证
- **测试报告** - 支持 Allure 和 TMReport 两种报告格式
- **通知集成** - 支持钉钉机器人测试结果通知
- **数据库支持** - 支持 MySQL、Redis、MongoDB 等多种数据源

## 快速开始

### 安装依赖

```bash
pip install -r requirements.txt
```

### 启动 Mock 服务

```bash
cd mock_server/api_server
python base/flask_service.py
```

### 运行测试

```bash
# 运行所有测试
python run.py

# 或直接使用 pytest
pytest testcase/ -v
```

## 目录结构

```
Test-Automation-Framework/
├── base/                   # 核心请求处理模块
│   ├── apiutil.py         # API 请求处理核心
│   └── ...
├── common/                 # 公共模块
│   ├── assertions.py      # 断言实现
│   ├── debugtalk.py       # YAML 函数替换
│   ├── sendrequest.py     # HTTP 请求封装
│   └── ...
├── conf/                   # 配置文件
│   ├── config.ini         # 外部配置
│   └── setting.py         # 核心设置
├── data/                   # 测试数据
├── testcase/               # 测试用例
├── mock_server/            # Mock 服务
├── report/                 # 测试报告
└── logs/                   # 日志文件
```

## YAML 测试用例示例

```yaml
- baseInfo:
    api_name: 用户登录
    url: /dar/user/login
    method: POST
    header:
      Content-Type: application/json
  testCase:
    - case_name: 正常登录
      data:
        username: test01
        password: admin123
      validation:
        - contains: { 'msg': 'success' }
        - eq: { 'status_code': 200 }
      extract:
        token: $.token
```

## 扩展规划

本框架具有良好的可扩展性，以下是从技术角度规划的可扩展和深化方向：

### 一、架构层面

#### 1. 插件化架构改造 ⭐⭐⭐⭐⭐
**技术目的：** 实现模块解耦，支持自定义扩展点

**实现方向：**
- 引入 pytest-hook 插件体系
- 定义清晰的扩展接口（IAssertion, IExtractor, IDataGenerator）
- 支持插件热加载和配置化注册

**引入阶段：** 中期 - 当框架稳定后，需要扩展生态时

**简历价值：** 架构设计能力体现

#### 2. 分布式执行架构 ⭐⭐⭐⭐⭐
**技术目的：** 支持大规模并发测试执行，缩短回归测试时间

**实现方向：**
```
Master节点 (调度)
  ├── 任务分发 (基于测试依赖拓扑)
  ├── 结果收集 (集中化报告)
  └── 失败重试管理

Worker节点 (执行)
  ├── 实例隔离 (Docker容器化)
  ├── 环境切换 (dev/test/stage)
  └── 资源监控
```

**引入阶段：** 后期 - 测试用例超过 500+、单次执行 > 30 分钟时

**技术栈：** pytest-xdist, Celery, Redis

#### 3. 测试数据管理层 ⭐⭐⭐⭐
**技术目的：** 解决 extract.yaml 单文件并发冲突，支持数据版本管理

**实现方向：**
- 使用 Redis/SQLite 替代 YAML 文件存储
- 引入命名空间隔离（session_id / test_case_id）
- 支持数据快照和回滚
- 实现数据可视化面板

**引入阶段：** 早期 - 解决并发隐患

---

### 二、工程实践

#### 4. CI/CD 深度集成 ⭐⭐⭐⭐
**技术目的：** 实现自动化测试流水线，支持门禁机制

**实现方向：**
```yaml
Pipeline:
  - 触发: Git Push / PR
  - 环境准备: Docker Compose (应用 + DB + Mock)
  - 静态检查: Black + Flake8 + MyPy
  - 单元测试: pytest --cov
  - 接口测试: pytest -k "smoke"
  - 全量测试: 并行执行
  - 报告发布: Allure S3 / 企业内部平台
  - 质量门禁: 覆盖率 > 80%, 阻塞失败用例
```

**技术栈：** Jenkins / GitHub Actions / GitLab CI, Docker, SonarQube

**引入阶段：** 早期 - 基础建设阶段

#### 5. 测试用例管理系统 ⭐⭐⭐⭐
**技术目的：** 可视化管理测试用例，与需求管理联动

**实现方向：**
```
Web UI:
├── 用例库管理 (YAML 转可视化编辑)
├── 执行计划配置 (定时/触发式)
├── 趋势分析 (通过率趋势)
└── 报告中心 (Allure 集成)
```

**引入阶段：** 中期 - 当用例数量快速增长、需要协作管理时

#### 6. 测试环境管理平台 ⭐⭐⭐⭐
**技术目的：** 解决环境不一致导致的测试失败，支持多环境并行测试

**实现方向：**
- 环境抽象层
- Docker 容器编排
- 自动化环境搭建和销毁
- 数据初始化和归档

**引入阶段：** 中期 - 需要多环境验证时

---

### 三、测试与质量保障

#### 7. 性能测试模块 ⭐⭐⭐⭐⭐
**技术目的：** 监控接口响应时间，识别性能瓶颈

**实现方向：**
```yaml
# 性能断言扩展
performance:
  - response_time: 500      # 响应时间 < 500ms
  - throughput: 1000        # 支持 1000 RPS
  - error_rate: 0.01         # 错误率 < 1%
```

**技术栈：** Locust, JMeter API, Prometheus

**引入阶段：** 早期 - 性能需求出现时

**简历价值：** 性能测试与优化

#### 8. Mock Server 增强 ⭐⭐⭐⭐
**技术目的：** 提供更强大的 Mock 能力，支持动态数据生成和异常模拟

**实现方向：**
```yaml
mock_config:
  - api: /dar/user/login
    response:
      - condition: ${request.username} == "test_fail"
        code: 401
        delay: 2000  # 模拟慢接口
      - default:
        code: 200
        token: ${generate_jwt_token()}
```

**引入阶段：** 中期 - 需要复杂场景模拟时

#### 9. 混沌测试模块 ⭐⭐⭐⭐⭐
**技术目的：** 测试系统容错能力，验证降级策略

**实现方向：**
```yaml
chaos_tests:
  - name: "数据库连接延迟测试"
    fault: db_latency_500ms
    duration: 30s
    validation:
      - interface: /api/user/info
        expected: "请求成功或返回友好错误码"
```

**技术栈：** Chaos Mesh / 自定义故障注入

**引入阶段：** 后期 - 系统稳定性要求高时

**简历价值：** 高可用与故障演练经验

#### 10. 数据一致性校验 ⭐⭐⭐⭐⭐
**技术目的：** 验证跨服务数据一致性，检测脏读/幻读问题

**实现方向：**
```yaml
data_consistency:
  - apis:
      - name: create_order
        extract: order_id
      - name: check_inventory
        verify: $.order_id == ${order_id}
    timeout: 10s  # 最终一致性容忍时间
```

**引入阶段：** 中期 - 微服务架构下需要

**简历价值：** 分布式系统测试经验

---

### 四、性能与稳定性

#### 11. 请求池与连接复用 ⭐⭐⭐
**技术目的：** 减少连接建立开销，提升请求吞吐量

**实现方向：**

```python
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

adapter = HTTPAdapter(
    pool_connections=10,
    pool_maxsize=20,
    max_retries=Retry(total=3, backoff_factor=0.5)
)
```

**引入阶段：** 早期 - 基础性能优化

#### 12. 异步执行框架 ⭐⭐⭐⭐
**技术目的：** 支持高并发测试，减少总体执行时间

**技术栈：** pytest-xdist, pytest-asyncio

**引入阶段：** 中期 - 需要加速回归测试时

**简历价值：** 异步编程与并发优化

#### 13. 智能重试与熔断机制 ⭐⭐⭐⭐
**技术目的：** 提高测试稳定性，避免雪崩效应

**实现方向：**
- 智能重试策略（区分可重试错误）
- 熔断器模式（CLOSED / OPEN / HALF_OPEN）
- 指数退避算法

**引入阶段：** 早期 - 提升测试稳定性

**简历价值：** 高可用架构思维

#### 14. 资源监控与告警 ⭐⭐⭐⭐
**技术目的：** 实时监控测试执行状态，及时发现资源瓶颈

**实现方向：**
- CPU、内存、磁盘 IO、网络 IO 监控
- 阈值告警
- Prometheus + Grafana 可视化

**技术栈：** Prometheus, Grafana, ELK

**引入阶段：** 中期 - 需要监控能力时

---

### 五、可维护性与可扩展性

#### 15. 配置中心化 ⭐⭐⭐
**技术目的：** 解决配置分散问题，支持配置版本管理和动态更新

**技术栈：** Apollo / Nacos / Consul

**引入阶段：** 早期 - 基础架构优化

#### 16. 测试数据工厂模式 ⭐⭐⭐
**技术目的：** 解决测试数据维护难题，支持数据生成策略和复用

**技术栈：** Factory Boy, Faker

**引入阶段：** 早期 - 减少手工维护

**简历价值：** 设计模式应用

#### 17. 领域特定语言 (DSL) ⭐⭐⭐⭐⭐
**技术目的：** 降低 YAML 复杂度，提升测试用例可读性

**实现方向：**
```python
@dsl.command
def 用户登录(username, password):
    return {...}

@dsl.sequence('购物流程')
def 购物流程():
    yield 用户登录('test01', 'admin123')
    yield 添加商品(商品ID=1001)
    yield 创建订单()
```

**技术栈：** PLY, Lark

**引入阶段：** 中期 - 需要提升可读性时

**简历价值：** DSL 设计与编译器思维

#### 18. AOP 面向切面测试 ⭐⭐⭐⭐
**技术目的：** 实现横切关注点复用，降低代码重复

**实现方向：**
- 定义认证检查、限流检查、日志记录等切面
- YAML 中声明式应用切面
- 测试前后置逻辑自动注入

**引入阶段：** 中期 - 提升代码复用性

**简历价值：** AOP 编程思维

#### 19. 智能缺陷分析 ⭐⭐⭐⭐⭐
**技术目的：** 自动分析失败原因，生成修复建议

**实现方向：**
```python
{
  "error_type": "数据不一致",
  "root_cause": "缓存未刷新导致读取到过期数据",
  "suggested_fix": "在更新 API 后添加缓存刷新步骤",
  "related_issues": ["ISSUE-123", "ISSUE-456"]
}
```

**技术栈：** 规则引擎, Scikit-learn（历史数据训练）

**引入阶段：** 后期 - 积累足够历史数据后

**简历价值：** AI/ML 应用与数据驱动

#### 20. 版本兼容性测试 ⭐⭐⭐⭐
**技术目的：** 验证 API 向后兼容性，支持多版本并行测试

**实现方向：**
- API 版本管理
- 兼容性矩阵维护
- 版本声明和自动切换

**引入阶段：** 中期 - API 频繁迭代时

**简历价值：** 版本管理策略

---

## 扩展路线图

### 阶段 1：基础优化（0-3 个月）
- [ ] 配置中心化
- [ ] 连接池优化
- [ ] 性能测试模块
- [ ] 智能重试机制
- [ ] 数据一致性校验

### 阶段 2：能力增强（3-6 个月）
- [ ] CI/CD 深度集成
- [ ] 测试数据工厂
- [ ] Mock Server 增强
- [ ] 资源监控与告警
- [ ] 版本兼容性测试

### 阶段 3：架构升级（6-12 个月）
- [ ] 插件化架构改造
- [ ] 测试用例管理系统
- [ ] 测试环境管理平台
- [ ] 异步执行框架
- [ ] AOP 面向切面测试

### 阶段 4：智能化演进（12 个月+）
- [ ] 分布式执行架构
- [ ] 测试数据管理层
- [ ] 混沌测试模块
- [ ] DSL 领域特定语言
- [ ] 智能缺陷分析

---

## 技术栈总结

| 方向 | 推荐技术栈 | 难度 | 简历价值 |
|------|-----------|------|----------|
| 分布式执行 | pytest-xdist, Celery, Redis | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| CI/CD | Jenkins/GitHub Actions, Docker | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| 性能测试 | Locust, JMeter, Prometheus | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 监控 | Prometheus, Grafana, ELK | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| 配置中心 | Apollo/Nacos/Consul | ⭐⭐⭐ | ⭐⭐⭐ |
| Mock 增强 | WireMock, Moco | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| 混沌测试 | Chaos Mesh | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 数据生成 | Factory Boy, Faker | ⭐⭐ | ⭐⭐⭐ |
| DSL 设计 | PLY, Lark | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 智能分析 | 规则引擎, Scikit-learn | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

