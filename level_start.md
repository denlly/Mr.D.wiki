# 依赖条件

* nodeJS 
* webpack  

# What

webpack is a module bundler.(模块打包⼯具)，Webpack可以看做是模块打包机：它做的事情是，分析你的项⽬结构，找到JavaScript模块以及其它的⼀些浏览器不能直接运⾏的拓展语⾔（Scss，TypeScript等），并将其打包为合适的格式以供浏览器使⽤。

## 安装

```shell

# 可以帮助我们在命令⾏⾥使⽤npx ,webpack等相关指令
npm install webpack webpack-cli -g//webpack-cli 

# 查看版本
webpack -v

# 删除版本
npm uninstall webpack webpack-cli -g

#局部安装 项⽬内安装
npm install webpack webpack-cli --save-dev 

#安装指定版本
npm info webpack//查看webpack的历史发布信息
npm install webpack@x.xx webpack-cli -D
```

