# Sprint 1
## Meta 1: 08/09/2025
### Requisitos da solução

**Resumo:** _Em uma rede ethernet de dispositivos IoT, implementar ferramentas e mecanismos de detecção de vulnerabilidades e comportamento malicioso através de recursos externos e não invasivos para análises de segurança no apoio a tomada de decisões reativas e proativas._

#### Requisitos funcionais:

1. Obtenção e armazenamento de tráfego de rede no enlace dos clientes IoT e o servidor gateway;
1. Exportação de logs (pelo menos DHCP, DNS e Firewall) do servidor gateway para ferramenta que centralize os registros;
1. Processamento, categorização e sumarização de dados de tráfego de rede;
1. Processamento de registros de log do gateway da rede para correlação direta com dados de tráfego dos dispositivos;
1. Geração de relatórios sobre vulnerabilidades e comportamento malicioso com apoio de IA.

[![](https://mermaid.ink/img/pako:eNpNUdFqwjAU_ZVwnxxUaTe1XRkDbVELG4zNpzU-hOZaw2xSklSn4r8vbYdb8nLPOfecG3IvUCiOEMN2r47FjmlL1imVszyTFrVEu3GAPA2Hz2Sef6A-CK40WTKLR3Zy2rzXkvwdOZJMrR2X9NwyT4WplRFWHJTpels6_YtxjoTVttHMqYtOXQ3etCrQGFahtKptSRlXhiB5UaW5ozLt-6hcdUXWv3TLCiSFqkg2u01a5IPEhWi2F2f2O68L2YAHpRYc4i3bG_SgQl2xFsOFSkIo2B1WSCF2JWf6iwKVV2eqmfxUqoLY6sbZtGrK3S2kqbn7llSwUrPqxmqUHHWiGmkhDsIuA-ILfLcoGoVhELk7GU8egkcPThBHo2kUjsNpeB_4_jSaXj04dzP9URRO_H8n8AC5sEq_9ivsNnn9AS2UkgM?type=png)](https://mermaid.live/edit#pako:eNpNUdFqwjAU_ZVwnxxUaTe1XRkDbVELG4zNpzU-hOZaw2xSklSn4r8vbYdb8nLPOfecG3IvUCiOEMN2r47FjmlL1imVszyTFrVEu3GAPA2Hz2Sef6A-CK40WTKLR3Zy2rzXkvwdOZJMrR2X9NwyT4WplRFWHJTpels6_YtxjoTVttHMqYtOXQ3etCrQGFahtKptSRlXhiB5UaW5ozLt-6hcdUXWv3TLCiSFqkg2u01a5IPEhWi2F2f2O68L2YAHpRYc4i3bG_SgQl2xFsOFSkIo2B1WSCF2JWf6iwKVV2eqmfxUqoLY6sbZtGrK3S2kqbn7llSwUrPqxmqUHHWiGmkhDsIuA-ILfLcoGoVhELk7GU8egkcPThBHo2kUjsNpeB_4_jSaXj04dzP9URRO_H8n8AC5sEq_9ivsNnn9AS2UkgM)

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

