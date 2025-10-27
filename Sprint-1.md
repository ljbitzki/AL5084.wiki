# Sprint 1
## Meta 1: 08/09/2025
### Definição de requisitos funcionais e não funcionais para a solução

~~**Resumo:** _Em uma rede ethernet de dispositivos IoT, implementar ferramentas e mecanismos de detecção de vulnerabilidades e comportamento malicioso através de recursos externos e não invasivos para análises de segurança no apoio a tomada de decisões reativas e proativas._~~ _(substituído em 10/09/2025)_

**Resumo:** _Em uma rede ethernet de dispositivos IoT, implementar ferramentas e mecanismos captura de tráfego da rede de dispositivos e centralização de logs do gateway da rede, para a geração de **datasets** que serão posteriormente utilizados para análise de detecção de vulnerabilidades, comportamento malicioso e no apoio a tomada de decisões reativas e proativas em políticas de segurança._

#### Requisitos funcionais:

1. Obtenção e armazenamento de tráfego de rede no enlace dos clientes IoT e o servidor gateway;
1. Exportação de logs (pelo menos DHCP, DNS e Firewall) do servidor gateway para ferramenta que centralize os registros;
1. Processamento, categorização e sumarização de dados de tráfego de rede;
1. Processamento de registros de log do gateway da rede para correlação direta com dados de tráfego dos dispositivos;
1. Geração de relatórios sobre vulnerabilidades e comportamento malicioso com apoio de IA.

#### Requisitos não funcionais:
- Criação de mecanismo de captura e armazenamento de dados brutos de tráfego de rede:
  - Armazenamento deve ser fracionado e identificado em ordem cronológica, com retenção dos dados de pelo menos os últimos **_n_** dias (dependendo do volume e capacidade).
- Definição e implementação de ferramenta de armazenamento centralizado dos logs dos serviços de rede oferecidos pelo equipamento gateway da rede:
  - A retenção dos registros deve ser feita em ferramenta que possibilite consultas complexas diretamente via API, possibilitando sumarizações por identificadores específicos (serviços, portas, clientes, etc).
- Desenvolvimento de ferramenta para análise de dados de tráfego:
  - Ferramenta deve ser capaz de sumarizar informações por cliente e outros conjuntos de elementos identificadores de tráfego (porta, origem, destino, protocolo, entre outros);
- Desenvolvimento de ferramenta para análise de registros dos serviços de rede do gateway:
  - Ferramenta deve extrair informações baseadas por tipo de serviço, janela de tempo e outros elementos identificadores de cliente; 
- Integração com IA para geração de relatórios e insights sobre comportamento malicioso e vulnerabilidades:
  - Em avaliação com a Disciplina Laboratório de Inteligência Artificial Aplicada.

## Meta 2: 15/09/2025

### Estabelecimento da arquitetura inicial e definição de stack de tecnologia

#### Arquitetura inicial:

A arquitetura inicial terá quatro camadas principais (ferramentas CLI):

1. Camada de captura e coleta de tráfego bruto da rede dos dispositivos IoT e centralização de logs do gateway da rede e armazenamento de metadados de alertas
> *Ferramenta a ser desenvolvida* para o acionamento de coleta contínua ou com início e término sob demanda, de coleta bruta ou com filtros de elementos de comunicação, armazenamento estático linear e cronológico com retenção de dados para análise assíncrona.
> A centralização dos logs e metadados será implementado sistema existente, onde possível a criação de um ou mais canais de armazenamento de registros de logs do gateway da rede e dos sensores de análise de comportamento, com API para possibilitar a consulta externa
2. Camada de processamento de arquivos coletados e correlação com logs
> *Ferramenta a ser desenvolvida* para o processamento dos arquivos e logs armazenados, em preparação para geração do dados que serão usados como base na geração dos datasets
3. Camada de geração de datasets
> *Ferramenta a ser desenvolvida* para a geração de datasets anonimizados com colunas de interesse para a análise estática e pesquisa específica
4. _Camada de interface com IA para ingestão de dataset para análise de comportamento, ataques e vulnerabilidades*_
> *Ferramenta a ser desenvolvida* para análises de dataset com apoio de SLMs, LLMs e/ou ML, dependendo do contexto de segurança que queira ser analisado.

