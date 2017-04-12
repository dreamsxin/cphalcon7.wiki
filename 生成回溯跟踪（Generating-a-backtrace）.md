当Phalcon内部发生段错误时，可能会导致web服务进程的崩溃（crash）。请提交bug报告并附上崩溃回溯跟踪信息，帮助我们找出问题。

请按照下面指南来了解如何产生回溯跟踪信息。

[ https://bugs.php.net/bugs-generating-backtrace.php]( https://bugs.php.net/bugs-generating-backtrace.php)

[http://bugs.php.net/bugs-generating-backtrace-win32.php](http://bugs.php.net/bugs-generating-backtrace-win32.php)

谢谢！

## 编译PHP增加选项 `--enable-debug`

## 编译Phalcon时，开启调试信息
```shell
./configure CFLAGS="-g3 -O0 -std=gnu90 -Wall -Werror -Wno-error=uninitialized"
```

## 开启 core dump 功能

```shell
export USE_ZEND_ALLOC=0
export ZEND_DONT_UNLOAD_MODULES=1
ulimit -c unlimited
sudo service apport stop
```

## 使用 gdb 调试

See https://github.com/dreamsxin/example/tree/master/gdb

```shell
gdb $(which php) core
#backtrace bt 打印当前调用栈的所有信息
bt
```

## 使用 apache 测试

```shell
gdb /usr/sbin/apache2 -d /etc/apache2
gdb /usr/local/apache/sbin/httpd
(gdb) run -X
```

## 使用 PHP 内置服务测试

配置入口文件index.php
```php
$url = parse_url($_SERVER["REQUEST_URI"])["path"];

$_GET['_url'] = $url;
#or
echo $application->handle($url)->getContent();
```
启动服务
```shell
gdb php
(gdb) run -S localhost:9090 -c /etc/php5/apache2/php.ini -t .
(gdb) run -S localhost:9090 -t .
```

## php-fpm 调试

切换到 root 用户，开启 coredump 文件输出：

```shell
su -
echo '/tmp/core-%e.%p' > /proc/sys/kernel/core_pattern
echo 0 > /proc/sys/kernel/core_uses_pid
ulimit -c unlimited
```

设置 `/etc/php-fpm.d/www.conf`

```conf
rlimit_core = unlimited
```

```shell
gdb /path/to/php-fpm core.dump
```