# QA 场景与验收证据 - WMS 与三方系统数据对接

> **文档说明**: 基于内容骨架生成的测试用例和验收标准，使用 Given-When-Then 格式。

---

## 1. 测试策略概述

### 1.1 测试范围
- **接口功能测试**: 验证所有 API 接口的正确性
- **数据同步测试**: 验证数据在 WMS 与三方系统间的一致性
- **性能测试**: 验证响应时间和并发能力
- **安全测试**: 验证认证、鉴权和数据加密
- **异常处理测试**: 验证错误处理和恢复机制

### 1.2 测试环境
- **测试地址**: https://sandbox-api.example.com
- **测试账号**: test_account / test_password
- **测试数据**: 标准测试数据集（见附录 A）

---

## 2. 功能测试场景

### 场景 1: 库存查询接口

#### TC-001: 正常查询库存
```gherkin
Given 用户已获取有效的 API Key 和签名
  And 测试仓库 "WH001" 中存在 SKU "SKU001"
When 调用 POST /api/v1/inventory/query
  And 请求体包含:
    """
    {
      "warehouse_code": "WH001",
      "sku": "SKU001"
    }
    """
Then 响应状态码应为 200
  And 响应体应包含:
    | 字段 | 值 |
    | sku | SKU001 |
    | warehouse_code | WH001 |
    | quantity | > 0 |
    | available_qty | >= 0 |
    | last_updated | 有效时间戳 |
```

#### TC-002: 查询不存在的 SKU
```gherkin
Given 用户已获取有效的 API Key 和签名
When 调用 POST /api/v1/inventory/query
  And 请求体包含:
    """
    {
      "warehouse_code": "WH001",
      "sku": "NON_EXISTENT_SKU"
    }
    """
Then 响应状态码应为 404
  And 响应体应包含错误信息:
    | 字段 | 值 |
    | code | 404 |
    | message | 包含 "not found" 或 "不存在" |
```

#### TC-003: 缺少必填参数
```gherkin
Given 用户已获取有效的 API Key 和签名
When 调用 POST /api/v1/inventory/query
  And 请求体缺少 "sku" 字段:
    """
    {
      "warehouse_code": "WH001"
    }
    """
Then 响应状态码应为 400
  And 响应体应包含错误信息:
    | 字段 | 值 |
    | code | 400 |
    | message | 包含 "sku is required" 或 "sku 必填" |
```

---

### 场景 2: 库存同步接口

#### TC-004: 正常同步库存变动
```gherkin
Given 用户已获取有效的 API Key 和签名
  And 初始库存: SKU001 @ WH001 = 100
When 调用 POST /api/v1/inventory/sync
  And 请求体包含:
    """
    {
      "warehouse_code": "WH001",
      "sku": "SKU001",
      "quantity_change": -10,
      "reason": "OUTBOUND",
      "reference_no": "ORD001"
    }
    """
Then 响应状态码应为 200
  And 响应体应包含更新后的库存:
    | 字段 | 值 |
    | sku | SKU001 |
    | quantity | 90 |
    | available_qty | >= 0 |
```

#### TC-005: 同步导致负库存
```gherkin
Given 用户已获取有效的 API Key 和签名
  And 初始库存: SKU001 @ WH001 = 5
When 调用 POST /api/v1/inventory/sync
  And 请求体包含:
    """
    {
      "warehouse_code": "WH001",
      "sku": "SKU001",
      "quantity_change": -10
    }
    """
Then 响应状态码应为 400 或 422
  And 响应体应包含错误信息:
    | 字段 | 值 |
    | code | 400/422 |
    | message | 包含 "insufficient stock" 或 "库存不足" |
```

---

### 场景 3: 订单创建接口

#### TC-006: 正常创建订单
```gherkin
Given 用户已获取有效的 API Key 和签名
  And 库存充足: SKU001 @ WH001 = 100
When 调用 POST /api/v1/order/create
  And 请求体包含:
    """
    {
      "order_type": "OUTBOUND",
      "customer_code": "CUST001",
      "items": [
        {"sku": "SKU001", "qty": 10, "price": 99.99}
      ],
      "shipping_address": {
        "name": "张三",
        "phone": "13800138000",
        "address": "北京市朝阳区"
      }
    }
    """
Then 响应状态码应为 201
  And 响应体应包含:
    | 字段 | 值 |
    | order_no | 非空，格式符合规范 |
    | status | PENDING 或 CREATED |
    | created_at | 有效时间戳 |
  And 库存应自动扣减: SKU001 @ WH001 = 90
```

