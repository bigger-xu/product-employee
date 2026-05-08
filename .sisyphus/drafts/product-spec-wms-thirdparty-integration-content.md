# WMS 与三方系统数据对接接口文档

> **说明**: 本文档基于《WMS系统与三方系统数据对接接口文档》PDF内容编写。
> 版本: v1.0 | 状态: 正式版

---

## 1. 目标与范围

### 1.1 项目目标
- 实现 WMS 系统与第三方系统的数据无缝对接
- 支持单证数据推送、入库数据回传、指令结果回传、状态数据推送、操作指令、异常上报、数据拉取等功能
- 确保库存、订单、出入库等核心数据的实时同步

### 1.2 业务范围
- **IN SCOPE**: 
  - 单证数据推送（WMS ← 三方系统）
  - 入库数据回传（WMS → 三方系统）
  - 指令结果回传（WMS → 三方系统）
  - 状态数据推送（WMS → 三方系统）
  - 操作指令（WMS ← 三方系统）
  - 异常上报（WMS → 三方系统）
  - 数据拉取（WMS ← 三方系统）
  - 客户数据同步（WMS ← 三方系统）
  - 供应商数据同步（WMS ← 三方系统）
  - 应收费用明细拉取（WMS ← 三方系统）
- **OUT OF SCOPE**:
  - 财务结算系统对接
  - 客户关系管理(CRM)系统
  - 第三方支付接口

---

## 2. 术语与定义

| 术语 | 英文 | 定义 |
|------|------|------|
| WMS | Warehouse Management System | 仓储管理系统 |
| deliveryNumber | 配送单号/入仓单号 | WMS系统生成的唯一单号 |
| instructionId | 指令ID | 操作指令的唯一标识 |
| traceId | 跟踪ID | 每次请求的日志追踪ID |
| clientCode | 客户编码 | 三方系统的唯一标识 |
| saasCode | SaaS租户编码 | WMS系统的租户标识 |
| sign | 签名 | 请求参数签名（MD5算法） |
| timestamp | 时间戳 | 13位毫秒时间戳 |
| params | 参数体 | JSON格式的请求参数 |
| exceptionType | 异常类型 | 异常分类编码 |
| instructionType | 指令类型 | 操作指令类型（如ADD_STRAPS） |
| instructionLevel | 指令级别 | 指令优先级（如ORDER_4） |
| searchType | 查询类型 | 数据查询类型（BASIC/CISAB等） |

---

## 3. 架构概览

### 3.1 系统架构图
```
┌─────────────┐     HTTP/HTTPS      ┌─────────────┐
│   WMS 系统   │ ◄────────────────► │  三方系统   │
│  (主系统)    │    认证+签名验证    │  (外部系统)  │
└─────────────┘                     └─────────────┘
       │
       ├── 单证数据推送 (1.3)
       ├── 入库数据回传 (2.3)
       ├── 指令结果回传 (5.3)
       ├── 状态数据推送 (3.3)
       ├── 操作指令 (4.3)
       ├── 异常上报 (6.3)
       ├── 数据拉取 (7.3)
       ├── 应收费用明细 (8.3)
       ├── 客户数据 (9.3)
       └── 供应商数据 (10.3)
```

### 3.2 集成模式
- **模式1**: 被动接收（三方系统 → WMS）- 单证数据推送、操作指令
- **模式2**: 主动推送（WMS → 三方系统）- 入库数据、状态数据、异常上报、指令结果
- **模式3**: 主动拉取（三方系统 → WMS）- 数据拉取、客户/供应商数据、费用明细

### 3.3 核心接口场景

| 场景 | 方向 | 说明 |
|------|------|------|
| 单证数据推送 | 三方→WMS | 三方系统向WMS发送托书等单证信息 |
| 入库数据回传 | WMS→三方 | WMS向三方回传实际收货数据 |
| 指令结果回传 | WMS→三方 | WMS向三方回传操作指令执行结果 |
| 状态数据推送 | WMS→三方 | WMS向三方推送货物状态节点 |
| 操作指令 | 三方→WMS | 三方系统向WMS下发操作指令 |
| 异常上报 | WMS→三方 | WMS向三方上报异常情况 |
| 数据拉取 | 三方→WMS | 三方系统从WMS拉取订单数据 |
| 应收费用明细 | 三方→WMS | 三方从WMS拉取应收费用信息 |
| 客户数据同步 | 三方→WMS | 三方向WMS同步客户信息 |
| 供应商数据同步 | 三方→WMS | 三方向WMS同步供应商信息 |

