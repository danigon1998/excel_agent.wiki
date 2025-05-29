# Wiki do Projeto: Agente de Análise de Custos com IA

## 📖 Visão Geral do Projeto

**Propósito:**
Este projeto implementa um sistema inteligente para automatizar a tarefa de análise de custos de colaboradores a partir de múltiplas planilhas Excel. Ele visa eliminar o esforço manual de consolidação, padronizar dados de formatos variados e gerar um relatório final coeso com o custo total por colaborador e um detalhamento dos componentes desse custo.

**Tecnologia Chave:**
O sistema utiliza Modelos de Linguagem Grandes (LLMs), acessados através da API da Groq, como o núcleo de sua inteligência para tarefas que exigem compreensão de linguagem natural e flexibilidade. Pandas é usado para a manipulação de dados estruturados. Langchain serve como framework para a orquestração do agente de análise.

**Benefício Principal:**
A principal vantagem é a capacidade de processar planilhas com nomes de colunas e estruturas diferentes de forma flexível, adaptando-se à variabilidade dos dados de entrada sem a necessidade de reescrever código para cada novo formato de planilha, ao mesmo tempo que produz um relatório final padronizado e informativo.

---

## 🏗️ Arquitetura do Sistema e Filosofia de Design

O design do sistema evoluiu para uma arquitetura robusta que equilibra o processamento de dados determinístico em Python com a capacidade de interpretação e orquestração dos LLMs. A filosofia por trás é usar cada componente para o que ele faz de melhor: Python para loops eficientes e manipulação de dados, e LLMs para "entender" variações de linguagem (nomes de colunas) e tomar decisões de alto nível.

**Componentes Principais:**

* **`main.py`**: Ponto de entrada e orquestrador principal do pipeline. Inicializa os LLMs e coordena as fases de processamento.
* **`src/`**: Diretório contendo o código fonte principal.
    * **`data_globals.py`**: Armazena variáveis globais (ex: DataFrames processados, `CANONICAL_COLUMN_NAMES`, instâncias LLM).
    * **`prompts.py`**: Centraliza os templates dos prompts usados para interagir com os LLMs, facilitando a manutenção e o "prompt engineering".
    * **`data_ingestion.py`** (ou lógica similar em `main.py`): Contém a função `load_and_standardize_data_phase` para a Etapa 1 de carga e padronização inicial e `save_dataframe_to_excel` para gerar o arquivo de saida.
    * **`data_handler.py`**: Funções utilitárias para manipulação de DataFrames, como `standardize_dataframe` (que usa o LLM para mapeamento de colunas e inclui suas funções auxiliares para parsear JSON, validar mapeamentos, etc.).
    * **`data_processor.py`**: Lógica de negócio para consolidar os dados de custo (`consolidate_all_costs`, que usa LLM para nomes de exibição), e calcular totais (`calculate_total_cost_per_collaborator`).
    * **`cost_analysis_agent.py`**: Define o Agente 2 (o único agente LLM orquestrador), suas ferramentas especializadas (`consolidate_all_data_tool`, `calculate_employee_total_cost_tool`).

**Fluxo de Processamento em Fases:**

O projeto opera em um pipeline claro, dividido em fases distintas:

---

## 📊 Fluxo Detalhado do Processo

### **Fase Preliminar: Configuração e Inicialização**

* **Passo 0: Início e Configuração Geral**
    * **O quê:**
        1.  O script `main.py` é executado, chamando a função principal `run_processing_pipeline` com os caminhos para o diretório de entrada (`INPUT_DATA_DIR`) e o arquivo de saída (`OUTPUT_REPORT_FILE`).
        2.  Dentro de `run_processing_pipeline`:
            * As variáveis de ambiente (ex: `GROQ_API_KEY`) são carregadas usando `load_dotenv()`.
            * Duas instâncias de LLM são configuradas através de `setup_llm_instance()`:
                * `llm_for_mapping`: Dedicada à tarefa de mapeamento de nomes de colunas na Fase 1 de preparação de dados.
                * `llm_for_analysis_agent`: Para uso pelo Agente 2 (orquestração da análise e geração de nomes de exibição para o relatório). Esta instância é armazenada em `data_globals.LLM_AGENT2`.
            * O Agente 2 (único agente LLM orquestrador) é configurado chamando `setup_cost_analysis_agent()`.
    * **Objetivo:** Preparar o ambiente de execução, carregar configurações essenciais e inicializar os modelos de linguagem que serão utilizados nas diferentes etapas do pipeline.
    * **Componentes Principais Envolvidos:** `main.py` (`run_processing_pipeline`, `setup_llm_instance`), `src/cost_analysis_agent.py` (`setup_cost_analysis_agent`), `src/data_globals.py` (para armazenar `LLM_AGENT2`).

