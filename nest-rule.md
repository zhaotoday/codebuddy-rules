# FZCES API 项目开发规范

这是一个基于 Nest.js 的企业级 API 服务项目的开发规范和最佳实践指南。

## 项目概述

**项目名称**: fzces-api  
**技术栈**: Nest.js + TypeScript + Sequelize + MySQL + Redis + JWT  
**架构模式**: 模块化架构，分层设计  
**主要功能**: 用户管理、文件处理、订单管理、支付集成、翻译服务等

## 核心技术栈

### 后端框架
- **Nest.js 10.x**: 主框架，提供依赖注入、装饰器等特性
- **TypeScript 5.x**: 类型安全的 JavaScript 超集
- **Express**: HTTP 服务器框架

### 数据库与 ORM
- **MySQL 2**: 主数据库
- **Sequelize + sequelize-typescript**: ORM 框架
- **Redis (ioredis)**: 缓存和会话存储

### 认证与安全
- **JWT**: 用户认证
- **Helmet**: 安全头设置
- **express-rate-limit**: 请求限流

### 第三方集成
- **阿里云 OSS**: 文件存储
- **腾讯云 COS**: 文件存储
- **支付宝 SDK**: 支付集成
- **微信支付**: 支付集成
- **OpenAI**: AI 服务集成

## 项目结构规范

```
src/
├── app/                    # 业务实体和服务
│   ├── entities.ts        # 实体导出文件
│   ├── user/              # 用户相关
│   ├── order/             # 订单相关
│   ├── product/           # 产品相关
│   └── ...
├── modules/               # 功能模块
│   ├── admin/             # 管理端模块
│   ├── client/            # 客户端模块
│   └── public/            # 公共模块
├── shared/                # 共享模块
│   ├── shared.module.ts   # 全局共享模块
│   ├── database.providers.ts
│   └── repository.providers.ts
├── config/                # 配置文件
│   ├── development/       # 开发环境配置
│   ├── production/        # 生产环境配置
│   └── index.ts          # 配置导出
├── middlewares/           # 中间件
├── filters/               # 异常过滤器
└── types/                 # 类型定义
```

## 编码规范

### 1. 命名约定

#### 文件命名
- **模块文件**: `*.module.ts`
- **控制器文件**: `*.controller.ts`
- **服务文件**: `*.service.ts`
- **实体文件**: `*.entity.ts`
- **DTO 文件**: `*.dto.ts`
- **枚举文件**: `*.enum.ts`
- **类型文件**: `*.type.ts`

#### 类命名
- **模块类**: `XxxModule`
- **控制器类**: `XxxController`
- **服务类**: `XxxService`
- **实体类**: `Xxx` (单数形式)
- **DTO 类**: `XxxDto`

#### 变量和方法命名
- 使用 camelCase
- 布尔值以 `is`、`has`、`can` 等开头
- 私有属性以 `_` 开头（可选）

### 2. 模块结构规范

#### 标准模块结构
```typescript
// xxx.module.ts
@Module({
  imports: [RouterModule.register(routes), ...subModules],
  controllers: [XxxController],
  providers: [XxxService],
  exports: [XxxService],
})
export class XxxModule {}
```

#### 路由配置
```typescript
const routes: Routes = [
  {
    path: "/admin",
    children: modules.map((module) => ({
      path: BaseUtil.moduleToPath(module),
      module,
    })),
  },
];
```

### 3. 实体定义规范

#### 基础实体结构
```typescript
@Table({
  tableName: "table_name",
  comment: "表注释",
})
export class EntityName extends BaseEntity {
  @ApiProperty({
    description: "字段描述",
    example: "示例值",
  })
  @Column({
    type: DataType.STRING,
    comment: "字段注释",
    allowNull: false,
  })
  fieldName: string;

  // 关联关系
  @BelongsTo(() => RelatedEntity)
  relatedEntity: RelatedEntity;
}
```

#### 必须包含的装饰器
- `@Table()`: 表配置
- `@Column()`: 字段配置
- `@ApiProperty()`: API 文档
- 关联关系装饰器: `@BelongsTo()`, `@HasMany()` 等

### 4. 控制器规范

#### 基础控制器结构
```typescript
@ApiHeader({
  name: "Authorization",
  description: "Auth token",
})
@ApiBearerAuth()
@Controller()
export class XxxController extends BaseController {
  constructor(private readonly xxxService: XxxService) {
    super();
  }

  @ApiOperation({ summary: "接口描述" })
  @ApiResponse({ status: 200, description: "成功响应" })
  @Get()
  async findAll(): Promise<ResponseType> {
    return this.xxxService.findAll();
  }
}
```

#### API 文档规范
- 所有控制器必须添加 `@ApiBearerAuth()`
- 所有接口必须添加 `@ApiOperation()`
- 复杂响应必须添加 `@ApiResponse()`
- DTO 必须添加验证装饰器

### 5. 服务层规范

#### 基础服务结构
```typescript
@Injectable()
export class XxxService extends BaseService {
  constructor(
    @Inject("XxxRepository")
    private readonly xxxRepository: typeof XxxEntity,
  ) {
    super();
  }

  async findAll(): Promise<XxxEntity[]> {
    return this.xxxRepository.findAll();
  }
}
```

#### 依赖注入规范
- 使用 `@Inject()` 注入 Repository
- Repository 命名: `EntityNameRepository`
- 服务继承 `BaseService`（如果有）

