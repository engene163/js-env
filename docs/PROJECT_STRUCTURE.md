项目结构与文件说明

此文档帮助快速了解仓库中每个主要目录与文件的作用，以及整体运行流程。

一、总体概览
- 目标：提供一个基于 V8 隔离环境的“浏览器样”JS 运行框架，在 Node.js 中模拟 Window、Document、DOM、事件、Storage、Navigator、WebGL、Canvas 等常见 Web 环境能力，并支持按需构建 DOM 和脚本执行。支持通过 DevTools 协议进行调试。
- 关键组件：
  - 自研/修改的 isolated-vm 原生扩展（isolated_rsvm.node），用于创建 V8 Isolate 与上下文，支持 inspector。
  - Browser 目录下按 Web API 颗粒化实现的各类原型与对象（Window、EventTarget、Node、Element、HTMLElement 子类、XMLHttpRequest、Navigator、Storage、WebGL 等）。
  - Tools 目录负责把运行时代码拼装为一段可在 Isolate 中执行的“大脚本”（包含 VM 适配、解析器、Browser 代码、指纹逻辑等）。
  - Sites 目录用于放置站点脚本示例，驱动框架构建 DOM、执行脚本，模拟真实页面行为。

二、顶层文件说明（仓库根目录）
- index.js
  - 入口文件。流程：
    1) 通过 Tools/ToolCode.js 的 GetVMCode(0) 组合出运行时代码（选择 type=0 使用 isolate-vm 适配）。
    2) 读取并拼接 Sites/rs_药监局.js 站点脚本。
    3) 使用 native 扩展 isolated_rsvm.node 暴露的 ivm 创建 Isolate 与 Context（开启 inspector、rsvm、intercept）。
    4) 编译并在隔离上下文中运行组合后的代码。
    5) 搭建一个 WebSocket Server（默认 9229 端口）桥接 V8 Inspector 协议，便于用 DevTools 远程调试。
    6) 控制台打印 DevTools 调试 URL 提示。

- README.md
  - 项目简要说明、用法片段、按需构建 DOM、版本控制（siteInfo.version）、调试缺值/补值方式等。

- package.json / package-lock.json
  - Node 项目依赖定义（ws、vm2、node-gyp、axios 等）。

- .gitignore
  - 忽略 node_modules、isolate-rsvm/build、IDE 配置等。

- 自吐脚本.js
  - 一个原型“自吐”工具：
    - 传入某原型对象与其实例，自动生成符合 rsvm 框架风格的构造器、属性访问器（getter/setter）、内存初始化等样板代码，
      用于加速向框架中补充新的 Web API 原型实现。

三、Tools 目录
- Tools/ToolCode.js
  - GetVMCode(type) 负责以给定运行时类型拼装最终注入隔离环境的“大脚本”。
  - 组合顺序：
    1) 运行时适配（type=0 使用 rsvm-isolate-vm.js；type=1 使用 rsvm-vm2.js）
    2) 解析器 parser.js（用于 DOM 构建流程中的 HTML/脚本解析与调度）
    3) Browser/BrowserCode.js（浏览器对象模型的分模块实现整体拼装）
    4) fingerprint.js（指纹与伪装逻辑）

- Tools/rsvm-isolate-vm.js 与 Tools/rsvm-vm2.js
  - 两套不同执行容器的适配层代码。index.js 当前选择 isolate-vm（type=0）。

- Tools/parser.js
  - 构建/解析 HTML 与脚本，以按需加载方式推进 DOM 构建（配合 rsvm.build(true/false)）。

- Tools/fingerprint.js
  - 浏览器指纹与环境细节的定制逻辑（如 Navigator/Plugins/MimeType 等伪装相关）。

- Tools/isolated_rsvm.node
  - 自定义编译出的原生 Node 扩展，封装/改造自 isolated-vm，提供 ivm 对象给上层使用（创建 Isolate、Context、Inspector 等）。

四、Browser 目录
- Browser/BrowserCode.js
  - 把 Browser 子目录下的所有 API 实现文件按顺序 readFile 并拼接为一段可执行代码。顺序对依赖关系敏感（例如先加载基础工具、列表类，再加载 EventTarget、Window、DOM、HTMLElement 子类等）。

