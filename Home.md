卸载干净重新安装，cursor 用 1.7.44 版本
安装以后先进去登录一下自己的号
此时发现 tab 亮着，运行 modifier 进行修改 
退出账号
重新登录账号发现登录不上
运行 dbwriter 重新打开发现账号变成 freetab@lilingfeng.dev，此时 tab 亮着但是没反应
设置里打开 cursor.general.disableHttp2
此时可以使用了，美美开用 :face_savoring_food:

需要下载 modifier 文件

,然后以管理员运行指令:

modifier --cursor-path <Cursor安装路径> --scheme https --suffix .lilingfeng.dev --skip-hosts --confirm --pass-token
 Beta 测试服务器
然后重新登录随便一个账号,如果登录不上就下载 dbwriter 运行这个

dbwriter apply -a test -m pro -s github
修改后将只能使用 Tab，取消修改只需要删除 --confirm 重新跑一边即可

无法使用请把网络调成 http 1.1，204 是正常的