# uni-app 升级方案

## 0. 目录结构说明

当前采用双轨迁移目录结构：

- 老项目参考目录：`E:\Naixue-s-Tea\Naixue-Reference`
- 新项目迁移目录：`E:\Naixue-s-Tea\Naixue-s-Tea`

后续执行原则：

1. `Naixue-Reference` 仅作为旧项目参考源，不直接在该目录中实施升级改造
2. 所有迁移、升级、重构后的新代码统一落到 `E:\Naixue-s-Tea\Naixue-s-Tea`
3. 所有“迁移顺序”“阶段实施方案”“高风险文件”均以老项目为参考对象，以新项目为落地对象

---

## 1. 项目现状

基于当前仓库分析，这个项目属于较早期的 uni-app 工程，主要特征如下：

- 工程中没有 `package.json`，依赖版本不可追踪
- 技术栈为 **uni-app + Vue2 + Vuex**
- 页面使用 **Options API** 风格
- `main.js` 中通过 `Vue.prototype` 挂载 `$api`、`$util`、`$store`
- `api/` 目录是本地静态 mock 数据，不是真实后端接口
- 存在一批早期本地组件和第三方组件，升级兼容风险较高

### 当前关键文件

- 应用入口：`main.js`、`App.vue`
- 页面配置：`pages.json`
- 平台配置：`manifest.json`
- 状态管理：`store/index.js`
- mock 数据：`api/index.js`
- 核心业务页：`pages/menu/menu.vue`

---

## 2. 升级目标

本次升级建议采用 **兼容升级路线**：

- 升级到现代 uni-app 工程形态
- 保留 **Vue2 + Vuex**
- 优先保证 **微信小程序端** 可运行
- 不在本次升级中直接迁移 Vue3 / Pinia / TypeScript
- 不在本次升级中同时接入真实后端接口

### 本次升级完成标准

- 新工程具备依赖管理能力
- 可稳定编译微信小程序
- 主要业务链路可用：
  - 首页
  - 登录
  - 地址
  - 点餐
  - 支付
  - 订单
- 关键老组件已验证、替换或降级处理

---

## 3. 升级路线建议

不建议在旧仓库中直接原地硬升，建议采用：

### 推荐方案

1. 以 `E:\Naixue-s-Tea\Naixue-s-Tea` 作为新的 uni-app 迁移工程
2. 以 `E:\Naixue-s-Tea\Naixue-Reference` 作为旧仓库参考源
3. 按模块把旧仓库代码逐步迁入新工程
4. 先恢复可运行状态，再处理兼容问题
5. 主链路稳定后，再考虑 Vue3 / Pinia / TS 演进

### 不建议的做法

- 直接在旧仓库里补环境并升级
- 一开始就迁 `pages/menu/menu.vue`
- 升级 uni-app 的同时重构全部业务代码
- 升级时同步做 UI 重构、接口重构、状态管理重构

---

## 4. 仓库高风险点

### A 级：最高风险

#### 1）`pages/menu/menu.vue`
风险原因：

- 核心点餐页面
- 集中处理商品展示、购物车、规格弹窗、滚动联动、缓存写入、去支付跳转
- 使用 `uni.createSelectorQuery()` 做尺寸测量，升级后最容易出兼容问题

重点关注位置：

- `pages/menu/menu.vue:303` 初始化
- `pages/menu/menu.vue:330` 商品滚动联动
- `pages/menu/menu.vue:340` 尺寸计算
- `pages/menu/menu.vue:362` 加入购物车
- `pages/menu/menu.vue:429` 规格商品加入购物车
- `pages/menu/menu.vue:469` 写入购物车缓存

#### 2）`components/jyf-parser/jyf-parser.vue`
风险原因：

- 老富文本解析组件
- 强依赖旧版渲染和多端兼容逻辑
- 内部使用了大量查询、图片和链接处理逻辑

#### 3）`components/uni-swipe-action-item/*`
风险原因：