---

### **Fase 1: Preparação e Padronização Inicial dos Dados (Processo Python Direto, Assistido por LLM para Mapeamento)**

* **Passo 1.1: Carga e Padronização Iterativa de Arquivos**
    * **O quê:** A função `load_and_standardize_data_phase` (chamada de `main.py`) executa o seguinte:
        1.  **Busca de Arquivos:** Identifica todos os arquivos `.xlsx` no `INPUT_DATA_DIR`.
        2.  **Loop por Arquivo:** Para cada arquivo Excel encontrado:
            * O arquivo é lido para um DataFrame Pandas.
            * A função `standardize_dataframe` (de `src/data_handler.py`) é chamada.
                * **Dentro de `standardize_dataframe`:**
                    * Um prompt detalhado é construído (usando `get_standardize_dataframe_prompt` de `src/prompt_templates.py`), contendo o nome do arquivo, suas colunas originais e a lista de `CANONICAL_COLUMN_NAMES` com descrições (de `data_globals.py`).
                    * O `llm_for_mapping` é invocado com este prompt para obter um JSON com o mapeamento de colunas originais para canônicas.
                    * A resposta JSON do LLM é rigorosamente parseada e validada (usando as funções auxiliares `_extract_json_from_llm_output`, `_build_valid_rename_map`).
                    * As colunas do DataFrame são renomeadas conforme o mapeamento validado.
                    * Um conjunto final de colunas únicas e ordenadas é selecionado (usando `_apply_mapping_and_select_final_columns`).
                    * O DataFrame padronizado (com colunas genéricas como `CPF Colaborador`, `Nome do Item`, `Custo Mensal do Item`) é retornado.
        3.  **Armazenamento Global:** O dicionário contendo todos os DataFrames padronizados é armazenado em `data_globals._GLOBAL_LOADED_DATAFRAMES`.
    * **Objetivo:** Transformar todas as planilhas de entrada, com seus diversos formatos, em um conjunto consistente de DataFrames. Estes DataFrames utilizam um esquema genérico e padronizado (`CPF Colaborador`, `Nome do Item`, `Custo Mensal do Item`, etc.), tornando-os prontos para a fase de análise. O LLM (`llm_for_mapping`) é essencial aqui para a interpretação flexível dos nomes das colunas originais.
    * **Componentes Principais Envolvidos:** `main.py` (chamada a `load_and_standardize_data_phase`), `src/data_ingestion.py` (onde `load_and_standardize_data_phase` reside), `src/data_handler.py` (`standardize_dataframe` e suas funções auxiliares), `src/prompt_templates.py` (`get_standardize_dataframe_prompt`), `src/data_globals.py` (`CANONICAL_COLUMN_NAMES`, `_GLOBAL_LOADED_DATAFRAMES`).

---

### **Fase 2: Análise de Custos (Orquestrada pelo Agente 2)**

* **Passo 2.1: Agente 2 Decide Consolidar os Dados**
    * **O quê:** O `cost_analysis_agent_executor` (invocado de `main.py`) recebe uma instrução de alto nível (ex: "Realize a análise de custos completa..."). O LLM do Agente 2, guiado por seu `SYSTEM_PROMPT_AGENT_2` (de `src/prompts.py`), decide chamar a ferramenta `consolidate_all_data_tool`.
    * **Objetivo:** Iniciar o processo de unificação de todos os dados de custos em uma única tabela, preparando o terreno para o cálculo dos totais.
    * **Componentes Principais Envolvidos:** `main.py` (invocação do agente), `src/cost_analysis_agent.py` (`setup_cost_analysis_agent`, `consolidate_all_data_tool`), `src/prompts.py` (`SYSTEM_PROMPT_AGENT_2`).

