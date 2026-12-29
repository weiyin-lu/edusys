# edusys · 学生尺码登记端

验证身份，填写身高、体重和鞋码，确认服装匹配结果。

[项目首页](../README.md) · [环境准备与后端启动](../README.md#快速启动) · [MIT-NC](../LICENSE)

## 本地开发

在当前目录执行以下命令，然后打开 [localhost:5101](http://localhost:5101)。

```bash
npm install
npm run dev
```

| 任务 | 位置或命令 |
| --- | --- |
| 修改接口地址 | [src/axios/axios.js](src/axios/axios.js) 中的 `baseURL`，默认为 `http://localhost:8080` |
| 查看页面路由 | [src/route/router.js](src/route/router.js) |
| 构建生产版本 | `npm run build` |
