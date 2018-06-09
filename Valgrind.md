Valgrind 是一个动态分析工具构建框架，可以用来分析程序的内存、线程等问题探测， 程序性能分析等。具体的功能见官网，这是非常值得尝试的工具。这里要使用的就是valgrind 的内存错误分析工具。

我们大部分的时候使用的是Web模式，这时的调试相对麻烦一些。

由于我们需要发现PHP的内存泄漏，根据前面的章节我们知道 PHP 的内存分配是有一个内存池的， 也就是说，并不是每次 `emalloc` 都会向操作系统申请内存，如果池有足够的内存的话是会从池里进行分配的， 而 valgrind 分析内存泄漏依赖的是内存的实际分配和实际释放之间的关系，它会记下所有的 `malloc` 调用和 `free` 调用，如果出现不匹配的情况，那么就是发生了内存泄漏，所以在这种情况 下我们需要将PHP的内存管理功能关闭才能不影响到我们的分析。

PHP 提供了一个 hook，我们可以在启动PHP前指定 `USE_ZEND_ALLOC` 环境变量为 0，即关闭内存管理功能。 这样所有的内存分配都会直接向操作系统申请，这样 valgrind 就可以帮助我们定位问题。

例子：
```shell
// 关闭这个，valgrind 才能正确跟踪
export USE_ZEND_ALLOC=0
// 开启这个，valgrind 才能正确显示所在代码
export ZEND_DONT_UNLOAD_MODULES=1
valgrind --leak-check=full php ../unit-tests/test.php
```
* php-fpm

想使用 valgrind 分析 `php-fpm` 可以通过修改 `php-fpm` 启动脚本，在启动脚本中增加环境变量以及修改原来的启动命令，修改如下:

```shell
export USE_ZEND_ALLOC=0

php_fpm_BIN="/usr/local/php/bin/php-fpm"
php_fpm_BIN="valgrind --log-file=/home/reeze/valgrind-log/%p.log /usr/local/php/bin/php-fpm"
```