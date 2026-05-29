# CMP + SLAP 编码规范

**目标：** 代码像自然语言叙事一样可读。入口方法像摘要，私有方法像展开的段落，每层只讲一件事。

## CMP（Composed Method Pattern）— 组合方法模式

**核心思想：** 入口方法只保留高层业务步骤，具体实现细节下沉到下层私有方法。

**Kent Beck 比喻：** 入口方法是目录，私有方法是具体章节。

**判断标准：** 被提取的方法是否具备独立语义单元？
- 能用一个业务动词命名
- 具备独立的变化理由
- 可被独立测试或复用

**反例（机械切割）：**
```java
// ❌ 错误：每个字段赋值都抽成方法，过度拆分
public void registerUser(RegisterCommand cmd) {
    setUsername(user, cmd.getUsername());
    setEmail(user, cmd.getEmail());
    setPassword(user, cmd.getPassword());
    // ...
}
```

**正例（Spring AbstractApplicationContext.refresh()）：**
```java
// ✅ 入口方法：5行业务步骤，完整容器生命周期一目了然
public void refresh() {
    prepareRefresh();
    ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();
    prepareBeanFactory(beanFactory);
    postProcessBeanFactory(beanFactory);
    invokeBeanFactoryPostProcessors(beanFactory);
    registerBeanPostProcessors(beanFactory);
    initMessageSource();
    initApplicationEventMulticaster();
    onRefresh();
    registerListeners();
    finishBeanFactoryInitialization(beanFactory);
    finishRefresh();
}
```

## SLAP（Single Level of Abstraction Principle）— 抽象层次一致性原则

**核心要求：** 一个方法内部的所有语句，应处在**同一个抽象层次**上。

**典型层次混乱（同一方法内）：**
1. 业务流程层：校验 → 查重 → 创建用户 → 发送验证
2. 规则判断层：长度校验、正则匹配
3. 技术实现层：SHA256加盐、UUID生成
4. 基础设施层：Repository调用、日志格式、邮件发送

## CMP + SLAP 联用示例

### 重构前（层次混杂，40+行）

```java
public void registerUser(RegisterCommand cmd) {
    if (StringUtils.isBlank(cmd.getUsername())) throw new BizException("用户名不能为空");
    if (cmd.getUsername().length() < 4 || cmd.getUsername().length() > 20) throw new BizException("...");
    if (!cmd.getUsername().matches("^[a-zA-Z0-9_]+$")) throw new BizException("...");
    // ... 10+ 行校验 + 业务逻辑混在一起
}
```

### 重构后（CMP组织步骤 + SLAP保持同层）

```java
// 入口方法：5行，纯业务步骤（SLAP：同一抽象层）
public void registerUser(RegisterCommand cmd) {
    validateInput(cmd);        // 业务流程层
    checkDuplicate(cmd);       // 业务流程层
    User user = createUser(cmd);
    saveUser(user);
    sendVerificationEmail(user);
}

// 私有方法：各自停留在对应的抽象层次
private void validateInput(RegisterCommand cmd) {
    Assert.notNull(cmd, "注册参数不能为空");
    Assert.hasText(cmd.getUsername(), "用户名不能为空");
    Assert.isTrue(cmd.getUsername().length() >= 4 && cmd.getUsername().length() <= 20, "...");
    // 规则判断层：只做输入校验
}

private void checkDuplicate(RegisterCommand cmd) {
    if (userRepository.findByUsername(cmd.getUsername()) != null)
        throw new BizException("用户名已存在");
    // 业务规则层：只做查重
}

private User createUser(RegisterCommand cmd) {
    User user = new User();
    user.setUsername(cmd.getUsername());
    user.setEmail(cmd.getEmail());
    encryptPassword(user, cmd.getPassword());
    return user;
    // 业务构造层：只做对象创建
}

private void encryptPassword(User user, String rawPassword) {
    String salt = UUID.randomUUID().toString().substring(0, 8);
    user.setPasswordSalt(salt);
    user.setPasswordHash(DigestUtils.sha256Hex(rawPassword + salt));
    // 技术实现层：只做加密
}
```

## 对比矩阵

| 维度 | 重构前 | 重构后 |
|------|--------|--------|
| 入口方法 | 40+行，混合四个抽象层 | 5行，纯业务步骤 |
| Code Review | 逐行阅读还原主流程 | 入口即主流程，结构审查高效 |
| 需求变更定位 | 通读全部代码 | 直接定位到对应私有方法 |

## AI 生成代码的四种典型问题（需避免）

1. **入口方法失去叙事能力**：承担参数校验、对象转换、日志拼接、异常包装等多类职责
2. **抽象层次混杂**：业务动作和字段判空、字符串拼接混在同一方法
3. **伪抽象泛滥**：引入无实际复用价值的Helper/Manager/Processor
4. **异常逻辑淹没主流程**：防御性代码写得很"满"，把核心业务动作切得支离破碎

## CMP vs SLAP 分工

| 原则 | 解决什么问题 |
|------|-------------|
| **CMP** | 怎么组织步骤（构造结构） |
| **SLAP** | 每一步说到什么层次（约束表达） |