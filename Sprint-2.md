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

<!--
## Meta 2.1: 13/10/2025
### Continuação da implementação de funcionalidades adicionais.
> Progresso significativo com funcionalidades adicionais (funcionando).

## Meta 2.2: 13/10/2025
### Aplicação das otimizações identificadas.
> Otimizações aplicadas com impacto positivo evidente.

## Meta 2.3: 13/10/2025
### Continuação da documentação.
> Evolução na documentação.


***


## Meta 3.1: 20/10/2025
### Finalização da implementação de funcionalidades adicionais.
> Funcionalidades implementadas e funcionando conforme o esperado.

## Meta 3.2: 20/10/2025
### Finalização das otimizações.
> Otimizações aplicadas com impacto positivo significativo e mensurável.

## Meta 3.3: 20/10/2025
### Conclusão da documentação.
> Documentação completa, clara e detalhada. -->