# ChatGPT 实用项目清单

整理日期：2026-12-13。收录实际案例、演示或教程；本清单没有实测所有示例，也没有把参考作品当作自制或开源项目。下方提示词是根据来源另写的复刻起点，不是原作者的提示词。

- **普通 ChatGPT**：适合先做分析、表格、图片和小型原型。
- **ChatGPT Work／Codex／Sites**：适合多文件开发、做可测试的工具；本地权限、部署和发布分别确认。
- **OpenAI API**：适合需要让模型在应用里持续工作的场景；原型可先用模拟数据，真正接入前核对成本、内容留存和密钥管理。

**建议先做**：网店订单与退款周报 → 软件安装服务交付看板 → 服务项目展示和预约页。顺序是先整理每天用的数据，再减少重复跟单，最后做对外展示。

| 项目 | 推荐工具与难度 | 来源类型 |
| --- | --- | --- |
| 网店订单与退款周报 | ChatGPT 数据分析｜入门 | [官方视频教学](https://openai.com/academy/data-analysis/) |
| 小店库存补货表 | ChatGPT／表格｜入门 | [真实商家案例](https://openai.com/openworks/) |
| 商品主图和详情页视觉 | ChatGPT 图像生成｜入门 | [官方视频演示](https://openai.com/business/learn/create-on-brand-visuals-with-image-generation/) |
| 现场活动／网点查询页 | ChatGPT 生成网页代码，或 Codex｜入门 | [真实项目与演示视频](https://openai.com/index/small-business-stories/) |
| 服务项目展示和预约页 | Codex／Sites｜入门到进阶 | [官方可玩演示和起始提示词](https://developers.openai.com/showcase/pli-pli) |
| 软件安装服务交付看板 | Codex／Sites｜进阶 | [官方可玩演示和起始提示词](https://developers.openai.com/showcase/event-planning-hub) |
| 服务资料搜索目录 | Codex／Sites｜进阶 | [官方工作流视频](https://academy.openai.com/public/clubs/champions-ecqup/videos/workflow-clip-streamline-team-engagement-with-codex-2026-07-09) |
| 产品报价与尺寸配置器 | Codex｜进阶 | [官方可玩演示和起始提示词](https://developers.openai.com/showcase/bay) |
| 从 CSV 提问、画图的 Web App | OpenAI API + Codex｜进阶 | [官方演示、截图、源码下载](https://developers.openai.com/showcase/facet) |
| 客户跟进简报 | ChatGPT Work／Codex｜进阶 | [官方工作流视频](https://academy.openai.com/public/clubs/champions-ecqup/videos/workflow-clip-proactively-monitor-accounts-with-codex-2026-06-12) |
| 按城市搜索服务人员的地图 | Codex｜进阶 | [真实业务案例](https://openai.com/business/customer-stories/gondola/) |
| 从现成素材制作产品介绍演示稿 | ChatGPT Work｜入门到进阶 | [官方工作流视频](https://academy.openai.com/public/clubs/champions-ecqup/videos/recording-make-work-flow-build-bespoke-presentations-with-chatgpt-work-2026-08-13) |

## 1. 网店订单与退款周报

- **参考**：[官方视频教学](https://openai.com/academy/data-analysis/)
- **需要准备**：脱敏的订单 CSV，包含订单号、日期、金额、退款及渠道。
- **做出来是什么**：一份含汇总、趋势图和异常明细的 Excel 周报。
- **可直接复制的提示词**：读入这份 CSV，先列缺失和重复订单；把支付额、退款额和净额分开展示，按周及渠道汇总。输出可复核的 Excel，不改原始表，解释跨周退款的处理口径。
- **怎么验收**：用 10 笔样本手算核对；金额对不上时能回溯到行。

## 2. 小店库存补货表

- **参考**：[真实商家案例](https://openai.com/openworks/)
- **需要准备**：SKU、现存数量、近期销量和补货周期。
- **做出来是什么**：低库存清单、建议补货量和缺数据提示。
- **可直接复制的提示词**：用虚构数据建立库存表，把日均销量、供应周期、安全库存做成可修改字段。数据不全就标记待确认，不自动向供应商下单。
- **怎么验收**：用畅销、零销量和缺字段三类 SKU 验证；补货公式可见。

## 3. 商品主图和详情页视觉

- **参考**：[官方视频演示](https://openai.com/business/learn/create-on-brand-visuals-with-image-generation/)
- **需要准备**：自有实拍图、品牌配色、经确认的规格及文案。
- **做出来是什么**：一版 1:1 主图和一版竖屏说明图。
- **可直接复制的提示词**：保留商品外形、颜色和配件数量，只改背景、构图和光线。用我提供的卖点；不要加销量、评价、认证或未给出的价格。分别给两版排版。
- **怎么验收**：与实拍对比造型和颜色；中文、尺寸、价格逐字检查，不准用生成图代替规格证据。

## 4. 现场活动／网点查询页

- **参考**：[真实项目与演示视频](https://openai.com/index/small-business-stories/)
- **需要准备**：地点清单、开放日期、城市及地图链接。
- **做出来是什么**：一个可按城市和日期查找地点的手机端页面。
- **可直接复制的提示词**：参考市集查询案例，做静态网页；数据独立保存在 locations.json。支持按城市和日期筛选、无结果提示和地图跳转，不请求访客定位。
- **怎么验收**：用 5 个地点测试组合筛选；在窄屏上不用横向滚动。

## 5. 服务项目展示和预约页

- **参考**：[官方可玩演示和起始提示词](https://developers.openai.com/showcase/pli-pli)
- **需要准备**：合规服务项目、公示价格、常见问题和预约方式。
- **做出来是什么**：一个展示套餐、服务范围、预约方式的落地页。
- **可直接复制的提示词**：做移动端优先的服务介绍页，只用我给的价格，先把预约按钮连到已核实的联系入口。原型不收款、不伪造表单成功提示。
- **怎么验收**：核对 375px 窄屏、键盘操作和按钮跳转；未接后端时，不显示「预约成功」。

## 6. 软件安装服务交付看板

- **参考**：[官方可玩演示和起始提示词](https://developers.openai.com/showcase/event-planning-hub)
- **需要准备**：虚构的订单号、预约时间、设备类型、阶段、验收时间。
- **做出来是什么**：一块能按状态筛选的预约与交付看板。
- **可直接复制的提示词**：把活动 Hub 的状态管理改成安装交付看板：待约、已约、安装中、客户验收、完成。支持导出脱敏 CSV。第一版用模拟数据，不连接真实订单和客户信息。
- **怎么验收**：新增、修改与重开页面后验证状态保持；导出不含客户联系方式或凭据。

## 7. 服务资料搜索目录

- **参考**：[官方工作流视频](https://academy.openai.com/public/clubs/champions-ecqup/videos/workflow-clip-streamline-team-engagement-with-codex-2026-07-09)
- **需要准备**：获准分享的教程、FAQ 和链接清单。
- **做出来是什么**：可搜索的资料卡片、分类、维护说明。
- **可直接复制的提示词**：用 Markdown 或 JSON 做内容源，搭一个可搜索目录。每条有标题、适用系统、来源和核对日期。先做本地版，不接需要登录的数据源。
- **怎么验收**：测试中文关键词、空结果和不完整链接；不把内部链接当公网页面。

## 8. 产品报价与尺寸配置器

- **参考**：[官方可玩演示和起始提示词](https://developers.openai.com/showcase/bay)
- **需要准备**：尺寸区间、规格表和收费规则。
- **做出来是什么**：一个可修改规格并立即计算报价的网页工具。
- **可直接复制的提示词**：做可配置报价页；尺寸用统一单位，价格从独立 JSON 读取。用明确规则计算总价，不在运行时调用 AI 判断价格。写出超界、空值和小数输入的测试。
- **怎么验收**：用三组手算报价对比；越界时显示错误，不悄悄替换用户输入。

## 9. 从 CSV 提问、画图的 Web App

- **参考**：[官方演示、截图、源码下载](https://developers.openai.com/showcase/facet)
- **需要准备**：合成的销售 CSV 与几条标准问题。
- **做出来是什么**：内置数据预览、自然语言提问和趋势图的轻量应用。
- **可直接复制的提示词**：做 Facet 风格的 CSV 问答；用确定性代码计算汇总，模型只生成结构化分析请求和解释。限制文件大小，API 密钥仅放服务端，遇到缺列先说明。
- **怎么验收**：预设 5 道能手算的问题；校验缺列、非法文件、空表、超限和数据清理。

## 10. 客户跟进简报

- **参考**：[官方工作流视频](https://academy.openai.com/public/clubs/champions-ecqup/videos/workflow-clip-proactively-monitor-accounts-with-codex-2026-06-12)
- **需要准备**：脱敏的接单、沟通和阶段记录。
- **做出来是什么**：需人工确认的待跟进清单，附来源和原因。
- **可直接复制的提示词**：以 CSV 的更新时间和状态生成待跟进简报。每条结论附对应记录编号，事实与建议分开。先仅做报告，不发消息、不改 CRM。
- **怎么验收**：同一输入重复运行不产生重复事项；日期、客户状态与源数据一致。

## 11. 按城市搜索服务人员的地图

- **参考**：[真实业务案例](https://openai.com/business/customer-stories/gondola/)
- **需要准备**：已授权公开的服务条目、城市和标签。
- **做出来是什么**：从现有清单生成按地区可搜索的地图或列表。
- **可直接复制的提示词**：先做城市列表和关键词搜索；只展示有公开授权的业务信息。地图可选，没有坐标时不编造位置，不展示私人地址。
- **怎么验收**：同名城市可区分；地图关闭时搜索仍能用；结果链接可追溯。

## 12. 从现成素材制作产品介绍演示稿

- **参考**：[官方工作流视频](https://academy.openai.com/public/clubs/champions-ecqup/videos/recording-make-work-flow-build-bespoke-presentations-with-chatgpt-work-2026-08-13)
- **需要准备**：已审核的截图、要点与品牌素材。
- **做出来是什么**：一份可编辑的演示稿：痛点、方案、实际操作、下一步。
- **可直接复制的提示词**：用我提供的材料做 6 页演示稿，每页只讲一件事。用实际截图展示操作，缺素材就列占位说明，不编客户评价、数据或承诺。
- **怎么验收**：检查版面、字体、截图清晰度和事实；导出后逐页预览。

## 通用复刻流程

1. 先定义最小成品：一页、一个表格或一个脚本；提供 5–10 条虚构样例和预期输出。
2. 让模型先做初版，再用正常、空值和异常案例分别验证；重要金额手算一次。
3. 上线前检查数据权限、许可证、密钥位置和回滚方法。不要把订单、聊天记录、API 密钥或客户资料提交到仓库。没有明确许可证的参考项目只链接，不复制其代码或素材。
