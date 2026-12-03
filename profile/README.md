<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeepLinkNext/.github/main/profile/deeplink-next-dark.png">
  <img alt="DeepLink Next · AI for Science" src="https://raw.githubusercontent.com/DeepLinkNext/.github/main/profile/deeplink-next.png" width="1600">
</picture>

## 面向 AI for Science 的开放算力基座

DeepLink Next 围绕异构算力开发训练、强化学习和推理系统，也为智能体提供分布式执行和隔离运行环境。这里汇集了可运行的工程实现，你可以在昇腾上验证一次参数更新，在数学与代码任务上复现强化学习实验，或将模型部署为推理服务。

[项目官网](https://deeplinknext.github.io/)　·　[总体架构](https://deeplinknext.github.io/architecture/)　·　[技术路线图](https://deeplinknext.github.io/overview/roadmap/)

### 从项目开始

| 方向 | 仓库 | 可以从这里开始 |
| --- | --- | --- |
| 分布式训练 | [**DLTrain**](https://github.com/DeepLinkNext/DLTrain) | 在昇腾上加载 Intern-S2-Preview 35B 权重，运行训练并验证参数更新。 |
| 强化学习 | [**DLRL**](https://github.com/DeepLinkNext/DLRL) | 复现数学与代码任务的强化学习实验，查阅运行记录和跨加速器验证方法。 |
| 后训练环境 | [**DLEnv**](https://github.com/DeepLinkNext/DLEnv) | 接入训练框架，注册仿真环境，采集执行轨迹。 |
| 推理服务 | [**DLEngine**](https://github.com/DeepLinkNext/DLEngine) | 在昇腾上安装推理引擎，启动兼容 OpenAI API 的服务并测试性能。 |
| 分布式 Actor 运行时 | [**Pulsing**](https://github.com/DeepLinkNext/Pulsing) | 用 Python 创建计数器 Actor，调用方法并读取返回值。 |
| Agent 容器运行时 | [**pVisor**](https://github.com/DeepLinkNext/pVisor) | 暂存 Agent 对工作目录的修改，查看差异并选择要保留的文件。 |
