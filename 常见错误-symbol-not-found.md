扩展加载顺序的问题。

`phalcon` 扩展先于 `sockets` 加载，会出现 `php_sockets_le_socket: symbol not found`。