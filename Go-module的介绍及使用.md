主要概念介绍# 
> module是一个相关Go包的集合，它是源代码更替和版本控制的单元。模块由源文件形成的go.mod文件的根目录定义，包含go.mod文件的目录也被称为模块根。moudles取代旧的的基于GOPATH方法来指定在工程中使用哪些源文件或导入包。模块路径是导入包的路径前缀，go.mod文件定义模块路径，并且列出了在项目构建过程中使用的特定版本。

<html>
<body>
<!--StartFragment--><div><div><p>go mod 有以下命令：</p>


命令 | 说明
-- | --
download | download modules to local cache(下载依赖包)
edit | edit go.mod from tools or scripts（编辑go.mod)
graph | print module requirement graph (打印模块依赖图)
verify | initialize new module in current directory（在当前目录初始化mod）
tidy | add missing and remove unused modules(拉取缺少的模块，移除不用的模块)
vendor | make vendored copy of dependencies(将依赖复制到vendor下)
verify | verify dependencies have expected content (验证依赖是否正确）
why | explain why packages or modules are needed(解释为什么需要依赖)

go mod init
go mod tidy
go mod vendor
