### 移植Anaconda环境

```shell
联网下创建好环境，切换到envs目录下
cd envs
安装打包工具
conda install -c conda-forge conda-pack

conda pack -n <环境名> -o <环境名>.tar.gz --ignore-editable-packages
比如
conda pack -n llama_factory -o llama_factory.tar.gz --ignore-editable-packages
传到跳板机用户目录下的test文件夹
scp -P 22888 <文件名> <用户名>@<跳板机IP地址>:<跳板机目标目录>
比如
scp -P 22888 llama_factory.tar.gz wxtt@100.124.3.57:/home/wxtt/test

接下来打开跳板机，切换到你的目标目录
cd test
在目标目录创建一个临时文件夹
mkdir llama_factory
解压文件到指定目录
tar -xzvf llama_factory.tar.gz -C /home/wxtt/test/llama_factory/
传输解压后的文件夹到局域网机器
scp -P 22888 -r /home/wxtt/test/llama_factory wxtt@192.168.7.88:/home/wxtt/miniconda3/envs/
```

>  至此，环境移植完毕



### 上传大模型

在本地上传大模型到跳板机(一次只能上传两个，否则会因为安全问题断开VPN)

```shell
scp -P 22888 <文件名> wxtt@100.124.3.57:/home/wxtt/qwen-72B/
```

从跳板机上传大模型到局域网

```shell
scp -P 22888 <文件名> wxtt@192.168.7.88:/home/wxtt/Qwen2-72B-Instruct-master/
```