#### TC-007: 创建订单时库存不足
```gherkin
Given 用户已获取有效的 API Key 和签名
  And 库存不足: SKU001 @ WH001 = 5
When 调用 POST /api/v1/order/create
  And 请求体包含:
    """
    {
      "order_type": "OUTBOUND",
      "items": [{"sku": "SKU001", "qty": 10}]
    }
    """
Then 响应状态码应为 400 或 422
  And 响应体应包含错误信息:
    | 字段 | 值 |
    | code | 400/422 |
    | message | 包含 "insufficient stock" 或 "库存不足" |
  And 库存应保持不变: SKU001 @ WH001 = 5
```

---

### 场景 4: 订单取消接口

#### TC-008: 正常取消待处理订单
```gherkin
Given 用户已获取有效的 API Key 和签名
  And 存在订单: order_no = "ORD001", status = "PENDING"
  And 该订单已扣减库存: SKU001 = 90
When 调用 POST /api/v1/order/cancel
  And 请求体包含:
    """
    {
      "order_no": "ORD001",
      "reason": "客户取消"
    }
    """
Then 响应状态码应为 200
  And 响应体应包含:
    | 字段 | 值 |
    | order_no | ORD001 |
    | status | CANCELLED |
  And 库存应自动恢复: SKU001 = 100
```

#### TC-009: 取消已发货订单
```gherkin
Given 用户已获取有效的 API Key 和签名
  And 存在订单: order_no = "ORD001", status = "SHIPPED"
When 调用 POST /api/v1/order/cancel
  And 请求体包含:
    """
    {
      "order_no": "ORD001"
    }
    """
Then 响应状态码应为 400 或 422
  And 响应体应包含错误信息:
    | 字段 | 值 |
    | code | 400/422 |
    | message | 包含 "cannot cancel" 或 "无法取消" |
```

---

## 3. 数据同步测试场景

### 场景 5: 实时数据同步

#### TC-010: WMS 向三方系统推送库存变动
```gherkin
Given WMS 系统已配置 Webhook 回调地址
  And 三方系统已注册回调接收端点
When WMS 中 SKU001 的库存发生变动（减少 10）
Then 三方系统应在 5 秒内收到回调通知
  And 回调 payload 应包含:
    | 字段 | 值 |
    | event_type | INVENTORY_CHANGE |
    | sku | SKU001 |
    | quantity_change | -10 |
    | timestamp | 有效时间戳 |
```

#### TC-011: 三方系统向 WMS 拉取库存
```gherkin
Given 三方系统已获取有效的 API Key
When 三方系统调用 GET /api/v1/inventory/query?sku=SKU001
Then 应在 500ms 内返回响应
  And 返回的库存数据应与 WMS 实际库存一致
```

---

### 场景 6: 批量数据同步

#### TC-012: 批量同步库存数据
```gherkin
Given 存在 1000 个 SKU 需要同步
When 调用 POST /api/v1/inventory/batch-sync
  And 请求体包含 1000 条库存记录
Then 响应状态码应为 200
  And 响应时间应 ≤ 5000ms
  And 响应体应包含处理结果:
    | 字段 | 值 |
    | total_count | 1000 |
    | success_count | >= 995 |
    | failed_count | <= 5 |
    | failures | 失败记录详情（如有） |
```

---

## 4. 性能测试场景

### 场景 7: 响应时间测试

#### TC-013: 简单查询响应时间
```gherkin
Given 系统处于正常运行状态
When 连续调用 POST /api/v1/inventory/query 100 次
Then 95% 的请求响应时间应 ≤ 500ms
  And 100% 的请求响应时间应 ≤ 1000ms
```

#### TC-014: 并发请求处理能力
```gherkin
Given 系统处于正常运行状态
When 同时发起 1000 个并发请求调用 /api/v1/inventory/query
Then 系统应能正常处理所有请求
  And 错误率应 ≤ 0.1%
  And 平均响应时间应 ≤ 2000ms
```

