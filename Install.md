## 部署 | Install
事前，你应具备：
- 进阶电脑使用技能
- 灵活的脑子
- 一台电脑，系统（Windows/Linux）
- 一条连上了互联网的网线
- Python3.8+
- Git（可选）

下载本项目至本地：
- 进入项目主页面
- 点击右上角绿色方框按钮：**Code**
- 选择 **Download ZIP**，Git 选手也可使用 **https url** 克隆至本地
- 解压，放至你喜欢的地方

此外，你还需要 **gocqhttp** 或者其他支持 **OneBot** 标准的协议端。
> gocqhttp安装教程请见此：[传送门](https://docs.go-cqhttp.org/guide/quick_start.html#%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B)<br>
> 什么是 OneBot 标准：[传送门](https://github.com/howmanybots/onebot)

以下以 **gocqhttp** 作为示范，同时也非常推荐使用。真正的轻量、原生、跨平台。

首先，请参照如下配置`gocqhttp`：

> 在此之前，我希望你去了解一下[YAML规范](https://www.runoob.com/w3cnote/yaml-intro.html)

- account
    - uin：QQ号
    - password QQ号密码
    - 其它原样
- servers
    - ws-reverse
        - disabled：改为`false`
        - universal：改为`ws://127.0.0.1:20000/onebot/v11/ws`

填写完毕后千万别忘记保存~★

### Windows部署：
1. 配置本项目：
- 进入项目文件夹，双击打开 **config.yml**，你将看到如下配置
  ```yml
  BotSelfConfig:
    host: "127.0.0.1"  #反向ws HOST
    port: 20000  #反向ws PORT
    debug: false  #是否启用开发模式
    superusers: ["1234567890"]  #超级用户，可多填
    nickname: ["ATRI", "Atri", "atri", "亚托莉", "アトリ"]  #机器人名称
    command_start: [""]  #命令前缀，勿动
    command_sep: ["."]  #命令分割，勿动
    session_expire_timeout: 0.6  #命令等待失效时间，单位小时
    session_exciting_time: 60  #命令冷却时间，单位秒
    proxy: ""  # demo：http://127.0.0.1:11451/  国内用户必须，安排方法请自行搜索，或者请选择购买腾讯云/阿里云的轻量型服务器，地区：国外均可

  SauceNAO:
    key: ""  #SauceNao搜图所需key，此处申请：https://saucenao.com/

  Setu:
    reverse_proxy: False  # pixiv图片反代开关。国内用户如无代理请启用，并按照下面方法设置属于自己的，或者选择白嫖我提供的。
    reverse_proxy_domain: ""  # 白嫖请填写: kyomotoi.workers.dev
  ```
  其中：
  - **BotSelfConfig**为机器人主体设置
  - **SauceNao**为搜图设置
  - **Setu**为涩图设置
  
  对于他们详细配置请查阅上面的注释。
  
  对于涩图：
    关于：由于`Pixiv`含有防盗措施，其源址为`i.pximg.net`，只要`Referer`是空值或不是来自`Pixiv`的就会返回`403`
    解决办法：

      - CloudFlare Worker:

        addEventListener("fetch", event => {
        let url = new URL(event.request.url);
        url.hostname = "i.pximg.net";

        let request = new Request(url, event.request);
          event.respondWith(
            fetch(request, {
              headers: {
                'Referer': 'https://www.pixiv.net/',
                'User-Agent': 'Cloudflare Workers'
              }
            })
          );
        });

      - Nginx

        proxy_cache_path /path/to/cache levels=1:2 keys_zone=pximg:10m max_size=10g inactive=7d use_temp_path=off;

        server {
            listen 443 ssl http2;

            ssl_certificate /path/to/ssl_certificate.crt;
            ssl_certificate_key /path/to/ssl_certificate.key;

            server_name i.pixiv.cat;
            access_log off;

            location / {
            proxy_cache pximg;
            proxy_pass https://i.pximg.net;
            proxy_cache_revalidate on;
            proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
            proxy_cache_lock on;
            add_header X-Cache-Status $upstream_cache_status;
            proxy_set_header Host i.pximg.net;
            proxy_set_header Referer "https://www.pixiv.net/";

            proxy_cache_valid 200 7d;
            proxy_cache_valid 404 5m;
         }
        }

  填写完毕后千万别忘记保存~★x2
  
 然后，然后打开`cmd`，cd至项目根目录：
> step.1 pip install -r requirements.txt<br>
> step.2 python main.py<br>
> step.3 启动OneBot协议端

> 当出现提示：ImportError: No module named 'xxx'<br>
> 请使用：pip install xxx 以补全模块

当看见如下类似内容：
```log
ATRI | 04-28 23:47:31 | INFO nonebot >> WebSocket Connection from OneBot Bot (Yours bot qq number) Accepted!
```
并开始处理消息，则表明你已经成功部署。

### Linux部署：
1. 配置本项目：
- cd进项目文件夹，使用你熟悉的编辑器参照上方`Windows部署`配置提示进行配置。这里不再作详细说明。
2. 安装`screen`：
- 具体安装方法请自行查阅搜索引擎，这里不再作详细说明。
3. 使用`screen`：
- screen -S (你喜欢的进程名)  # 这里用
- 此时你会进入该进程，如果不小心退出或者重新连上而发现自己不在此进程时，可以使用`screen -ls`以查看自己开了多少个子进程，使用`screen -r -D (你喜欢的进程名)`进入目标进程。
- cd至项目文件，键入：
    - pip install -r requirements.txt
    - python3 main.py<br>
然后退出本线程，请放心，本线程会一直活在后台，除非发生不可抗力。
- 启动`gocqhttp`
    - 使用`screen`创建一个新线程
    - 在目标文件下键入`./go-cqhttp`

当看见如下类似内容：
```log
ATRI | 04-28 23:47:31 | INFO nonebot >> WebSocket Connection from OneBot Bot (Yours bot qq number) Accepted!
```
并开始处理消息，则表明你已经成功部署。

### 历史性的对话
现在，尝试向你的机器人账号发送如下内容：
```
/ping
```
到这里如果一切 OK，你应该会收到机器人给你回复了：`I'm fine.`这一历史性的对话标志着你已经成功地运行ATRI！

接下来请移步至[使用方法](Using)
