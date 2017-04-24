```shell
export USE_ZEND_ALLOC=0 // 关闭这个，valgrind 才能正确跟踪
export ZEND_DONT_UNLOAD_MODULES=1 // 开启这个，valgrind 才能正确显示所在代码
valgrind --leak-check=full php ../unit-tests/test.php
```