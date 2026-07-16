# SpatialMOO

SpatialMOO is a desktop platform for geospatial research and multi-objective optimization. It helps researchers organize spatial data, configure research scenarios, run optimization algorithms, compare candidate solutions, and export scientific results.

The software can be used for land-use optimization, ecological conservation, resource allocation, spatial planning, facility location, network optimization, and other spatial decision problems. Its architecture is independent of any fixed study area, number of spatial units, data resolution, or number of objectives.

## Main Features

### 1. Project and Scenario Management

- Create, open, save, and manage research projects.
- Define multiple research scenarios within a single project.
- Configure objectives, constraints, algorithm parameters, spatial parameters, and data sources separately.
- Manage and compare scenario configurations and results independently.
- Check project readiness before execution to prevent runs with missing critical inputs.

### 2. Geospatial Data Support

SpatialMOO supports common geospatial and research data formats, including:

- GeoTIFF raster data;
- Shapefile vector data;
- GeoPackage;
- GeoJSON;
- Tabular data;
- Spatial-unit data;
- Network and node-edge data.

Core capabilities include:

- Data import and export;
- Coordinate reference system detection and transformation;
- Raster, vector, and attribute-data management;
- Mask, spatial extent, and data-role configuration;
- Data integrity and path validation;
- Support for Unicode, spaces, and long paths.

### 3. Multi-Objective Optimization

The platform provides multi-objective optimization capabilities, including:

- NSGA-II;
- NSGA-III;
- Spatial multi-objective optimization methods;
- SPG-NSGA-III;
- Reference directions, non-dominated sorting, and solution-set management;
- Parallel execution with multiple workers;
- Reproducible random seeds;
- Pause, resume, and cancel operations;
- Checkpoint save and recovery;
- Resource budgets and runtime monitoring.

### 4. Objective and Constraint Configuration

- Use multiple objectives in the same optimization task.
- Support both maximization and minimization objectives.
- Support hard and soft constraints.
- Validate objective parameters, units, and data sources.
- Use built-in evaluators.
- Integrate custom scientific evaluation models through external programs or plugins.
- Support single-candidate and batch evaluation.
- Support multiple fidelity levels such as Quick, Standard, and Exact.

SpatialMOO blocks formal execution when an evaluator is missing required data, parameters, units, or model settings. This prevents the generation of scientifically unreliable or uninterpretable results.

### 5. Spatial Optimization

- Support raster, spatial-unit, network, and mixed spatial representations.
- Support adjacency relationships and spatial constraints.
- Support patch, connectivity, and spatial-structure operations.
- Support land-use transition matrices and spatial rules.
- Support spatial partitioning, halo regions, and tiled tasks.
- Support different spatial scales and arbitrary numbers of spatial units.

### 6. Scheduling and Runtime Reliability

- Schedule tasks across one or more workers.
- Support batch evaluation and external evaluator processes.
- Handle timeouts, cancellation, crashes, and diagnostic reporting.
- Cache evaluation results and avoid unnecessary repeated computation.
- Use Single-Flight execution to prevent duplicate work.
- Monitor CPU, memory, disk, and managed external processes.
- Report progress, estimated remaining time, and diagnostic logs.
- Resume interrupted runs from checkpoints.

### 7. Result Analysis and Decision Support

- Inspect Pareto solution sets and candidate solutions.
- Compare trade-offs across multiple objectives.
- Calculate and display multi-objective quality indicators.
- Perform scenario comparison, sensitivity analysis, and decision filtering.
- Inspect spatial outputs for candidate solutions.
- Store Result, Analysis, and Decision artifacts.
- Verify formal results using integrity checks and scientific fingerprints.
- Preserve reproducibility and scientific provenance.

### 8. Result Export

SpatialMOO can export:

- CSV;
- JSON;
- JSONL;
- GeoJSON;
- GeoTIFF;
- Shapefile;
- GeoPackage;
- Graph CSV;
- GraphML;
- Portable raster result bundles;
- Analysis and decision outputs;
- Reproducibility metadata and checksum manifests.

Export operations use integrity validation and atomic commit mechanisms to reduce the risk of incomplete or partially written results.

