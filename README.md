# SpatialMOO

**Spatial Multi-Objective Optimization Platform**  
**空间多目标优化科研平台**

[中文](#中文说明) · [English](#english)

---

## 界面预览 / Interface Preview

### 项目总览 / Dashboard

![SpatialMOO Dashboard](docs/images/dashboard.png)

### 空间数据管理 / Spatial Data Management

![SpatialMOO Project Data](docs/images/project-data.png)

### 模型与目标配置 / Model and Objective Configuration

![SpatialMOO Model Configuration](docs/images/model-configuration.png)

### 运行监控 / Run Monitoring

![SpatialMOO Run Monitor](docs/images/run-monitor.png)

### 结果分析 / Result Analysis

![SpatialMOO Result Analysis](docs/images/result-analysis.png)

---

# 中文说明

## 软件简介

SpatialMOO 是一套面向地理空间研究与多目标优化的桌面软件平台。它用于组织研究数据、建立情景、配置目标与约束、运行多目标优化算法，并对候选方案进行分析、比较和导出。

平台采用通用化设计，不绑定固定地区、行政级别、空间单元数量、栅格分辨率、目标数量或研究主题。用户可以根据自己的数据、评价模型和约束条件构建不同类型的空间优化任务。

## 主要功能

### 项目与情景管理

- 创建、打开、保存和管理研究项目。
- 在同一项目中建立多个独立情景。
- 配置目标、约束、转移规则、空间参数和算法参数。
- 导入、导出、复制和比较情景。
- 在运行前检查项目与情景是否具备完整数据和参数。

### 地理空间数据支持

支持常见地理空间和研究数据，包括：

- GeoTIFF；
- Shapefile；
- GeoPackage；
- GeoJSON；
- 表格数据；
- 空间单元数据；
- 网络与节点—边数据。

主要数据能力包括：

- 数据导入与导出；
- 坐标参考系统识别和转换；
- 栅格、矢量与属性数据管理；
- 数据角色、空间范围和掩膜配置；
- 数据路径、完整性和空间元数据检查；
- 中文、空格和较长路径支持。

### 多目标优化算法

平台提供：

- NSGA-II；
- NSGA-III；
- SPG-NSGA-III；
- 面向空间问题的多目标优化方法；
- 非支配排序和参考方向；
- 多 Worker 并行计算；
- 可重复随机种子；
- 暂停、继续和取消；
- 检查点保存与恢复；
- 资源预算、缓存和运行监控。

### 目标、约束与评价器

- 支持多个目标同时参与优化。
- 支持最大化和最小化目标。
- 支持硬约束与软约束。
- 检查目标参数、单位和数据来源。
- 提供内置科学评价器。
- 支持通过独立程序或插件接入外部评价模型。
- 支持单候选评价和批量评价。
- 支持不同评价精度与缓存复用。

当评价器缺少必要数据、参数、单位或模型设置时，软件会阻止正式运行，避免生成无法解释或不可靠的科研结果。

### 空间优化

- 支持栅格、空间单元、网络及混合空间表示。
- 支持邻接关系、空间约束和空间结构规则。
- 支持斑块、连通性、紧凑度和破碎化相关参数。
- 支持土地利用转换矩阵和空间规则。
- 支持空间分区、分块任务和 Halo 区域。
- 支持不同空间尺度和任意数量的空间单元。

### 运行调度与监控

- 支持多 Worker 任务调度。
- 支持外部评价进程和批量评价。
- 支持超时、取消、异常退出和错误诊断。
- 支持评价缓存和重复计算消除。
- 支持 CPU、内存、磁盘、队列和外部进程监控。
- 显示运行进度、当前阶段和预计剩余时间。
- 支持中断后从检查点继续运行。
- 支持导出运行遥测与诊断信息。

### 结果分析与决策支持

- 查看 Pareto 解集和候选方案。
- 比较多个目标之间的权衡关系。
- 计算多目标质量指标。
- 进行情景比较和敏感性分析。
- 支持权重、排序和多准则决策。
- 查看候选方案的空间结果。
- 保存 Result、Analysis 和 Decision 成果。
- 使用完整性校验和科学指纹验证结果。
- 保存可复现信息和研究记录。

### 成果导出

支持导出：

- CSV；
- JSON；
- JSONL；
- GeoJSON；
- GeoTIFF；
- Shapefile；
- GeoPackage；
- GraphML；
- 图结构 CSV；
- 栅格成果包；
- 分析与决策结果；
- 校验清单和可复现信息。

导出过程采用完整性检查和原子提交机制，降低成果不完整或写入中断的风险。

### 插件与外部模型

- 支持外部科学评价器。
- 支持运行 Python、C++ 或其他独立程序。
- 支持输入验证、单次评价和批量评价。
- 支持插件能力、版本和兼容性检查。
- 支持超时、取消、标准输出和错误输出记录。
- 记录插件指纹与运行环境。
- 用户插件与内置插件分离管理。

### GIS 运行时

软件包内置所需 GIS 运行时，用户无需单独安装 GDAL 或 PROJ。

- GIS 默认启用。
- 可在设置中关闭或重新启用 GIS。
- 关闭 GIS 后，非 GIS 工作流仍可使用。
- GIS 自检可检查坐标转换和常见格式读写。
- GIS 组件按需初始化，不会在普通启动时无条件加载。

## 快速开始

1. 启动 SpatialMOO。
2. 创建新项目。
3. 导入所需空间数据或表格数据。
4. 创建研究情景。
5. 配置优化目标、约束和评价器。
6. 配置算法参数与空间参数。
7. 运行完整性检查。
8. 启动优化任务。
9. 查看 Pareto 解集与空间方案。
10. 导出分析、决策和地理空间成果。

## 使用注意事项

- 重要项目应定期备份。
- 不要随意删除或修改程序目录中的 DLL、插件及 GIS 数据文件。
- 缺少必要数据或参数时，软件拒绝运行属于正常的科研完整性保护。
- 外部插件和评价器应来自可信来源。
- 用于论文、规划或工程决策的关键结果，应结合原始数据、参数设置和独立方法复核。

## 运行环境

- Windows 10 或 Windows 11；
- 64 位操作系统；
- 建议准备足够的内存和可用磁盘空间；
- 大型栅格、多情景或长时间优化任务需要更多 CPU、内存和存储资源。

---

# English

## Overview

SpatialMOO is a desktop platform for geospatial research and multi-objective optimization. It helps researchers organize data, create scenarios, configure objectives and constraints, run optimization algorithms, compare candidate solutions, and export scientific results.

The platform is designed to remain independent of any fixed region, administrative level, number of spatial units, raster resolution, number of objectives, or application domain. Researchers can build different optimization tasks using their own data, evaluation models, and constraints.

## Main Features

### Project and Scenario Management

- Create, open, save, and manage research projects.
- Define multiple independent scenarios within a project.
- Configure objectives, constraints, transition rules, spatial parameters, and algorithm parameters.
- Import, export, copy, and compare scenarios.
- Check project and scenario readiness before execution.

### Geospatial Data Support

Supported data types include:

- GeoTIFF;
- Shapefile;
- GeoPackage;
- GeoJSON;
- Tabular data;
- Spatial-unit data;
- Network and node-edge data.

Core capabilities include:

- Data import and export;
- Coordinate reference system detection and transformation;
- Raster, vector, and attribute-data management;
- Data-role, spatial-extent, and mask configuration;
- Path, integrity, and spatial-metadata validation;
- Support for Unicode, spaces, and long paths.

### Multi-Objective Optimization

SpatialMOO provides:

- NSGA-II;
- NSGA-III;
- SPG-NSGA-III;
- Spatial multi-objective optimization methods;
- Non-dominated sorting and reference directions;
- Parallel execution with multiple workers;
- Reproducible random seeds;
- Pause, resume, and cancel operations;
- Checkpoint save and recovery;
- Resource budgets, caching, and runtime monitoring.

### Objectives, Constraints, and Evaluators

- Use multiple objectives in one optimization task.
- Support maximization and minimization.
- Support hard and soft constraints.
- Validate objective parameters, units, and data sources.
- Use built-in scientific evaluators.
- Integrate external evaluation models through executables or plugins.
- Support single-candidate and batch evaluation.
- Support multiple fidelity levels and evaluation caching.

SpatialMOO blocks formal execution when required evaluator data, parameters, units, or model settings are missing. This prevents the production of scientifically unreliable results.

### Spatial Optimization

- Support raster, spatial-unit, network, and mixed representations.
- Support adjacency, spatial constraints, and structural rules.
- Support patch, connectivity, compactness, and fragmentation parameters.
- Support land-use transition matrices and spatial rules.
- Support spatial partitioning, tiled tasks, and halo regions.
- Support different spatial scales and arbitrary numbers of spatial units.

### Scheduling and Monitoring

- Schedule work across multiple workers.
- Support external evaluator processes and batch evaluation.
- Handle timeouts, cancellation, crashes, and diagnostics.
- Cache evaluation results and avoid duplicate computation.
- Monitor CPU, memory, disk, queues, and managed processes.
- Report progress, current stage, and estimated remaining time.
- Resume interrupted runs from checkpoints.
- Export runtime telemetry and diagnostic information.

### Result Analysis and Decision Support

- Inspect Pareto solution sets and candidate solutions.
- Compare trade-offs among objectives.
- Calculate multi-objective quality indicators.
- Perform scenario comparison and sensitivity analysis.
- Support weighting, ranking, and multi-criteria decision methods.
- Inspect spatial outputs for candidate solutions.
- Store Result, Analysis, and Decision artifacts.
- Validate outputs using integrity checks and scientific fingerprints.
- Preserve reproducibility metadata and research records.

### Result Export

Supported export formats include:

- CSV;
- JSON;
- JSONL;
- GeoJSON;
- GeoTIFF;
- Shapefile;
- GeoPackage;
- GraphML;
- Graph CSV;
- Raster result bundles;
- Analysis and decision outputs;
- Checksum manifests and reproducibility metadata.

Export operations use integrity validation and atomic commit mechanisms to reduce the risk of incomplete results.

### Plugins and External Models

- Integrate external scientific evaluators.
- Run Python, C++, or other executables.
- Support input validation, single evaluation, and batch evaluation.
- Check plugin capabilities, versions, and compatibility.
- Handle timeout, cancellation, standard output, and error output.
- Record plugin fingerprints and execution environments.
- Keep user plugins separate from built-in plugins.

### GIS Runtime

The application package includes the required GIS runtime. Users do not need to install GDAL or PROJ separately.

- GIS is enabled by default.
- GIS can be disabled or re-enabled in Settings.
- Non-GIS workflows remain available when GIS is disabled.
- The GIS self-test checks coordinate transformation and common format I/O.
- GIS components are initialized on demand rather than unconditionally at startup.

## Quick Start

1. Start SpatialMOO.
2. Create a new project.
3. Import the required spatial or tabular data.
4. Create a research scenario.
5. Configure objectives, constraints, and evaluators.
6. Configure algorithm and spatial parameters.
7. Run the readiness check.
8. Start the optimization task.
9. Inspect the Pareto set and spatial solutions.
10. Export analysis, decision, and geospatial outputs.

## Important Notes

- Back up important projects regularly.
- Do not remove or modify DLLs, plugins, or GIS data files in the application directory.
- Refusal to run with missing data or parameters is an intentional scientific-integrity safeguard.
- Use external plugins and evaluators only from trusted sources.
- Results used in publications, planning, or engineering decisions should be reviewed together with the original data, parameter settings, and independent validation methods.

## System Requirements

- Windows 10 or Windows 11;
- 64-bit operating system;
- Sufficient memory and available disk space;
- Large raster datasets, multiple scenarios, or long optimization runs may require additional CPU, memory, and storage resources.
