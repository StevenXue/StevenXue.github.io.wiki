Welcome to the StevenXue.github.io wiki!


GitHub 代理配置
(来源: https://gist.github.com/laispace/666dd7b27e9116faece6#gistcomment-2836692)

以下以macOS为准.

https访问

仅为github.com设置socks5代理(推荐这种方式, 公司内网就不用设代理了, 多此一举):
git config --global http.https://github.com.proxy socks5://127.0.0.1:1080
其中1080是socks5的监听端口, 这个可以配置的, 每个人不同, 在macOS上一般为1086.
设置完成后, ~/.gitconfig文件中会增加以下条目:

`
[http "https://github.com"]``
    ``proxy = socks5://127.0.0.1:1080
`
ssh访问

需要修改~/.ssh/config文件, 没有的话新建一个. 同样仅为github.com设置代理:

`Host github.com`
    `User git`
    `ProxyCommand nc -v -x 127.0.0.1:1080 %h %p`

如果是在Windows下, 则需要个性%home%.ssh\config, 其中内容类似于:

```Host github.com`
    `User git`
    `ProxyCommand connect -S 127.0.0.1:1080 %h %p```
这里-S表示使用socks5代理, 如果是http代理则为-H. connect工具git自带, 在\mingw64\bin\下面.

阿里云容器加速
https://1wlp2bc9.mirror.aliyuncs.com