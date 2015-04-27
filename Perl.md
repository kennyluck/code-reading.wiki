Perl 源码的根目录下有一个 `MANIFEST` 文件描述，对于要查询哪一个内置模块在哪个文件里定义的很有用。

# Q & A
## Q：`Configure` 里的 `cat` 变量是在哪里定义的？

A：`Configure` 里 `echo "Locating common programs..."` 的后面，透过 `eval` 设置的。

## Q：`use vars qw(...)` 是什么意思，他是怎么解析的？

## Q：`SV` 是怎么存参引（reference）的？`SV` 的布局为何？`SV` 的 `undefined` 有哪些布局？

## Q：Perl 是怎么处理上下文（scalar context vs. list context）的？是在编译时间决定的？有哪些操作有二义性？

## Q：动态作用域是怎么实现的？

## Q：在各文档里 `TERM` 是什么意思？

## Q：在 perlsub 里，“If an argument is an array or hash element which did not exist when the function was called, that element is created only when (and if) it is modified or a reference to it is taken.” 是什么意思？ 
