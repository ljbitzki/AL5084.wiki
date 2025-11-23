# Sprint 2

## Meta 1.1: 06/10/2025
### Progresso na implementação de funcionalidades básicas.
> Implementação inicial de funcionalidades básicas.
- Criação da estrutura inicial de código no [repositório](https://github.com/ljbitzki/AL5084);
- Criação da [CLI](https://github.com/ljbitzki/AL5084/blob/main/al5084.py) para a execução das funcionalidades;
- Desenvolvimento inicial do módulo de [captura](https://github.com/ljbitzki/AL5084/blob/main/cap.py);
- Desenvolvimento inicial do módulo de extração de [features](https://github.com/ljbitzki/AL5084/blob/main/feat.py).

## Meta 1.2: 06/10/2025
### Identificação de áreas de otimização.
> Identificação de áreas de otimização.
- [CLI](https://github.com/ljbitzki/AL5084/blob/main/al5084.py) para a execução das funcionalidades:
  - Melhorar tratamento de parâmetros para guiar melhor a execução pretendida.
- Módulo de [captura](https://github.com/ljbitzki/AL5084/blob/main/cap.py):
  - Implementar mecanismo de limitação por tamanho máximo de arquivo.
  - Implementar mecanismo de captura contínua com rotação ou por tempo ou por tamanho máximo.
  - Estudar a possibilidade de em cada ferramenta fazer sempre a finalização completa do arquivo para a última entrada não seja considerada truncada e inválida.
- Módulo de [features](https://github.com/ljbitzki/AL5084/blob/main/feat.py):
  - CICFlowMeter apresenta falha quando a captura é incompleta (com interrupção), necessário tentar contornar esses casos.
  - Estudar a possibilidade de execução em paralelo (talvez usar Celery?).
  - Estudar e melhorar as features extraídas (todas as ferramentas).
    - Avaliação será em paralelo com o desenvolvimento do módulo de geração e consolidação de datasets.
- Desenvolver módulo de geração e consolidação de datasets.
- Desenvolver módulo de análise e predição com Machine Learning.

## Meta 1.3: 06/10/2025
### Início da documentação.
> Início da documentação.
- Documentação inicial do ambiente de desenvolvimento, requisitos técnicos de reprodução e funcionalidades implementadas.
  - Utilização da [wiki](https://github.com/ljbitzki/AL5084/wiki) para o registrp do progresso das (atividades x aulas) e documentação e do [README.md](https://github.com/ljbitzki/AL5084/blob/main/README.md) para a documentação técnica.
  - Utilização de [painel](https://github.com/users/ljbitzki/projects/1) de projeto do próprio Github para o controle das tarefas.


***

## Meta 2.1: 13/10/2025
### Continuação da implementação de funcionalidades adicionais.
> Progresso significativo com funcionalidades adicionais (funcionando).
- Adaptação da CLI com [Rich/Textualize](https://github.com/Textualize/rich) para testes de molhoria e usabilidade. Ver [al5084_rich.py](https://github.com/ljbitzki/AL5084/blob/main/al5084_rich.py) no repositório.
- Adaptação da CLI com [Streamlit](https://streamlit.io/) para testes de molhoria e usabilidade. Ver [al5084_streamlit.py](https://github.com/ljbitzki/AL5084/blob/main/al5084_streamlit.py) no repositório.
  - Optado por seguir desenvolvimento utilizando o **Streamlit**.
- Melhorias dos processos anteriores ([Captura](https://github.com/ljbitzki/AL5084/blob/main/cap.py) e [Features/Fluxos](https://github.com/ljbitzki/AL5084/blob/main/feat.py))
- Implantação do [Celery](https://docs.celeryq.dev/) para transformar as ações em tarefas desacopladas.
- Criação de visualizador simples de arquivos gerados.
- Início do desenvolvimento do módulo de geração de datasets [ds.py](https://github.com/ljbitzki/AL5084/blob/main/ds.py) e incorporação na interface do Streamlit.

## Meta 2.2: 13/10/2025
### Aplicação das otimizações identificadas.
> Otimizações aplicadas com impacto positivo evidente.
- Com a criação da interface de utilização da ferramenta com o Streamlit, as funcionalidades são acessíveis através de formulários formatados, garantindo (ou pelo menos tentando) a correta formatação dos parâmetros.
- Implantação do Celery possibilitou a execução das diferentes funcionalidades sem a necessidade de aguardar a conclusão da tarefa anterior.
  - Possivelmente agora será possível a criação dos mecanismos para a execução contínua e não assistida do pipeline.
- Início do desenvolvimento do módulo de geração de datasets e incorporação na interface Streamlit ajuda a compôr o pipeline do objetivo da ferramenta.
- Versão inicial do visualizador dos arquivos de features/fluxos facilita o acompanhamento dos arquivos gerados.
- _CICFlowMeter ainda apresenta dificuldades de execução dependendo do tipo de arquivo de captura._
  - Avaliar a incorporação do NTLFlowLyzer (Fork do CICFlowMeter).

## Meta 2.3: 13/10/2025
### Continuação da documentação.
> Evolução na documentação.
- Continuidade e melhorias na documentação ambiente de desenvolvimento, requisitos técnicos de reprodução e funcionalidades implementadas.
  - Utilização da [wiki](https://github.com/ljbitzki/AL5084/wiki) para o registro do progresso das (atividades x aulas) e documentação e do [README.md](https://github.com/ljbitzki/AL5084/blob/main/README.md) para a documentação técnica.
  - Utilização de [painel](https://github.com/users/ljbitzki/projects/1) de projeto do próprio Github para o controle das tarefas.

***

## Meta 3.1: 20/10/2025 - 03/11/2025
### Finalização da implementação de funcionalidades adicionais.
> Funcionalidades implementadas e funcionando conforme o esperado.
- Inclusão do [NTLFlowLyzer](https://github.com/ahlashkari/NTLFlowLyzer) no módulo de extração de features.

## Meta 3.2: 20/10/2025 - 03/11/2025
### Finalização das otimizações.
> Otimizações aplicadas com impacto positivo significativo e mensurável.
- Adaptação da CLI para o suporte completo ao enfileiramento de tarefas com o Celery.
- Correção do formato .pcap no módulo de captura.
- Inclusão do NTLFlowLyzer no pipeline do módulo de extração de features.
- Internacionalização do código.

## Meta 3.3: 20/10/2025 - 03/11/2025
### Conclusão da documentação.
> Documentação completa, clara e detalhada.
- Inclusão do streamlit na documentação.
- Inclusão dos passos de instalação do NTLFlowLyzer.
- Criação do processo de coleta e extração contínua e automatizada.
