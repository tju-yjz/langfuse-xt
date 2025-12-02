# Langfuse本地部署
```
项目地址：Langfuse · GitHub（https://github.com/langfuse）
# 克隆源代码
git clone https://github.com/langfuse/langfuse.git
cd langfuse

# 运行服务和数据库
docker compose up -d
```
# 本地端口配置
先停止服务：```docker compose down```
在Langfuse文件夹内找到docker-compose.yml文件，里面包含每一个服务组件的设置，目前因端口数量问题小天老师只开放langfuse-web的端口映射，其他服务若想访问需增加访问端口（不影响正常工作）
```
langfuse-web:
    image: docker.io/langfuse/langfuse:3
    restart: always
    depends_on: *langfuse-depends-on
    ports:
      - 6012:3000
```
# 本地访问langfuse的web页面
由于外界网络无法访问服务器端口，故需要再访问时再做一步端口映射
```ssh -L 8080:localhost:6012 user@172.19.135.204```
（如上述中6012是web界面的端口。user为用户在服务器上的名称）
在本地的命令提示符中运行此命令（需挂校园网vpn）后访问本地的8080端口便等同于访问服务器的6012端口，即可进入web界面
# Web界面的使用
若是第一次登录，则需要使用邮箱/github账号注册，能够注册成功的前提是联系小天老师拥有管理员权限及以上的人员在项目成员中添加邮箱/github账号，注册后登录即可正常使用

左侧边栏中主要使用Home、Tracing、Sessions、Users四个栏目内容：home栏可进入相应的项目，目前只存在xiaotianlaoshi这一个项目，进入后可看整体的数据、曲线、表格等内容；Tracing栏可看每一次问答的追踪，点进去可看每一次的问答详情；Sessions栏可看每一次会话的追踪，点进去每一个会话可查看包含的trace；Users栏可看每一个用户（学号/工资号），点进每一个用户可看该用户的每一个trace