- 本地复制的老版本多端滑动组件
- 含 `mpwxs.js`、`mpalipay.js`、`mpother.js` 等多端兼容脚本
- 升级后容易出现滑动交互异常

### B 级：高风险业务页

- `pages/pay/pay.vue`
- `pages/orders/orders.vue`
- `pages/orders/detail.vue`
- `pages/address/address.vue`
- `pages/login/login.vue`

### C 级：框架与配置风险

- `main.js`
- `store/index.js`
- `pages.json`
- `manifest.json`
- `App.vue`
- `uni.scss`

---

## 5. 分阶段实施方案

# 第一阶段：新工程骨架与公共基础能力

### 目标

建立新的 uni-app 工程骨架，先恢复基础可运行能力。

### 本阶段迁移内容

从 `E:\Naixue-s-Tea\Naixue-Reference` 参考迁移以下内容到 `E:\Naixue-s-Tea\Naixue-s-Tea`：

- `App.vue`
- `main.js`
- `pages.json`
- `manifest.json`
- `uni.scss`
- `static/`
- `common/`
- `api/`
- `store/`

### 重点检查

- 新工程能启动
- 微信小程序端能编译
- `this.$api` 可用
- `this.$util` 可用
- `this.$store` 可用
- 静态资源和全局样式正常

### 本阶段完成标准

- 新工程创建完成
- 有依赖管理文件
- 基础公共目录已迁入
- 至少一个简单页面可打开
- mock 数据和 Vuex 状态可用

---

# 第二阶段：低风险页面与用户基础链路

### 目标

先迁展示型页面和用户链路，验证页面跳转、登录态和地址状态。

### 建议迁移顺序

#### 第一批：低风险页面
- `pages/index/index.vue`
- `pages/mine/mine.vue`
- `pages/services/services.vue`
- `pages/services/help-center.vue`
- `pages/activities/invite.vue`

#### 第二批：用户状态页面
- `pages/login/login.vue`
- `pages/mine/member-code.vue`
- `pages/mine/userinfo.vue`

#### 第三批：地址链路页面
- `pages/address/address.vue`
- `pages/address/add.vue`

### 重点检查

- 首页和我的页可正常打开
- 登录后 `member` 能写入 Vuex
- `isLogin` getter 状态正常
- 地址选择、删除、返回逻辑正常
- `navigateTo` / `navigateBack` / `switchTab` 正常

### 本阶段完成标准

- 首页正常
- 我的页正常
- 登录页正常
- 会员页正常
- 地址链路正常
- 用户基础状态流转正常

---

# 第三阶段：核心业务链路迁移

### 目标

先跑通订单/支付外围，再最后迁移点餐主页面。

### 建议迁移顺序

#### 第一批：订单外围
- `pages/orders/orders.vue`
- `pages/orders/detail.vue`

#### 第二批：支付页
- `pages/pay/pay.vue`

#### 第三批：点餐主页面
- `pages/menu/menu.vue`
- `pages/menu/menu.scss`

### 点餐页建议拆分迁移

#### Step 1：先恢复静态展示
- 门店信息
- 商品列表
- 分类列表

#### Step 2：恢复基础交互
- 分类点击
- 商品加减
- 购物车数量与总价

#### Step 3：恢复高风险逻辑
- 滚动联动
- 规格弹窗
- 购物车弹层
- 去支付缓存写入

### 本阶段重点检查

- `pages/pay/pay.vue:217` 缓存读取
- `pages/pay/pay.vue:221` 订单写入
- `pages/menu/menu.vue:340` 尺寸测量
- `pages/menu/menu.vue:429` 规格商品加入购物车
- `pages/menu/menu.vue:469` 购物车缓存写入

### 本阶段完成标准

- 订单列表正常
- 订单详情正常
- 支付页正常
- 点餐页正常展示商品
- 商品加购正常
- 规格弹窗正常
- 购物车正常
- 去支付链路正常

---

# 第四阶段：剩余页面、老组件、配置收口与回归

### 目标

补齐剩余页面，处理老组件，完成配置收口和最终验收。

