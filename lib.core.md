lib.core 通常是核心功能模块的集合, 封装工具运行所需的核心逻辑和基础组件

是自己定义的内部模块，不是python的内置，进服务于sqlmap的业务逻辑


### enums

没有import任何东西![1754296349192](D:\Code\Attack\sqlmap-project\lib.core.assets\1754296349192.png)

而是通过类来管理常量

```python
class CUSTOM_LOGGING(object):
    PAYLOAD = 9
    TRAFFIC_OUT = 8
    TRAFFIC_IN = 7
```

Python 内置的日志级别有固定数值（如 `DEBUG=10`、`INFO=20` 等）。这里的自定义级别使用了比 `DEBUG`（10）更低的数值（7-9），意味着它们比 `DEBUG` 更 “详细”—— 当日志级别设置为这些值时，能输出更细致的调试信息（比如实际发送的攻击代码、网络交互数据等）。

所以enums包是一个常量集，里面集合了很多类，类的每个元素都是常量，类似const



### 内置logging

####getLogger、addLevelName

```python
from lib.core.enums import CUSTOM_LOGGING
logging.addLevelName(CUSTOM_LOGGING.PAYLOAD, "PAYLOAD")
logging.addLevelName(CUSTOM_LOGGING.TRAFFIC_OUT, "TRAFFIC OUT")
logging.addLevelName(CUSTOM_LOGGING.TRAFFIC_IN, "TRAFFIC IN")

# 新建日志并命名，本质是一个python对象，今后该功能模块的日志信息全部导入此
LOGGER = logging.getLogger("sqlmapLog")
```

`logging.addLevelName()` 的主要作用不是简单的 “起别名”，而是**为日志系统注册一个新的日志级别**，并关联一个名称。

具体来说，它的功能是：
给一个数值（日志级别值）绑定一个字符串名称，让这个数值成为日志系统可识别的 “官方级别”，自定义的级别像 Python 内置的 DEBUG（10）、INFO（20）一样被日志系统 “承认”。像`logging.addLevelName(9, "PAYLOAD")` ，就表示告诉日志系统：
“以后遇到数值为 `9` 的日志级别，就用名称 `PAYLOAD` 来表示它”。

作用：日志输出时会显示这个名称（比如打印 `[PAYLOAD] xxxx`），也可以通过这个名称来设置日志过滤级别（比如只输出 PAYLOAD 及以上级别的日志）。

#### Formatter

决定了日志信息最终以什么样的形式（如包含哪些内容、如何排版）显示或保存

```python
FORMATTER = logging.Formatter(
   "\r[%(asctime)s] [%(levelname)s] %(message)s", "%H:%M:%S")
```

- `%(asctime)s`：日志产生的时间（默认格式如 `2023-10-01 12:00:00,123`）
- `%(levelname)s`：日志级别（如 `DEBUG`、`INFO`、`ERROR` 或自定义级别名）
- `%(message)s`：日志的具体内容（即 `logger.info("内容")` 中的内容）

当然，sqlmap没有为sqlmapLog指定输出流，`StreamHandler()` 会默认将日志输出到 **控制台（sys.stdout）**。

```python
import logging
from logging.FileHandler import FileHandler  # 另一种处理器，输出到文件

# 创建记录器
logger = logging.getLogger("multi_output")
logger.setLevel(logging.DEBUG)

# 控制台处理器
console_handler = logging.StreamHandler()
# 文件处理器（日志保存到文件）
file_handler = FileHandler("app.log")

# 给记录器添加两个处理器
logger.addHandler(console_handler)
logger.addHandler(file_handler)

# 输出日志：同时显示在控制台和写入 app.log 文件
logger.debug("调试信息")
logger.info("普通信息")
```

为什么不和`setFormatter`组成在一个函数内？复用。

```python
# 定义一个通用格式
formatter = logging.Formatter('%(asctime)s - %(message)s')

# 同一个格式可以给控制台处理器和文件处理器同时使用
console_handler = logging.StreamHandler()
file_handler = logging.FileHandler('app.log')

console_handler.setFormatter(formatter)  # 复用格式
file_handler.setFormatter(formatter)    # 复用格式
```



