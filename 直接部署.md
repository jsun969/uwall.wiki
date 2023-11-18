## 🛠️ 准备工作

### Node.js `>=18`

推荐使用 [fnm](https://github.com/Schniz/fnm#shell-setup) 安装

### PNPM

如果你安装了正确版本的 Node.js

```sh
corepack enable pnpm
```

## ⬇️ 下载 Release 文件

1. 在 [Release 页面](https://github.com/jsun969/uwall/releases) 下载最新版本的 `.tar.gz` 文件
2. 上传至服务器
3. 解压

```sh
tar -xzf 文件名.tar.gz
```

## 🔑 初始化

1. 进入解压后的目录
2. 安装依赖

```sh
pnpm i
```

3. 生成环境变量

```sh
pnpm run gen-env
```

按照提示输入即可

4. 初始化数据库

> [!IMPORTANT]  
> 数据库使用 SQLite，初始化后默认位于 `prisma/db.sqlite`

```sh
pnpm run db:push
pnpm run db:seed
```

## 🚀 启动项目

> [!TIP]  
> 以下示例端口默认使用 `1314`，可修改

```sh
pnpn run build
pnpm run start -p 1314
```
