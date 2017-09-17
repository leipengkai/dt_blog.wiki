Session，用用于标识这个用户(状态)，并且跟踪用户
思考一下服务端如何识别特定的客户？这个时候Cookie就登场了,实际上大多数的应用都是用 Cookie 来实现Session跟踪的，第一次创建Session的时候，服务端会在HTTP协议中告诉客户端，需要在 Cookie 里面记录一个Session ID，以后每次请求把这个会话ID发送到服务器

Session是在服务端保存的一个数据结构，用来跟踪用户的状态，这个数据可以保存在集群、数据库、文件中；
Cookie是客户端保存用户信息的一种机制，用来记录用户的一些信息，也是实现Session的一种方式。

Cookie其实还可以用在一些方便用户的场景下，设想你某次登陆过一个网站，下次登录的时候不想再次输入账号了，怎么办？这个信息可以写到Cookie里面，访问网站的时候，网站页面的脚本可以读取这个信息，就自动帮你把用户名给填了，能够方便一下用户。这也是Cookie名称的由来，给用户的一点甜头



#### 创建数据库或更新表
python main.py upgradedb

mysql> select * from blog_info;

+----+-------+-----------------------------------------------+---------+

| id | title | signature                                     | navbar  |

+----+-------+-----------------------------------------------+---------+

|  1 | femn  | 基于tornado的分布式博客！— by femn            | inverse |

+----+-------+-----------------------------------------------+---------+

1 row in set (0.00 sec)

mysql> select * from users;
Empty set (0.00 sec)

    select 0
    get uv_tag
    get TR_SESSION_ID
    select 1
    get title
    get menus

都是为空.配置好数据库，并保存基本的缓存信息

### 启动服务
python main.py --master=true --port=8888

  1.1 加载session缓存,保存在0数据库中，

  1.2 其中session是个dict,只有用户登陆时才会产生，(用户登陆状态或保持用户时)并可以在结束任何一个请求之前改变session的数据并保存在redis中(base.py on_finish)

  1.3 数据格式:{u'messages': [{u'category': u'success', u'message': 
u'\u521b\u5efa\u6210\u529f!'}],u'login_user':User}

  1.4 同时为了获得session的信息，此类还传入了request_handler，设置名为TR_SESSION_ID的Cookie来跟踪Session_id

  1.5 同时有一个uv_tag的Cookie，值为datetime.date.today()，来计数uv,并且缓存到 redis 1这个数据库中和MYSQL中

    select 0
    get TR_SESSION_ID的Session_id 还没有登陆，所以还是为空
    get uv

### 加载redis消息监听客户端

 通过loop.add_callback和yield实现这面的功能

 2.1 一启动就 实现订阅功能,只有此一个频道并且只订阅一次，目前只是一个client订阅一个频道

    通过yield阻塞并保持连接

 2.2 而后读取站点的缓存信息(SiteCacheService.query_all)，如果没有信息，则从MYSQL数据库去读取，并更新缓存

    select 1
    get title
    "femn"
    get menus
    "[]"
    get uv
    "0"

### localhost:8888
 3.1 之后的所有请求都会通过Loop的回调函数，使用pub_call更新redis 1缓存，给订阅者(客户端)发布的信息

    get uv
    "1"
 使用另一个浏览器访问 localhost:8888

    get uv
    "2"

### http://localhost:8888/super/init
发表博客时，先将内容直接操作MYSQL,然后缓存REDIS 1的博客数量而已，并没有博客的内容
还得读取MYSQL，当Redis 1没有的缓存时