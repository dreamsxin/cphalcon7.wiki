```shell
export ZEND_DONT_UNLOAD_MODULES=1
valgrind --read-var-info=yes --error-exitcode=1 --fullpath-after= --track-origins=yes --leak-check=full  php test.php 
```