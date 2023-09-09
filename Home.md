cloudtoolkit是一款云安全渗透辅助工具，习惯上将其简称为ctk。  
这款工具仿照了msf的命令交互模式，支持AccessKey凭证管理，“像管理webshell一样管理获取到的云凭证”。  
目前已支持六大公有云的`cloudlist`模块以及部分有趣的定制化模块，项目仍在积极开发中～  


## 安装  
### 二进制安装  
下载相应平台的[最新版本](https://github.com/404tk/cloudtoolkit/releases)。  

### 源码编译  
```  
git clone https://github.com/404tk/cloudtoolkit.git
cd cloudtoolkit/
go build --ldflags "-s -w" -trimpath -o ctk cmd/main.go
```  