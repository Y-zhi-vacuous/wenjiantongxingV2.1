# AGENTS.md - 项目开发指南

## 项目概述
这是一个名为"wenjiantongxing"的新项目，目前处于初始化阶段。项目位于 `D:/art_test/wenjiantongxing`。

## 构建与开发命令

### 初始化项目
由于这是一个新项目，需要首先建立基础架构：

1. **选择技术栈** - 根据项目需求选择合适的技术栈（如Node.js、Python、Java等）
2. **初始化包管理器** - 运行对应的初始化命令：
   - Node.js: `npm init -y` 或 `yarn init -y`
   - Python: `pip install -r requirements.txt`（如果存在）或创建虚拟环境
   - Java: 创建Maven/Gradle配置文件

### 开发服务器
项目目前没有开发服务器配置。根据选择的技术栈添加：

- **前端项目**（React/Vue等）: 配置 `npm run dev` 或 `yarn dev`
- **后端项目**（Node.js/Express等）: 配置 `npm run start:dev` 或 `nodemon`
- **Python项目**: 配置 `python app.py` 或相关启动脚本

### 构建命令
项目目前没有构建配置。根据选择的技术栈添加：

- **Node.js**: `npm run build` 或 `yarn build`
- **Python**: `python setup.py build` 或相关构建命令
- **Java**: `mvn package` 或 `gradle build`

## 测试配置

### 测试框架
项目目前没有测试配置。建议根据技术栈选择：

1. **JavaScript/TypeScript项目**:
   - 测试框架: Jest, Mocha, Vitest
   - 运行所有测试: `npm test` 或 `yarn test`
   - 运行单个测试: `npm test -- path/to/test-file.test.js`

2. **Python项目**:
   - 测试框架: pytest, unittest
   - 运行所有测试: `pytest` 或 `python -m pytest`
   - 运行单个测试: `pytest path/to/test_file.py::test_function_name`

3. **Java项目**:
   - 测试框架: JUnit, TestNG
   - 运行所有测试: `mvn test` 或 `gradle test`
   - 运行单个测试: `mvn test -Dtest=TestClassName` 或使用IDE集成

### 测试目录结构
建议创建以下测试目录结构：
```
tests/
├── unit/           # 单元测试
├── integration/    # 集成测试
├── e2e/           # 端到端测试
└── fixtures/      # 测试夹具
```

## 代码质量与风格指南

### 代码格式化
项目目前没有代码风格配置。建议添加：

1. **JavaScript/TypeScript**:
   - ESLint配置文件: `.eslintrc.js`
   - Prettier配置文件: `.prettierrc`
   - 格式化命令: `npm run lint:fix` 或 `yarn lint:fix`

2. **Python**:
   - Black配置文件: `pyproject.toml` 或 `.black`
   - Flake8配置文件: `.flake8`
   - isort配置文件: `.isort.cfg`
   - 格式化命令: `black .` 和 `isort .`

3. **Java**:
   - Checkstyle配置文件: `checkstyle.xml`
   - Spotless配置（如果使用Gradle）
   - 格式化命令: IDE集成或 `mvn fmt:format`

### 静态类型检查
- **TypeScript**: `tsc --noEmit` 或 `npm run type-check`
- **Python**: `mypy .` 或 `pyright`
- **Java**: 编译时类型检查

### 命名约定
项目需要建立一致的命名约定：

1. **文件命名**:
   - 使用kebab-case（短横线分隔）: `my-component.jsx`
   - 或使用PascalCase: `MyComponent.jsx`
   - 测试文件: `component.test.js` 或 `component.spec.js`

2. **变量和函数命名**:
   - 变量: camelCase (`myVariable`)
   - 常量: UPPER_SNAKE_CASE (`MAX_SIZE`)
   - 函数: camelCase (`calculateTotal`)
   - 类: PascalCase (`UserService`)

3. **目录命名**:
   - 使用kebab-case: `src/components/`
   - 或使用小写: `src/utils/`

### 导入规范
- **相对导入**: 优先使用相对导入 (`./components/Button`)
- **绝对导入**: 配置路径别名避免深层相对路径
- **导入顺序**: 第三方库 → 内部模块 → 相对导入
- **命名导入**: 优先使用命名导入而不是默认导入

### 错误处理
1. **异常处理**:
   - 使用try-catch处理预期异常
   - 不要捕获无法处理的异常
   - 记录详细的错误信息

2. **返回值**:
   - 使用Result模式（成功/失败）
   - 或使用Option/Maybe模式处理可选值
   - 避免返回null，使用undefined或空对象

3. **错误信息**:
   - 提供有意义的错误消息
   - 包含上下文信息
   - 避免暴露敏感信息

### 代码组织
1. **模块化**:
   - 单一职责原则
   - 每个文件一个主要导出
   - 合理的文件大小（< 300行）

2. **目录结构**:
   - 按功能组织，而不是按类型
   - 清晰的层次结构
   - 避免过深的嵌套

## 开发工具配置

### Git工作流
1. **分支策略**:
   - `main`: 生产就绪代码
   - `develop`: 开发分支
   - 功能分支: `feature/feature-name`
   - 修复分支: `fix/bug-description`

2. **提交规范**:
   - 使用约定式提交: `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `test:`, `chore:`
   - 提交消息格式: `<type>(<scope>): <description>`

### IDE配置
1. **编辑器配置**:
   - `.editorconfig`: 跨编辑器统一配置
   - IDE特定配置（如 `.vscode/settings.json`）

2. **推荐的扩展**:
   - 代码格式化工具
   - 语法高亮
   - 调试工具
   - Git集成

### 现有配置
项目目前包含以下配置：
- `.arts/settings.json`: CodeArts编辑器配置
- `.codeartsdoer/`: 智能体相关目录（空）
  - `agents/`: 智能体配置目录
  - `skills/`: 技能配置目录

## 智能体开发指南

### 代码生成规范
1. **遵循现有模式**:
   - 检查类似文件以了解代码风格
   - 复用现有工具和库
   - 保持一致性

2. **代码验证**:
   - 运行lint命令: `npm run lint` 或等效命令
   - 运行类型检查: `npm run type-check` 或等效命令
   - 运行测试: `npm test` 或等效命令

3. **代码审查要点**:
   - 功能正确性
   - 代码可读性
   - 性能考虑
   - 安全考虑
   - 测试覆盖率

### 文件操作
1. **创建新文件**:
   - 遵循项目命名约定
   - 包含适当的文件头注释
   - 添加必要的导入

2. **修改现有文件**:
   - 保持现有代码风格
   - 更新相关测试
   - 更新文档（如有）

### 测试驱动开发
1. **红-绿-重构循环**:
   - 先写失败的测试
   - 实现功能使测试通过
   - 重构改进代码

2. **测试质量**:
   - 有意义的测试名称
   - 清晰的测试结构
   - 适当的测试数据
   - 边缘情况覆盖

## 项目特定说明

### 当前状态
这是一个新初始化的项目，需要建立：
1. 技术栈选择
2. 项目结构
3. 构建配置
4. 测试配置
5. 代码风格配置

### 下一步行动
1. 确定项目类型和技术栈
2. 初始化包管理器
3. 设置构建和测试脚本
4. 配置代码质量和格式化工具
5. 创建基本项目结构

### 注意事项
- 这是一个空项目，所有配置都需要从零开始
- 优先考虑可维护性和一致性
- 遵循行业最佳实践
- 文档化所有重要的配置决策