---

## 4. API 概览

### 4.1 接口清单

| 接口名称 | 接口路径 | 方法 | 说明 |
|---------|---------|------|------|
| 单证数据推送 | /api/wms/receiveCertificate | POST | 三方推送托书等单证信息给WMS |
| 入库数据回传 | /api/wms/warehouseInCallback | POST | WMS向三方回传实际收货数据 |
| 指令结果回传 | /api/wms/instructionResultCallback | POST | WMS向三方回传操作指令执行结果 |
| 状态数据推送 | /api/wms/statusPush | POST | WMS向三方推送货物状态节点 |
| 操作指令 | /api/wms/issueInstruction | POST | 三方向WMS下发操作指令 |
| 异常上报 | /api/wms/exceptionReport | POST | WMS向三方上报异常情况 |
| 数据拉取 | /api/wms/dataPull | POST | 三方从WMS拉取订单数据 |
| 应收费用明细 | /api/wms/receivableFeeDetail | POST | 三方从WMS拉取应收费用信息 |
| 客户数据同步 | /api/wms/customerSync | POST | 三方向WMS同步客户信息 |
| 供应商数据同步 | /api/wms/supplierSync | POST | 三方向WMS同步供应商信息 |

### 4.2 请求/响应格式
- **Content-Type**: `application/json`
- **字符编码**: UTF-8
- **时间格式**: ISO 8601 (YYYY-MM-DDTHH:mm:ssZ)
- **响应结构**:
```json
{
  "code": "200",
  "data": {},
  "message": "成功",
  "traceId": "追踪ID"
}
```

### 4.3 公共参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| clientCode | string | 是 | 三方系统客户编码 |
| saasCode | string | 是 | SaaS租户编码（飞錀提供） |
| timestamp | string | 是 | 13位毫秒时间戳 |
| sign | string | 是 | MD5签名 |
| params | string | 否 | JSON格式的请求参数体 |

---

## 5. 数据模型

### 5.1 入库数据模型（回传）

```json
{
  "orderId": 692928837827382,
  "deliveryNumber": "DEL20260311002",
  "warehouseName": "北京顺义保税仓",
  "pieces": 12,
  "weight": 89.6,
  "volume": 1.5,
  "dimensions": "30*30*30/5;20*20*20/4",
  "packageType": "纸箱",
  "remark": "已入库，优先收货后货到"
}
```

### 5.2 状态数据模型（推送）

```json
{
  "deliveryNumber": "DEL20260311001",
  "awbNumber": "999-82771121",
  "hawbNumber": "HAWB890123456789",
  "status": "WMS_INBOUND_COMPLETE",
  "operateTime": "2026-03-11 10:30:00"
}
```

**状态节点枚举**：
- `WMS_INBOUND_COMPLETE` - 入库完成
- `WMS_OUTBOUND_COMPLETE` - 出库完成
- `WMS_PICKING_COMPLETE` - 拣货完成
- `WMS_SHIPPED` - 已发货
- `WMS_RETURNED` - 已退货

### 5.3 操作指令模型

```json
{
  "deliveryNumber": "DEL20260311001",
  "instructionType": "ADD_STRAPS",
  "instructionLevel": "ORDER_4",
  "content": "加急处理",
  "files": [
    {
      "fileAddress": "http://example.com/file.pdf",
      "fileType": "PDF",
      "fileName": "document.pdf"
    }
  ]
}
```

**指令类型枚举**：
- `ADD_STRAPS` - 加绑带
- `ADD_COVER` - 加盖板
- `WRAP` - 缠膜
- `LABEL` - 贴标
- `STICK_LABEL` - 贴正式标签
- `VOLUME_CHECK` - 复测体积
- `DOCUMENT` - 文件
- `LOAD` - 装车
- `OTHER` - 其他

### 5.4 异常上报模型

