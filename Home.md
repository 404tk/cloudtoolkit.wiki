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

## 常用命令  
- sessions - [会话管理](https://github.com/404tk/cloudtoolkit/wiki/%E4%BC%9A%E8%AF%9D%E7%AE%A1%E7%90%86)

## 功能模块
| Payload          | Link                                                         |
| ---------------- | ------------------------------------------------------------ |
| cloudlist        | [云资源枚举](https://github.com/404tk/cloudtoolkit/wiki/%E4%BA%91%E8%B5%84%E6%BA%90%E6%9E%9A%E4%B8%BE) |
| backdoor-user    | [创建后门账户](https://github.com/404tk/cloudtoolkit/wiki/%E5%88%9B%E5%BB%BA%E5%90%8E%E9%97%A8%E8%B4%A6%E6%88%B7) |
| bucket-dump      | [存储桶导出](https://github.com/404tk/cloudtoolkit/wiki/%E5%AD%98%E5%82%A8%E6%A1%B6%E5%AF%BC%E5%87%BA) |
| event-dump       | [告警事件导出](https://github.com/404tk/cloudtoolkit/wiki/%E5%91%8A%E8%AD%A6%E4%BA%8B%E4%BB%B6%E5%AF%BC%E5%87%BA) |
| exec-command     | [云主机命令执行](https://github.com/404tk/cloudtoolkit/wiki/%E4%BA%91%E4%B8%BB%E6%9C%BA%E5%91%BD%E4%BB%A4%E6%89%A7%E8%A1%8C) |
| database-account | [云数据库创建账户](https://github.com/404tk/cloudtoolkit/wiki/%E4%BA%91%E6%95%B0%E6%8D%AE%E5%BA%93%E5%88%9B%E5%BB%BA%E8%B4%A6%E6%88%B7) |