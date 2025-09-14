# Sprint 1
## Meta 1: 08/09/2025
### Requisitos da solução

~~**Resumo:** _Em uma rede ethernet de dispositivos IoT, implementar ferramentas e mecanismos de detecção de vulnerabilidades e comportamento malicioso através de recursos externos e não invasivos para análises de segurança no apoio a tomada de decisões reativas e proativas._~~ _(substituído em 10/09/2025)_

**Resumo:** _Em uma rede ethernet de dispositivos IoT, implementar ferramentas e mecanismos captura de tráfego da rede de dispositivos e centralização de logs do gateway da rede, para a geração de **datasets** que serão posteriormente disponibilizados para análise de detecção de vulnerabilidades, comportamento malicioso e no apoio a tomada de decisões reativas e proativas em políticas de segurança._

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

### Arquitetura inicial e stack

#### Arquitetura inicial

[![](https://mermaid.ink/img/pako:eNo9UsFu2kAQ_ZXVnIzkoMU2NVhVJWRXlqVQEKBEqp3Dyh7AKt5F43XSBPE1OfTennpNfixrm3Db92bee7OjOUGuCoQAtgf1lO8FabaJMpn8SBOpkSTqhxaxrzc339hqsUlXSqMoFBnawJ6P79M10mNpaBYLjU_i2ZTj-76atCoskCVq05p9qqLvd2lU1kdVl7p8VPXFsS3Nk1U6L4m6GAM6MpwtrWuMsQvFUTck2NvfQSZvF3HvulwtQmtJKse6FhVKrdreyIxcM2S3alezt39GYNzYZ383awuMS2qFRkTiUL6IS1Av-j8ws7TdXWe0ttIYSbz_eX-9JGhRm20Z6ySZWf36tiJHlquKJbOHweXXa7BhR2UBwVYcarShQqpEi-GUScYy0HusMIPAPAtBvzLI5NmIjkL-VKqCQFNjZKSa3f5q0hwLs_ioFDsS1ZUllAVSqBqpIZj4vDOB4AS_IXD4dMjHnj8d-77jO87EhmcIRpwPPT7lrjtx3NFo4o7PNrx0sXzoeyPX1Lwvvjd2OXdswKLUiub9CXWXdP4AUbC8lw?type=png)](https://mermaid.live/edit#pako:eNo9UsFu2kAQ_ZXVnIzkoMU2NVhVJWRXlqVQEKBEqp3Dyh7AKt5F43XSBPE1OfTennpNfixrm3Db92bee7OjOUGuCoQAtgf1lO8FabaJMpn8SBOpkSTqhxaxrzc339hqsUlXSqMoFBnawJ6P79M10mNpaBYLjU_i2ZTj-76atCoskCVq05p9qqLvd2lU1kdVl7p8VPXFsS3Nk1U6L4m6GAM6MpwtrWuMsQvFUTck2NvfQSZvF3HvulwtQmtJKse6FhVKrdreyIxcM2S3alezt39GYNzYZ383awuMS2qFRkTiUL6IS1Av-j8ws7TdXWe0ttIYSbz_eX-9JGhRm20Z6ySZWf36tiJHlquKJbOHweXXa7BhR2UBwVYcarShQqpEi-GUScYy0HusMIPAPAtBvzLI5NmIjkL-VKqCQFNjZKSa3f5q0hwLs_ioFDsS1ZUllAVSqBqpIZj4vDOB4AS_IXD4dMjHnj8d-77jO87EhmcIRpwPPT7lrjtx3NFo4o7PNrx0sXzoeyPX1Lwvvjd2OXdswKLUiub9CXWXdP4AUbC8lw)

#### Stack

Em se tratando de 

* Python
* Gaylog
* Scapy
* CICFlowMeter