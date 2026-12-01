# Project Report

## 2. Data Sources

### 2.1 Context and Technology Choice

The project uses the professor-provided, modified CIC-IDS2017 network-flow dataset stored in the repository's `data/` directory. It is supplied as 12 files in CSV, JSON Lines, and Parquet formats (`ids_0` through `ids_11`). Together, the files contain 78 numeric flow features and a labeled target column.

The records include BENIGN traffic, three DoS categories (DoS Hulk, DoS Slowhttptest, and DoS GoldenEye), and a small number of Heartbleed records. For this binary-classification project, the three DoS labels are grouped as `attack`, BENIGN remains the negative class, and Heartbleed is excluded from the analysis. No external API, live network feed, or production source is used.

### 2.2 Justifications

This dataset was chosen because it is the course-provided source for the project and contains labeled network flows relevant to the goal of distinguishing benign traffic from DoS traffic. Its numeric flow features can be used directly by the five classifiers in the notebook, while the labels support supervised training and evaluation.

The files also provide an opportunity to examine practical data-integration issues: multiple file formats, repeated records, class imbalance, and the need to keep provenance while combining shards. Using the supplied dataset keeps the model comparison consistent and reproducible within the project. Its limitations are that it is a modified course dataset and does not provide verified capture/session identifiers for a grouped or temporal evaluation; results should not be treated as proof of performance on new or production traffic.

### 2.3 Status

**Status: Proposed; pending team acceptance.** The dataset and binary-label approach are used for the current analysis, but the notebook identifies the overall approach as proposed for team approval. This report does not imply that the decision has been formally accepted.

- **Project team:** Raul Tejada, Kuree Sisk, and Yempabe Noupokou
- **Instructor:** Manar Mohaisen, Ph.D.
- **Decision date:** November 30, 2026

## 3. Data Integration (Extract)

### 3.1 Context and Technology Choice

The project extracts data from 12 professor-provided files in the local `data/` directory (`ids_0` through `ids_11`). The files use CSV, newline-delimited JSON, and Parquet formats. No web, social-media, streaming-device, e-mail, relational-database, or live network sources are ingested.

The ingestion technology is Python with Pandas: `read_csv` loads CSV files, `read_json(lines=True, precise_float=True)` loads JSON Lines files, and `read_parquet` loads Parquet files. Each file is first read into a Pandas DataFrame. The notebook verifies the column names, aligns all files to a common column order, and concatenates the DataFrames while retaining source-file and source-row provenance.

The local `data/` directory is the persistent source area. The per-file DataFrames and the combined DataFrame are the temporary staging area for transformation, and remain in notebook memory. The project does not create a separate staging database or intermediate stored dataset.

### 3.2 Justifications

The files are provided locally for the course project, so reading them directly avoids introducing unrelated external dependencies or live-source variability. Pandas provides readers for all three formats and a consistent DataFrame representation, making it practical to check schemas, align columns, preserve provenance, and combine the records in one reproducible notebook workflow.

The dataset is small enough for this project to stage in memory. A separate database or ETL service would add setup and operational complexity without a demonstrated need. The original files remain available in `data/`, while the notebook can repeat the integration steps when needed.

### 3.3 Status

**Status: Proposed; pending team acceptance.** The current notebook implements this local-file/Pandas ingestion approach, but the project describes the overall data approach as proposed for team approval.

- **Project team:** Raul Tejada, Kuree Sisk, and Yempabe Noupokou
- **Decision date:** November 30, 2026
