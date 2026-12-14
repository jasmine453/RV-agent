# RV-Agent · 企业重组与重整分析

财务报表里写着负债总额，债权清单里列着各笔欠款，重组意向书里还有一份新的还款计划。起草协议时，哪些数字能直接用，哪些还要补？

RV-Agent 把这些材料放进同一个工作区。用户可以预览解析出的原文，选择分析任务，再对照材料改写草稿、补齐缺失字段，最后导出 Word。

**首届全国大学生法律 AI 智能体搭建大赛全国三等奖** · 华东政法大学 Restructure Vision 团队 · 2025 年 9 月至 12 月

我是项目负责人任嘉敏，负责产品定位、业务流程、AI 任务拆解、系统架构、全栈开发与交付。法学成员负责法律规则和专业内容。团队用 9 份结构化材料测试了原型，随代码交付了产品手册和演示视频。

[项目复盘](https://jasmine453.github.io/#project/rv-agent) · [快速开始](#快速开始) · [试做一份协议](#试做一份协议) · [工作区](#工作区) · [接口与代码](#接口与代码) · [部署与排查](#部署与排查)

## 快速开始

[package.json](./package.json) 要求 Node.js 18 及以上、npm 9 及以上。在仓库根目录安装依赖。

```bash
git clone https://github.com/jasmine453/RV-agent.git
cd RV-agent
npm ci
```

将 [env.example](./env.example) 复制为 `.env`。macOS 和 Linux 可执行 `cp env.example .env`，Windows PowerShell 可执行 `Copy-Item env.example .env`。

| 环境变量 | 用途 |
| --- | --- |
| `DEEPSEEK_API_KEY` | 用于文档分析和草稿生成。将示例值替换为自己的密钥。 |
| `DOUBAO_API_KEY` | 可选，用于生成图表。只体验文本流程时留空。 |
| `PORT` | 本地保留 `3000`，[前端](./main.js) 在本机访问这个端口。 |

运行 `npm start`，打开 [http://localhost:3000](http://localhost:3000)。开发时可用 `npm run dev`，修改服务端代码后会自动重启。

访问 [健康检查](http://localhost:3000/api/health) 时，返回的 `success` 为 `true` 表示服务已启动。此接口不调用模型，可以在配置密钥前单独检查。

## 试做一份协议

下面是一个虚构的例子，专门留出了签约日期，方便检查编辑和导出是否生效。

1. 将下面的文字保存为 UTF-8 编码的 `demo.txt`。
2. 打开本地的[庭外重组协议工作区](http://localhost:3000/manager.html)，上传文件，在预览里核对金额。
3. 点击「生成庭外重组协议」，选择「单个生成」。分析时，服务会把解析出的材料文本发给 DeepSeek。
4. 在草稿里核对两期金额之和是否为 60 万元，检查模型是否自行补写了签约日期。填入一个测试日期，点击「应用编辑并下载」，在 Word 中核对修改是否保留。

```text
示例甲公司向示例乙公司采购设备，尚欠货款 60 万元。
双方拟分两期清偿，第一期支付 20 万元，第二期支付 40 万元。
两期付款期限分别为协议签订后 30 天和 90 天。
双方尚未确定协议签订日期。
```

## 工作区

| 页面 | 建议准备的材料 | 重点复核的内容 |
| --- | --- | --- |
| [企业价值详细评估](./creditor.html) | 近三年财务报表、最近一年审计报告、资产明细 | 估值依据、风险指标与原始数据能否对应 |
| [庭外重组协议](./manager.html) | 企业资料、债权债务清单、重组意向书 | 债权人、债务金额、付款日期与待补条款 |
| [重组可行性报告](./feasibility-report.html) | 财务报表、债务清单、方案草稿 | 关键风险、实施条件与时间安排 |
| [预重整方案](./pre-restructure.html) | 企业资料、财务报表、债权债务清单、重组意向书 | 资产处置、债务清偿与股权调整安排 |

一次最多上传 10 个文件，每个不超过 10 MB。上传入口接受 PDF、DOC、DOCX、XLS、XLSX 和 TXT。Word 建议使用 DOCX。若预览中出现扫描件提示，请先进行文字识别，再上传可提取文本的文件。[扫描件检测](./server/ocrService.js) 默认只返回处理建议。

## 接口与代码

[main.js](./main.js) 管理页面交互与编辑状态，[api-server.js](./api-server.js) 注册 Express 路由。以下路径都以 `/api` 开头。

| 请求 | 输入与返回 |
| --- | --- |
| `POST /upload` | 用 `multipart/form-data` 的 `files` 字段上传，返回文件列表。 |
| `POST /preview` | 传入上传结果中的 `files`，预览各份材料提取出的文本。 |
| `GET /download/:filename` | 用上传结果里的 `filename` 读取临时原件。 |
| `POST /analyze` | 传入 `files` 和 `analysisType`，从 `result` 读取模型输出。 |
| `POST /generate-word` | 传入复核后的 `content` 和文件名 `filename`，返回 DOCX 文件。 |
| `POST /generate-chart/:type` | 根据类型生成一张图表，支持的四种类型见下文。 |
| `GET /health` | 返回服务状态和时间戳。 |

### 六类分析任务

[文档解析模块](./server/documentParser.js) 分别调用 pdf-parse、Mammoth 和 SheetJS 处理 PDF、Word 和 Excel，再合并提取的文本。[AI 服务](./server/aiService.js) 按 `analysisType` 选取[任务提示词](./server/prompts.js)和超时配置。

| `analysisType` | 提示词要求 |
| --- | --- |
| `enterprise-value` | 用市场法、收益法和资产法分析企业价值，列出现金流折现所用的预测和假设。 |
| `risk-indicators` | 从 13 个维度分析风险，说明指标、计算过程、评级依据与缓解措施。 |
| `outside-agreement` | 根据材料和协议模板起草庭外重组协议。 |
| `restructure-feasibility` | 评估可行性，列出关键风险、措施和实施时间。 |
| `pre-restructure-plan` | 根据企业材料和方案模板起草预重整方案。 |
| `meeting-fields` | 从第一次债权人会议资料中提取时间、地点、主持人、参会人、议题和表决结果等字段。 |

### 图表生成

企业价值评估页提供企业价值图 `enterprise-value`、风险雷达图 `risk-radar` 和财务看板 `financial-dashboard`。服务端另有可行性图 `feasibility` 接口。[图表服务](./server/imageService.js) 根据分析结果编写绘图提示词，调用豆包生成图片。复核图中数字时请对照原始材料和文字报告。

## 部署与排查

[render.yaml](./render.yaml) 定义了 Render Web Service。使用仓库根目录，构建命令为 `npm install`，启动命令为 `npm start`，健康检查路径为 `/api/health`。在部署环境中单独设置模型密钥。部署后先检查健康接口，再用上面的示例测试上传、分析和导出。

| 现象 | 排查方法 |
| --- | --- |
| 页面无法连接服务或返回 502 | 先检查健康接口和启动日志。本地确认 3000 端口空闲，部署环境核对服务监听端口与平台配置。 |
| 页面可以打开，分析失败 | 核对 `DEEPSEEK_API_KEY`。修改本地 `.env` 后重启服务，部署环境则检查对应服务的环境变量。 |
| 预览为空或出现扫描件提示 | 尝试用可复制文字的 PDF、DOCX 或 UTF-8 文本重新上传。 |
| 长文档生成超时 | 先用示例文件确认分析服务可用，再分批整理材料，分别检查前端、服务端和部署平台的超时设置。 |
| 只有图表不可用 | 先确认已有文字分析结果，再核对可选的 `DOUBAO_API_KEY`。 |
| 原文件无法下载 | 服务在内存中记录上传信息，每小时清理修改时间超过 24 小时的临时文件。服务重启或临时文件过期后请重新上传。 |

项目在 [package.json](./package.json) 中标注为 MIT。