* **Passo 2.2: Execução da Consolidação de Dados (Dentro da Ferramenta `consolidate_all_data_tool`)**
    * **O quê:**
        1.  A ferramenta `consolidate_all_data_tool` chama a função `consolidate_costs_with_llm_display_names` (de `src/data_processor.py`).
        2.  `consolidate_costs_with_llm_display_names`:
            * Identifica o DataFrame principal de colaboradores (`df_colaboradores`) a partir de `data_globals._GLOBAL_LOADED_DATAFRAMES`.
            * Itera sobre os demais DataFrames (que são os de itens de custo, já com colunas genéricas `CPF Colaborador`, `Nome do Item`, `Custo Mensal do Item`).
            * Para cada DataFrame de item (identificado por sua `df_key`, que é o nome do arquivo):
                * Chama `_get_display_name_from_llm(df_key, data_globals.LLM_AGENT2)`.
                    * `_get_display_name_from_llm` (em `src/data_processor.py`) usa `data_globals.LLM_AGENT2` e o prompt `get_display_name_from_df_key_prompt` (de `src/prompts.py`) para gerar um nome de exibição específico e limpo para o tipo de custo (ex: "Unimed", "AWS", "Seguro Viagem XPTO").
                * Com o `display_name` gerado, chama `merge_cost_data_flexible(final_consolidated_df, df_item_source, display_name_from_llm)` (de `src/data_processor.py`).
                    * `merge_cost_data` pega o DataFrame do item (com `Custo Mensal do Item`), agrega (soma) os custos por `CPF Colaborador` (para consolidar sub-itens), e renomeia a coluna de custo agregada para `f"Custo Mensal {display_name_gerado_pelo_LLM}"` (ex: `"Custo Mensal Unimed"`). Em seguida, fusiona este resultado na tabela consolidada principal (`final_consolidated_df`).
        3.  O DataFrame consolidado intermediário (com colunas de custo específicas, mas antes do cálculo do total por colaborador) é guardado em `data_globals._CONSOLIDATED_DF_PRE_TOTALS`.
        4.  A ferramenta `consolidate_all_data_tool` retorna uma mensagem de resumo para o Agente 2.
    * **Objetivo:** Unificar todos os custos de diferentes fontes (benefícios, ferramentas) em uma única tabela, associados a cada colaborador. Crucialmente, transformar as colunas de custo genéricas em colunas específicas e legíveis para o relatório final, usando o LLM para determinar esses nomes.
    * **Componentes Principais Envolvidos:** `src/cost_analysis_agent.py` (`consolidate_all_data_tool`), `src/data_processor.py` (`consolidate_costs_with_llm_display_names`, `_get_display_name_from_llm`, `merge_cost_data`), `src/prompts.py` (`get_display_name_from_df_key_prompt`), `data_globals.py` (`_GLOBAL_LOADED_DATAFRAMES`, `_CONSOLIDATED_DF_PRE_TOTALS`, `LLM_AGENT2`).

* **Passo 2.3: Agente 2 Decide Calcular os Custos Totais**
    * **O quê:** Após receber a confirmação da ferramenta de consolidação, o LLM do Agente 2 decide chamar `calculate_employee_total_cost_tool`.
    * **Objetivo:** Prosseguir para a etapa final de cálculo agregado por colaborador.
    * **Componentes Principais Envolvidos:** `src/cost_analysis_agent.py` (Agente 2, `calculate_employee_total_cost_tool`).

* **Passo 2.4: Execução do Cálculo de Custos Totais (Dentro da Ferramenta `calculate_employee_total_cost_tool`)**
    * **O quê:**
        1.  A ferramenta `calculate_employee_total_cost_tool` lê o DataFrame de `data_globals._CONSOLIDATED_DF_PRE_TOTALS`.
        2.  Chama a função `calculate_total_cost_per_collaborator` (de `src/data_processor.py`).
        3.  `calculate_total_cost_per_collaborator` identifica a coluna "Salario" e todas as colunas que começam com "Custo Mensal " (ex: "Custo Mensal Unimed", "Custo Mensal AWS"). Soma essas colunas para cada colaborador para criar a coluna final `"Custo Total Colaborador"`.
        4.  O DataFrame final, completamente processado, é guardado em `data_globals._GLOBAL_PROCESSED_DATAFRAME`.
        5.  A ferramenta retorna uma mensagem de resumo, incluindo uma prévia dos dados.
    * **Objetivo:** Calcular o custo agregado final para cada colaborador, somando seu salário e todos os custos de benefícios e ferramentas associados.
    * **Componentes Principais Envolvidos:** `src/cost_analysis_agent.py` (`calculate_employee_total_cost_tool`), `src/data_processor.py` (`calculate_total_cost_per_collaborator`), `data_globals.py` (`_CONSOLIDATED_DF_PRE_TOTALS`, `_GLOBAL_PROCESSED_DATAFRAME`).