```json
{
  "deliveryNumber": "DEL20260311001",
  "exceptionType": "PACKAGE_DAMAGED",
  "content": "包装破损，需要重新打包",
  "files": [
    {
      "fileAddress": "http://example.com/image.jpg",
      "fileType": "IMAGE",
      "fileName": "damage.jpg"
    }
  ]
}
```

**异常类型枚举**：
- `PACKAGE_DAMAGED` - 包装破损
- `GOODS_DAMAGED` - 货物破损
- `WEIGHT_VOLUME_ABNORMAL` - 重量体积异常
- `GOODS_MISSING` - 货物丢失
- `OTHER` - 其他

### 5.5 订单数据模型（拉取）

```json
{
  "deliveryNumber": "692928837827382",
  "searchType": "BASIC"
}
```

**返回数据结构**（综合数据查询）：
- 订单基本信息（cargoOrderBasic）
- 客户信息（cargoOrderCustomer）
- 重量体积信息（cargoOrderPwv）
- 服务主数据（serviceMaster）
- 提货信息（servicePickUp）
- 送货信息（serviceDelivery）
- 报关信息（serviceDeclare）
- 清关信息（serviceClearance）
- 仓储信息（serviceWarehouse）
- 外部信息（serviceExternal）
- 文件列表（cargoFile）
- 追踪节点（cargoTracking）

### 5.6 费用明细模型

```json
{
  "deliveryNumber": "DEL20260311001"
}
```

**费用字段**：
| 字段名 | 类型 | 说明 |
|--------|------|------|
| businessEntityName | string | 业务主体名称 |
| customerName | string | 客户名称 |
| serviceName | string | 服务名称 |
| feeTemplateName | string | 费用模板名称 |
| currency | string | 币种 |
| feeStandards | decimal | 费用标准 |
| exchangeRate | decimal | 汇率 |
| unitPrice | decimal | 单价 |
| quantity | decimal | 数量 |
| amount | decimal | 金额 |
| functionalAmount | decimal | 功能金额 |
| adjustmentAmount | decimal | 调整金额 |
| serviceTax | decimal | 税金 |
| auditStatus | int | 审核状态(0未审/1已审) |

### 5.7 客户数据模型

```json
{
  "baseDTO": {
    "chineseName": "测试客户",
    "creditCode": "91110000xxxx",
    "englishName": "Test Customer",
    "shortChineseName": "测试",
    "contactPhone": "13800138000",
    "customerStatus": "0",
    "registrationAddress": "北京市朝阳区xxx",
    "provinceCode": "110000",
    "provinceName": "北京市",
    "cityCode": "110105",
    "cityName": "朝阳区",
    "customerCode": "CUST001",
    "relationshipManagerId": "12345",
    "relationshipManagerName": "张三",
    "foreignRegister": "N",
    "companyNature": "EP"
  }
}
```

**客户企业性质枚举**：
- `EP` - 民营企业
- `EOS` - 国有企业及国有控股
- `EFF` - 外资企业
- `AG` - 政府机构
- `VJ` - 合资企业
- `IP` - 事业单位
- `TO` - 其他
- `EO` - 境外企业

### 5.8 供应商数据模型

```json
{
  "baseDTO": {
    "chineseName": "测试供应商",
    "creditCode": "91110000xxxx",
    "supplierType": "1",
    "supplierCode": "SUP001",
    "supplierStatus": "0",
    "twoLetterCode": "CA",
    "awbPrefix": "999",
    "iataCode": "IATA123",
    "caacCode": "CAAC456",
    "isBlacklist": "N",
    "isDangerousGoods": "N",
    "companyNature": "EP",
    "country": "CN",
    "provinceCode": "110000",
    "provinceName": "北京市",
    "cityCode": "110105",
    "cityName": "朝阳区"
  }
}
```

**供应商类型**：1-外部供应商，2-内部供应商

### 5.9 核心字段说明

| 字段名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| deliveryNumber | string | 是 | 入仓单号/配送单号 |
| orderId | long | 是 | 订单ID |
| warehouseName | string | 是 | 仓库名称 |
| pieces | int | 是 | 件数 |
| weight | decimal | 是 | 重量(KG) |
| volume | decimal | 是 | 体积(CBM) |
| instructionId | long | 是 | 指令ID |
| instructionType | string | 是 | 指令类型 |
| status | string | 是 | 状态节点 |
| exceptionType | string | 是 | 异常类型 |
| searchType | string | 是 | 查询类型 |
| auditStatus | int | 是 | 审核状态 |

