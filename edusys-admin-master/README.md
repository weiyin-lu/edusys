# edusys · 管理后台

维护组织与人员、分配连队、审核服装及考勤并核算成绩。

[项目首页](../README.md) · [环境准备与后端启动](../README.md#快速启动) · [MIT-NC](../LICENSE)

## 本地开发

在当前目录执行以下命令，然后打开 [localhost:5100](http://localhost:5100)。

```bash
npm install
npm run dev
```

| 任务 | 位置或命令 |
| --- | --- |
| 修改接口地址 | [src/axios/axios.js](src/axios/axios.js) 中的 `baseURL`，默认为 `http://localhost:8080` |
| 查看页面路由 | [src/route/router.js](src/route/router.js) |
| 构建生产版本 | `npm run build` |
