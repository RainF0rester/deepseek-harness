# Deepseek Harness

Deepseek Harness一切皆插件，通过Cordis实现。Cordis底层使用vendor方式引入插件。

## 文档

所有Deepseek Harness文档都在 [这里](https://deepseek-harness.github.io/deepseek-harness/reference/)，这个网站比较方便学习。

## 运行

### 通过源码启动

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

pnpm是npm, Yarn同类的JS/TS包管理器，负责安装项目依赖，也可以运行package.json里定义的命令。

启动之后需要配置Api Key.