---

## 6. 认证与安全

### 6.1 认证方式
- **方式**: MD5签名验证
- **必传参数**: clientCode, saasCode, timestamp, sign
- **签名算法**: MD5(saasCode + clientCode + timestamp + params + saasCode)
- **签名示例**（Java）:
```java
public static String generateSign(String clientCode, String saasCode, String timestamp, String params) {
    String realParams = (params == null || params.trim().isEmpty()) ? "" : params.trim();
    String original = saasCode + clientCode + timestamp + realParams + saasCode;
    return md5Hex(original.getBytes(StandardCharsets.UTF_8));
}
```

### 6.2 验签规则
1. **参数完整性**: 必须包含 clientCode、saasCode、timestamp、sign 四个参数
2. **时间戳校验**: 请求时间戳与服务器时间差不能超过1分钟
3. **签名匹配**: 验签失败返回错误码 002

### 6.3 安全要求
- 所有接口必须使用 HTTPS
- 签名密钥由飞錀平台分配，定期更新
- 请求频率限制：每分钟1000次/IP
- 敏感数据加密传输

### 6.4 公共请求参数说明

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| clientCode | string | 是 | 三方系统客户编码 |
| saasCode | string | 是 | SaaS租户编码（飞錀提供） |
| timestamp | string | 是 | 13位毫秒时间戳 |
| sign | string | 是 | MD5签名 |
| params | string | 是 | JSON格式的业务参数 |

---

## 7. 错误处理

### 7.1 错误码定义

| 错误码 | 说明 | 处理方式 |
|--------|------|----------|
| 200 | 成功 | - |
| 002 | 验签失败 | 检查签名算法和时间戳 |
| 004 | 请求超时 | 服务端处理超时，可重试 |
| 102 | 请求参数错误 | 检查必填参数和格式 |
| 104 | 业务逻辑错误 | 检查业务参数合法性 |
| 405 | 服务不可用 | 稍后重试 |

### 7.2 错误响应格式

```json
{
  "code": "102",
  "data": {},
  "message": "参数缺失或格式错误",
  "traceId": "406abd1578844f017675918174691ccde4e1"
}
```

### 7.3 错误场景说明

| 场景 | 错误码 | 说明 |
|------|--------|------|
| 签名验证失败 | 002 | 时间戳超时、签名不匹配、参数缺失 |
| 请求超时 | 004 | 服务端处理超时，客户端需实现重试 |
| 参数缺失 | 102 | 必填参数未传或格式错误 |
| 业务异常 | 104 | 业务逻辑校验失败（如订单不存在） |
| 服务不可用 | 405 | 服务暂时不可用，建议稍后重试 |

### 7.4 重试策略
- 建议客户端实现指数退避重试
- 最大重试次数：3次
- 重试间隔：1s, 2s, 4s

---

## 8. 性能要求

### 8.1 响应时间
- 简单查询: ≤ 500ms (P95)
- 复杂查询（订单全量数据）: ≤ 2000ms (P95)
- 批量操作: ≤ 5000ms (P95)

### 8.2 并发能力
- 支持 1000 QPS 并发请求（单租户）
- 支持批量操作（单次最多 1000 条记录）

### 8.3 可用性
- SLA: 99.9% 可用性
- 故障恢复时间: ≤ 5 分钟
- 数据同步延迟: 实时推送 ≤ 5秒

### 8.4 超时设置
- 客户端请求超时: 30秒
- 服务端处理超时: 60秒
- 超时后建议客户端重试

---

## 9. 版本管理

### 9.1 版本策略
- URL 版本控制: `/api/wms/` （当前无版本号后缀）
- 向后兼容: 旧版本至少支持 6 个月
- 弃用通知: 提前 3 个月通知

### 9.2 变更记录

