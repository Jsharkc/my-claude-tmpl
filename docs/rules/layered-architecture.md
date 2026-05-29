# 分层架构 + 依赖倒置

> 默认架构模式。除非明确采用 DDD，所有项目强制使用此模式。

## 核心结构

```
Controller (handler/)  →  Service (service/)  →  Repository Interface (repo/)
                                                          ↑
                                              Repository Implementation（细节）
```

**依赖方向：**
```
Controller → Service → Repository Interface
                          ↑
            Repository Implementation（具体实现）
```

## 包结构

```
├── handler/          # Controller/Handler 层
│   └── XxxController.java
├── service/         # Service 接口层
│   └── XxxService.java
├── service/impl/    # Service 实现层（可选）
│   └── XxxServiceImpl.java
├── repo/            # Repository 接口层（依赖倒置的关键）
│   └── XxxRepository.java
└── infra/           # Infrastructure 实现层
    └── XxxRepositoryImpl.java
```

## 依赖倒置原则

**关键规则：** Service 只依赖接口，不依赖实现。

```java
// ✅ 正确：依赖接口
@Service
public class UserService {
    private final UserRepository userRepository;  // 接口

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

// ❌ 错误：依赖具体实现
@Service
public class UserService {
    private final JdbcUserRepository userRepository;  // 具体实现
}
```

## 判断标准：是否需要完整 DDD

以下情况考虑使用完整 DDD：
- 业务规则复杂且经常变化
- 团队有 DDD 经验
- 需要明确的限界上下文（Bounded Context）

否则，**默认使用分层+依赖倒置**。

## 分层职责

| 层 | 职责 | 依赖方向 |
|----|------|---------|
| Controller | 参数校验、调用Service、返回响应 | → Service |
| Service | 业务逻辑、事务管理 | → Repository接口 |
| Repository Interface | 数据访问抽象 | 无（interface） |
| Repository Implementation | 具体技术实现（JDBC/JPA/Redis） | 无 |

## 优势

1. **可测试性**：Service 可用 Mock Repository 做单元测试
2. **可替换性**：换数据库实现不影响 Service
3. **清晰度**：每层职责明确
4. **简单性**：比 DDD 轻量，易于理解和维护