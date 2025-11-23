# Sprint 1
## Goal 1: 08/09/2025
### Definition of functional and non-functional requirements for the solution

**Summary:** _In an Ethernet network of IoT devices, implement tools and mechanisms for capturing network traffic from devices and centralizing logs from the network gateway, to generate **datasets** that will later be used for vulnerability detection analysis, malicious behavior analysis, and to support reactive and proactive decision-making in security policies._

#### Functional requirements:

1. Obtaining and storing network traffic on the link between IoT clients and the gateway server;
1. Exporting logs (at least DHCP, DNS, and Firewall) from the gateway server to a tool that centralizes the records;
1. Processing, categorizing, and summarizing network traffic data;
1. Processing network gateway log records for direct correlation with device traffic data;
1. Generation of reports on vulnerabilities and malicious behavior with AI support.

#### Non-functional requirements:
- Captures in continuous or fractional .pcap format, with the ability to pause and start a new cycle in less than 1 second.
- Ability to process streams of at least 100Mbps.
- Stream extraction must occur in less time than the period of a fractional capture; for example, if captures are 10 seconds long, processing must occur in less than 10 seconds.

## Goal 2: 09/15/2025

### Establishment of the initial architecture and definition of the technology stack

#### Initial Architecture:

The initial architecture will have four main layers (CLI tools):

1. Layer for capturing and collecting raw network traffic from IoT devices and centralizing network gateway logs and storing alert metadata
> *Tool to be developed* for triggering continuous collection or with on-demand start and end, raw collection or with communication element filters, linear and chronological static storage with data retention for asynchronous analysis.
> Centralization of logs and metadata will be implemented in an existing system, where it is possible to create one or more storage channels for network gateway log records and behavioral analysis sensors, with an API to enable external querying.
2. Layer for processing collected files and correlation with logs
> *Tool to be developed* for processing stored files and logs, in preparation for generating data that will be used as a basis for generating datasets.
3. Dataset generation layer
> *Tool to be developed* for generating anonymized datasets with columns of interest for static analysis and specific research.
4. _AI interface layer for dataset ingestion for behavioral analysis, attacks, and vulnerabilities_
> *Tool to be developed* for dataset analysis with the support of SLMs, LLMs, and/or ML, depending on the security context to be analyzed.