### 9. Plugins and External Models

- Integrate external scientific evaluators.
- Run Python, C++, or other executables as isolated processes.
- Support validation, single evaluation, and batch evaluation workflows.
- Support capability descriptions, version checks, and input validation.
- Handle timeouts, cancellation, standard output, and error output.
- Record plugin fingerprints and execution environments.
- Keep user plugins separate from built-in plugins.

### 10. GIS Runtime

The application package includes the required GIS runtime. Users do not need to install GDAL or PROJ separately.

- GIS functionality is enabled by default.
- GIS can be disabled or re-enabled from the application settings.
- Disabling GIS does not prevent non-GIS workflows.
- A GIS self-test can verify runtime files, coordinate transformations, and common format I/O.
- GIS components are initialized on demand instead of being loaded unconditionally at startup.

## Quick Start

1. Start SpatialMOO.
2. Create a new project.
3. Import the required spatial or tabular data.
4. Create a research scenario.
5. Configure objectives, constraints, and evaluators.
6. Configure algorithm and spatial parameters.
7. Run the project readiness check.
8. Start the optimization run.
9. Inspect the Pareto set and spatial candidate solutions.
10. Export analysis, decision, and geospatial outputs.

## Important Notes

- Back up important projects regularly.
- Do not manually remove or modify runtime libraries, plugins, or GIS data files inside the application directory.
- The software may refuse to run when required data, parameters, units, or evaluator settings are missing. This is an intentional scientific-integrity safeguard.
- Only use external plugins and evaluators from trusted sources.
- Results used in publications, planning, or engineering decisions should be reviewed together with the original data, parameter settings, and independent validation methods.

## System Requirements

- Windows 10 or Windows 11;
- 64-bit operating system;
- Sufficient memory and available disk space;
- Large raster datasets, many scenarios, or long optimization runs may require additional CPU, memory, and storage resources.

## Software Scope

SpatialMOO is a general-purpose platform for spatial multi-objective optimization and geospatial research. It is not restricted to a particular region, administrative level, spatial resolution, number of objectives, or application domain. Researchers can construct different optimization tasks using their own data, evaluators, and constraints.


# SpatialMOO

SpatialMOO 是一套面向地理空间研究与多目标优化的桌面软件平台。它用于组织空间数据、配置研究情景、运行多目标优化算法，并对候选方案进行分析、比较与导出。

软件适用于土地利用优化、生态保护、资源配置、空间规划、设施选址、网络优化及其他空间决策问题。平台采用通用化设计，不绑定固定研究区域、空间单元数量、数据分辨率或目标数量。

## 主要功能

### 1. 项目与情景管理

- 创建、打开、保存和管理研究项目。
- 在同一项目中建立多个研究情景。
- 分别配置目标、约束、算法参数、空间参数和数据来源。
- 对不同情景的配置与结果进行独立管理和比较。
- 在运行前检查项目完整性，避免因关键数据或参数缺失而产生无效结果。

### 2. 地理空间数据支持

软件可处理常见地理空间与研究数据，包括：

- GeoTIFF 栅格数据；
- Shapefile 矢量数据；
- GeoPackage；
- GeoJSON；
- 表格数据；
- 空间单元数据；
- 网络与节点—边结构数据。

主要能力包括：

- 数据导入与导出；
- 坐标参考系统识别与转换；
- 栅格、矢量和属性数据管理；
- 掩膜、空间范围和数据角色配置；
- 数据完整性与路径检查；
- 中文、空格及较长路径支持。

### 3. 多目标优化算法

平台提供多目标优化能力，包括：

- NSGA-II；
- NSGA-III；
- 面向空间问题的多目标优化方法；
- SPG-NSGA-III；
- 参考方向、非支配排序和解集维护；
- 多 Worker 并行计算；
- 可重复随机种子；
- 运行暂停、继续和取消；
- 检查点保存与恢复；
- 资源预算和运行状态监控。

### 4. 目标与约束配置

- 支持多个优化目标同时参与计算。
- 支持最大化和最小化目标。
- 支持硬约束与软约束。
- 支持目标参数、单位和数据来源检查。
- 支持内置评价器。
- 支持通过外部程序或插件接入自定义科学评价模型。
- 支持单候选评价与批量评价。
- 支持 Quick、Standard 和 Exact 等不同评价精度。