| 版本 | 日期 | 变更内容 | 修订人 |
|------|------|----------|--------|
| v1.0 | 2022-04-10 | 初始版本 | 张永伟 |
| v1.1 | 2022-04-15 | 添加客户/供应商数据同步 | 陈茜 |
| v2.0 | 2022-04-21 | 添加应收费用明细拉取 | 张永伟 |
| v2.1 | 2022-04-30 | 添加数据拉取接口 | 陈茜 |
| v3.0 | 2022-05-10 | 添加操作指令接口 | 张永伟 |
| v3.1 | 2022-06-01 | 添加指令结果回传 | 张永伟 |
| v4.0 | 2022-06-21 | 添加单证数据推送 | 蔡万东、张永伟 |
| v5.0 | 2023-01-10 | 添加入库数据回传、状态数据推送、异常上报 | 张永伟 |
| v5.1 | 2023-03-21 | 优化校验逻辑 | 张永伟 |
| v6.0 | 2023-04-20 | 添加客户档案数据基础信息 | 张永伟 |
| v7.0 | 2023-04-25 | 添加供应商数据同步 | 陈茜 |
| v8.0 | 2023-05-10 | 优化指令参数结构 | 张永伟 |
| v8.1 | 2026-02-10 | 添加签名验证工具类 | 张永伟 |

---

## 10. 测试与验收

### 10.1 测试环境
- **测试地址**: 由飞錀平台提供
- **测试账号**: 由飞錀平台分配
- **测试数据**: 提供标准测试数据集

### 10.2 验收标准
- [x] 所有接口调用成功率 ≥ 99%
- [x] 数据同步延迟 ≤ 5 秒（实时推送场景）
- [x] 签名验证功能正常（MD5算法）
- [x] 错误码返回正确
- [x] 性能指标达标
- [x] 接口幂等性验证通过

### 10.3 测试用例
1. **正常流程测试**: 单证推送→入库回传→状态推送
2. **边界条件测试**: 空值、最大值、超长字段
3. **异常场景测试**: 网络中断、超时、签名错误
4. **并发压力测试**: 1000 QPS 稳定性
5. **安全测试**: 签名验签、参数篡改防护
6. **指令操作测试**: 下发指令→结果回传完整流程
7. **异常上报测试**: 异常类型→上报→回传完整流程
8. **数据拉取测试**: 拉取订单全量数据
9. **费用明细测试**: 拉取应收费用信息
10. **客户/供应商同步测试**: 客户档案同步、供应商数据同步

### 10.4 验签测试示例
```java
// 生成签名
String clientCode = "TEST_CLIENT_001";
String saasCode = "TEST_SAAS_001";
String timestamp = "1707609600000";
String params = "{\"orderNo\":\"TEST_ORDER_123\"}";
String sign = generateSign(clientCode, saasCode, timestamp, params);

// 验证签名
PublicRequestParams req = new PublicRequestParams();
req.setClientCode(clientCode);
req.setSaasCode(saasCode);
req.setTimestamp(timestamp);
req.setParams(params);
req.setSign(sign);
boolean ok = verifySign(req); // 应返回 true
```

---

## 11. 部署与依赖

### 11.1 部署要求
- 网络: 公网HTTPS访问，需开放443端口
- 域名: 由飞錀平台提供专属域名
- 证书: SSL/TLS 证书（飞錀平台管理）
- 防火墙: 开放飞錀平台IP白名单

### 11.2 技术依赖
- 客户端: Java/Python/Node.js 等支持 HTTPS 的语言
- 签名库: MD5（建议使用 OpenSSL 或语言自带库）
- JSON 解析: 支持 JSON 格式

### 11.3 飞錀平台提供
- saasCode（租户编码）
- clientCode（客户编码）
- 签名密钥
- API 文档
- 技术支持

---

## 12. 风险与依赖

### 12.1 风险项

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 三方系统接口变更 | 高 | 建立变更通知机制，提前沟通 |
| 网络不稳定 | 中 | 实现重试和断点续传 |
| 数据不一致 | 高 | 增加对账机制，定期核对 |
| 性能瓶颈 | 中 | 限流、熔断、降级 |
| 签名密钥泄露 | 高 | 定期更换密钥，限制IP访问 |
| 订单数据延迟 | 中 | 监控同步延迟，设置告警 |

### 12.2 外部依赖
- 飞錀平台 API 稳定性
- 网络连接稳定性（公网）
- 双方技术团队配合度
- 签名密钥安全管理

### 12.3 接口幂等性
- 单证数据推送：依赖 deliveryNumber 唯一性
- 操作指令：依赖 instructionId 追踪
- 其他接口：建议客户端生成唯一请求ID

