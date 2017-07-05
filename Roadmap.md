纳入开发计划的功能（具体完成时间不可控，按照实际空闲时间安排）：

 Name            |  Class                              |  Details            	                     | Time required
-----------------|-------------------------------------|---------------------------------------------|--------------
Machine Learning  | `Phalcon\MLN\DLN`                    |  实现深度学习                              | 2 months
Http Server      | `Phalcon\Server\Http`               |  解析数据到 $_POST、$_SERVER 等全局         | 5 weeks
Socket 服务      | `Phalcon\Socket\Server`             |  强化                                       | 1 weeks
图形基类         | `Phalcon\Graphics`                  |  图形生成类                                 | 1 days
图形Imagick      | `Phalcon\Graphics\Adapter\Imagick`  |  -                                          | 1 weeks
图形GD           | `Phalcon\Graphics\Adapter\GD`       |  -                                          | 1 weeks
图形颜色         | `Phalcon\Graphics\Color`            |  -                                          | 1 days
验证码           | `Phalcon\Chart\Captcha`             |  强化                                       | 5 weeks
二维码           | `Phalcon\Chart\Qrcode`              |  增加特效                                   | 5 weeks

已完成的功能：


 Name            |  Class                              |  Details            	                     | Time consuming
-----------------|-------------------------------------|---------------------------------------------|---------------
进程通讯         | `Phalcon\Process\SharedMemory`      |  共享内存                                   | 1 weeks
AVL树            | `Phalcon\Intrusive\Avltree`         |  -                                          | 1 weeks
RB树             | `Phalcon\Intrusive\Rbtree`          |  -                                          | 1 weeks
B+tree存储       | `Phalcon\Storage\Btree`             |  -                                          | 1 weeks
WiredTiger存储   | `Phalcon\Storage\WiredTiger`        |  -                                          | 1 weeks
TCP Server       | `Phalcon\Server`                    |  -                                          | 1 weeks
Yac              | `Phalcon\Cache\Backend\Yac`         |  -                                          | 1 days
命令行选项       | `Phalcon\CLI\Options`               |  -                                          | 1 days