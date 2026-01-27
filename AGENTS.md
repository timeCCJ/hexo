# Hexo 博客项目 - 开发指南

本文档为AI助手提供在此Hexo博客项目中工作的指导。

## 项目概述

这是一个使用Hexo 7.3.0构建的静态博客网站，采用Fluid主题。项目使用中文作为主要语言，包含博客文章、页面和主题配置。

## 构建和部署命令

### 基础命令
```bash
# 清理生成的文件
npm run clean  # 或 hexo clean

# 生成静态文件
npm run build  # 或 hexo generate

# 启动本地开发服务器
npm run server # 或 hexo server

# 部署到GitHub Pages
npm run deploy # 或 hexo deploy
```

### 开发工作流
1. 创建新文章：`hexo new "文章标题"`
2. 创建新页面：`hexo new page 页面名称`
3. 本地预览：`hexo server`
4. 生成静态文件：`hexo generate`
5. 部署：`hexo deploy`

## 项目结构

```
├── _config.yml          # Hexo主配置文件
├── _config.fluid.yml    # Fluid主题配置文件
├── package.json         # 项目依赖和脚本
├── source/              # 源文件目录
│   ├── _posts/          # 博客文章
│   ├── about/           # 关于页面
│   └── ...              # 其他页面
├── themes/              # 主题目录
│   └── fluid/           # Fluid主题
├── scaffolds/           # 模板文件
└── public/              # 生成的静态文件
```

## 代码风格指南

### Markdown文件格式

#### Front-matter格式
所有Markdown文件必须包含YAML front-matter：

```yaml
---
title: 文章标题
date: YYYY-MM-DD HH:mm:ss
tags: [标签1, 标签2]
categories: 分类
---
```

**要求：**
- 使用三个连字符(`---`)包裹
- 日期格式：`YYYY-MM-DD HH:mm:ss`
- 标签可以是字符串或数组
- 分类使用字符串

#### 内容格式
- 使用中文标点符号
- 标题使用`#`标记，最多支持六级标题
- 代码块使用三个反引号包裹，并指定语言
- 链接格式：`[链接文本](URL)`
- 图片格式：`![图片描述](图片URL)`

### 配置文件格式

#### YAML配置文件
- 使用2个空格缩进
- 键值对使用冒号加空格分隔
- 数组使用连字符表示
- 注释使用`#`开头

#### JavaScript/TypeScript（如主题自定义）
- 使用ES6+语法
- 变量和函数使用camelCase命名
- 类名使用PascalCase命名
- 常量使用UPPER_SNAKE_CASE命名

### 命名约定

#### 文件命名
- 文章文件：使用英文或拼音，小写字母，连字符分隔
- 图片文件：描述性名称，小写字母，连字符分隔
- 配置文件：`_config.xxx.yml`格式

#### 目录命名
- 使用小写字母
- 使用连字符分隔单词
- 保持简洁和描述性

## 错误处理

### 常见问题解决

1. **部署失败**
   - 检查Git配置：`git config --list`
   - 验证部署配置：`_config.yml`中的deploy部分
   - 检查网络连接

2. **主题不生效**
   - 确认主题名称正确：`theme: fluid`
   - 检查`_config.fluid.yml`是否存在
   - 运行`hexo clean`后重新生成

3. **本地服务器无法启动**
   - 检查端口占用：`lsof -i :4000`
   - 确认Node.js版本兼容性
   - 检查依赖安装：`npm install`

### 调试命令
```bash
# 显示详细日志
hexo generate --debug

# 检查配置
hexo config

# 验证配置
hexo --version
```

## 最佳实践

### 文章管理
1. 每篇文章一个独立的Markdown文件
2. 使用有意义的文件名
3. 包含适当的标签和分类
4. 定期备份源文件

### 主题定制
1. 通过`_config.fluid.yml`覆盖主题配置
2. 避免直接修改主题文件
3. 使用自定义CSS进行样式调整
4. 保持主题更新

### 性能优化
1. 压缩图片资源
2. 使用CDN加速静态资源
3. 启用浏览器缓存
4. 优化SEO设置

## 测试和质量保证

### 本地测试
```bash
# 生成并启动本地服务器
hexo clean && hexo generate && hexo server

# 检查生成的文件
ls -la public/

# 验证HTML结构
# 使用浏览器开发者工具检查
```

### 部署前检查清单
1. [ ] 所有文章正确渲染
2. [ ] 链接没有404错误
3. [ ] 图片正常显示
4. [ ] 移动端响应式正常
5. [ ] SEO元标签正确设置

## 版本控制

### Git工作流
- 主分支：`main`
- 文章修改直接提交到主分支
- 主题更新创建独立分支
- 提交信息使用中文描述

### 提交规范
```
feat: 添加新功能
fix: 修复问题
docs: 文档更新
style: 代码格式调整
refactor: 代码重构
test: 测试相关
chore: 构建过程或辅助工具变动
```

## 扩展和插件

### 已安装插件
- hexo-deployer-git: Git部署
- hexo-generator-archive: 归档生成
- hexo-generator-category: 分类生成
- hexo-generator-index: 首页生成
- hexo-generator-tag: 标签生成
- hexo-renderer-ejs: EJS模板渲染
- hexo-renderer-marked: Markdown渲染
- hexo-renderer-stylus: Stylus CSS预处理器

### 添加新插件
```bash
npm install hexo-plugin-name --save
# 然后在_config.yml中配置
```

## 注意事项

1. **安全性**
   - 不要提交敏感信息到版本控制
   - 定期更新依赖包
   - 使用HTTPS链接

2. **兼容性**
   - 确保主题与Hexo版本兼容
   - 测试不同浏览器兼容性
   - 考虑移动设备适配

3. **维护**
   - 定期清理`public/`和`.deploy_git/`目录
   - 备份`source/`目录
   - 记录配置变更

## 快速参考

### 常用命令速查
```bash
# 新建文章
hexo new "文章标题"

# 新建页面
hexo new page about

# 草稿管理
hexo new draft "草稿标题"
hexo publish draft "草稿标题"

# 清理缓存
hexo clean

# 一键部署
hexo deploy -g
```

### 配置文件路径
- Hexo配置: `_config.yml`
- Fluid主题配置: `_config.fluid.yml`
- 包管理: `package.json`
- Git忽略: `.gitignore`

---

*最后更新: 2025年1月27日*  
*适用于: Hexo 7.3.0 + Fluid主题*