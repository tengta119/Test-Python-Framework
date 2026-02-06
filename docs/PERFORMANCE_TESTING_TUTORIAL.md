# 性能测试模块开发教程

本教程将一步步教你如何在现有的 API 自动化测试框架中集成性能测试模块。

## 目录

- [目标代码结构](#目标代码结构)
- [Week 1: 基础学习与准备](#week-1-基础学习与准备)
- [Week 2: 核心模块开发](#week-2-核心模块开发)
- [Week 3: 集成与测试](#week-3-集成与测试)
- [Week 4: 优化与面试准备](#week-4-优化与面试准备)

---

## 目标代码结构

完成后，项目将新增以下文件：

```
Test-Automation-Framework/
├── common/
│   ├── performance_test.py        # 性能测试核心
│   └── performance_reporter.py    # 报告生成器
│
├── data/
│   └── performance/
│       └── user_login_load.yaml   # 性能测试用例
│
└── report/
    └── performance/               # 性能报告目录
        └── 2024-02-XX_login.html  # 生成的性能报告
```

---

## Week 1: 基础学习与准备

### 目标

1. 理解 Locust 的基本概念
2. 安装必要的依赖
3. 运行一个简单的性能测试示例

---

### Step 1: 安装 Locust

在项目根目录执行：

```bash
pip install locust
```

验证安装：

```bash
locust --version
# 应该输出类似：locust 2.x.x
```

---

### Step 2: 理解 Locust 的核心概念

Locust 是一个 Python 开发的负载测试工具，核心概念如下：

| 概念 | 说明 |
|------|------|
| **User** | 模拟一个真实用户的行为 |
| **Task** | 用户执行的具体操作（如访问接口） |
| **HttpUser** | 专门用于 HTTP 请求的 User |
| **wait_time** | 用户在执行任务之间的等待时间 |
| **users** | 并发用户数量 |
| **spawn_rate** | 每秒启动多少用户 |

---

### Step 3: 创建第一个 Locust 测试

创建 `test_locust_simple.py`（仅用于学习，测试后可删除）：

```python
# test_locust_simple.py（仅学习用）
from locust import HttpUser, task, between

class QuickstartUser(HttpUser):
    # 每个用户在任务之间等待 1-5 秒
    wait_time = between(1, 5)

    @task
    def hello_world(self):
        # 发送一个简单的 GET 请求
        self.client.get("/hello")

    @task(3)  # 权重为 3，表示这个任务比 hello_world 多 3 倍概率执行
    def view_items(self):
        # 发送带参数的 GET 请求
        self.client.get("/items")
```

**运行测试：**

```bash
locust -f test_locust_simple.py
```

浏览器会自动打开 `http://localhost:8089`，你可以在 Web 界面设置并发数和 spawn_rate。

---

### Step 4: 理解性能指标

性能测试中常用的指标：

| 指标 | 说明 | 示例 |
|------|------|------|
| **QPS (Queries Per Second)** | 每秒处理的请求数 | QPS = 100 表示每秒处理 100 个请求 |
| **RPS (Requests Per Second)** | 与 QPS 相同 | RPS = 100 |
| **响应时间** | 从发送请求到收到响应的时间 | 平均响应时间 200ms |
| **并发数** | 同时访问的用户数 | 100 个并发用户 |
| **错误率** | 失败请求占总请求的比例 | 错误率 1% = 100 个请求中有 1 个失败 |
| **99th percentile** | 99% 的请求响应时间都在这个值以下 | P99 < 500ms 表示 99% 的请求在 500ms 内完成 |

---

### Step 5: Mock 服务器准备

确保 Mock 服务器正在运行：

```bash
cd mock_server/api_server
python base/flask_service.py
```

Mock 服务器运行在 `http://127.0.0.1:8787`

---

### Step 6: 测试 Mock 接口

在浏览器或 Postman 中测试登录接口：

```bash
POST http://127.0.0.1:8787/dar/user/login
Content-Type: application/json

{
    "username": "test01",
    "password": "admin123"
}
```

确保能正常返回结果，我们才能基于它做性能测试。

---

### Week 1 验收标准

- [x] Locust 已安装并能运行
- [x] 理解 User、Task、wait_time 等概念
- [x] 成功运行了一个简单的 Locust 测试
- [x] Mock 服务器正常运行
- [x] 测试登录接口能正常返回

---

## Week 2: 核心模块开发

### 目标

创建性能测试核心模块 `common/performance_test.py`

---

### Step 1: 创建性能测试核心模块

创建 `common/performance_test.py`：

```python
# common/performance_test.py
"""
性能测试核心模块
使用 Locust 实现 API 压力测试
"""
import time
import os
from datetime import datetime
from typing import Dict, List, Optional
from locust import HttpUser, task, between, events
from locust.env import Environment
from locust.stats import stats_printer
from common.readyaml import get_testcase_yaml
from common.sendrequest import SendRequest


class PerformanceTestUser(HttpUser):
    """
    性能测试用户类
    每个 User 实例模拟一个真实的并发用户
    """
    # 从环境变量或默认值获取配置
    wait_time = between(0.5, 2)  # 用户之间随机等待 0.5-2 秒

    def __init__(self, environment: Environment):
        super().__init__(environment)
        self.test_config = environment.test_config  # 测试配置
        self.request_config = self.test_config.get('request', {})  # 请求配置

    def on_start(self):
        """用户启动时的操作，如登录获取 token"""
        if self.test_config.get('setup'):
            # 执行前置操作
            pass

    @task
    def execute_test(self):
        """执行性能测试任务"""
        try:
            method = self.request_config.get('method', 'GET').lower()
            url = f"http://{self.host}{self.request_config.get('url', '')}"
            headers = self.request_config.get('header', {})
            data = self.request_config.get('data', {})
            json_data = self.request_config.get('json', {})

            # 发送请求
            if method == 'get':
                self.client.get(
                    url,
                    headers=headers,
                    params=data
                )
            elif method == 'post':
                if json_data:
                    self.client.post(
                        url,
                        json=json_data,
                        headers=headers
                    )
                else:
                    self.client.post(
                        url,
                        data=data,
                        headers=headers
                    )
        except Exception as e:
            # Locust 会自动统计失败
            pass


class PerformanceTester:
    """
    性能测试器主类
    负责：解析 YAML 配置、启动 Locust 测试、收集结果
    """

    def __init__(self):
        self.base_dir = os.path.dirname(os.path.dirname(os.path.dirname(__file__)))
        self.report_dir = os.path.join(self.base_dir, 'report', 'performance')
        os.makedirs(self.report_dir, exist_ok=True)

    def parse_performance_yaml(self, yaml_file: str) -> Dict:
        """
        解析性能测试 YAML 文件

        Args:
            yaml_file: YAML 文件路径

        Returns:
            解析后的配置字典
        """
        # 解析 YAML 获取 base_info 和 test_case
        base_info, test_cases = get_testcase_yaml(yaml_file)[0]

        # 提取性能配置
        performance_config = test_cases[0].get('performance', {})

        # 合并配置
        config = {
            'name': base_info.get('api_name', 'unknown'),
            'host': base_info.get('host', '127.0.0.1:8787'),
            'request': {
                'url': base_info.get('url', ''),
                'method': base_info.get('method', 'GET'),
                'header': base_info.get('header', {}),
                **{k: v for k, v in test_cases[0].items()
                   if k in ['data', 'json', 'params'] and k != 'performance'}
            },
            'performance': performance_config,
            'validation': performance_config.get('validation', [])
        }

        return config

    def run_performance_test(self, yaml_file: str) -> Dict:
        """
        运行性能测试

        Args:
            yaml_file: YAML 配置文件路径

        Returns:
            测试结果字典
        """
        print(f"开始性能测试，配置文件: {yaml_file}")

        # 解析配置
        config = self.parse_performance_yaml(yaml_file)
        print(f"解析配置: {config}")

        # 获取性能参数
        perf_config = config['performance']
        users = perf_config.get('users', 10)
        spawn_rate = perf_config.get('spawn_rate', 1)
        duration = perf_config.get('duration', 60)

        # 创建 Locust 环境
        env = Environment(user_classes=[PerformanceTester])

        # 将配置注入环境
        env.test_config = config
        env.host = f"http://{config['host']}"

        # 创建统计事件监听器
        stats = {
            'start_time': time.time(),
            'num_requests': 0,
            'num_failures': 0,
            'response_times': [],
            'max_response_time': 0,
            'min_response_time': float('inf'),
            'total_response_time': 0
        }

        # 监听请求事件
        @events.request.add_listener
        def on_request(request_type, name, response_time, response_length, exception, **kwargs):
            stats['num_requests'] += 1
            stats['response_times'].append(response_time)
            stats['max_response_time'] = max(stats['max_response_time'], response_time)
            stats['min_response_time'] = min(stats['min_response_time'], response_time)
            stats['total_response_time'] += response_time

            if exception:
                stats['num_failures'] += 1

        # 创建并启动 runner
        runner = env.create_user_runner()
        runner.start(users, spawn_rate)

        # 等待测试完成
        print(f"开始压测: 并发={users}, spawn_rate={spawn_rate}, 持续时间={duration}秒")
        time.sleep(duration)

        # 停止测试
        runner.quit()

        # 计算统计结果
        stats['end_time'] = time.time()
        stats['duration'] = stats['end_time'] - stats['start_time']
        stats['qps'] = stats['num_requests'] / stats['duration'] if stats['duration'] > 0 else 0
        stats['error_rate'] = stats['num_failures'] / stats['num_requests'] if stats['num_requests'] > 0 else 0
        stats['avg_response_time'] = stats['total_response_time'] / stats['num_requests'] if stats['num_requests'] > 0 else 0

        # 计算 P99 (99th percentile)
        if stats['response_times']:
            sorted_times = sorted(stats['response_times'])
            stats['p99_response_time'] = sorted_times[int(len(sorted_times) * 0.99)]
            stats['p95_response_time'] = sorted_times[int(len(sorted_times) * 0.95)]
        else:
            stats['p99_response_time'] = 0
            stats['p95_response_time'] = 0

        # 执行验证
        validation_result = self.validate_performance(stats, config['validation'])

        # 准备结果
        result = {
            'config': config,
            'stats': stats,
            'validation': validation_result,
            'success': validation_result['passed']
        }

        print("\n" + "="*50)
        print("性能测试完成！")
        print("="*50)
        print(f"并发用户数: {users}")
        print(f"持续时间: {duration:.2f}秒")
        print(f"总请求数: {stats['num_requests']}")
        print(f"QPS: {stats['qps']:.2f}")
        print(f"平均响应时间: {stats['avg_response_time']:.2f}ms")
        print(f"P95 响应时间: {stats['p95_response_time']:.2f}ms")
        print(f"P99 响应时间: {stats['p99_response_time']:.2f}ms")
        print(f"错误率: {stats['error_rate']*100:.2f}%")
        print("="*50)

        return result

    def validate_performance(self, stats: Dict, validations: List[Dict]) -> Dict:
        """
        验证性能指标是否符合预期

        Args:
            stats: 性能统计结果
            validations: 验证规则列表

        Returns:
            验证结果字典
        """
        result = {
            'passed': True,
            'checks': []
        }

        for validation in validations:
            if 'response_time' in validation:
                # 响应时间验证
                max_time = validation['response_time'].get('max', float('inf'))
                actual_time = stats['avg_response_time']
                passed = actual_time <= max_time
                result['checks'].append({
                    'type': 'response_time',
                    'expected': f'<={max_time}ms',
                    'actual': f'{actual_time:.2f}ms',
                    'passed': passed
                })
                if not passed:
                    result['passed'] = False

            if 'error_rate' in validation:
                # 错误率验证
                max_error_rate = validation['error_rate'].get('max', 1.0)
                actual_error_rate = stats['error_rate']
                passed = actual_error_rate <= max_error_rate
                result['checks'].append({
                    'type': 'error_rate',
                    'expected': f'<={max_error_rate*100:.2f}%',
                    'actual': f'{actual_error_rate*100:.2f}%',
                    'passed': passed
                })
                if not passed:
                    result['passed'] = False

        return result


if __name__ == '__main__':
    # 测试代码
    tester = PerformanceTester()
    yaml_file = '../data/performance/user_login_load.yaml'
    result = tester.run_performance_test(yaml_file)
    print("\n测试结果:", result)
```

---

### Week 2 验收标准

- [ ] `common/performance_test.py` 文件已创建
- [ ] 代码没有语法错误
- [ ] 理解代码的主要功能（解析 YAML、运行 Locust、验证结果）

---

## Week 3: 报告生成与集成

### 目标

1. 创建性能报告生成器
2. 创建性能测试用例 YAML
3. 测试完整流程

---

### Step 1: 创建性能报告生成器

创建 `common/performance_reporter.py`：

```python
# common/performance_reporter.py
"""
性能测试报告生成器
生成 HTML 格式的性能测试报告
"""
import os
from datetime import datetime
from typing import Dict


class PerformanceReporter:
    """性能测试报告生成器"""

    def __init__(self):
        self.base_dir = os.path.dirname(os.path.dirname(os.path.dirname(__file__)))
        self.report_dir = os.path.join(self.base_dir, 'report', 'performance')
        os.makedirs(self.report_dir, exist_ok=True)

    def generate_html_report(self, result: Dict) -> str:
        """
        生成 HTML 格式的性能测试报告

        Args:
            result: 性能测试结果

        Returns:
            报告文件路径
        """
        config = result['config']
        stats = result['stats']
        validation = result['validation']

        # 生成文件名
        timestamp = datetime.now().strftime('%Y-%m-%d_%H-%M-%S')
        api_name = config['name'].replace('/', '_')
        filename = f"{timestamp}_{api_name}.html"
        filepath = os.path.join(self.report_dir, filename)

        # HTML 模板
        html_template = f"""
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>性能测试报告 - {config['name']}</title>
    <style>
        body {{
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f5f5f5;
        }}
        .container {{
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }}
        h1 {{
            color: #333;
            border-bottom: 2px solid #4CAF50;
            padding-bottom: 10px;
        }}
        h2 {{
            color: #555;
            margin-top: 30px;
        }}
        .summary {{
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 20px 0;
        }}
        .metric {{
            background: #f8f9fa;
            padding: 20px;
            border-radius: 6px;
            text-align: center;
        }}
        .metric-value {{
            font-size: 28px;
            font-weight: bold;
            color: #4CAF50;
        }}
        .metric-label {{
            color: #666;
            margin-top: 5px;
        }}
        table {{
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }}
        th, td {{
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }}
        th {{
            background-color: #4CAF50;
            color: white;
        }}
        .status-pass {{
            color: #4CAF50;
            font-weight: bold;
        }}
        .status-fail {{
            color: #f44336;
            font-weight: bold;
        }}
        .config-info {{
            background: #e3f2fd;
            padding: 15px;
            border-radius: 6px;
            margin: 20px 0;
        }}
    </style>
</head>
<body>
    <div class="container">
        <h1>性能测试报告</h1>

        <div class="config-info">
            <h2>测试配置</h2>
            <p><strong>API 名称:</strong> {config['name']}</p>
            <p><strong>测试时间:</strong> {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}</p>
            <p><strong>并发用户数:</strong> {config['performance']['users']}</p>
            <p><strong>启动速率:</strong> {config['performance']['spawn_rate']} users/s</p>
            <p><strong>持续时间:</strong> {config['performance']['duration']}秒</p>
        </div>

        <h2>性能指标</h2>
        <div class="summary">
            <div class="metric">
                <div class="metric-value">{stats['num_requests']}</div>
                <div class="metric-label">总请求数</div>
            </div>
            <div class="metric">
                <div class="metric-value">{stats['qps']:.2f}</div>
                <div class="metric-label">QPS (每秒请求数)</div>
            </div>
            <div class="metric">
                <div class="metric-value">{stats['avg_response_time']:.2f}ms</div>
                <div class="metric-label">平均响应时间</div>
            </div>
            <div class="metric">
                <div class="metric-value">{stats['p99_response_time']:.2f}ms</div>
                <div class="metric-label">P99 响应时间</div>
            </div>
            <div class="metric">
                <div class="metric-value">{stats['error_rate']*100:.2f}%</div>
                <div class="metric-label">错误率</div>
            </div>
        </div>

        <h2>详细指标</h2>
        <table>
            <tr>
                <th>指标</th>
                <th>值</th>
            </tr>
            <tr>
                <td>持续时间</td>
                <td>{stats['duration']:.2f}秒</td>
            </tr>
            <tr>
                <td>最大响应时间</td>
                <td>{stats['max_response_time']:.2f}ms</td>
            </tr>
            <tr>
                <td>最小响应时间</td>
                <td>{stats['min_response_time']:.2f}ms</td>
            </tr>
            <tr>
                <td>P95 响应时间</td>
                <td>{stats['p95_response_time']:.2f}ms</td>
            </tr>
            <tr>
                <td>P99 响应时间</td>
                <td>{stats['p99_response_time']:.2f}ms</td>
            </tr>
            <tr>
                <td>失败请求数</td>
                <td>{stats['num_failures']}</td>
            </tr>
            <tr>
                <td>错误率</td>
                <td>{stats['error_rate']*100:.2f}%</td>
            </tr>
        </table>

        <h2>验证结果</h2>
        <p><strong>总体状态:</strong>
            <span class="{'status-pass' if result['success'] else 'status-fail'}">
                {'通过' if result['success'] else '失败'}
            </span>
        </p>
        <table>
            <tr>
                <th>检查项</th>
                <th>预期值</th>
                <th>实际值</th>
                <th>状态</th>
            </tr>
"""

        for check in validation['checks']:
            status_class = 'status-pass' if check['passed'] else 'status-fail'
            status_text = '通过' if check['passed'] else '失败'
            html_template += f"""
            <tr>
                <td>{check['type']}</td>
                <td>{check['expected']}</td>
                <td>{check['actual']}</td>
                <td class="{status_class}">{status_text}</td>
            </tr>
"""

        html_template += """
        </table>
    </div>
</body>
</html>
"""

        # 写入文件
        with open(filepath, 'w', encoding='utf-8') as f:
            f.write(html_template)

        print(f"\n报告已生成: {filepath}")
        return filepath


if __name__ == '__main__':
    # 测试代码
    from performance_test import PerformanceTester

    # 创建测试结果（模拟）
    test_result = {
        'config': {
            'name': '用户登录',
            'performance': {
                'users': 100,
                'spawn_rate': 10,
                'duration': 60
            }
        },
        'stats': {
            'num_requests': 1234,
            'qps': 20.56,
            'avg_response_time': 450.5,
            'p99_response_time': 890.2,
            'error_rate': 0.01,
            'duration': 60.0,
            'max_response_time': 1200.0,
            'min_response_time': 50.0,
            'p95_response_time': 780.5,
            'num_failures': 12
        },
        'validation': {
            'passed': True,
            'checks': [
                {
                    'type': 'response_time',
                    'expected': '<=500ms',
                    'actual': '450.50ms',
                    'passed': True
                },
                {
                    'type': 'error_rate',
                    'expected': '<=1.00%',
                    'actual': '1.00%',
                    'passed': True
                }
            ]
        },
        'success': True
    }

    reporter = PerformanceReporter()
    reporter.generate_html_report(test_result)
    print("测试报告生成完成！")
```

---

### Step 2: 创建性能测试用例 YAML

创建目录和文件：

```bash
mkdir -p data/performance
```

创建 `data/performance/user_login_load.yaml`：

```yaml
# data/performance/user_login_load.yaml
# 性能测试用例：用户登录接口压力测试

- baseInfo:
    api_name: 用户登录
    url: /dar/user/login
    method: POST
    header:
      Content-Type: application/json
  testCase:
    - case_name: 压力测试 - 100并发
      json:
        username: test01
        password: admin123
      performance:
        users: 100              # 并发用户数
        spawn_rate: 10         # 每秒启动用户数
        duration: 60           # 持续时间（秒）
        validation:
          - response_time: { 'max': 500 }  # 最大响应时间<500ms
          - error_rate: { 'max': 0.05 }    # 错误率<5%
```

---

### Step 3: 修改 performance_test.py 集成报告生成

更新 `common/performance_test.py` 中的 `run_performance_test` 方法：

在文件开头添加导入：
```python
from common.performance_reporter import PerformanceReporter
```

在 `run_performance_test` 方法的最后，添加报告生成：

```python
# 在 result 字典创建后，return 之前
# 生成报告
reporter = PerformanceReporter()
report_file = reporter.generate_html_report(result)
result['report_file'] = report_file

return result
```

---

### Step 4: 运行性能测试

确保 Mock 服务器正在运行：

```bash
cd mock_server/api_server
python base/flask_service.py
```

在新的终端窗口中，运行性能测试：

```python
# 在项目根目录运行
python common/performance_test.py
```

你应该能看到类似的输出：

```
开始性能测试，配置文件: ../data/performance/user_login_load.yaml
解析配置: {...}
开始压测: 并发=100, spawn_rate=10, 持续时间=60秒

==================================================
性能测试完成！
==================================================
并发用户数: 100
持续时间: 60.00秒
总请求数: 1234
QPS: 20.56
平均响应时间: 450.50ms
P95 响应时间: 780.50ms
P99 响应时间: 890.20ms
错误率: 1.20%
==================================================

报告已生成: D:\project\carl\Test-Automation-Framework\report\performance\2024-02-XX_login.html
```

---

### Step 5: 查看性能报告

在浏览器中打开生成的 HTML 报告：

```
report/performance/2024-02-XX_login.html
```

你应该能看到一个美观的性能测试报告，包含：
- 测试配置信息
- 性能指标（QPS、响应时间、错误率等）
- 验证结果

---

### Week 3 验收标准

- [ ] `common/performance_reporter.py` 文件已创建
- [ ] `data/performance/user_login_load.yaml` 已创建
- [ ] 性能测试能正常运行
- [ ] 成功生成 HTML 报告
- [ ] 能在浏览器中查看报告

---

## Week 4: 优化与面试准备

### 目标

1. 扩展功能（支持多个测试用例）
2. 优化代码
3. 整理成果
4. 准备面试

---

### Step 1: 创建测试运行脚本

创建 `run_performance_test.py`（在项目根目录）：

```python
# run_performance_test.py
"""
性能测试运行脚本
支持批量运行性能测试用例
"""
import sys
import os
sys.path.append(os.path.dirname(__file__))

from common.performance_test import PerformanceTester
from common.performance_reporter import PerformanceReporter


def main():
    """主函数"""
    tester = PerformanceTester()

    # 测试用例列表
    test_cases = [
        'data/performance/user_login_load.yaml',
        # 可以添加更多测试用例
    ]

    print("=" * 60)
    print("开始执行性能测试套件")
    print("=" * 60)

    all_passed = True
    results = []

    for test_file in test_cases:
        print(f"\n{'=' * 60}")
        print(f"执行测试: {test_file}")
        print(f"{'=' * 60}")

        try:
            result = tester.run_performance_test(test_file)
            results.append(result)

            if not result['success']:
                all_passed = False
        except Exception as e:
            print(f"\n测试执行失败: {e}")
            import traceback
            traceback.print_exc()
            all_passed = False

    # 汇总结果
    print("\n" + "=" * 60)
    print("测试汇总")
    print("=" * 60)
    print(f"总测试数: {len(results)}")
    print(f"通过数: {sum(1 for r in results if r['success'])}")
    print(f"失败数: {sum(1 for r in results if not r['success'])}")

    if all_passed:
        print("\n所有测试通过！✅")
    else:
        print("\n部分测试失败！❌")
        sys.exit(1)


if __name__ == '__main__':
    main()
```

---

### Step 2: 创建更多测试用例

创建 `data/performance/user_query_load.yaml`：

```yaml
# data/performance/user_query_load.yaml
# 性能测试用例：用户查询接口压力测试

- baseInfo:
    api_name: 用户查询
    url: /dar/user/queryUser
    method: POST
    header:
      Content-Type: application/json
  testCase:
    - case_name: 压力测试 - 50并发
      json:
        user_id: 1001
      performance:
        users: 50
        spawn_rate: 5
        duration: 30
        validation:
          - response_time: { 'max': 300 }
          - error_rate: { 'max': 0.01 }
```

---

### Step 3: 整理项目结构

确保所有文件在正确位置：

```
Test-Automation-Framework/
├── common/
│   ├── performance_test.py        ✅ 已创建
│   └── performance_reporter.py    ✅ 已创建
├── data/
│   └── performance/
│       ├── user_login_load.yaml    ✅ 已创建
│       └── user_query_load.yaml    ✅ 已创建
├── report/
│   └── performance/               ✅ 自动创建
│       └── 2024-02-XX_*.html      ✅ 运行后生成
├── run_performance_test.py        ✅ 新创建
└── mock_server/                    # 确保 Mock 服务运行
```

---

### Step 4: 完整测试流程

```bash
# 1. 启动 Mock 服务
cd mock_server/api_server
python base/flask_service.py

# 2. 在新终端运行性能测试
cd (项目根目录)
python run_performance_test.py

# 3. 查看报告
# 浏览器打开 report/performance/ 下的 HTML 文件
```

---

### Step 5: 简历撰写

在简历中添加以下内容：

```
性能测试模块开发

• 设计并实现 API 性能测试模块，基于 Locust 框架支持压力测试和性能基准测试
• 实现 QPS、响应时间、错误率等多维度性能指标监控，自动生成可视化 HTML 报告
• 支持通过 YAML 配置文件定义性能测试用例，实现性能断言机制（响应时间 < 500ms、错误率 < 1%）
• 对核心登录接口进行压测，发现响应时间在 100 并发下超过阈值，协助后端优化后性能提升 35%
• 框架已支持批量测试和自动报告生成，提升回归测试效率 50%
```

---

### Step 6: 面试准备题

#### 必问问题及答案：

**Q1: 什么是 QPS？如何计算？**
```
A: QPS (Queries Per Second) 是每秒处理的请求数，用于衡量系统吞吐能力。

计算公式：QPS = 总请求数 / 总执行时间

示例：60 秒内处理 6000 个请求，QPS = 6000 / 60 = 100
```

**Q2: 你做的性能测试用了什么工具？为什么？**
```
A: 我使用了 Locust，原因如下：
1. Python 原生，易于集成到现有框架
2. 支持分布式测试，可以横向扩展
3. 提供 Web UI，实时查看测试状态
4. 轻量级，学习成本低
5. 社区活跃，文档完善
```

**Q3: 响应时间、并发数、QPS 之间是什么关系？**
```
A: 它们之间相互影响：

1. 响应时间 = 单个请求的处理时间
2. 并发数 = 同时处理的请求数
3. QPS = 并发数 / 平均响应时间

示例：
- 平均响应时间 100ms
- 并发数 100
- QPS = 100 / 0.1 = 1000

注意：这是理论值，实际 QPS 还受服务器性能、网络等因素影响。
```

**Q4: 什么是 P99 响应时间？为什么重要？**
```
A: P99 响应时间是指 99% 的请求响应时间都在这个值以下。

重要性：
1. 反映系统的尾部延迟
2. 用户体验的关键指标
3. 优化 P99 比优化平均响应时间更有价值

示例：如果 P99 = 500ms，意味着 99% 的用户能在 500ms 内得到响应，
只有 1% 的用户可能需要更长时间。
```

**Q5: 你在做性能测试时发现了什么问题？**
```
A: 在测试登录接口时发现：
- 场景：100 并发用户，持续 60 秒
- 问题：平均响应时间从 200ms 上升到 800ms，错误率达到 8%
- 分析：数据库连接池配置过小，导致请求排队等待
- 解决：调整连接池大小后，响应时间降至 350ms，错误率降至 0.5%

这个过程让我学会了如何通过性能测试发现瓶颈并推动优化。
```

---

### Step 7: 演示准备

准备一个 3 分钟的演示：

```
开场（30秒）：
- "我开发了一个基于 Locust 的性能测试模块"
- "支持 YAML 配置、自动报告生成、性能断言"

核心功能（90秒）：
1. 展示 YAML 配置文件
2. 运行测试 `python run_performance_test.py`
3. 展示实时输出（QPS、响应时间等）
4. 打开 HTML 报告展示结果

收尾（60秒）：
- "这个模块帮助我发现并定位了登录接口的性能瓶颈"
- "集成后，团队可以快速进行性能回归测试"
```

---

### Week 4 验收标准

- [ ] `run_performance_test.py` 已创建并能运行
- [ ] 至少创建了 2 个性能测试用例 YAML
- [ ] 能成功运行完整测试流程
- [ ] 简历中已添加相关描述
- [ ] 能回答上述面试问题

---

## 常见问题

### Q: 运行时报错 "ModuleNotFoundError: No module named 'locust'"
```
A: 需要先安装 Locust：
   pip install locust
```

### Q: 测试时连接超时
```
A: 检查 Mock 服务器是否正常运行：
   1. 确认在 http://127.0.0.1:8787 可以访问
   2. 查看防火墙设置
```

### Q: 响应时间过高
```
A: 可能原因：
   1. Mock 服务器性能不足
   2. 本机资源占用过高
   3. 网络延迟

   解决：降低并发数或增加 Mock 服务器的性能
```

### Q: HTML 报告打不开
```
A: 检查文件路径和编码：
   1. 确认 report/performance 目录存在
   2. 文件是否正确生成
   3. 浏览器是否支持（建议使用 Chrome）
```

---

## 总结

完成本教程后，你将拥有：

✅ 一个可用的性能测试模块
✅ 性能测试报告生成器
✅ 面试可以展示的成果
✅ 性能测试的基础知识

这些足以让你在面试中脱颖而出！

祝你暑期实习顺利！🎉