<!-- ![graph](https://github.com/ljbitzki/annotations/blob/main/mermaid-diagram-2025-09-20-195618.png) -->
![graph](https://raw.githubusercontent.com/ljbitzki/AL5084/main/assets/6.png)

#### **Initial ADRs**

**ADR 001 – Centralized Data Collection Storage Structure from the Gateway**

* **Options Considered:** Local data on the gateway itself, remote Syslog, and network filesystem sharing.
* **Decision:**
  * Use **Syslog for logs** and **NFS for PCAP file sharing**. IoT gateways only capture and send data; processing and storage are centralized.
* **Consequence:** Standardized communication with the operating systems involved, although it requires configuration for sending and receiving. Facilitates development, since the gateway's operating system would be limited (FreeBSD).

**ADR 002 – Storage of log data and metadata in a dedicated service**

* **Options considered:**
  * PostgreSQL/TimescaleDB (SQL, structured, time series).
  * Elasticsearch/OpenSearch (flexible search, log indexing).
  * Organized storage only in the filesystem (less structure, greater simplicity).
* **Decision:**
  * Use **Elasticsearch** via Graylog for log and metadata storage and API queries.
* **Consequence:** Scalability and flexibility of queries, but requires more infrastructure.

**ADR 003 – Tools for operationalizing Gateway capture and generating metadata for logs and alerts**

* **Options considered:** direct tcpdump, Scapy, Argus, Zeek, Suricata.
* **Decision:**
  * **Scapy** for raw captures, due to its Python module offering considerable flexibility.
  * **Zeek** for detailed metadata of flows/protocols and alert generation.
  * **Argus** for traffic summarization and correlation.
  * **Suricata** will not be used initially due to its resource requirements that are not currently available. It may be reconsidered for future use.
* **Consequence:** Integration of raw data manipulation tools + security data + metadata.

**ADR 004 – Data Processing for Dataset Generation**

* **Options Considered:** Pure PCAP, PyCapkit, Scapy, Pandas, CICFlowMeter flows, Argus flow logs.
* **Decision:**
  * **Scapy** for filtering stored static raw traffic.
  * **CICFlowMeter and Argus flows** for generating flows and correlations.
  * **Pandas** for data manipulation and outputting tabular CSV of flow relationships, metadata, and alerts. Implement the possibility of multiple output formats.
* **Consequence:** PCAP ensures fidelity for future analyses. Direct flows, summaries, and correlations will allow data export, where tabular CSV is the most used format for data ingestion by existing tools.

---

#### Technology Stack:

* Python
  * Scapy (Traffic Capture)
  * Pandas (Data Manipulation)
* Gaylog (Log Centralizer)
* Zeek (Network Event and Behavior Analysis Sensor)
* Argus (Traffic Summarization)
* CICFlowMeter (Flow Processing)

## Goal 3: 09/22/2025

### Define Solution Requirements and Establish Architecture

*Main Entities*

1. **Capture (PCAP)**
  * Represents a traffic capture file.
  * Attributes: `id_capture`, `pcap_file`, `interface`, `start`, `duration`.
2. **Network Flow (Flow)**
  * Unit of analysis derived from the capture.
  * Attributes: `flow_id`, `ip.src`, `srcport`, `ip.dst`, `dstport`, `proto`, `stime`, `ltime`, `dur`.
3. **Features**
  * Set of metrics extracted from each flow (depends on the tool).
  * Attributes: `pkts`, `bytes`, `pkt_len_mean`, `iat_mean`, `tcp_flags_count`, etc.
  * There may be **different collections** of features per flow, depending on whether they were extracted by *Argus*, *CICFlowMeter*, *Tshark*, or *Scapy*.

4. **Dataset**
  * Consolidation of multiple feature tables into a unified dataset.
  * Attributes: `id_dataset`, `data_criacao`, `num_fluxos`, `colunas_incluidas`.
  * Relates to many flows (each row of the dataset = 1 flow + features + label).

5. **Label**
  * Identification of the (supervised) flow.
  * Attributes: `id_label`, `flow_id`, `classe` (e.g., `normal`, `suspect`, `malicious`).

6. **ML Model**
  * Represents a model trained on a dataset.
  * Attributes: `id_modelo`, `tipo` (RF/IForest), `parametros`, `arquivo_modelo`.

7. **Prediction**
  * Output of applying a model to a dataset.
  * Attributes: `id_prediction`, `flow_id`, `predicted_class`, `confidence` (optional).

*Relationships between entities*
- **Capture → Flows**
  - A capture file (PCAP) contains **several flows**.
- **Flow → Features**
  - Each resulting flow file generates **a set of features** (depending on the tool used).
- **Dataset → Flows + Features + Labels (may have _0_ or _n_)**
  - A dataset consolidates features and labels from **several flows**.
- **Model → Dataset**
  - **A dataset** is used as input for training **one or more models**.
- **Prediction → Model + Dataset**
  - A prediction is the result of applying **a trained model to a dataset**.

```
[Capture] 1---N [Flows] N---N [Features]
                  1   1
                  |   |
                  |   | (can have)
                  |   N
                  | [Label]
    [Dataset] 1---N
     1
     |
     N
    [Model] 1---N [Prediction]
```

Pipeline:

Capture → Feature Extraction → Label Creation → Dataset Construction → ML Training → ML Evaluation → ML Prediction → LLM Analysis

### Organize the solution skeleton

Initial logical structure / solution skeleton (idea field):
```
project_dessoft/
├── principal.py  # Main script with CLI and all functions
├── cap.py        # Functions related to the capture module
├── feat.py       # Functions related to the feature extraction module
├── ds.py         # Functions related to the dataset generation module
├── ml.py         # Functions related to the Machine Learning training module
├── pred.py       # Functions related to to the prediction report generation module
├── captures/     # directory with .pcap capture files
├── features/     # directory of extracted feature CSVs
├── datasets/     # directory of labeled consolidated datasets
├── models/       # directory of model training data
└── predictions/  # directory of prediction reports (CSV)
```

* **CLI for pipeline triggering:**
  * Allows using modules independently or chaining the entire pipeline.
* **Capture Layer**
  * Uses `tshark` (when available on the OS), with fallback to `Scapy` and `tcpdump`.
  * Generates a `.pcap` file as input for subsequent steps.
* **Feature extraction and consolidation/dataset layer**
  * Different backends:
    * `argus/ra` → stream generation.
    * `cicflowmeter` → stream generation.
    * `tshark` → per-packet CSV + aggregation in Python.
    * `scapy` → pure Python fallback.
    * `tcpdump` → pure Linux fallback.
  * Output: CSV(s) with different columns and granularities.
  * Columns (`ip.src`, `srcport`, `dstport`, `proto`, etc.).
  * Label injection when available.
  * Final CSV dataset generation.
  * CLI with all utility functions, feature processing, ML, and prediction. Each step can be called separately (via arguments)

* **Machine Learning Layer**
  * Under evaluation