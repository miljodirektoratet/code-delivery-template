# [Project Name]-[Year]

_Please complete this README.md template according to the instructions. Make project-specific adjustments where necessary. Remove all instructions and comments when finished._

- **Norwegian title**: [Project Name]-[Year]
- **Project owner**: Norwegian Environment Agency (Miljødirektoratet)
- **Contractor**: [Contractor]
- **Delivery date**: [Delivery date]
- **Download link:** [dataleveranser.miljodirektoratet.no/nedlasting/leveranse-id](https://dataleveranser.miljodirektoratet.no/nedlasting/<leveranse-id>) _Enter the URL to the download page for the delivery in the Dataleveranse application (public deliveries only)._

Brief description of the purpose and content of the repository.

- **English**:
- **Norwegian**:

Example: "Calculation of population indices and multi-species indices in the Norwegian Breeding Bird Monitoring Programme 2026"

## 1. Contributors / Contact

- **Name**: [Name of contributor(s)]
- **Organisation**: [Name]
- **Email**: [Email]
- **Any external collaborators:**

## 2. Purpose / Background

- Brief description of the project
- Methods used
- Relevant references

## 3. Requirements / Dependencies

_Document all requirements necessary to run the analysis and reproduce the results._

- **Hardware**:
  - **OS:** [Name, version/build]
  - **Memory (RAM):** [Total GB, speed]
  - **CPU:** [Model, total cores/threads]
  - **GPU:** [Model, VRAM, driver/CUDA]
  - **Storage:** [Type, size]
  - **Performance:** _Preferably specify expected runtime or benchmark tests for the analyses._
- **Execution environment:**
  - **Container:** _Dockerfile, Docker Compose, other relevant configuration files._
  - **Local PC:** _OS and version/build, important system dependencies (e.g. GDAL), and any other dependencies required by Python/R packages._
  - **Databricks:** _Databricks Runtime version, any cluster init scripts or policy requirements._
  - **Other execution environments:** _Describe relevant configurations and system requirements._
- **Software:**
  - [Software (version ≥ x.x)]
  - _Document all required software dependencies and versions (QGIS, ArcGIS Pro, eCognition, FME, etc.)._
- **AI tools:**
  - [AI tool (model + version ≥ x.x)]
  - _Document all AI tools and versions used (ChatGPT, Claude, etc.)_
  - _All relevant instruction files (e.g., `AGENTS.md` or `CLAUDE.md`) should be included in the repo._
  - _Briefly describe how the AI tools are used (e.g., documentation, analysis, code generation)._
- **Programming languages:**
  - [Programming language (version ≥ x.x)]
  - _Document all programming languages and versions used (Python, R, SQL, etc.)._
- **Analysis environment definition:**
  - All required packages, dependencies, and versions must be specified in an environment file stored in the repository.
  - The environment file must be sufficient to reproduce the analysis environment without manually installing or specifying packages and versions.
  - `renv.lock` (_recommended for R_), `pyproject.toml` (_recommended for Python_), `environment.yml`, `pixi.toml`, or `requirements.txt`.

  **R environment:**
  - We recommend using `renv` to manage packages and dependencies.
  - Any system dependencies required to build or run packages (e.g. GDAL, PROJ, and GEOS for geospatial packages) must be documented.
  - If installing system dependencies requires specific commands, we recommend including a script (e.g. `.sh`) documenting the installation steps.
  - R version must be >4.4.

  **Python environment:**
  - We recommend using `uv` as the package manager and defining the environment in `pyproject.toml`.
  - If conda support is needed, we recommend using `pixi`.
  - See [uv-demo](https://github.com/miljodirektoratet/uv-demo) repository for recommended practices for Python development and reproducible environments.
  - Python version must be >3.11.

  **ArcPy environment:**
  - For analyses using ArcPy, we recommend using the Conda environment provided by ArcGIS Pro.
  - The environment should be exported to an `environment.yml` file and stored in the repository.
  - See [gis-utils-public](https://github.com/miljodirektoratet/gis-utils-public) for recommended practices for ArcPy development and reproducible environments.

## 4. Structure

This repository follows a standard folder structure to make navigation easier.

- `/config` - Configuration files, parameter files.
- `/notebooks` - Python or Rmd notebooks.
- `/src`, `/R`, `/sql` - All code files.
- `/data` - Example data or small test files (if appropriate), as well as metadata.
- `/docs` - Methodology, reports, documentation.
- `/outputs` - Results (figures, tables, reports).

The contractor may create other necessary files (such as `.gitignore`, etc.) as needed.

## 5. Input / Output

- **Input**: Describe which files are required, file formats, and example data. If data is retrieved from external sources, the version, extraction date, and procedure for retrieving the same data must be documented.
- **Output**: Describe what the scripts generate, e.g. figures, tables, files, or reports.

### Data delivery

Unless otherwise specified, data must be delivered through the Norwegian Environment Agency's data delivery portal ([Dataleveranser](https://dataleveranser.miljodirektoratet.no/sign_in/)).

- **Test data:** Include a small test dataset (mock data) in the repository with the same format and structure as the actual input data, allowing the code to be tested directly.
- **Folder structure:** Include the expected input and output folder structure in the repository, with test data placed in the appropriate locations. The actual data should be usable without modifying the code.

## 6. Installation / Execution

- Brief explanation of how to set up the environment and how and in which order the script(s) should be executed.

## 7. License / Rights

See the [**LICENSE** file](LICENSE) for more information.
​‌
