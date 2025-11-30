# Sprint 3

## Meta 1: 17/11/2025
### Progresso na implementação do módulo de Machine Learning.
- Implementação inicial do módulo de Machine Learning.
  - Inicialmente implementado módulo não supervisionado [IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html) do módulo Python `sklearn.ensemble.IsolationForest`.

### Remoção do pacote CICFlowMeter do módulo de extração de features.
- Módulo apresenta instabilidades e problemas de processamento de certos tipos de capturas e não é possível adaptá-lo para o pipeline
  - Módulo encontra-se "abandonado" há quatro anos, sem atualizações ou correções de erros e bugs (como o relatado anteriormente).

### Encadeamento de execução:
- Implementação do encadeamento dos módulos via argumentos `continuous` e `pipeline` na [CLI principal](https://github.com/ljbitzki/AL5084/blob/main/al5084.py).
- Utilizando o argumento `continuos`, onde um dos parâmetros é tempo em segundos, uma captura é iniciada e se encerra ao término desse valor de segundos. Imediatamente ao concluir a captura, outra é iniciada e, paralelamente, o arquivo salvo anteriormente começa a ser processado pelos módulos de extração de features, consolidação em dataset único e treinamento de ML não-supervisionado. O processo fica continuamente neste loop até a interrupção pelo operador.
  - `Captura por x segundos` 🠒 `Extração de Features` 🠒 `Consolidação de Dataset` 🠒 `Treinamento não-supervisionado` 🠒 `Captura` 🠒 `...`
- Utilizando o argumento `pipeline`, o parâmetro de entrada é o de um arquivo de captura já realizado, e todo o restante do processamento dos demais módulos ocorre automaticamente até o treinamento de ML.
  - `Arquivo de captura` 🠒 `Extração de Features` 🠒 `Consolidação de Dataset` 🠒 `Treinamento não-supervisionado`

## Meta 2: 24/11/2025
### Documentação do sistema
- Finalização da internacionalização do código, README.md e Wiki.
- Diversas melhorias na documentação
  - Adicionadas `Docstrings` em todas as funções dos módulos
  - Adicionados comentários em todos os elementos lógicos

### Melhorias no processo de geração de datasets consolidados
- Sumarização de features e identificação/remoção de linhas sem dados relevantes

### Melhorias no módulo de ML não-supervisionado
- Saída ordenada por maior diferença e pontuação
  - Protótipo de rotulamento (visando futuro módulo ML supervisionado)

## Meta 3: 01/12/2025
### Melhorias de implementação
- Estudando melhor como seria a evolução da análise de dados de tráfego não-supervisionado para o rotulamento e análise supervisionada, identifiquei que primeiro preciso capturar tráfego real para aplicar o ML não-supervisionado e criar um `baseline` do que é tráfego `normal`.
  - Após observar e estudar a distribuição do tráfego normal, será necessário criar um cenário idêntico onde possa criar ataques deliberados e sob demanda para aí sim incluir rotulamento específico para os fluxos sabidamente maliciosos.

#### Inclusão de dois novos módulos de Machine Learning não-supervisionado
- Criação de módulo de Machine Learning **Local Outlier Factor (LOF)**
- Criação de módulo de Machine Learning **K-means clustering (Kmeans)**
  - Desta forma, há três módulos não-supervisionados para comparação de resultados.

### Melhorias de documentação
- Refatoração de todos os `Docstrings`
- Criação de documentação por `Docstrings` através do módulo `Sphinx`

### Apresentação final da Sprint 3.
- Apresentação da Sprint 3 na aula de 01/12/2025.