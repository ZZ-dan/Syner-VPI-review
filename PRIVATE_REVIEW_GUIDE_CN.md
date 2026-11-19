# Syner VPI 私有审稿软件说明

私有仓库：https://github.com/ZZ-dan/Syner-VPI-review

已发布的私有审稿预发布版本：https://github.com/ZZ-dan/Syner-VPI-review/releases/tag/0.4.3-review

仓库私有状态、附件大小及GitHub服务器SHA256已核对。私有链接只对获授权账户可见。

## 本地构建

Syner-VPI-0.4.3-review.zip包含Electron前端、Python后端代码、依赖文件及历史模型权重。保留第三方声明，未代选开源许可证。真实CT、mask、study state、病例级输入和结果、截图以及validation/runtime树已排除；真实病例按钮与接口已禁用，默认缓存隔离到SynerVPI-review。原E盘目录未修改。最终归档校验值见外部SHA256SUMS.txt。

## 模型与论文版本差异

legacy CT实现label1_v3_541VPI的配置记录fit_N=1505，Syner仅以四个基概率进行nested-OOF融合，logistic C=0.1，Pleural-Aware还使用ResNet嵌入；这些设置不同于稿件描述。K40数值输入实现的full_model训练n=3057，提供full_refit、five_fold_mean、oof_replay，元数据明确为探索性全数据联合开发，不是独立外部验证。

两条软件路径均不能当作论文冻结最终模型的完整部署。正式用于复现论文前，需要核对并换入对应模型、预处理和推理实现。本包仅供研究演示与软件审阅。current_ct_classifier_available=False仅针对K40路径，不代表整个软件没有CT功能。

## 依赖和已完成检查

需要另备64位Python 3.12及requirements-offline.txt所列影像依赖，通过Select Python选择解释器。软件不自带完整Python环境，不能称为解压即完全独立运行。

Python/JavaScript语法、本地服务启动、API状态和合成K40推理检查通过；真实病例API返回404。CT推理、干净机器安装及桌面GUI未测试。检查结果见SMOKE_TEST.json；这些检查不等于复现论文性能。

## 审稿访问

私有仓库只对获授权账户可见。待期刊明确访问方式后，作者可提供离线去敏包或按期刊要求安排访问。将来公开发布及Zenodo DOI需要另行设置；当前未分配DOI。