---

## 5. 安全测试场景

### 场景 8: 认证与鉴权

#### TC-015: 无效 API Key
```gherkin
Given 使用无效的 API Key: "INVALID_KEY"
When 调用任意受保护的接口
Then 响应状态码应为 401
  And 响应体应包含:
    | 字段 | 值 |
    | code | 401 |
    | message | 包含 "unauthorized" 或 "认证失败" |
```

#### TC-016: 签名验证失败
```gherkin
Given 使用有效的 API Key
  But 使用错误的签名算法或密钥
When 调用任意需要签名的接口
Then 响应状态码应为 401
  And 响应体应包含签名验证失败的错误信息
```

#### TC-017: 请求频率限制
```gherkin
Given 用户已获取有效的 API Key
When 在 1 分钟内连续调用接口超过 1000 次
Then 第 1001 次请求应返回状态码 429
  And 响应体应包含:
    | 字段 | 值 |
    | code | 429 |
    | message | 包含 "rate limit" 或 "请求过于频繁" |
    | retry_after | 重试等待时间（秒） |
```

---

### 场景 9: 数据安全

#### TC-018: HTTPS 强制要求
```gherkin
When 尝试使用 HTTP 协议调用接口
Then 请求应被重定向到 HTTPS
  Or 返回错误提示要求使用 HTTPS
```

#### TC-019: 敏感信息脱敏
```gherkin
Given 订单中包含客户手机号: "13800138000"
When 查询订单详情
Then 响应中的手机号应脱敏显示: "138****8000"
```

---

## 6. 异常处理测试场景

### 场景 10: 网络异常

#### TC-020: 网络超时重试
```gherkin
Given 模拟网络延迟 10 秒
When 调用接口并设置超时时间为 5 秒
Then 请求应超时失败
  And 客户端应实现自动重试机制（最多 3 次）
```

#### TC-021: 服务端故障恢复
```gherkin
Given 服务端模拟 500 错误
When 调用接口
Then 应返回 500 状态码
  And 响应体应包含 request_id 便于问题追踪
  And 服务端恢复后应能正常响应
```

---

## 7. 验收标准清单

### 7.1 功能验收
- [ ] TC-001 至 TC-009 全部通过
- [ ] 所有 API 接口按文档定义正确响应
- [ ] 数据模型符合规范

### 7.2 数据同步验收
- [ ] TC-010 至 TC-012 全部通过
- [ ] 实时同步延迟 ≤ 5 秒
- [ ] 批量同步成功率 ≥ 99.5%

### 7.3 性能验收
- [ ] TC-013 至 TC-014 全部通过
- [ ] P95 响应时间达标
- [ ] 并发处理能力达标

### 7.4 安全验收
- [ ] TC-015 至 TC-019 全部通过
- [ ] 认证鉴权机制完整
- [ ] 数据加密传输

### 7.5 异常处理验收
- [ ] TC-020 至 TC-021 全部通过
- [ ] 错误码定义清晰
- [ ] 重试和恢复机制有效

---

## 8. 测试数据附录

### 附录 A: 标准测试数据集

#### 仓库数据
```json
{
  "warehouses": [
    {"code": "WH001", "name": "北京仓", "address": "北京市"},
    {"code": "WH002", "name": "上海仓", "address": "上海市"}
  ]
}
```

#### SKU 数据
```json
{
  "skus": [
    {"code": "SKU001", "name": "测试商品A", "category": "电子"},
    {"code": "SKU002", "name": "测试商品B", "category": "服装"},
    {"code": "SKU003", "name": "测试商品C", "category": "食品"}
  ]
}
```

#### 库存初始数据
```json
{
  "inventory": [
    {"sku": "SKU001", "warehouse": "WH001", "qty": 100},
    {"sku": "SKU002", "warehouse": "WH001", "qty": 200},
    {"sku": "SKU003", "warehouse": "WH002", "qty": 150}
  ]
}
```

---

## 9. 执行记录

| 日期 | 执行人 | 场景 | 结果 | 备注 |
|------|--------|------|------|------|
| - | - | - | - | 待执行 |

---

**文档版本**: v1.0
**最后更新**: 2025-01-15
**状态**: 待执行
