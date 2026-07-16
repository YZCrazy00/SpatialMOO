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
