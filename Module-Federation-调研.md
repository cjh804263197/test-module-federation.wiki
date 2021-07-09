### Typescript

Webpack 官方并没有提供 Module Federation 对 Typescript 的支持，但是可以从这个 issue [How typesafe can a remote be with Typescript?](https://github.com/module-federation/module-federation-examples/issues/20#) 的讨论中，找出一些人针对 Typescript 的一些开源解决方案。从评论中可以看出，大家都在围绕两种项目管理方式即 Mono-repo & Multi-repo ，下面我们先熟悉下这两种项目管理方式分别是什么，然后再深入去介绍该项目管理方式下有哪些解决方案

#### Multi-repo

> （又称为 polyrepo），使用多个 Git 仓库分别管理项目的每一个 模块/包/功能/应用，我们的项目就是采用这种风格

目前调研到的有两种针对Multi-repo项目的typescript解决方案，分别是 [emp-tune-dts-plugin](https://github.com/efoxTeam/emp/tree/main/packages/emp-tune-dts-plugin) +  [emp-sync-base](https://marketplace.visualstudio.com/items?itemName=Benny.emp-sync-base) 和 [dts-loader](https://github.com/ruanyl/dts-loader) + [WebpackRemoteTypesPlugin](https://github.com/ruanyl/webpack-remote-types-plugin)，他们两个的大致思想都是提供一种方式(plugin/loader)为子应用（即为其他应用 **exposes components** 的应用）生成类型定义文件，提供一种方式为主应用（即引用其他应用 **exposes components** 的应用）同步子应用的类型定义文件

##### emp-tune-dts-plugin + emp-sync-base

  > 该解决方案由[YY语音团队](https://github.com/efoxTeam)提供
  >
  > emp-tune-dts-plugin 为项目生成类型文件提供的 Webpack 插件
  >
  > emp-sync-base 为项目引入类型定义文件提供的 VSCode 插件

  ###### ✨ 特性

  - 生成一个含有项目所有类型的 d.ts 文件
  - 类型中带有当前项目名，并非相对路径
  - 形成类型闭环，生成到引用已完善
  - 支持自定义修改

  ###### 📦 配置

  该插件配置过程在其项目的[README](https://github.com/efoxTeam/emp/blob/main/packages/emp-tune-dts-plugin/README-zh_CN.md#-%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)中介绍的很清楚，配置过程我就不再做过多赘述了。但是在配置过程中有一些需要注意的点

  * 配置参数的说明

    ```javascript
    const createName = 'index.d.ts'
    const createPath = './dist'
    ...
    plugins: [
        new TuneDtsPlugin({
          output: path.join(createPath, createName), // d.ts 文件输出目录
          path: createPath, // d.ts 文件夹路径
          name: createName, // d.ts 文件名
          isDefault:true, // 默认将相对路径替换为绝对路径
          operation: fileData => { // 自定义操作 d.ts 文件函数（isDefault 为 true 时，operation 会继承 默认 Replace 后的内容）。入参为 d.ts 文件内容，操作完成后必须返回 d.ts 数据
            console.log(fileData);
            return fileData;
          }
        })
    ]
    ```
    官方的配置实例如上面的代码所示，一开始我不太明白 output、path、name 这三个参数的作用是什么，看了文档解释（代码中的注释）之后也还是一头雾水；经过我多次改变参数试验之后，得出下面的解释：
    
    * **output** 即类型定义文件的输出路径，如上面的配置，将类型定义文件输出到 `./dist/index.d.ts`中
    * **path**和**name**即类型定义文件所在文件夹的路径和类型定义文件的名称，这两个参数的作用是为了指定 operation cb读取文件的路径，其实我觉的有点多余，直接读取 output 中的路径不就好了
    
  * 引用类型定义文件

    远程引用类型定义文件我尝试了 VSCode 插件 [emp-sync-base](https://marketplace.visualstudio.com/items?itemName=Benny.emp-sync-base) 来定时/主动的同步，`settings.json`配置文件如下：

    ```json
    {
        "empSyncBase.autoUpdate": true, // 开启自动同步
        "empSyncBase.fileURL": [
            {
                "url": "http://localhost:3002/index.d.ts", // 同步类型定义文件的远程url
                "name": "app1/src/types/index.d.ts" // 同步到本地的文件路径，一定要包含文件名，否则同步不成功
            }
        ]
    }
    ```

  ###### 🗒 总结

  * 优势：
      * 配置简单
  * 劣势：
      * 整个流程走下来不是特别自动化，实现方式不是很优雅
      * 不能指定生成文件的类型文件，而是把项目中的所有文件的类型定义全部放入类型文件中（虽然可以通过 operation cb 来 replace 生成文件的内容，但是太麻烦了）
      * 远程同步类型文件的方式对于有多环境的项目来说不是很方便，难以做多环境的区分
      * ~~【bug】开发环境下[emp-tune-dts-plugin](https://github.com/efoxTeam/emp/tree/main/packages/emp-tune-dts-plugin)会一直导致应用Hot update~~(文章后面有讲解决方法，[点击这里](https://github.com/cjh804263197/test-module-federation/wiki/Module-Federation-%E8%B0%83%E7%A0%94/_edit#-%E9%97%AE%E9%A2%98))
##### dts-loader + webpack-remote-types-plugin

  > Github 上的一套开源解决方案
  >
  > dts-loader 为项目生成类型文件提供的 Webpack loader
  >
  > webpack-remote-types-plugin 为项目引入类型定义文件提供的 Webpack 插件

该解决方案的工作流程如下图所示
![dts-loader](https://cdn.jsdelivr.net/gh/cjh804263197/AssetsLibrary@master/img/dts-loader.png)

  ###### 📦 配置

详细配置流程可以参考[README](https://github.com/ruanyl/dts-loader#dts-loader)，我这里只做简化描述

1. **在 SubApp 项目中安装 dts-loader**

   ```shell
   yarn add -D dts-loader
   ```
   
2. **在 SubApp 项目的webpack配置中增加 dts-loader**

   ```javascript
   {
     ...
     module: {
       rules: [
         {
           test: /\.tsx?$/,
           exclude: /node_modules/,
           use: [
             {
               loader: 'ts-loader',
             },
   +++       {
   +++         loader: 'dts-loader',
   +++         options: {
   +++           name: 'app2', // 与 ModuleFederationPlugin 配置中的 name 保持一致
   +++           exposes: { // 与 ModuleFederationPlugin 配置中的 exposes 保持一致
   +++             "./Button": "./src/Button",
   +++           }
   +++           typesOutputDir: 'dist' // 类型定义文件的输出路径，选填，默认是 '.wp_federation'
   +++         },
   +++       },
           ],
         },
       ],
     },
     plugins: [
         new ModuleFederationPlugin({
           name: "app2",
           library: { type: "var", name: "app2" },
           filename: "remoteEntry.js",
           exposes: {
             "./Button": "./src/Button",
           },
           shared: { react: { singleton: true }, "react-dom": { singleton: true } },
         }),
     ]
   }
   ```

   **注：这一步需要注意的是 `ts-loader` 千万不要去掉，并且要放在 `dts-loader`前面**

   通过这一步我们得到了下面的类型输出文件

   ```
   |- dist
   |-- app2
   |--- dts
   |---- **.d.ts
   |---- Button.d.ts
   |--- Button.d.ts
   ```

3. **把上面的输出的类型定义文件打包和压缩**

   *PS：其实这一步可以省略，可以直接将其拷贝到 MainApp 中的 types 目录下或 node_modules/@types目录下，即可在 MainApp 项目中使用，虽然这样很简单，但这会增加很多人工运维成本，对于一个有追求的攻城狮是不可接受的*

   由于 `dts-loader`中不带有打包和压缩功能，其作者给我提供了一个打包压缩命令

   ```shell
   tar czvf ./dist/app-dts.tgz -C ./dist/ app2
   ```

   可以将该命令配置在项目的打包脚本中实现自动化，但是配置在打包脚本中若要修改源文件路径，生成压缩包的文件路径就要去修改另一个文件，这样的操作会使整个流程变得比较繁琐，不太优雅。因此我决定将 `tar` 命令封装为一个**webpack plugin**即 [tar-webpack-plugin](https://github.com/cjh804263197/tar-webpack-plugin) 其执行的时机是 `afterEmit` 即 `dts-loader` 输出类型文件后执行，webpack配置如下：

   ```javascript
   
   {
     ...
     plugins: [
       	...
         new TarWebpackPlugin({
           action: 'c', // 执行的动作，'c'、'create' 代表打包和压缩；'x'、'extract' 代表解压缩
           gzip: true, // 使用gzip压缩
           cwd: path.resolve(process.cwd(), 'dist'), // 创建和提取操作的工作目录
           file: path.resolve(process.cwd(), 'dist', 'app2-ts.tgz'), // 正在读取或写入的存档文件
           fileList: ['app2'] // 被压缩的文件/文件夹列表
         })
     ]
   }
   ```

4. **在MainApp下载引入**

   在主应用中下载引入主要使用 [webpack-remote-types-plugin](https://github.com/ruanyl/webpack-remote-types-plugin) 来实现，其执行的时机是 `beforeCompile`即在 `ts-loader`执行之前去下载并解压缩类型定义的压缩文件，并放到你预期的位置，使 `ts-loader` 可以顺利通过校验，配置如下：

   ```javascript
   {
       ...
       plugins: [
         new ModuleFederationPlugin({
           name: "app1",
           remotes: {
             app2: 'app2@//localhost:3002',
           },
           shared: { react: { singleton: true }, "react-dom": { singleton: true } },
         }),
   +++   new WebpackRemoteTypesPlugin({
   +++     remotes: {
   +++       app2: 'app2@http://localhost:3002', // remote的下载地址
   +++     },
   +++     outputDir: 'src/types', // 输出类型定义文件的目录
   +++     remoteFileName: '[name]-ts.tgz' // 远程类型定义压缩文件的名称，[name]表示获取 remotes 中的 key
   +++   }),
       ],
   }
   ```

   **注意：remotes中的url配置相比较 `ModuleFederationPlugin` 中remotes的url配置要多一个http协议**
   
5. **MainApp 中的改动**

   引用示例

   ```typescript
   import React from "react";
   // import { Button as RemoteButton, ButtonProps } from "app2/Button";
   
   const RemoteButton = React.lazy(() => import("app2/Button"));
   
   const App = () => (
     <div>
       <h1>Basic Host-Remote</h1>
       <h2>App 1</h2>
       <React.Suspense fallback="Loading Button">
         <RemoteButton />
       </React.Suspense>
     </div>
   );
   
   export default App;
   ```

   此时你会发现 `import("app2/Button")`还会有 typescript 的错误提示，即找不到 `app2/Button`的类型定义，此时需要去配置下 tsconfig.json 中的 paths，这样才能让 typescript 意识到我要处理  `app2/Button` 应该去 `./src/types/app2/Button.d.ts`中寻找类型，配置如下：

   ```json
   {
     ...
     "paths": {
       "app2/*": ["./src/types/app2/*"]
     }
   }
   ```
   
   至此，大功告成！

  ###### 🐞 问题

1. **生成的类型定义文件被主项目引用，使用React.lazy无法类型检查通过**
   
    ```markdown
    原因是类型定义文件中没有 `export default` ，针对该问题，提了个 [PR](https://github.com/ruanyl/dts-loader/pull/2) 
    ```
    
  2. **typesOutputDir 如果不存在，则在 `yarn start` 中一直会循环编译**
    
     ```markdown
     原因是项目的tsconfig.json中没有配置 `"include": ["src"]` ，导致 typescript 认为整个项目下的所有文件的改动都被 watch，
     由于 `dts-loader` 生成了类型定义文件，触发了watch，然后又 Compiling，进入了一个死循环
     ```

###### 🗒 总结

  * 优势：
      * 全流程已实现自动化（中间的大坑已帮大家填平）
      * 可以做多环境的区分
      * 可以按需生成类型定义文件
  * 劣势：
    * star数较少，担心作者不维护

##### 结论

上面对比了  `emp-tune-dts-plugin +  emp-sync-base` 和 `dts-loader + WebpackRemoteTypesPlugin` 两种方案，可以看出第二种方案几乎把第一个方案的劣势都给解决了，虽然 star数较少，担心作者不维护，其实我们遇到问题时可以自己 fork 过来，改完之后可以给作者提PR，因此我推荐使用第二个方案。

#### Mono-repo

> 使用一个 Git 仓库管理项目相关的多个 模块/包/功能/应用，常见如Lerna、Nx、Rush Stack、Yarn Workspaces

* example [federated-modules-typescript](https://github.com/rangle/federated-modules-typescript) 采用配置 `ts-config.json` 中的 [路径映射](https://www.typescriptlang.org/docs/handbook/module-resolution.html#path-mapping)方式。[参考](https://github.com/module-federation/module-federation-examples/issues/20#issuecomment-644930018)

#### Todo

- [ ] tar-webpack-plugin 增加是否移除掉被 `压缩/解压` 的源文件的参数控制

- [ ] tar-webpack-plugin 补充 Readme.md