当评价器缺少数据、参数、单位或模型配置时，软件会阻止正式运行，避免生成无法解释或不可靠的科研结果。

### 5. 空间优化能力

- 支持栅格、空间单元、网络及混合空间表示。
- 支持空间邻接关系和空间约束。
- 支持斑块、连通性和空间结构相关操作。
- 支持土地利用转换矩阵与空间规则。
- 支持空间分区、Halo 区域和分块任务。
- 支持不同空间尺度和不同数量的空间单元。

### 6. 运行调度与稳定性

- 支持一个或多个 Worker 的并行任务调度。
- 支持批量评价和外部评价进程。
- 支持超时、取消、异常退出和错误诊断。
- 支持评价缓存与重复计算消除。
- 支持 Single-Flight，避免相同任务被重复执行。
- 支持内存、CPU、磁盘和外部进程状态监控。
- 支持运行进度、预计剩余时间和诊断日志。
- 支持中断后从检查点继续运行。

### 7. 结果分析与决策支持

- 查看 Pareto 解集和候选方案。
- 比较多个目标之间的权衡关系。
- 计算和展示多目标质量指标。
- 进行情景比较、敏感性分析和决策筛选。
- 查看候选方案的空间结果。
- 保存 Result、Analysis 和 Decision 成果。
- 对正式结果执行完整性与指纹校验。
- 支持结果复现和科学记录。

### 8. 成果导出

软件可导出：

- CSV；
- JSON；
- JSONL；
- GeoJSON；
- GeoTIFF；
- Shapefile；
- GeoPackage；
- 图结构 CSV；
- GraphML；
- 便携式栅格成果包；
- 分析与决策结果；
- 可复现研究信息和校验清单。

导出过程采用完整性检查和原子提交机制，降低成果不完整或写入中断的风险。

### 9. 插件与外部模型

- 支持外部科学评价器。
- 支持独立进程执行 Python、C++ 或其他程序。
- 支持验证、单候选评价和批量评价流程。
- 支持插件能力描述、版本检查和输入验证。
- 支持执行超时、取消、标准输出和错误输出记录。
- 支持插件指纹与运行环境记录。
- 用户插件与内置插件分离管理。

### 10. GIS 运行时

软件包内置所需 GIS 运行时，无需用户单独安装 GDAL 或 PROJ。

- GIS 功能默认启用。
- 用户可在软件设置中关闭或重新启用 GIS。
- 关闭 GIS 不影响非 GIS 工作流。
- 可执行 GIS 自检，检查运行时、坐标转换和常见格式读写状态。
- GIS 功能采用按需初始化，普通启动不会无条件加载全部 GIS 模块。

## 快速开始

1. 启动 SpatialMOO。
2. 创建一个新项目。
3. 导入研究所需的空间数据或表格数据。
4. 创建研究情景。
5. 配置优化目标、约束和评价器。
6. 配置算法参数与空间参数。
7. 运行项目完整性检查。
8. 启动优化任务。
9. 在结果页面查看 Pareto 解集和空间方案。
10. 将分析、决策和地理空间成果导出到指定目录。

## 使用注意事项

- 重要项目应定期备份。
- 不要直接修改程序目录中的运行库、插件或 GIS 数据文件。
- 在缺少数据、参数、单位或评价器配置时，软件可能拒绝运行，这是正常的科研完整性保护行为。
- 外部插件和评价器应来自可信来源。
- 对论文、规划或工程决策中的关键结果，应结合原始数据、参数设置和独立方法进行复核。

## 运行环境

- Windows 10 或 Windows 11；
- 64 位操作系统；
- 建议使用足够的内存和可用磁盘空间；
- 大型栅格、多情景或高代数任务可能需要更高的 CPU、内存和存储资源。

## 软件定位

SpatialMOO 是通用空间多目标优化与地理研究平台，不限定具体地区、行政级别、空间分辨率、目标数量或应用主题。研究者可以根据自己的数据、评价模型和约束条件构建不同类型的空间优化任务。
