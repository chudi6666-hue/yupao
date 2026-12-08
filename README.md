在鱼泡直聘网页版 （www.yupao.com） 批量投递简历的 Tampermonkey 用户脚本。基于 muyuniao 的《Boss/猎聘/智联/前程无忧 自动投递助手》二次开发，在原脚本的多平台适配器框架上新增鱼泡直聘平台支持。
<img width="497" height="764" alt="ScreenShot_2026-12-08_163053_871" src="https://github.com/user-attachments/assets/5f32a293-1ded-48d3-b508-06200351ea23" />

## 功能

- **分栏列表页直接投递**：在 `/zhaogong/` 列表页点开职位卡片，自动点「发送简历」，识别 ant-design 成功弹窗判定结果
- **「免费聊」等同投递**：只有聊一聊入口的岗位自动发开场白（`您好，还在招人吗，期望跟您进一步沟通岗位内容~`），按成功计数
- **无响应兜底**：点「发送简历」12 秒无任何反馈自动改点「免费聊」；连续两个岗位双按钮都点不动则停机提示刷新
- **四组筛选按「或」语义**：工作名包含 / 工作名排除 / 内容包含 / 工作内容排除，包含侧任一组命中即投递，排除侧任一组命中即跳过
- **月薪过滤**：按 k/月 区间过滤
- **防空转与防重复**：随机 4–10 秒间隔、每日 150 上限、30 天内不重复投递同一岗位
- **面板可折叠**，实时显示扫描 / 匹配 / 成功 / 跳过 / 失败计数与运行日志

## 安装

1. 浏览器安装 [Tampermonkey](https://www.tampermonkey.net/) 扩展
2. 直接安装 [点击直达](https://greasyfork.org/zh-CN/scripts/609733-boss-%E7%8C%8E%E8%81%98-%E6%99%BA%E8%81%94-%E5%89%8D%E7%A8%8B%E6%97%A0%E5%BF%A7-%E9%B1%BC%E6%B3%A1-%E8%87%AA%E5%8A%A8%E6%8A%95%E9%80%92%E5%8A%A9%E6%89%8B) 脚本
3. 直接安装打不开的可以打开本仓库的 `Boss-猎聘-智联-前程无忧-鱼泡 自动投递助手-0.2.19.user.js`，点 Raw，Tampermonkey 会弹出安装页
4. 打开鱼泡列表页（如 `https://www.yupao.com/zhaogong/a76_rmgz/`），右下角出现面板即为加载成功
5. 在面板里填好四组筛选标签与月薪区间，点「开始」
6. 备用 [下载js文件](https://raw.githubusercontent.com/chudi6666-hue/yupao/refs/heads/main/Boss-%E7%8C%8E%E8%81%98-%E6%99%BA%E8%81%94-%E5%89%8D%E7%A8%8B%E6%97%A0%E5%BF%A7-%E9%B1%BC%E6%B3%A1%20%E8%87%AA%E5%8A%A8%E6%8A%95%E9%80%92%E5%8A%A9%E6%89%8B-0.2.19.user.js) 
## 使用说明!
<img width="2553" height="1273" alt="自动投递助手" src="https://github.com/user-attachments/assets/d67bd9c8-ac0e-46f3-8097-2959add26424" />


- 只在**列表页**运行，详情页不投递
- 筛选标签在输入框里回车添加，点标签上的 × 删除
- 「包含」类条件任一命中即通过；「排除」类条件任一命中即跳过；某组留空视为不参与
-打开首页点首页旁边的职位-支持关键词和岗位筛选

## 版本记录

| 版本 | 变更 |
| --- | --- |
| 0.2.19 | 面板去掉「仅在线招聘者」，鱼泡暂不支持 |
| 0.2.18 | 筛选改为「或」语义：包含两组任一命中即投，排除两组任一命中即跳过 |
| 0.2.17 | 适配鱼泡 ant-design 成功弹窗；12 秒无响应自动转「免费聊」；连续卡死停机 |
| 0.2.16 及更早 | 鱼泡适配器初版、分栏页内投递、聊天抽屉开关 |

## 免责声明

仅供个人求职提效使用。请遵守鱼泡直聘的用户协议，控制投递频率；因高频投递导致的账号限制由使用者自行承担。

## 致谢

- 原始脚本作者：[muyuniao] (https://greasyfork.org/)
- 鱼泡适配与后续迭代：本项目维护者 
<img width="820" height="1031" alt="赞助" src="https://github.com/user-attachments/assets/e8dbf3e5-cda2-4c85-892f-fd9cdad0b6c2" />

<img width="1080" height="1105" alt="联系作者" src="https://github.com/user-attachments/assets/822d27c7-4448-49d1-9ba3-c37f110f42c2" />