### 6. DTO 和验证规范

#### DTO 定义
```typescript
export class CreateXxxDto {
  @ApiProperty({
    description: "字段描述",
    example: "示例值",
  })
  @IsString()
  @IsNotEmpty()
  fieldName: string;

  @ApiProperty({
    description: "可选字段",
    required: false,
  })
  @IsOptional()
  @IsString()
  optionalField?: string;
}
```

#### 验证装饰器使用
- `@IsString()`, `@IsNumber()`, `@IsBoolean()`: 类型验证
- `@IsNotEmpty()`, `@IsOptional()`: 必填验证
- `@Length()`, `@Min()`, `@Max()`: 长度和范围验证
- `@IsEmail()`, `@IsUrl()`: 格式验证

## 数据库规范

### 1. 表命名
- 使用复数形式: `users`, `orders`, `products`
- 使用下划线分隔: `user_profiles`, `order_items`

### 2. 字段命名
- 使用 camelCase: `firstName`, `createdAt`
- 外键字段: `userId`, `orderId`
- 布尔字段: `isActive`, `hasPermission`

### 3. 索引规范
- 主键: `id` (雪花算法生成)
- 外键必须添加索引
- 查询频繁的字段添加索引
- 复合索引按查询频率排序

## 中间件和过滤器

### 1. JWT 中间件
```typescript
@Injectable()
export class JwtMiddleware implements NestMiddleware {
  async use(req: JwtRequest, res: Response, next: NextFunction) {
    // JWT 验证逻辑
    // 路径匹配逻辑
    // 用户信息注入
  }
}
```

### 2. 异常过滤器
- 统一异常处理
- 错误日志记录
- 用户友好的错误信息

## 配置管理

### 1. 环境配置
```typescript
// config/index.ts
export const config = {
  development: developmentConfig,
  production: productionConfig,
}[process.env.NODE_ENV] || developmentConfig;
```

### 2. 配置项分类
- 数据库配置: `databaseConfig`
- Redis 配置: `redisConfig`
- JWT 配置: `jwtConfig`
- 第三方服务配置: `aliOssConfig`, `tencentCosConfig`

## 日志规范

### 1. 日志配置
```typescript
LoggerModule.forRoot({
  pinoHttp: pinoHttpOptions(),
  exclude: [{ method: RequestMethod.GET, path: "/favicon.ico" }],
})
```

### 2. 日志级别
- `error`: 错误信息
- `warn`: 警告信息
- `info`: 一般信息
- `debug`: 调试信息

## 测试规范

### 1. 测试文件命名
- 单元测试: `*.spec.ts`
- 集成测试: `*.e2e-spec.ts`

### 2. 测试覆盖率
- 服务层: 80% 以上
- 控制器层: 70% 以上
- 工具函数: 90% 以上

## 部署和运维

### 1. 脚本命令
```json
{
  "dev": "nest start --watch",
  "build": "nest build",
  "start:prod": "pm2 start processes.json --env production",
  "stop": "pm2 stop fzces-api"
}
```

### 2. PM2 配置
- 使用 `processes.json` 配置
- 生产环境使用集群模式
- 配置日志轮转

## 安全规范

### 1. 认证授权
- JWT Token 验证
- 路径级别的权限控制
- Token 过期时间管理

### 2. 数据安全
- 敏感数据加密存储
- SQL 注入防护
- XSS 攻击防护

### 3. 接口安全
- 请求频率限制
- 参数验证
- 响应数据脱敏

## 性能优化

### 1. 数据库优化
- 合理使用索引
- 避免 N+1 查询
- 使用连接池

### 2. 缓存策略
- Redis 缓存热点数据
- 接口响应缓存
- 静态资源缓存

### 3. 代码优化
- 避免循环依赖
- 合理使用异步操作
- 内存泄漏防护

## 代码审查清单

### 1. 代码质量
- [ ] 遵循命名规范
- [ ] 添加必要注释
- [ ] 错误处理完整
- [ ] 类型定义准确

### 2. 安全检查
- [ ] 输入验证完整
- [ ] 权限控制正确
- [ ] 敏感信息保护

### 3. 性能检查
- [ ] 数据库查询优化
- [ ] 缓存使用合理
- [ ] 资源释放及时

## 常用工具和库

### 1. 开发工具
- **nestjs-base**: 基础工具库
- **nest-modules**: 模块库
- **class-validator**: 数据验证
- **class-transformer**: 数据转换

### 2. 第三方集成
- **@nestjs/swagger**: API 文档
- **@nestjs/event-emitter**: 事件系统
- **nestjs-pino**: 日志系统

### 3. 工具函数
- **BaseUtil**: 基础工具类
- **JwtUtil**: JWT 工具类
- **SnowflakeId**: 雪花算法 ID 生成

## 最佳实践

### 1. 模块设计
- 单一职责原则
- 高内聚低耦合
- 合理的模块划分

### 2. 错误处理
- 统一异常处理机制
- 友好的错误提示
- 完整的错误日志

### 3. 代码复用
- 提取公共组件
- 使用基类和继承
- 工具函数封装

### 4. 文档维护
- API 文档自动生成
- 代码注释完整
- README 文档更新

---

**注意**: 本规范基于当前项目结构和技术栈制定，在实际开发中应根据具体需求进行调整和完善。
