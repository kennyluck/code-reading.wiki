以下记录一些 AngularJS（1.4.0）源码的学习方法与笔记。

## Q & A

发现到 AngularJS 的源码，特别是 `compile.js` 的部分，很适合用自问自答的方式学习。另外，有可能回答不出来的问题会是可以打 patch 的机会。以下是我学习中问得一些问题（继续累积中）：

### Q：`{{expression}}` 是怎么编译的？
### Q：`$compile` 如何遍历整颗 DOM 树？
### Q：`routeProvider.when('xxx', {controler:})` 中的 controller 是怎么被使用的？
### Q：TodoMVC `todoCtrl.js` 里是不是没必要监视 `$routeChangeSuccess` 是不是没意义？
### Q：被 `<ng-view>` 引用的模版是什么时候编译的？
### Q：`<ng-view>` 在 `applyDirectivesToNode`@`compile.js` 被 `replaceWith` 成 `<!-- ngView: undefined -->` 之后是怎么被换回去的？
### Q：为什么 `nodeLinkFn` 跟 `compositeLinkFn` 都有 `scope.$new()`？
### Q：什么情况下一个 `Scope` 的原型跟 `.$$parent` 会不一样？这个区别有什么意义？

## HTML 编译、链接相关

在 AngularJS 中，编译、处理声明式语法（指令：`ng-*` 标签、`ng-*` 属性）的架构的源码是 `compile.js`，也是 AngularJS 1.x 项目中最大的单一文件（2728 行，第二名是 `parse.js` 的 1907 行），大体上如果能对这部分代码有比较强烈的印象，对各个指令的实现就可以有比较深刻的认识，进而对 AngularJS 源码有比较透彻的理解。以源码生成的[官方文档](http://docs.ngnice.com/guide/compiler)有比较入门的介绍，这里补充一些更能帮助源码阅读的信息。

在 AngularJS 术语中大体上所谓 “编译” 与 “链接” 的意思是：

* 编译：`jqLite` → `function publicLinkFn(scope, cloneConnectFn, options)`，即透过遍历一个 DOM 数组（单一个元素或是一个元素的所有子节点）跟所有元素子孙节点上的指令，进行指令的前期处理，得到一个后期处理的 “链接函数”。
* 链接：`(Scope, 可选的 function cloneConnectFn(node, scope))` → `jqLite`，指令后期处理，这做的事包括：
 1. 若参数给了 `cloneConnectFn`，复制一分原来编译的 DOM 树，这用在处理 `ngRepeat`、`ngView` 上。
 2. 在必要的地方创建子作用域，即有 `scope: {}` 指令的节点。
 3. 将元素与作用域作绑定：每个指令透过调用 `scope.$watch` 与 `$element.on` 完成。
 4. 返回 1. 复制的结果或是 “编译” 的输入。

注意到在这里的 “编译”、“链接” 与传统编译原理中这两个词的意义不太一样，特别是 “链接”。这里的 “链接” 并不像一般编译的 “把不同编译单元结合在一起”（实际上 `publicLinkFn` 已经是整颗树编译出来的东西）而是 **“把 DOM 树跟根作用域链接起来，并创建必要的子作用域或是子节点”**。另外，官方文档讲的有点不清楚，“链接” 并没有产生新对象（所谓的 “视图”），而是对 DOM 树与传入的作用域进行有副作用的操作。所以另外一种简单的理解是：这个区分只是把处理指令的逻辑分成没有副作用的前期处理（“编译”）跟有副作用的后期处理（“链接”），以达到可以最大缓存没有副作用的前期处理。

编译函数与链接函数的递归调用顺序类似，可以整理成一下表格：

| 编译函数                | 链接函数         | 链接函数说明                                     |
| -------               | -------         | -------------------------------------    |
| `$compile`              | `publicLinkFn`    | 外部取得到的函数，其他函数都仅供内部调用。      |              
| `compileNodes`          | `compositeLinkFn` | 集结某一个节点所有子节点链接函数（`nodeLinkFn`）跟孙节点以下链接函数（`compositeLinkFn`）。|
| `applyDirectivesToNode` | `nodeLinkFn`      | 集结一个节点上所有（编译时间）有的指令对应的链接函数。|

其中，左边的编译函数会返回右边的链接函数。请注意在源码中 `function compositeLinkFn` 会被存到 `childLinkFn` 变量或形参，不过他们是同一个东西，以下都称作 `compositeLinkFn`。

编译函数的递归顺序是 `compileNodes` → `compileNodes` → `compileNodes`，而编译函数的递归顺序是 `compositeLinkFn` → `nodeLinkFn` → `compositeLinkFn`。由于 `compileNodes` → `applyDirectivesToNode` 的调用在 `compileNodes` → `compileNodes` 之前，编译过程的节点遍历是[预序遍历（preorder）](https://en.wikipedia.org/wiki/Depth-first_search#Vertex_orderings)。`nodeLinkFn` → `PRELINKING` 在 `nodeLinkFn` → `compositeLinkFn` 之前，所以指令的 `pre:` 函数调用是预序遍历，`nodeLinkFn` → `POSTLINKING` 在 `nodeLinkFn` → `compositeLinkFn` 之后，所以指令的 `post:` 函数调用是后序遍历（注意到如果指令里没有 `pre:`、`post:` 之分则 `applyDirectivesToNode` → `addLinkFns` 会把 `link:` 放到 `postLinkFns` 变成后续遍历）。

### Transclude