* **Passo 2.5: Conclusão do Agente 2**
    * **O quê:** O Agente 2 recebe a observação da última ferramenta e conclui sua tarefa de análise, retornando uma mensagem final.
    * **Objetivo:** Finalizar a orquestração da análise de custos.
    * **Componentes Principais Envolvidos:** `src/cost_analysis_agent.py`.

---

### **Fase 3: Guardado do Relatório Final (Processo Python Direto)**

* **Passo 3.1: Verificação e Guardado do DataFrame Processado**
    * **O quê:** Em `main.py` (dentro de `run_processing_pipeline`), após o Agente 2 completar seu trabalho:
        1.  Verifica-se se `data_globals._GLOBAL_PROCESSED_DATAFRAME` contém dados válidos.
        2.  Se sim, a função `save_dataframe_to_excel` (de `src/data_ingestion.py`) é chamada, passando o DataFrame final e o `OUTPUT_REPORT_FILE`.
        3.  `save_dataframe_to_excel` lida com a criação de diretórios e o versionamento de nomes de arquivos para evitar sobrescrever arquivos existentes.
    * **Objetivo:** Persistir o resultado final da análise em um arquivo Excel de forma determinista e robusta, pronto para o usuário.
    * **Componentes Principais Envolvidos:** `main.py` (chamada a `save_dataframe_to_excel`), `src/data_ingestion.py` (`save_dataframe_to_excel`), `data_globals.py` (`_GLOBAL_PROCESSED_DATAFRAME`).

* **Passo 3.2: Fim do Pipeline**
    * **O quê:** O script `main.py` imprime uma mensagem indicando que todo o pipeline foi concluído.
    * **Objetivo:** Informar o término do processo.
    * **Componentes Principais Envolvidos:** `main.py`.

---

### **Vantagens Gerais da Arquitetura Adotada**

* **Flexibilidade Robusta:** O sistema pode lidar com variações significativas nos nomes das colunas das planilhas de entrada graças ao LLM na Fase 1.
* **Escalabilidade para Novos Tipos de Dados:**
    * Para novas planilhas de benefícios ou ferramentas, a Fase 1 (mapeamento LLM para esquema genérico) deve conseguir se adaptar.
    * A Fase 2, através de `_get_display_name_from_llm`, tentará gerar um nome de exibição para este novo tipo para o relatório final.
* **Manutenibilidade:** A separação em módulos e a centralização do estado e dos prompts tornam o código mais fácil de entender e evoluir.
* **Eficiência Equilibrada:** Tarefas repetitivas são feitas em Python/Pandas, enquanto os LLMs são reservados para interpretação de linguagem e orquestração.
* **Relatório Final Claro e Útil:** O esforço para gerar nomes de coluna específicos aumenta o valor para o usuário.
---
## Modelos LLM Escolhidos e Justificativas

A escolha dos modelos de linguagem (LLMs) e suas configurações foi pensada para otimizar tanto a performance quanto o custo (em termos de tokens) para as diferentes etapas do projeto. Utilizamos a API da Groq para acesso aos LLMs.

### LLM para Padronização de Colunas (Fase 1 - `llm_for_mapping`)

* **Modelo Inicialmente Considerado/Utilizado:** Um modelo LLM mais robusto e com maior capacidade de interpretação (primeiro `deepseek-r1-distill-llama-70b` e finalmente `llama-3.3-70b-versatile`).
* **Temperatura:** `0.1` (ou uma temperatura baixa para manter a consistência, mas com alguma flexibilidade para o mapeamento).
* **Justificativa:**
    * A Fase 1, onde ocorre a padronização dos nomes das colunas de cada planilha (`standardize_dataframe`), é uma tarefa complexa que exige que o LLM compreenda variações nos nomes das colunas, interprete o contexto do nome do arquivo e das colunas originais, e siga instruções de formato JSON estritas.
    * Um modelo maior e mais capaz tende a ser mais preciso e robusto para esta tarefa crítica, minimizando erros de mapeamento que poderiam comprometer todo o fluxo subsequente.
    * A capacidade de processar um volume maior de tokens por minuto também foi uma consideração, dado que esta etapa envolve uma chamada LLM por arquivo.
* **Limites de Tokens (Exemplo Baseado na sua Informação):**
    * Tokens por Minuto (TPM): 12.000
    * Tokens por Dia (TPD): 100.000

### LLM para Agente de Análise e Geração de Nomes de Exibição (Agente 2 - `llm_for_analysis_agent`)