- Browser/CreateEnv.js
  - 在隔离上下文中构造完整的 window 环境：
    - 定义 window 的 memory（document、location、navigator、screen、innerWidth/Height、storage、事件回调等）。
    - 使用 rsvm.RsCreateWindowGetter/Setter 暴露属性访问（既支持直访问又能通过 rsvm.get/set 绕过访问器）。
    - 初始化并挂接众多子系统：Performance、Crypto、IndexedDB、Storage、VisualViewport、TrustedTypes、Scheduler、CacheStorage、CookieStore 等。
    - 构建并分发 load / beforeunload 等事件，驱动异步任务（rsvm.exeTimeout）。

- Browser 下的各子目录（部分）：
  - Window/：Window_isolate.js 或 Window_vm2.js，随运行时类型选择。
  - EventTarget/：事件模型基础与各类事件源（WebSocket、FileReader、ServiceWorker、Performance、Navigator 相关等）。
  - Event/：各种事件类型（UIEvent、MouseEvent、TouchEvent、AnimationEvent、BeforeUnloadEvent 等）。
  - EventTarget/Node/：Node、Element、Document、DocumentType、CharacterData/Text/Comment 等 DOM 基础；以及 HTMLElement 及其子类（HTMLDivElement、HTMLImageElement、HTMLScriptElement、HTMLCanvasElement、HTMLVideoElement、HTMLInputElement 等）。
  - Storage/、Location/、History/、Navigator/、Permissions/ 等：浏览器状态与导航相关 API。
  - Fetch/网络相关：Headers、Request、Response、XMLHttpRequestEventTarget/XMLHttpRequest。
  - WebGL、Canvas：WebGLRenderingContext/WebGL2、各类 WebGL* 资源、CanvasRenderingContext2D。
  - CSS 与样式类：CSSStyleDeclaration、StyleSheetList、StylePropertyMapReadOnly 等。
  - 其他环境能力：MutationObserver、Performance*、Crypto/SubtleCrypto、SharedStorage、LaunchQueue、WakeLock、GPU/WGSL、Media* 与设备相关等。

五、Sites 目录
- Sites/rs_药监局.js
  - 示例站点脚本：
    - 设置 rsvm.siteInfo.version / url / referrer 等，注入初始 cookie。
    - 通过 rsvm.siteInfo.html 赋值整段 HTML，触发框架的 DOM 构建。
    - 使用 rsvm.build(true/false) 控制“按需加载”：遇到 <script> 节点时暂停并获取脚本（rsvm.curScript），可在宿主侧 eval 该脚本再继续构建。
    - 脚本中包含大量站点自带的混淆/校验代码，用于模拟真实页面逻辑与反调试行为。

六、isolate-rsvm 目录
- 自定义的原生扩展源码与打包工程（binding.gyp、src/、vendor/ 等）：
  - 基于 isolated-vm 改造，支持创建 Isolate、Context、Inspector，并提供额外参数（rsvm、intercept）以满足框架对全局代理与拦截的需求。
  - include.js / inspector-example.js / native-example：示例与集成辅助文件。

七、运行与调试流程
- 运行入口：node index.js
- 执行后：
  1) 控制台会输出 DevTools 前端地址，例如：
     devtools://devtools/bundled/inspector.html?experiments=true&v8only=true&ws=127.0.0.1:9229
  2) 在支持该协议的浏览器中打开上述链接，可连接到 Isolate 的调试会话，查看脚本、断点、堆栈等。

八、开发约定与扩展指引
- 新增 Web API：
  - 参考 Browser 目录下已有实现的模式：
    - rsvm.prototype.<Class> = { memory, malloc, new, ... }；
    - 使用 rsvm.RsCreateGetter/Setter 构造访问器；
    - 在 Browser/BrowserCode.js 中按依赖顺序追加 readFile 以纳入拼装；
    - 在 CreateEnv.js 中为 window 或相关全局对象挂载实例与默认值。
- 调试缺值：
  - 将 rsvm.ifProxy / rsvm.glog / rsvm.log 打开，结合 DevTools 与日志，定位并补齐对象/方法缺失；必要时可利用“自吐脚本.js”快速生成样板。

九、常见文件速查（根级）
- index.js：入口与 Inspector WebSocket 桥接。
- Tools/：运行时代码拼装、容器适配、解析器、指纹、原生扩展。
- Browser/：Web API 与 DOM 的各类实现，CreateEnv 建立 window 环境。
- Sites/：示例站点脚本，驱动 DOM 构建与脚本执行。
- isolate-rsvm/：原生扩展源码与构建脚本。
- 自吐脚本.js：根据原型与实例自动“吐出”rsvm 兼容代码的工具。

以上。