### 建议迁移页面

- `pages/take-foods/take-foods.vue`
- `pages/coupons/coupons.vue`
- `pages/packages/index.vue`
- `pages/packages/detail.vue`
- `pages/integrals/integrals.vue`
- `pages/integrals/flow.vue`
- `pages/integrals/detail.vue`
- `pages/attendance/attendance.vue`
- `pages/giftcard/giftcard.vue`
- `pages/review/review.vue`
- `pages/remark/remark.vue`
- `pages/balance/balance.vue`

### 老组件处理建议

#### `components/jyf-parser/*`
优先决策：
- 保留并验证
- 替换
- 暂时降级/禁用

建议优先评估是否可以替换或降级，而不是深度修补。

#### `components/uni-swipe-action-item/*`
建议优先判断是否还能继续使用；若升级后交互异常，优先替换新版组件方案。

### 配置收口

#### `manifest.json`
重点检查：
- 微信小程序配置
- `es6: false` 是否仍需要
- 是否有过时平台配置影响构建

#### `pages.json`
重点检查：
- 页面路径是否都有效
- tabBar 是否正常
- 自定义导航与页面配置是否正常

#### 样式收口
重点文件：
- `App.vue`
- `uni.scss`
- `static/style/app.scss`
- `pages/menu/menu.scss`

### 最终回归范围

#### 用户链路
- 首页
- 登录
- 我的
- 地址

#### 点餐链路
- 点餐
- 支付
- 订单列表
- 订单详情

#### 营销权益链路
- 卡券
- 券包
- 积分
- 礼品卡
- 签到
- 取餐
- 评价

### 本阶段完成标准

- 剩余页面基本可用
- 老组件已验证或替换
- 配置已收口
- 样式无重大异常
- 主业务链路和主要权益链路已回归
- 有明确遗留问题清单

---

## 6. 目录级迁移顺序建议

以下迁移顺序默认含义为：

- 来源目录：`E:\Naixue-s-Tea\Naixue-Reference`
- 目标目录：`E:\Naixue-s-Tea\Naixue-s-Tea`

### 第一轮
- 根目录配置文件
- `static/`
- `common/`
- `api/`
- `store/`

### 第二轮
- `pages/index/`
- `pages/mine/`
- `pages/services/`
- `pages/activities/`

### 第三轮
- `pages/login/`
- `pages/address/`

### 第四轮
- `pages/orders/`
- `pages/pay/`

### 第五轮
- `pages/menu/`

### 第六轮
- `pages/take-foods/`
- `pages/coupons/`
- `pages/packages/`
- `pages/integrals/`
- `pages/attendance/`
- `pages/giftcard/`
- `pages/review/`
- `pages/remark/`
- `pages/balance/`

### 第七轮
- `components/jyf-parser/`
- `components/uni-swipe-action-item/`
- 其余老组件清理

---

## 7. 回归测试清单

### 主链路

1. 首页 → 自取 → 点餐 → 加购物车 → 去支付
2. 首页 → 外卖 → 登录 → 地址 → 点餐
3. 我的 → 登录 → 会员码 / 地址 / 订单
4. 订单列表 → 订单详情

### 页面与组件回归

- 弹窗是否正常
- popup 是否正常
- 富文本是否正常
- 滑动组件是否正常
- 自定义导航返回是否正常
- 二维码 / 会员码尺寸是否正常

---

## 8. 升级后的遗留演进建议

本次升级完成后，后续可以继续评估：

- Vue3 迁移
- Pinia 替换 Vuex
- TypeScript 化
- mock API 替换为真实请求层
- 老组件逐步替换为现代方案
- 高复杂页面拆分与重构

---

## 9. 结论

对于当前这个 6 年前的 uni-app 奶茶店小程序仓库，最稳妥的升级策略是：

**新建现代 uni-app 工程，保留 Vue2 + Vuex，按阶段迁移旧代码，先跑通微信小程序核心业务链路，再逐步处理老组件和后续架构演进。**
