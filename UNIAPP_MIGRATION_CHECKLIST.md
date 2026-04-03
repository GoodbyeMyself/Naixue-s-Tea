# uni-app 迁移执行清单

## 0. 目录约定

- 旧项目参考目录：`E:\Naixue-s-Tea\Naixue-Reference`
- 新项目迁移目录：`E:\Naixue-s-Tea\Naixue-s-Tea`

执行原则：

- 只从 `Naixue-Reference` 读取与对照
- 所有迁移和改造只写入 `Naixue-s-Tea`
- 每完成一个阶段，先验证，再进入下一阶段

---

## 1. 第一阶段：新工程骨架与公共基础能力

### 1.1 新工程准备
- [ ] 确认 `E:\Naixue-s-Tea\Naixue-s-Tea` 已存在
- [ ] 确认新项目可独立启动
- [ ] 确认新项目具备依赖管理能力（如 `package.json`）
- [ ] 确认可编译到微信小程序

### 1.2 根级基础文件迁移
从 `E:\Naixue-s-Tea\Naixue-Reference` 迁移到 `E:\Naixue-s-Tea\Naixue-s-Tea`：

- [ ] `App.vue`
- [ ] `main.js`
- [ ] `pages.json`
- [ ] `manifest.json`
- [ ] `uni.scss`

### 1.3 公共目录迁移
- [ ] `static/`
- [ ] `common/`
- [ ] `api/`
- [ ] `store/`

### 1.4 第一阶段检查项
- [ ] 新工程能启动
- [ ] 微信小程序端能编译
- [ ] `this.$api` 可用
- [ ] `this.$util` 可用
- [ ] `this.$store` 可用
- [ ] 静态资源加载正常
- [ ] 全局样式加载正常
- [ ] 至少一个简单页面能打开

### 1.5 第一阶段完成标准
- [ ] 基础文件已迁入新项目
- [ ] 公共目录已迁入新项目
- [ ] mock 数据可读取
- [ ] Vuex 状态可用
- [ ] 无关键编译报错

---

## 2. 第二阶段：低风险页面与用户基础链路

### 2.1 第一批：低风险页面
- [ ] `pages/index/index.vue`
- [ ] `pages/mine/mine.vue`
- [ ] `pages/services/services.vue`
- [ ] `pages/services/help-center.vue`
- [ ] `pages/activities/invite.vue`

### 2.2 第二批：用户状态页面
- [ ] `pages/login/login.vue`
- [ ] `pages/mine/member-code.vue`
- [ ] `pages/mine/userinfo.vue`

### 2.3 第三批：地址链路页面
- [ ] `pages/address/address.vue`
- [ ] `pages/address/add.vue`

### 2.4 第二阶段检查项
- [ ] 首页能打开
- [ ] 我的页能打开
- [ ] 登录页能正常写入 `member`
- [ ] `isLogin` 状态正常
- [ ] 地址列表显示正常
- [ ] 地址新增/编辑正常
- [ ] 地址选择返回逻辑正常
- [ ] 页面跳转正常（`navigateTo` / `navigateBack` / `switchTab`）

### 2.5 第二阶段完成标准
- [ ] 用户基础链路可用
- [ ] 登录态流转正常
- [ ] 地址链路可用
- [ ] 低风险页面展示正常

---

## 3. 第三阶段：核心业务链路迁移

### 3.1 订单外围
- [ ] `pages/orders/orders.vue`
- [ ] `pages/orders/detail.vue`

### 3.2 支付页
- [ ] `pages/pay/pay.vue`

### 3.3 点餐主页面
- [ ] `pages/menu/menu.vue`
- [ ] `pages/menu/menu.scss`

### 3.4 点餐页分步迁移
#### Step 1：静态展示
- [ ] 门店信息显示正常
- [ ] 商品列表显示正常
- [ ] 分类列表显示正常

#### Step 2：基础交互
- [ ] 分类点击正常
- [ ] 商品加减正常
- [ ] 购物车数量统计正常
- [ ] 购物车总价统计正常