<!-- ![graph](https://github.com/ljbitzki/annotations/blob/main/mermaid-diagram-2025-09-20-195618.png) -->
![graph](https://raw.githubusercontent.com/ljbitzki/AL5084/main/assets/6.png)

#### **ADRs Iniciais**

**ADR 001 – Estrutura do armazenamento centralizado da coleta de dados do gateway**

* **Opções consideradas:** Dados locais no próprio gateway, Syslog remoto e compartilhamento de filesystem de rede.
* **Decisão:**
  * Usar **Syslog para logs** e **NFS para compartilhamento de arquivos PCAP**. Os gateways IoT apenas capturam e enviam dados, o processamento e armazenamento ficam centralizados.
* **Consequência:** Comunicação padronizada com os sistemas operacionais envolvidos, apesar de exigir configuração de envio e recepção. Facilita desenvolvimento, uma vez que o sistema operacional do gateway seria limitado (FreeBSD).

**ADR 002 – Armazenamento de dados de logs e metadados em serviço dedicado**

* **Opções consideradas:**
  * PostgreSQL/TimescaleDB (SQL, estruturado, séries temporais).
  * Elasticsearch/OpenSearch (busca flexível, indexação de logs).
  * Apenas armazenamento organizado no filesystem (menos estrutura, maior simplicidade).
* **Decisão:**
  * Usar **Elasticsearch** via Graylog para armazenamento logs e metadados e consultas por API.
* **Consequência:** Escalabilidade e flexibilidade de consultas, mas exige mais infraestrutura.

**ADR 003 – Ferramentas para operacionalizar a captura do Gateway e geração de metadados de logs e alertas**

* **Opções consideradas:** tcpdump direto, Scapy, Argus, Zeek, Suricata.
* **Decisão:**
  * **Scapy** para capturas brutas, por ser módulo Python com bastante flexibilidade.
  * **Zeek** para metadados detalhados de fluxos/protocolos e geração de alertas.
  * **Argus** para sumarização e correlação de tráfego.
  * **Suricata** inicialmente não será utilizado por demandar recursos que não estão disponíveis no momento. Poderá ser reconsiderado para uso futuro.
* **Consequência:** Integração das ferramentas de manipulação dos dados brutos + dados de segurança + metadados.

**ADR 004 – Processamento de dados para geração dos datasets**

* **Opções consideradas:** PCAP puro, pycapkit, Scapy, Pandas, CICFlowMeter flows, Argus flow logs.
* **Decisão:**
  * **Scapy** para filtragem de tráfego bruto estático armazenado.
  * **CICFlowMeter e Argus flows** para geração de fluxos e correlação
  * **Pandas** para manipulação de dados e saída de CSV tabular dos relacionamentos de fluxos, metadados e alertas. Implementar possibilidade de múltiplos formatos de saída.
* **Consequência:** PCAP garante fidelidade para análises futuras. Os fluxos diretos, sumarizações e correlações permitirão a exportação de dados, onde o CSV tabular é o formato mais utilizado na ingestão de dados por ferramentas existentes.

---

#### Stack de tecnologias:

* Python 
  * Scapy (Captura de tráfego)
  * Pandas (Manipulação de dados)
* Gaylog (Centralizador de logs)
* Zeek (Sensor de análise de eventos e comportamentos de rede)
* Argus (Sumarização de tráfego)
* CICFlowMeter (Processamento de fluxos)

## Meta 3: 22/09/2025

### Definir requisitos da solução e estabelecer a arquitetura

*Entidades principais*
1. **Captura (PCAP)**
   * Representa um arquivo de captura de tráfego.
   * Atributos: `id_captura`, `arquivo_pcap`, `interface`, `inicio`, `duracao`.
2. **Fluxo de Rede (Flow)**
   * Unidade de análise derivada da captura.
   * Atributos: `flow_id`, `ip.src`, `srcport`, `ip.dst`, `dstport`, `proto`, `stime`, `ltime`, `dur`.
3. **Features**
   * Conjunto de métricas extraídas de cada fluxo (depende da ferramenta).
   * Atributos: `pkts`, `bytes`, `pkt_len_mean`, `iat_mean`, `tcp_flags_count`, etc.
   * Pode haver **diferentes coleções** de features por fluxo, dependendo se foram extraídas por *Argus*, *CICFlowMeter*, *Tshark* ou *Scapy*.
4. **Dataset**
   * Consolidação de múltiplas tabelas de features em um dataset unificado.
   * Atributos: `id_dataset`, `data_criacao`, `num_fluxos`, `colunas_incluidas`.
   * Relaciona-se com muitos fluxos (cada linha do dataset = 1 fluxo + features + rótulo).
5. **Rótulo (Label)**
   * Identificação do fluxo (supervisionado).
   * Atributos: `id_label`, `flow_id`, `classe` (ex.: `normal`, `suspect`, `malicious`).
6. **Modelo de ML (Model)**
   * Representa um modelo treinado sobre um dataset.
   * Atributos: `id_modelo`, `tipo` (RF/IForest), `parametros`, `arquivo_modelo`.
7. **Predição (Prediction)**
   * Saída da aplicação de um modelo sobre um dataset.
   * Atributos: `id_predicao`, `flow_id`, `classe_prevista`, `confianca` (opcional).

*Relações entre entidades*
- **Captura → Fluxos**
  - Um arquivo de captura (PCAP) contém **vários fluxos**.
- **Fluxo → Features**
  - Cada arquivo resultando de fluxos gera **um conjunto de features** (dependendo da ferramenta usada).
- **Dataset → Fluxos + Features + Labels (pode haver _0_ ou _n_)**
  - Um dataset consolida features e rótulos de **vários fluxos**.
- **Modelo → Dataset**
  - **Um dataset** é usado como entrada para o treinamento de **um ou vários modelos**.
- **Predição → Modelo + Dataset**
  - Uma predição é o resultado da aplicação de **um modelo treinado sobre um dataset**.

```
[Captura] 1---N [Fluxos] N---N [Features]
                  1   1
                  |   |
                  |   | (pode ter)
                  |   N
                  | [Label]
    [Dataset] 1---N
     1
     |
     N
    [Modelo] 1---N [Predição]
```

Pipeline:

Captura → Extração de _Features_ → Criação de _Labels_ → Construção do _Dataset_ → Treinamento ML → Avaliação ML → Predição ML → Análise LLM

### Organizar esqueleto da solução

Estrutura lógica inicial / esqueleto da soluação (campo das ideias):
```
projeto_dessoft/
├── principal.py       # Script principal com CLI e todas as funções
├── cap.py             # Funções relativas ao módulo de captura
├── feat.py            # Funções relativas ao módulo de extração de features
├── ds.py              # Funções relativas ao módulo de geração de datasets
├── ml.py              # Funções relativas ao módulo de treinamento de Machine Learning
├── pred.py            # Funções relativas ao módulo de geração de relatório de predições
├── captures/          # diretório com arquivos .pcap de captura
├── features/          # diretório de CSVs de features extraídas
├── datasets/          # diretório de datasets consolidados rotulados
├── models/            # diretório de treinamentos de modelos
└── predictions/       # diretório de relatórios de predição (CSV)
```

* **CLI para acionamento do pipeline:**
  * Permitir usar módulos de forma independente ou encadear todo pipeline.

* **Camada de captura**
  * Usa `tshark` (quando disponível no SO), com fallback em `Scapy` e `tcpdump`.
  * Gera arquivo `.pcap` como insumo para etapas seguintes.

* **Camada de extração de *features e consolidação/dataset***
  * Diferentes backends:
    * `argus/ra` → geração de fluxos.
    * `cicflowmeter` → geração de fluxos.
    * `tshark` → per-packet CSV + agregação em Python.
    * `scapy` → fallback puro-Python.
    * `tcpdump` → fallback puro-Linux.
  * Saída: CSV(s) com diferentes colunas e granularidades.
  * Colunas (`ip.src`, `srcport`, `dstport`, `proto`, etc.).
  * Injeção de rótulos (labels) quando disponíveis.
  * Geração de dataset CSV final.
  * CLI com todas as funções utilitárias, processamento de features, ML e predição. Cada etapa pode ser chamada separadamente (via argumentos)

* **Camada de machine learning**
  * Em avaliação