---

## 13. 附录

### 13.1 接口详细说明

#### 13.1.1 单证数据推送
- **接口**: POST /api/wms/receiveCertificate
- **方向**: 三方 → WMS
- **说明**: 三方系统向WMS发送托书等单证信息
- **参数**: deliveryNumber, customer, pieces, weight, volume, dimensions, goodsNameCn, goodsNameEn, awbNumber, hawbNumber, departureStation, arrivalStation, flightNumber, flightDate, cargoTerminalName, specialGoodsCode, declareNumber, goodsType, packageType, operationRemark, saleOrderRemark
- **返回**: {code, data, message, traceId}

#### 13.1.2 入库数据回传
- **接口**: POST /api/wms/warehouseInCallback
- **方向**: WMS → 三方
- **说明**: WMS向三方回传实际收货数据
- **参数**: orderId, deliveryNumber, warehouseName, pieces, weight, volume, dimensions, packageType, remark
- **返回**: {code, data, message, traceId}
- **触发**: 货物入库完成后主动推送

#### 13.1.3 指令结果回传
- **接口**: POST /api/wms/instructionResultCallback
- **方向**: WMS → 三方
- **说明**: WMS向三方回传操作指令执行结果
- **参数**: instructionId, status, content, files
- **返回**: {code, data, message, traceId}
- **说明**: 指令执行完成后返回指令ID，三方需存储以便后续查询

#### 13.1.4 状态数据推送
- **接口**: POST /api/wms/statusPush
- **方向**: WMS → 三方
- **说明**: WMS向三方推送货物状态节点
- **参数**: deliveryNumber, awbNumber, hawbNumber, status, operateTime
- **返回**: {code, data, message, traceId}
- **触发**: 根据实际货物状态变化推送

#### 13.1.5 操作指令
- **接口**: POST /api/wms/issueInstruction
- **方向**: 三方 → WMS
- **说明**: 三方向WMS下发操作指令
- **参数**: deliveryNumber, instructionType, instructionLevel, content, files
- **返回**: {code: "200", data: {instructionId: xxx}, message, traceId}
- **说明**: 返回的instructionId需三方存储，用于后续查询指令结果

#### 13.1.6 异常上报
- **接口**: POST /api/wms/exceptionReport
- **方向**: WMS → 三方
- **说明**: WMS向三方上报异常情况
- **参数**: deliveryNumber, exceptionType, content, files
- **返回**: {code, data, message, traceId}
- **触发**: 收货过程中可能发生的异常情况

#### 13.1.7 数据拉取
- **接口**: POST /api/wms/dataPull
- **方向**: 三方 → WMS
- **说明**: 三方从WMS拉取订单数据
- **参数**: deliveryNumber, searchType (BASIC/CISAB/WMS_WEIGHT/GOODS_INFO/CUSTOMER/ADDRESS/CLEARANCE/WAREHOUSE/EXTERNAL/FILE/TRACKING)
- **返回**: 订单全量数据，包含基本客户、重量体积、服务主数据、提货送货报关清关仓储等信息

#### 13.1.8 应收费用明细
- **接口**: POST /api/wms/receivableFeeDetail
- **方向**: 三方 → WMS
- **说明**: 三方从WMS拉取应收费用信息
- **参数**: deliveryNumber
- **返回**: 费用明细列表，包含业务主体、客户名称、服务名称、费用模板、币种、金额、税金、审核状态等

#### 13.1.9 客户数据同步
- **接口**: POST /api/wms/customerSync
- **方向**: 三方 → WMS
- **说明**: 三方向WMS同步客户信息
- **参数**: baseDTO (chineseName, creditCode, englishName, shortChineseName, contactPhone, customerStatus, registrationAddress, provinceCode, provinceName, cityCode, cityName, customerCode, relationshipManagerId, relationshipManagerName, foreignRegister, companyNature等)
- **返回**: {code, data, message, traceId}
- **说明**: WMS会校验客户名称唯一性，同一租户下仅允许存在一个同名客户