#### Step 3：高风险逻辑
- [ ] 滚动联动正常
- [ ] 规格弹窗正常
- [ ] 购物车弹层正常
- [ ] 去支付缓存写入正常

### 3.5 第三阶段检查项
- [ ] 订单列表可展示
- [ ] 订单详情可进入
- [ ] 支付页可读取购物车缓存
- [ ] 支付页订单写入正常
- [ ] 点餐页可正常加购
- [ ] 多规格商品逻辑正常
- [ ] 去支付链路正常

### 3.6 第三阶段完成标准
- [ ] 首页 → 点餐 → 加购 → 支付 → 订单链路可用
- [ ] 核心页面无关键报错
- [ ] 购物车与订单状态流转正常

---

## 4. 第四阶段：剩余页面、老组件、配置收口与回归

### 4.1 剩余业务页面
- [ ] `pages/take-foods/take-foods.vue`
- [ ] `pages/coupons/coupons.vue`
- [ ] `pages/packages/index.vue`
- [ ] `pages/packages/detail.vue`
- [ ] `pages/integrals/integrals.vue`
- [ ] `pages/integrals/flow.vue`
- [ ] `pages/integrals/detail.vue`
- [ ] `pages/attendance/attendance.vue`
- [ ] `pages/giftcard/giftcard.vue`
- [ ] `pages/review/review.vue`
- [ ] `pages/remark/remark.vue`
- [ ] `pages/balance/balance.vue`

### 4.2 老组件处理
- [ ] 评估 `components/jyf-parser/*`：保留 / 替换 / 降级
- [ ] 验证 `components/jyf-parser/*` 富文本行为
- [ ] 评估 `components/uni-swipe-action-item/*` 是否继续使用
- [ ] 如异常，替换 `components/uni-swipe-action-item/*`
- [ ] 验证 `components/uni-icons/*`
- [ ] 验证 `components/modal/modal.vue`
- [ ] 验证 `components/popup-layer/popup-layer.vue`
- [ ] 验证 `components/loading.vue`

### 4.3 配置收口
- [ ] 检查 `manifest.json`
- [ ] 检查微信小程序配置
- [ ] 评估 `es6: false` 是否保留
- [ ] 检查 `pages.json` 页面路径完整性
- [ ] 检查 tabBar 配置
- [ ] 检查全局样式导入方式
- [ ] 检查 `uni.scss` 变量可用性

### 4.4 回归测试
#### 主链路
- [ ] 首页 → 自取 → 点餐 → 加购物车 → 去支付
- [ ] 首页 → 外卖 → 登录 → 地址 → 点餐
- [ ] 我的 → 登录 → 会员码 / 地址 / 订单
- [ ] 订单列表 → 订单详情

#### 组件与页面回归
- [ ] 弹窗正常
- [ ] popup 正常
- [ ] 富文本正常
- [ ] 滑动组件正常
- [ ] 自定义导航返回正常
- [ ] 会员码尺寸正常

### 4.5 第四阶段完成标准
- [ ] 剩余页面基本可用
- [ ] 老组件已验证或替换
- [ ] 配置已收口
- [ ] 主业务链路和主要权益链路已回归
- [ ] 有明确遗留问题清单

---

## 5. 建议执行顺序

### 第一批
- [ ] 第一阶段全部完成

### 第二批
- [ ] 第二阶段全部完成

### 第三批
- [ ] 第三阶段全部完成

### 第四批
- [ ] 第四阶段全部完成

---

## 6. 开工注意事项

- [ ] 不要直接改 `Naixue-Reference`
- [ ] 不要一开始就迁 `pages/menu/menu.vue`
- [ ] 不要升级时同步做 Vue3 / Pinia / TS 重构
- [ ] 每个阶段结束后先验证再继续
- [ ] 高风险组件优先评估替换，不优先深度修补

---

## 7. 后续演进项

- [ ] Vue3 迁移评估
- [ ] Pinia 替换 Vuex 评估
- [ ] TypeScript 化评估
- [ ] mock 数据替换为真实请求层
- [ ] 老组件替换为现代方案
- [ ] 高复杂页面拆分与重构
