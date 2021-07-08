### Typescript

[How typesafe can a remote be with Typescript?](https://github.com/module-federation/module-federation-examples/issues/20#)

#### Mono-repo & Multi-repo(Poly-repo)

##### Multi-repo

> （又称为 polyrepo），使用多个 Git 仓库分别管理项目的每一个 模块/包/功能/应用，我们的项目就是采用这种风格

* [emp-tune-dts-plugin](https://github.com/efoxTeam/emp/tree/main/packages/emp-tune-dts-plugin)

  > [YY语音团队](https://github.com/efoxTeam)为 Module Federation 项目生成类型文件提供的webpack插件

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

  * 优势：配置简单
  * 劣势：
      * 整个流程走下来不是特别自动化，实现方式不是很优雅
      * 不能指定生成文件的类型文件，而是把项目中的所有文件的类型定义全部放入类型文件中（虽然可以通过 operation cb 来 replace 生成文件的内容，但是太麻烦了）
      * 远程同步类型文件的方式对于有多环境的项目来说不是很方便，难以做多环境的区分
      * ~~【bug】开发环境下[emp-tune-dts-plugin](https://github.com/efoxTeam/emp/tree/main/packages/emp-tune-dts-plugin)会一直导致应用Hot update~~(文章后面有讲解决方法，[点击这里](https://github.com/cjh804263197/test-module-federation/wiki/Module-Federation-%E8%B0%83%E7%A0%94/_edit#-%E9%97%AE%E9%A2%98))
  
* [dts-loader](https://github.com/ruanyl/dts-loader) + [WebpackRemoteTypesPlugin](https://github.com/ruanyl/webpack-remote-types-plugin)

  > 为 Module Federation 项目生成类型文件的开源解决方案

  ![dts-loader](https://cdn.jsdelivr.net/gh/cjh804263197/AssetsLibrary@master/img/dts-loader.png)

  ###### 📦 配置

  ###### 🐞 问题

    1. **生成的类型定义文件被主项目引用，使用React.lazy无法类型检查通过**
  
    ```markdown
    原因是类型定义文件中没有 `export default` ，针对该问题，提了个 [PR](https://github.com/ruanyl/dts-loader/pull/2) 
    ```
  
  2. **typesOutputDir 如果不存在，则在 `yarn start` 中一直会循环编译**

    ```markdown
    原因是项目的tsconfig.json中没有配置 `"include": ["src"]` ，导致typescript认为整个项目下的所有文件的改动都被watch，
    由于 dts-loader 生成了类型定义文件，触发了watch，然后又 Compiling，进入了一个死循环
    ```
##### Mono-repo

> 使用一个 Git 仓库管理项目相关的多个 模块/包/功能/应用，常见如Lerna、Nx、Rush Stack、Yarn Workspaces

* example [federated-modules-typescript](https://github.com/rangle/federated-modules-typescript) 采用配置 ts-config.json中的 [路径映射](https://www.typescriptlang.org/docs/handbook/module-resolution.html#path-mapping)方式。[参考](https://github.com/module-federation/module-federation-examples/issues/20#issuecomment-644930018)

#### Todo

[] tar-webpack-plugin 增加是否移除掉被 `压缩/解压` 的源文件的参数控制

[] tar-webpack-plugin 补充 Readme.md