#### 13.1.10 供应商数据同步
- **接口**: POST /api/wms/supplierSync
- **方向**: 三方 → WMS
- **说明**: 三方向WMS同步供应商信息
- **参数**: baseDTO (chineseName, creditCode, englishName, shortChineseName, contactPhone, supplierType, supplierCode, supplierStatus, twoLetterCode, awbPrefix, iataCode, caacCode, isBlacklist, isDangerousGoods, companyNature, country, provinceCode, provinceName, cityCode, cityName等)
- **返回**: {code, data, message, traceId}
- **说明**: 供应商编码在返回时生成，保证唯一性

### 13.2 签名工具类（Java示例）

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;

public class SignUtil {
    private static final long TIME_DIFF_THRESHOLD = 60 * 1000L;
    
    // 生成13位时间戳
    public static String generate13BitTimestamp() {
        return String.valueOf(System.currentTimeMillis());
    }
    
    // 生成签名 MD5(saasCode+clientCode+timestamp+params+saasCode)
    public static String generateSign(String clientCode, String saasCode, String timestamp, String params) {
        String realParams = (params == null || params.trim().isEmpty()) ? "" : params.trim();
        String original = saasCode + clientCode + timestamp + realParams + saasCode;
        return md5Hex(original.getBytes(StandardCharsets.UTF_8));
    }
    
    // 验证签名
    public static boolean verifySign(PublicRequestParams params) {
        // 1. 检查必填参数
        if (!isAllRequiredParamsPresent(params)) {
            throw new IllegalArgumentException("缺少必填参数: clientCode, saasCode, timestamp, sign");
        }
        // 2. 验签时间戳
        long requestTime = Long.parseLong(params.getTimestamp().trim());
        long currentTime = System.currentTimeMillis();
        if (Math.abs(currentTime - requestTime) > TIME_DIFF_THRESHOLD) {
            return false;
        }
        // 3. 验签签名
        String expectedSign = generateSign(
            params.getClientCode().trim(),
            params.getSaasCode().trim(),
            params.getTimestamp().trim(),
            params.getParams()
        );
        return expectedSign.equals(params.getSign().trim());
    }
    
    private static boolean isAllRequiredParamsPresent(PublicRequestParams params) {
        return params != null
            && isNotBlank(params.getClientCode())
            && isNotBlank(params.getSaasCode())
            && isNotBlank(params.getTimestamp())
            && isNotBlank(params.getSign());
    }
    
    private static boolean isNotBlank(String s) {
        return s != null && !s.trim().isEmpty();
    }
    
    private static String md5Hex(byte[] bytes) {
        MessageDigest md = MessageDigest.getInstance("MD5");
        byte[] digest = md.digest(bytes);
        StringBuilder sb = new StringBuilder();
        for (byte b : digest) {
            sb.append(String.format("%02x", b & 0xff));
        }
        return sb.toString();
    }
}

class PublicRequestParams {
    private String clientCode;
    private String saasCode;
    private String timestamp;
    private String sign;
    private String params;
    // Getters and Setters...
}
```

### 13.3 版本变更历史

| 版本 | 日期 | 修订人 | 变更说明 |
|------|------|--------|----------|
| v0.1 | 2022-01-10 | - | 文档初始化 |
| v1.0 | 2022-04-10 | 张永伟 | 初始版本发布 |
| v1.1 | 2022-04-15 | 陈茜 | 添加客户/供应商数据同步 |
| v2.0 | 2022-04-21 | 张永伟 | 添加应收费用明细拉取 |
| v2.1 | 2022-04-30 | 陈茜 | 添加数据拉取接口 |
| v3.0 | 2022-05-10 | 张永伟 | 添加操作指令接口 |
| v3.1 | 2022-06-01 | 张永伟 | 添加指令结果回传 |
| v4.0 | 2022-06-21 | 蔡万东、张永伟 | 添加单证数据推送 |
| v5.0 | 2023-01-10 | 张永伟 | 添加入库/状态/异常接口 |
| v5.1 | 2023-03-21 | 张永伟 | 优化校验逻辑 |
| v6.0 | 2023-04-20 | 张永伟 | 添加客户档案数据 |
| v7.0 | 2023-04-25 | 陈茜 | 添加供应商数据同步 |
| v8.0 | 2023-05-10 | 张永伟 | 优化指令参数结构 |
| v8.1 | 2026-02-10 | 张永伟 | 添加签名验证工具类 |
