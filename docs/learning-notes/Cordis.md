# Cordis

Cordis是DeepSeek Harness底层的插件框架。Harness的每一项能力，包括工具，LLM适配器，文件访问甚至agent loop都是插件。

## 教程

Cordis的教程在 [这里](https://deepseek-harness.github.io/deepseek-harness/develop/cordis-tutorial/).

## 准备工作

clone deepseek-harness 然后 npnm install。

创建`tmp/cordis-tutorial`目录，`tmp/`目录已经被gitignore。

每一章学习都从这个目录运行这个命令

```sh
node --import tsx ../../vendor/cordis/bin.js
```

这是一个单文件启动器，会创建跟Contex，挂载Loader插件，并让他们从当前目录加载`./cordis.yml`。其余所有内容，包括哪些插件以及如何配置他们，都在稍后编写的YMAL文件。`--import tsx`让Node无需构建步骤，既可以运行配置所指向的TS文件。

运行这个命令，并不会影响已经启动的DSH，因为这两个是完全独立的OS进程，各有一个根Contex，他们之间不共享注册表，事件总线或者effect作用域。

## 第一个插件

Cordis插件通过命名导出提供`apply`函数，Cordis加载模块时，会用一个Contex调用`apply`，这个Contex就是ctx对象，插件通过它注册自己贡献所有的内容。

创建`tmp/cordis-tutorial/hello.ts`

```typescript
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello'

export function apply(ctx: Context) {
  console.log('hello from my first plugin')
}
```

创建`cordis.yml`

```yaml
- name: './hello.ts'
```

这个文件是一组Cordis配置项的列表，`name`是模块指定符，可以是相对路径或者npm包名，Loader会挂载每个配置项，各项会并发启动，因此他们在列表中的先后位置不保证加载的先后顺序。

运行

```sh
node --import tsx ../../vendor/cordis/bin.js
```

当运行没有任何内容继续运行时，进程自动退出。

具体运行步骤：

1. 启动器创建根Context，并挂载Loader插件。
2. Loader插件读取`cordis.yml`，解析`hello.ts`，然后将其作为子插件挂载。
3. Cordis调用`apply(ctx)`。

这个插件很简单，没有框架启动代码，插件要描述自己的贡献，`cordis.yml`将其组合应用，比如dsh base就是一个更长的yml。

插件还可以是Object或者Class

```typescript
import { Service, type Context } from '@deepseek-ai/cordis'

// 1. Function plugin (what you just wrote).
export function apply(ctx: Context) {}

// 2. Object plugin: an object with an `apply` method.
export const objectPlugin = {
  name: 'object-plugin',
  apply(ctx: Context) {},
}

// 3. Class plugin: a Service subclass (covered in chapter 3).
export class MyService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'myTutorialService')
  }
}
```

如果插件中有错误，插件加载失败会明确报错，而不是跳过这一个配置项。

如果某一个配置项没办法被解析，Cordis会通过logger服务报错，而不是使进程崩溃。在启动阶段，这条报告可能在 console 导出器开始观察之前丢失。如果新增配置项似乎没有任何效果，请先检查拼写。