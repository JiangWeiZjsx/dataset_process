# 化工过程数据集索引

本目录汇总了用于**过程监测、故障检测与诊断（FDD）、时间序列异常检测（TSAD）**的多套化工过程数据。

| 数据集 | 数据性质 | 研究对象 | 参考文献/下载地址 |
| --- | --- | --- | --- |
| NoBOOM | 实验室、中试、工业 | 间歇精馏、连续精馏、真实工业过程 | |
| Tennessee Eastman Process (TEP) | 全流程仿真 | 间歇反应过程 | |
| CSTHSimulation | 仿真 | 连续搅拌釜加热器 | |
| 三相流数据 | 实验 | Cranfield 多相流实验装置 |  |

注意：数据集更新不及时，请到源地址进行下载。

# NoBOOM

NoBOOM（“No Big Outage Or Mishap”）是面向化工过程异常检测的真实世界数据集集合，包含实验室批式蒸馏、中试连续蒸馏/反应精馏，以及 BASF 真实工业过程。

| 文件夹 | 论文简称 | 中文含义 | 实验规模 |
| --- | --- | --- | --- |
| `batch_dist_ternary_acetone+butan-1-ol+methanol` | ABM | 丙酮、正丁醇、甲醇三元间歇精馏 | 实验室 |
| `batch_dist_ternary_butan-1-ol+propan-2-ol+water` | BPW | 正丁醇、异丙醇、水三元间歇精馏 | 实验室 |
| `cont_binary_component_n_butanol` | BUT | 正丁醇与水二元连续精馏 | 中试 |
| `cont_reactive_ome` | OME | 聚甲氧基二甲醚反应精馏 | 中试 |
| `cont_single_component_water` | WAT | 单组分水连续精馏 | 中试 |
| `industry_process` | IND | BASF 真实工业生产过程 | 工业级 |

- 论文：D. Wagner, F. Hartung, J. Arweiler, et al., *NoBOOM: Chemical Process Datasets for Industrial Anomaly Detection*, NeurIPS 2025 Datasets & Benchmarks Track. PDF: https://ml.cs.rptu.de/publications/2025/noboom.pdf
- 数据集：https://www.kaggle.com/datasets/faebs94/noboom-anomaly-detection-in-chemical-processes
- 数据集论文说明：
  - ABM / BPW（批式蒸馏）：*Batch Distillation Data for Developing Machine Learning Anomaly Detection Methods*，https://arxiv.org/html/2510.18075v2
  - BUT / OME / WAT（连续精馏/反应精馏）：*Experimental time series data with and without anomalies from a continuous distillation mini-plant...*，https://www.researchgate.net/publication/396712677_Experimental_time_series_data_with_and_without_anomalies_from_a_continuous_distillation_mini-plant_for_development_of_machine_learning_anomaly_detection_methods
  - IND（BASF 工业过程）：数据随 NoBOOM Kaggle 包发布，工艺细节见 NoBOOM 总论文。

# Tennessee Eastman Process（TEP）

TEP 是化工过程控制与故障诊断中最常用的**全流程仿真 benchmark**，基于 Downs & Vogel 的 Tennessee Eastman 过程，由 Braatz 等修改并发布训练/测试数据。

- 论文：J.J. Downs, E.F. Vogel, *A plant-wide industrial process control problem*, Computers and Chemical Engineering 17 (1993) 245–255. DOI: https://doi.org/10.1016/0098-1354(93)80018-I
    - 数据集：https://github.com/jkitchin/tennessee-eastman-profbraatz
- Braatz 修改版/数据说明：E.L. Russell, L.H. Chiang, R.D. Braatz, *Data-driven Techniques for Fault Detection and Diagnosis in Chemical Processes*, Springer, 2000. DOI: https://doi.org/10.1007/978-1-4471-0409-4


# CSTH

`CSTHSimulation` 是 University of Alberta 的**连续搅拌釜加热器（CSTH）** 第一性原理 Simulink 模型，由 Thornhill、Patwardhan、Shah 开发。

注意：本地模型是正常工况仿真模型，没有故障场景、没有故障标签。 正常/故障二分类来自派生的 `The CSTH Dataset`，不是本地 `.mdl` 自带的。

- 论文：N.F. Thornhill, S.C. Patwardhan, S.L. Shah, *A continuous stirred tank heater simulation model with applications*, Journal of Process Control 18 (2008) 347–360. DOI: https://doi.org/10.1016/j.jprocont.2007.07.006
    - 模型与扰动数据下载：https://zenodo.org/records/10093059
- 论文：I. Yousef, S.L. Shah, R.B. Gopaluni, *Time series representation learning via cross-domain predictive and contextual contrasting: Application to fault detection*, Engineering Applications of Artificial Intelligence 154 (2025) 110914. DOI: https://doi.org/10.1016/j.engappai.2025.110914
    - 数据集下载（Borealis）：https://doi.org/10.5683/SP3/8FXNGM
    - 代码：https://github.com/iy641/CDPCC

# 三相流数据

工业尺度多相流实验装置；设施为气/油/水三相流，但这批基准实验主要用空气+水

数据规模说明：`Training.mat`：正常工况数据；`FaultyCase1–6.mat`：16 组故障测试段（1. 空气管线堵塞；2. 水管线堵塞；3. 顶部分离器入口堵塞；4. 直接旁通；5. 段塞流；6. 2″ 管线加压。）；

- 论文：C. Ruiz-Cárcel, Y. Cao, D. Mba, L. Lao, R.T. Samuel, *Statistical process monitoring of a multiphase flow facility*, Control Engineering Practice 42 (2015) 74–88. DOI: https://doi.org/10.1016/j.conengprac.2015.04.012
    - 数据集/代码下载（MATLAB File Exchange）：https://www.mathworks.com/matlabcentral/fileexchange/50938-a-benchmark-case-for-statistical-process-monitoring-cranfield-multiphase-flow-facility
    - Kaggle 镜像：https://www.kaggle.com/datasets/afrniomelo/cranfield