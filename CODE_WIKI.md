# 进销存管理系统 Code Wiki

## 1. 项目概览

这是一个完整的进销存管理系统，包含后台管理端和小程序端两个部分，用于管理企业的商品库存、采购、调拨、售后等业务流程。

### 主要功能
- 商品SKU管理
- 门店管理
- 供应商管理
- 采购管理（需求、订单、发货）
- 调拨管理
- 库存管理（实时库存、库存流水）
- 售后管理
- 财务管理
- 员工管理

### 技术栈
- 前端：纯HTML5 + CSS3 + JavaScript
- 数据存储：前端模拟数据（内存中的JavaScript对象）
- 无后端服务，所有数据操作在前端完成

## 2. 项目结构

项目由两个主要HTML文件组成，分别对应后台管理端和小程序端：

```
├── admin.html        # 后台管理端
└── miniapp.html      # 小程序端
```

### 文件职责

| 文件 | 职责 | 主要功能模块 |
|------|------|------------|
| [admin.html](file:///workspace/admin.html) | 后台管理端 | 仪表盘、基础数据管理、采购管理、调拨管理、库存管理、售后管理、财务管理 |
| [miniapp.html](file:///workspace/miniapp.html) | 小程序端 | 首页、收货入库、调拨管理、订单核销、现货补单、库存查询、售后处理、返厂登记 |

## 3. 系统架构

### 整体架构

该系统采用前端单页应用架构，所有功能都在一个HTML文件中实现，通过JavaScript控制页面内容的切换和数据操作。

```mermaid
flowchart TD
    subgraph 后台管理端
        A[仪表盘] --> B[基础数据管理]
        B --> C1[门店管理]
        B --> C2[供应商管理]
        B --> C3[SKU管理]
        B --> C4[员工管理]
        A --> D[采购管理]
        D --> D1[采购需求汇总]
        D --> D2[采购单管理]
        D --> D3[发货单管理]
        D --> D4[补发单管理]
        A --> E[调拨管理]
        E --> E1[调拨单监控]
        E --> E2[调拨异常处理]
        A --> F[库存管理]
        F --> F1[实时库存]
        F --> F2[库存流水]
        F --> F3[库存调整记录]
        A --> G[售后管理]
        A --> H[财务管理]
        A --> I[系统配置]
    end

    subgraph 小程序端
        J[首页] --> K[收货入库]
        J --> L[调拨管理]
        J --> M[个人中心]
        M --> N1[订单核销]
        M --> N2[现货补单]
        M --> N3[库存查询]
        M --> N4[售后处理]
        M --> N5[返厂登记]
    end

    A <--> J
```

### 数据流

系统使用前端模拟数据，所有数据存储在JavaScript对象中，通过函数操作这些对象来实现CRUD功能。数据流向如下：

1. 数据定义：在JavaScript中定义模拟数据数组
2. 数据渲染：通过函数将数据渲染到HTML页面
3. 数据操作：用户通过UI操作触发JavaScript函数，修改数据
4. 数据更新：数据修改后，重新渲染页面

## 4. 核心功能模块

### 4.1 基础数据管理

#### 门店管理
- 功能：添加、编辑、查询门店信息
- 数据结构：
  ```javascript
  {id: 'S001', name: '北京朝阳旗舰店', type: '直营', province: '北京市', city: '北京市', district: '朝阳区', address: '建国路88号', phone: '010-88886666', status: true}
  ```
- 核心函数：`pgStores()`, `fStores()`, `openStoreModal()`, `saveStore()`

#### 供应商管理
- 功能：添加、编辑、查询供应商信息
- 数据结构：
  ```javascript
  {id: 'SUP001', name: '华创科技有限公司', contact: '张经理', phone: '13800138001', province: '广东省', city: '深圳市', district: '南山区', address: '科技园路20号', status: true}
  ```
- 核心函数：`pgSuppliers()`, `fSuppliers()`, `openSupModal()`, `saveSup()`

#### SKU管理
- 功能：添加、编辑、查询商品SKU信息，支持套装配置
- 数据结构：
  ```javascript
  {id: 'SKU001', name: '无线蓝牙耳机Pro', spec: '黑色/主动降噪', barcode: '6901234567890', category: '音频设备', isSet: false, pu: '个', su: '个', rate: 1, status: true, setItems: []}
  ```
- 核心函数：`pgSkus()`, `fSkus()`, `openSkuModal()`, `saveSku()`, `openSetConfig()`

#### 员工管理
- 功能：添加、编辑、查询员工信息，支持角色管理
- 数据结构：
  ```javascript
  {id: 'E001', name: '张三', phone: '13800001111', role: '系统管理员', storeIds: ['S001'], status: true}
  ```
- 核心函数：`pgEmployees()`, `fEmps()`, `openEmpModal()`, `saveEmp()`, `resetPwd()`

### 4.2 采购管理

#### 采购需求汇总
- 功能：查看各门店的采购需求，生成采购单
- 核心函数：`pgPurchaseReq()`, `fPr()`, `genPO()`

#### 采购单管理
- 功能：创建、查询、取消采购单
- 数据结构：
  ```javascript
  {id: 'PO20240315001', supplier: 'SUP001', store: 'S001', items: [{skuId: 'SKU001', name: '无线蓝牙耳机Pro', qty: 50}, {skuId: 'SKU002', name: 'Type-C快充数据线', qty: 100}], status: '待发货', creator: '张三', time: randomDate(3), remark: '加急'}
  ```
- 核心函数：`pgPurchases()`, `fPo()`, `openPoModal()`, `savePo()`, `openPoDetail()`, `cancelPo()`

#### 发货单管理
- 功能：查询、上传物流单、签收发货单
- 数据结构：
  ```javascript
  {id: 'SH20240315001', supplier: 'SUP001', store: 'S001', totalQty: 150, goodQty: 145, diffQty: 5, signStatus: '部分签收', shipTime: randomDate(2), lastSign: randomDate(1), packages: [{no: 'SF2024031500001', company: '顺丰速运', items: [{skuId: 'SKU001', name: '无线蓝牙耳机Pro', qty: 80}, {skuId: 'SKU002', name: 'Type-C快充数据线', qty: 20}], status: '已签收'}, {no: 'SF2024031500002', company: '顺丰速运', items: [{skuId: 'SKU001', name: '无线蓝牙耳机Pro', qty: 70}], status: '部分签收'}]}
  ```
- 核心函数：`pgShipments()`, `fSh()`, `openShDetail()`, `openUploadLogistics()`, `openBatchUploadLogistics()`, `openExcelUpload()`

### 4.3 调拨管理

#### 调拨单监控
- 功能：创建、查询、处理调拨单
- 数据结构：
  ```javascript
  {id: 'DB20240315001', fromStore: 'S001', toStore: 'S002', totalQty: 80, actualQty: 78, status: '已完成', creator: '张三', time: randomDate(3)}
  ```
- 核心函数：`pgTransfers()`, `fTf()`, `openTfDetail()`, `createTf()`

#### 调拨异常处理
- 功能：处理调拨超时等异常情况
- 核心函数：`pgTransferErrors()`, `fTfErrors()`

### 4.4 库存管理

#### 实时库存
- 功能：查看各门店的实时库存情况
- 数据结构：
  ```javascript
  {store: 'S001', skuId: 'SKU001', name: '无线蓝牙耳机Pro', spec: '黑色/主动降噪', available: 45, lockPick: 5, inTransit: 10, outTf: 3, inTf: 2, tfLock: 1, defect: 2}
  ```
- 核心函数：`pgInventory()`, `fInv()`

#### 库存流水
- 功能：查看库存变动记录
- 核心函数：`pgInvFlow()`, `fInvFlow()`

#### 库存调整记录
- 功能：查看库存调整历史
- 核心函数：`pgInvAdjust()`, `fInvAdjust()`

### 4.5 售后管理
- 功能：处理售后退款、退货
- 数据结构：
  ```javascript
  {id: 'AS20240315001', origOrder: 'ORD20240314001', type: '仅退款', store: 'S001', user: '用户A', phone: '138****1111', items: [{skuId: 'SKU001', name: '无线蓝牙耳机Pro', qty: 1, price: 299}], status: '待审核', time: randomDate(2), reason: '不想要了'}
  ```
- 核心函数：`pgAftersales()`, `fAs()`

### 4.6 财务管理
- 功能：处理返厂报销
- 数据结构：
  ```javascript
  {id: 'FN20240315001', store: 'S001', supplier: 'SUP001', totalDefect: 10, freight: 25.50, status: '待审核', creator: '张三', time: randomDate(3), items: [{skuId: 'SKU001', name: '无线蓝牙耳机Pro', qty: 5}, {skuId: 'SKU002', name: 'Type-C快充数据线', qty: 5}], logistics: {company: '顺丰速运', no: 'SF202403150001'}, vouchers: ['voucher1.jpg', 'voucher2.jpg']}
  ```
- 核心函数：`pgFinance()`, `fFn()`

## 5. 小程序端功能

### 5.1 首页
- 功能：待办事项、快捷入口、库存概览
- 核心函数：`switchTab()`, `openSubPage()`

### 5.2 收货入库
- 功能：扫描物流单号、签收发货单、处理批次签收
- 核心函数：`renderReceiveList()`, `filterReceiveByStatus()`, `openReceiveDetail()`, `openBatchSign()`

### 5.3 调拨管理
- 功能：创建调拨单、查询调拨状态
- 核心函数：`renderTransferList()`, `filterTransferByStatus()`, `filterTransferDirection()`, `openTransferDetail()`, `openSubPage('page-transfer-create')`

### 5.4 订单核销
- 功能：核销销售订单
- 核心函数：`renderVerifyPage()`

### 5.5 现货补单
- 功能：根据现货情况创建补单
- 核心函数：`renderReplenishPage()`

### 5.6 库存查询
- 功能：查询门店库存情况
- 核心函数：`renderInventoryPage()`

### 5.7 售后处理
- 功能：处理售后申请
- 核心函数：`renderAfterSalePage()`, `openAfterSaleDetail()`

### 5.8 返厂登记
- 功能：登记残次品返厂
- 核心函数：`renderReturnFactoryPage()`, `openSubPage('page-return-factory-create')`

## 6. 核心 API/函数

### 6.1 工具函数

| 函数名 | 功能 | 参数 | 返回值 | 位置 |
|-------|------|------|-------|------|
| `$()` | 选择单个DOM元素 | 选择器字符串 | DOM元素 | [admin.html](file:///workspace/admin.html#L244) |
| `$$()` | 选择多个DOM元素 | 选择器字符串 | DOM元素集合 | [admin.html](file:///workspace/admin.html#L245) |
| `formatDate()` | 格式化日期 | 日期对象或字符串 | 格式化后的日期字符串 | [admin.html](file:///workspace/admin.html#L246) |
| `formatDateTime()` | 格式化日期时间 | 日期对象或字符串 | 格式化后的日期时间字符串 | [admin.html](file:///workspace/admin.html#L247) |
| `randomDate()` | 生成随机日期 | 天数 | 日期对象 | [admin.html](file:///workspace/admin.html#L248) |
| `getStoreName()` | 根据ID获取门店名称 | 门店ID | 门店名称 | [admin.html](file:///workspace/admin.html#L249) |
| `getSupplierName()` | 根据ID获取供应商名称 | 供应商ID | 供应商名称 | [admin.html](file:///workspace/admin.html#L250) |
| `getSkuName()` | 根据ID获取SKU名称 | SKU ID | SKU名称 | [admin.html](file:///workspace/admin.html#L251) |
| `tag()` | 生成标签HTML | 文本, 类型 | HTML字符串 | [admin.html](file:///workspace/admin.html#L252) |
| `switchHtml()` | 生成开关HTML | 是否开启, ID | HTML字符串 | [admin.html](file:///workspace/admin.html#L253) |
| `showToast()` | 显示提示信息 | 消息, 类型 | 无 | [admin.html](file:///workspace/admin.html#L254) |
| `renderPagination()` | 生成分页HTML | 总数, 当前页, 每页大小, 回调函数 | HTML字符串 | [admin.html](file:///workspace/admin.html#L255) |
| `sortData()` | 排序数据 | 数据数组, 字段 | 排序后的数据数组 | [admin.html](file:///workspace/admin.html#L257) |
| `sortIcon()` | 生成排序图标HTML | 字段 | HTML字符串 | [admin.html](file:///workspace/admin.html#L258) |
| `showConfirm()` | 显示确认对话框 | 配置对象 | Promise<boolean> | [admin.html](file:///workspace/admin.html#L260) |
| `openModal()` | 打开模态框 | 标题, 内容, 底部按钮, 类名 | 无 | [admin.html](file:///workspace/admin.html#L262) |
| `closeModal()` | 关闭模态框 | 无 | 无 | [admin.html](file:///workspace/admin.html#L263) |
| `openDrawer()` | 打开抽屉 | 标题, 内容, 底部按钮 | 无 | [admin.html](file:///workspace/admin.html#L264) |
| `closeDrawer()` | 关闭抽屉 | 无 | 无 | [admin.html](file:///workspace/admin.html#L265) |

### 6.2 页面渲染函数

| 函数名 | 功能 | 位置 |
|-------|------|------|
| `pgDashboard()` | 渲染仪表盘页面 | [admin.html](file:///workspace/admin.html#L432) |
| `pgStores()` | 渲染门店管理页面 | [admin.html](file:///workspace/admin.html#L435) |
| `pgSuppliers()` | 渲染供应商管理页面 | [admin.html](file:///workspace/admin.html#L445) |
| `pgSkus()` | 渲染SKU管理页面 | [admin.html](file:///workspace/admin.html#L453) |
| `pgEmployees()` | 渲染员工管理页面 | [admin.html](file:///workspace/admin.html#L466) |
| `pgPurchaseReq()` | 渲染采购需求汇总页面 | [admin.html](file:///workspace/admin.html#L475) |
| `pgPurchases()` | 渲染采购单管理页面 | [admin.html](file:///workspace/admin.html#L486) |
| `pgShipments()` | 渲染发货单管理页面 | [admin.html](file:///workspace/admin.html#L501) |
| `pgReships()` | 渲染补发单管理页面 | [admin.html](file:///workspace/admin.html) |
| `pgTransfers()` | 渲染调拨单监控页面 | [admin.html](file:///workspace/admin.html) |
| `pgTransferErrors()` | 渲染调拨异常处理页面 | [admin.html](file:///workspace/admin.html) |
| `pgInventory()` | 渲染实时库存页面 | [admin.html](file:///workspace/admin.html) |
| `pgInvFlow()` | 渲染库存流水页面 | [admin.html](file:///workspace/admin.html) |
| `pgInvAdjust()` | 渲染库存调整记录页面 | [admin.html](file:///workspace/admin.html) |
| `pgAftersales()` | 渲染售后单管理页面 | [admin.html](file:///workspace/admin.html) |
| `pgFinance()` | 渲染返厂报销页面 | [admin.html](file:///workspace/admin.html) |
| `pgExportCenter()` | 渲染导出任务中心页面 | [admin.html](file:///workspace/admin.html) |

### 6.3 小程序端函数

| 函数名 | 功能 | 位置 |
|-------|------|------|
| `switchTab()` | 切换小程序标签页 | [miniapp.html](file:///workspace/miniapp.html#L254) |
| `openSubPage()` | 打开子页面 | [miniapp.html](file:///workspace/miniapp.html#L255) |
| `closeSubPage()` | 关闭子页面 | [miniapp.html](file:///workspace/miniapp.html#L256) |
| `renderReceiveList()` | 渲染收货列表 | [miniapp.html](file:///workspace/miniapp.html#L264) |
| `renderTransferList()` | 渲染调拨列表 | [miniapp.html](file:///workspace/miniapp.html) |
| `renderVerifyPage()` | 渲染订单核销页面 | [miniapp.html](file:///workspace/miniapp.html) |
| `renderReplenishPage()` | 渲染现货补单页面 | [miniapp.html](file:///workspace/miniapp.html) |
| `renderInventoryPage()` | 渲染库存查询页面 | [miniapp.html](file:///workspace/miniapp.html) |
| `renderAfterSalePage()` | 渲染售后处理页面 | [miniapp.html](file:///workspace/miniapp.html) |
| `renderReturnFactoryPage()` | 渲染返厂登记页面 | [miniapp.html](file:///workspace/miniapp.html) |

## 7. 数据结构

### 7.1 核心数据模型

#### 门店 (STORES)
```javascript
{
  id: 'S001',           // 门店编码
  name: '北京朝阳旗舰店', // 门店名称
  type: '直营',          // 门店类型
  province: '北京市',     // 省份
  city: '北京市',         // 城市
  district: '朝阳区',      // 区县
  address: '建国路88号',   // 详细地址
  phone: '010-88886666',  // 电话
  status: true           // 状态
}
```

#### 供应商 (SUPPLIERS)
```javascript
{
  id: 'SUP001',          // 供应商编码
  name: '华创科技有限公司', // 供应商名称
  contact: '张经理',       // 联系人
  phone: '13800138001',   // 电话
  province: '广东省',      // 省份
  city: '深圳市',          // 城市
  district: '南山区',       // 区县
  address: '科技园路20号',  // 地址
  status: true            // 状态
}
```

#### SKU (SKUS)
```javascript
{
  id: 'SKU001',                 // SKU编码
  name: '无线蓝牙耳机Pro',        // 名称
  spec: '黑色/主动降噪',          // 规格
  barcode: '6901234567890',      // 条码
  category: '音频设备',           // 分类
  isSet: false,                  // 是否套装
  pu: '个',                      // 采购单位
  su: '个',                      // 库存单位
  rate: 1,                       // 换算率
  status: true,                  // 状态
  setItems: []                   // 套装子项
}
```

#### 员工 (EMPLOYEES)
```javascript
{
  id: 'E001',              // 工号
  name: '张三',             // 姓名
  phone: '13800001111',     // 手机号
  role: '系统管理员',         // 角色
  storeIds: ['S001'],       // 绑定门店
  status: true              // 状态
}
```

#### 采购单 (PURCHASES)
```javascript
{
  id: 'PO20240315001',                 // 采购单号
  supplier: 'SUP001',                  // 供应商
  store: 'S001',                       // 门店
  items: [                             // 商品
    {skuId: 'SKU001', name: '无线蓝牙耳机Pro', qty: 50},
    {skuId: 'SKU002', name: 'Type-C快充数据线', qty: 100}
  ],
  status: '待发货',                      // 状态
  creator: '张三',                       // 创建人
  time: randomDate(3),                  // 创建时间
  remark: '加急'                        // 备注
}
```

#### 发货单 (SHIPMENTS)
```javascript
{
  id: 'SH20240315001',                 // 发货单号
  supplier: 'SUP001',                  // 供应商
  store: 'S001',                       // 门店
  totalQty: 150,                       // 总数量
  goodQty: 145,                        // 良品数量
  diffQty: 5,                          // 差异数量
  signStatus: '部分签收',                // 签收状态
  shipTime: randomDate(2),              // 发货时间
  lastSign: randomDate(1),              // 最后签收时间
  packages: [                           // 包裹
    {
      no: 'SF2024031500001',           // 物流单号
      company: '顺丰速运',              // 物流公司
      items: [                         // 商品
        {skuId: 'SKU001', name: '无线蓝牙耳机Pro', qty: 80},
        {skuId: 'SKU002', name: 'Type-C快充数据线', qty: 20}
      ],
      status: '已签收'                   // 状态
    }
  ]
}
```

#### 调拨单 (TRANSFERS)
```javascript
{
  id: 'DB20240315001',                 // 调拨单号
  fromStore: 'S001',                   // 调出门店
  toStore: 'S002',                     // 调入门店
  totalQty: 80,                        // 总数量
  actualQty: 78,                       // 实际数量
  status: '已完成',                      // 状态
  creator: '张三',                       // 创建人
  time: randomDate(3)                   // 创建时间
}
```

#### 库存数据 (INVENTORY_DATA)
```javascript
{
  store: 'S001',                       // 门店
  skuId: 'SKU001',                     // SKU编码
  name: '无线蓝牙耳机Pro',               // 名称
  spec: '黑色/主动降噪',                 // 规格
  available: 45,                       // 可用库存
  lockPick: 5,                         // 锁定库存
  inTransit: 10,                       // 在途库存
  outTf: 3,                            // 调出中
  inTf: 2,                             // 调入中
  tfLock: 1,                           // 调拨锁定
  defect: 2                            // 残次品
}
```

#### 售后单 (AFTERSALES)
```javascript
{
  id: 'AS20240315001',                 // 售后单号
  origOrder: 'ORD20240314001',          // 原订单号
  type: '仅退款',                        // 类型
  store: 'S001',                       // 门店
  user: '用户A',                        // 用户
  phone: '138****1111',                // 电话
  items: [                             // 商品
    {skuId: 'SKU001', name: '无线蓝牙耳机Pro', qty: 1, price: 299}
  ],
  status: '待审核',                      // 状态
  time: randomDate(2),                  // 时间
  reason: '不想要了'                    // 原因
}
```

## 8. 运行方式

### 8.1 直接打开

1. 后台管理端：直接在浏览器中打开 `admin.html` 文件
2. 小程序端：直接在浏览器中打开 `miniapp.html` 文件

### 8.2 本地服务器

对于更好的体验，可以使用本地服务器运行：

1. 安装 Node.js
2. 安装 http-server：`npm install -g http-server`
3. 在项目目录运行：`http-server -p 8080`
4. 访问：
   - 后台管理端：`http://localhost:8080/admin.html`
   - 小程序端：`http://localhost:8080/miniapp.html`

## 9. 注意事项与限制

1. **数据存储**：所有数据均存储在前端内存中，刷新页面后数据会重置
2. **功能限制**：由于是前端模拟，部分功能可能仅为UI展示，不具备实际后端交互能力
3. **浏览器兼容性**：建议使用现代浏览器（Chrome、Firefox、Safari、Edge）访问
4. **响应式设计**：
   - 后台管理端：适配桌面端
   - 小程序端：模拟移动端界面，建议在浏览器开发者工具中使用移动设备模式查看

## 10. 扩展建议

1. **后端实现**：
   - 开发真实的后端API，实现数据持久化
   - 使用数据库存储数据
   - 实现用户认证和权限控制

2. **功能扩展**：
   - 添加销售管理模块
   - 实现报表统计功能
   - 添加数据导入/导出功能
   - 集成第三方物流API

3. **技术升级**：
   - 使用现代前端框架（Vue、React）重构
   - 采用组件化开发
   - 实现状态管理
   - 添加单元测试

4. **性能优化**：
   - 实现数据分页加载
   - 优化大型数据渲染
   - 添加缓存机制

## 11. 总结

本项目是一个功能完整的进销存管理系统，包含后台管理端和小程序端，覆盖了企业日常运营的核心业务流程。系统采用纯前端技术实现，通过模拟数据展示了完整的业务逻辑和UI交互。

系统的主要优势：
- 功能完整，覆盖了进销存管理的核心流程
- UI设计美观，交互流畅
- 代码结构清晰，易于理解和维护
- 响应式设计，适配不同设备

作为一个前端演示项目，它展示了如何使用纯HTML、CSS和JavaScript构建一个复杂的业务系统，为后续的实际开发提供了参考和基础。