# 高考备考资料与练习工具

为高考复习整理学习计划、各科要点、参考讲解和错题。网页也提供拍题分析和知识检索。仓库自带的文字资料可以直接阅读，网页的完整功能需要配置服务端。

## 先看资料，或本机启动

- **只想看资料**：打开 [knowledge-base.ts](knowledge-base.ts)，查找 `STUDY_PLAN`、`SUBJECT_GUIDES` 和 `BLOGGERS`，分别对应冲刺计划、各科指南和推荐链接。不需要安装依赖或配置密钥。内置冲刺计划标题为 2025 年，不代表本年度考试安排。
- **想核对网页入口**：使用 Node.js 22.12+（22.x）或 Node.js 24。第一次安装依赖可能需要联网。

```bash
git clone https://github.com/shengdabai/Gaokao-Study-Materials.git
cd Gaokao-Study-Materials
npm ci
npm run dev -- --host 127.0.0.1 --port 3000 --strictPort
```

打开 <http://127.0.0.1:3000/>。未配置 `GEMINI_API_KEY` 时，页面只显示配置提示和「重新检查服务配置」，包括资料库在内的完整应用不会开放。即使只配了知识库 Webhook，这个网页门槛也不变。退出试用时在终端按 Ctrl+C。

## 功能与数据边界

| 功能 | 实际入口和边界 |
| --- | --- |
| 资料库 | [资料页](components/ResourcesTab.tsx)展示仓库自带的计划和各科指南。名师推荐是站外链接，头像也可能从第三方加载。 |
| 拍题分析 | [`POST /api/analyze`](api/analyze.js)会通过配置的 Gemini 服务处理题图。选图只用于浏览器预览，点「开始 AI 分析」才发送。 |
| 知识检索 | [`POST /api/search`](api/search.js)收到问题后，如果配置了 `WEBHOOK_URL`，先尝试知识库检索。Webhook 不可用或没有可用结果时，可由 Gemini 生成并标为「AI 智能生成」。两者都没配时不会返回本地搜索结果。 |
| 错题本 | 分析完成后可手动保存题图和解析。[存储代码](storage/notebookDb.ts)优先用当前浏览器的 IndexedDB，并保留本地回退逻辑。搜索词历史另存于 `localStorage`。没有跨设备同步，清除站点数据可能丢失记录。 |

本机开发模式由 [Vite 配置](vite.config.ts)提供三个 API。可在开发服务端环境（例如本机的 `.env.local`）配置 `GEMINI_API_KEY`，并按需设置 `WEBHOOK_URL` 与 `WEBHOOK_TOKEN`；不要把凭据写进 `VITE_*`、前端文档或 Git。[`GET /api/status`](api/status.js)只返回配置状态，不会验证凭据是否有效，也不会调用供应商。静态构建与 `npm run preview` 不会自动提供这些开发 API。

试用在线功能时，请使用自制题图或有权使用的样例，不提交含姓名、学校、成绩、账号或个人笔记的真实学生资料。配置知识库或模型后，问题或题图会发往相应的外部服务。

## 验证与资料来源

```bash
npm run lint   # TypeScript 类型检查
npm test
npm run build
```

[离线测试](tests/)用样本核对 API 输入处理、配置缺失和浏览器存储行为，不需要真实题图或供应商账号。这些检查不证明答案正确、老师推荐有效，也不证明提分。请结合教材与考试机构的当年资料核对内容和解题步骤。

原有资料和推荐来源随 [知识库文件](knowledge-base.ts)保留。仓库的 [MIT 许可证](LICENSE)不代表第三方头像、视频、题目或站外资料都获准转载。需要重用外部材料时，请保留出处并核对原权利人的许可。安全问题按 [SECURITY.md](SECURITY.md)报告。

## 关于

由 [Tony Sheng](https://github.com/shengdabai) 开发维护。相关项目：

- [gaokao-600](https://github.com/shengdabai/gaokao-600)
- [gaokao-review](https://github.com/shengdabai/gaokao-review)
- [gaokao-assistant](https://github.com/shengdabai/gaokao-assistant)