* **Modelo Utilizado:** `llama3-8b-8192`.
* **Temperatura:** `0.0` (para maior determinismo nas decisões do agente e na geração dos nomes de exibição, que deve seguir um padrão).
* **Justificativa:**
    * Para a orquestração das ferramentas do Agente 2 (`consolidate_all_data_tool`, `calculate_employee_total_cost_tool`) e para a tarefa de gerar os "display names" limpos para as colunas de custo finais (dentro de `_get_display_name_from_llm`), um modelo como o Llama 3 8B é geralmente suficiente.
    * A tarefa de gerar o `display_name` a partir do nome do arquivo (`df_key`) é mais direcionada e menos complexa do que o mapeamento inicial de todas as colunas de uma planilha.
    * Este modelo oferece um bom equilíbrio entre capacidade e eficiência no uso de tokens para estas tarefas de orquestração e geração de texto mais contida.
* **Limites de Tokens:**
    * Tokens por Minuto (TPM): 6.000
    * Tokens por Dia (TPD): 500.000
    *(Estes limites são específicos do provedor/modelo e devem ser verificados, pois podem mudar).*

A estratégia de usar modelos diferentes ou configurações diferentes para cada fase permite otimizar os recursos: um modelo mais potente para a tarefa mais exigente de padronização inicial por arquivo, e um modelo eficiente para a orquestração e as tarefas mais contidas do segundo agente, alem da questão de poder usar mais tokens.

---

## Limitações do Projeto e Suposições

É importante entender as limitações e as suposições sob as quais este projeto foi construído para garantir seu funcionamento adequado:

* **Dependência de uma Planilha Base de Colaboradores:**
    O sistema assume a existência de uma planilha principal de "colaboradores" que contém informações fundamentais e fixas, como `CPF Colaborador`, `Nome Colaborador` e `Salario`. Esta planilha serve como a base para a consolidação dos demais custos. Sem ela, ou se ela não contiver `CPF Colaborador`, o processo de consolidação falhará.

* **Suposição sobre Colunas de Custo Mensal nas Planilhas de Itens:**
    Para que a Fase 1 de padronização funcione corretamente, assume-se que cada planilha de benefício ou ferramenta que precisa ser processada contenha pelo menos uma coluna que represente o "custo mensal" ou um valor total relevante para aquele item/serviço. O LLM (`llm_for_mapping`) é instruído a encontrar tal coluna e mapeá-la para o canônico `"Custo Mensal do Item"`. Se essa informação de custo estiver ausente ou for apresentada de forma muito ambígua, a padronização desse custo pode falhar para aquele arquivo.

* **Limites de Taxa da API LLM (Tokens por Minuto e por Dia):**
    O projeto depende de chamadas a uma API de LLM (Groq). Estas APIs geralmente têm limites de taxa:
    * **Tokens por Minuto (TPM):** O número de tokens que podem ser processados em um minuto. Para a Fase 1, onde há uma chamada LLM por arquivo para `standardize_dataframe`, e para a Fase 2, onde há uma chamada LLM por tipo de arquivo para `_get_display_name_from_llm`, um grande número de arquivos pode levar a atingir este limite, causando lentidão ou necessidade de pausas. (Ex: 12.000 TPM para o modelo de mapeamento, 6.000 TPM para o modelo do Agente 2).
    * **Tokens por Dia (TPD):** O total de tokens que podem ser processados em um período de 24 horas. Processamentos muito extensos ou frequentes podem esbarrar neste limite. (Ex: 100.000 TPD para o modelo de mapeamento, 500.000 TPD para o modelo do Agente 2).
    Estes limites são fatores operacionais importantes a serem considerados.

* **Especificidade do Agente (Não é uma Solução Genérica Universal):**
    Embora o sistema seja projetado para ser flexível com os nomes das colunas de entrada, ele foi construído e treinado (através dos prompts e `CANONICAL_COLUMN_NAMES`) para um contexto específico de análise de custos de colaboradores. Ele não é um agente de propósito geral capaz de processar qualquer tipo de planilha para qualquer finalidade. Sua eficácia depende da similaridade dos novos dados com os padrões para os quais foi orientado.

* **Qualidade da Inferência do LLM:**
    O sucesso de tarefas chave, como o mapeamento correto de colunas na Fase 1 e a geração de `display_names` na Fase 2, depende da capacidade de inferência do LLM. Prompts bem elaborados e descrições claras nos `CANONICAL_COLUMN_NAMES` são muito importantes, mas sempre haverá casos onde o LLM pode interpretar algo de forma inesperada. Testes e ajustes iterativos nos prompts podem ser necessários ao encontrar novas variações de planilhas.

---