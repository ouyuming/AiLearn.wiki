### 一、使用工具
* （一）MobaXterm
> 整合了Windows操作和Linux命令
### 二、使用命令行
* （一）创建一个docker镜像
* docker run -ti --name ouyuming -v /home/meiqicheng/ouyuming/:/opt/ouyuming --gpus all cuda-pytorch:devel_py37 /bin/bash
1. --name ouyuming 
> 创建的镜像名为欧宇铭
2. -v /home/meiqicheng/ouyuming/:/opt/ouyuming  
> 挂载的主目录是/home/meiqicheng/ouyuming/
> 镜像目录是/opt/ouyuming
> 将主目录下的项目内容复制到镜像目录下，实时更新
* （二）退出后该镜像后，重新进入
1. 启动镜像
> docker start ouyuming
2. 进入镜像
> docker attach ouyuming
* （三）其余命令
1. docker ps -a
> 能看到服务器里面的所有镜像运行情况，包括已运行和未运行，若无-a则只能看到正在运行的
2.docker images
> 能看到服务器里面的所有镜像
3. df -l
> Linux下的所有目录
4. df -h
> 显示Linux目录下文件大小和使用情况
5. du -sh *
> 显示各个文件的大小










