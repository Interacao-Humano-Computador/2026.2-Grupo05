## Histórico de Versão e Contribuição

| Data | Versão | Descrição | Autor(es) | Revisor(es) | Declaração de Uso de IA |
| :---: | :---: | :--- | :--- | :--- | :--- |
| 28/11/2026 | `1.0` | Consolidação da Apresentação do Projeto Final com todos os tópicos, tabelas de rastreabilidade, gravações e síntese de ferramentas e IA Generativa. | [Igor Dantas Araújo](https://github.com/IgorDARAUJO) | [Gabriel Melo](https://github.com/gabriellcardone-06) | Google Gemini: apoio na estruturação das tabelas em Markdown e revisão gramatical. |

---

# Apresentação do Projeto Final

Este documento consolida a **Apresentação do Projeto Final** do **Grupo 05** na disciplina de **Interação Humano-Computador (IHC)**, ministrada pelo Prof. André Barros de Sales na Universidade de Brasília (FCTE/UnB). O relatório sintetiza, com rastreabilidade direta para os artefatos produzidos ao longo do semestre, o portal escolhido, o ciclo de vida adotado, o planejamento, a execução das etapas, os resultados alcançados, as ferramentas, técnicas, avaliações de protótipos, gravações, facilidades/dificuldades da equipe e o uso de Inteligência Artificial Generativa.

---

## 1. Site Selecionado para o Projeto

O sistema escolhido como objeto de estudo e intervenção em IHC foi o portal oficial da **Secretaria de Estado de Transporte e Mobilidade do Distrito Federal (SEMOB-DF)** ([semob.df.gov.br](https://www.semob.df.gov.br/)). A seleção ocorreu após a avaliação comparativa de portais públicos governamentais documentada em [Sites Avaliados e Descartados](../planejamento/selecao_v2.md) e justificada integralmente em [Site Selecionado: Portal da SEMOB-DF](../planejamento/escolha-semob.md).

### 1.1 Justificativa da Escolha e Aspectos Selecionados

| Critério / Aspecto | Síntese da Justificativa | Artefato de Referência |
| :--- | :--- | :--- |
| **Impacto Social e Diversidade de Usuários** | O transporte público atende um público amplo e heterogêneo no DF (estudantes, trabalhadores, idosos, pessoas com deficiência e motoristas), exigindo alta usabilidade e acessibilidade (e-MAG / WCAG 2.1). | [Site Selecionado](../planejamento/escolha-semob.md#2-motivacao-da-escolha) |
| **Oportunidades Concretas de Intervenção** | A inspeção heurística preliminar identificou problemas de severidade grave e catastrófica: links quebrados em *"Serviços Mais Procurados"* (erro de DNS), baixo contraste tipográfico, imagens sem carregamento (HTTP 404), duplicação de widgets flutuantes (VLibras) e inconsistência no menu principal. | [Problemas de IHC](../planejamento/escolha-semob.md#4-problemas-de-ihc-encontrados-no-portal) |
| **Acesso Direto ao Público-Alvo** | Facilidade de recrutamento de usuários reais do transporte público coletivo do DF (STPC/DF) para entrevistas, brainstorming e avaliações empíricas dos protótipos. | [Critérios de Seleção](../planejamento/escolha-semob.md#3-criterios-de-selecao) |
| **Aspectos Trabalhados no Projeto** | Fluxos críticos de mobilidade urbana: alerta inteligente de saída de casa (`TAR-01`), pré-agendamento no DF Acessível (`TAR-02`), planejamento de rota porta a porta (`TAR-03`), rotinas de motoristas (`TAR-04`/`TAR-05`), consulta em tempo real no DF no Ponto (`TAR-06`), indisponibilidade de crédito de Vale-Transporte (`TAR-07`), registro de reclamação sobre ônibus (`TAR-08`) e limite do Vale-Transporte (`TAR-09`). | [Análise de Tarefas](../analise-de-requisitos/analise-de-tarefas/index.md) |

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base em escolha-semob.md e selecao_v2.md.</em></p>
</div>

---

## 2. Ciclo de Vida Utilizado no Projeto

O grupo adotou o ciclo de vida da **Engenharia de Usabilidade de Mayhew** (MAYHEW, 1999 *apud* BARBOSA et al., 2021), estruturado em três grandes fases iterativas: **Análise de Requisitos**, **Design, Avaliação e Desenvolvimento** (em três níveis crescentes de detalhamento) e **Instalação**.

* **Justificativa da Escolha:** Em comparação a processos menos prescritivos (como o Ciclo de Vida em Estrela), o ciclo de Mayhew apresenta etapas sequenciais, bem delimitadas e com critérios explícitos de transição e avaliação. Essa estruturação reduz a subjetividade na condução do trabalho por uma equipe de sete integrantes e garante o alinhamento contínuo com as metas de usabilidade e o Guia de Estilo.
* **Adaptação ao Portal Existente:** Como o portal da SEMOB-DF já se encontra em produção, o trabalho iniciou-se pela observação da fase de **Instalação** (diagnóstico do sistema atual), retroalimentando a **Análise de Requisitos** e seguindo pelos três níveis de **Design, Avaliação e Desenvolvimento**.
* **Documentação completa:** [Processo de Design](../planejamento/ProcessoDesign.md).

---

## 3. Planejamento dos Recursos e das Entregas

O planejamento das oito etapas do projeto, contemplando datas previstas, períodos de revisão por pares, gravações, ajustes pós-feedback, alocação de recursos e execução real, encontra-se distribuído nos artefatos consolidados na **Tabela 1**.

<div align="center">
<p><strong>Tabela 1</strong> — Rastreabilidade do Planejamento de Recursos, Entregas e Execução</p>
</div>

| Dimensão do Planejamento | Descrição | Link do Artefato |
| :--- | :--- | :--- |
| **Cronograma Planejado e Executado** | Cronograma macro das 8 etapas e detalhamento planejado vs. executado de cada entrega. | [Cronograma](../planejamento/cronograma.md) |
| **Disponibilidade da Equipe** | Mapa de calor (*heatmap*) de horários disponíveis dos 7 integrantes para reuniões e inspeções. | [Mapa de Disponibilidade](../planejamento/HeatMap_do_Grupo.md) |
| **Recursos e Ferramentas** | Catálogo das ferramentas tecnológicas de comunicação, versionamento, prototipação e gravação. | [Ferramentas do Projeto](../planejamento/Ferramentas_do_Projeto.md) |
| **Logística das Avaliações** | Organização de sessões, papéis e protocolos de testes-piloto nos níveis de avaliação. | [Cronograma e Logística (Nível 1)](../design-avaliacao-desenvolvimento/nivel1/cronograma-e-logistica-das-sessoes.md) |
| **Acompanhamento de Entregas e Contribuições** | Consolidação do status de execução, autoria, revisão e gravações das Etapas 1 a 8. | [Contribuições da Equipe](../contribuicoes/index.md) |

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026).</em></p>
</div>

### 3.1 Resumo do Cronograma Planejado vs. Executado

| Etapa | Foco da Entrega | Período Planejado | Situação Executada |
| :---: | :--- | :---: | :--- |
| **1** | Planejamento, Equipe, Seleção do Site, Processo de Design e Ferramentas | 20/08 a 06/09/2026 | Concluída (apresentação e inspeção registradas) |
| **2** | Perfil do Usuário, Aspectos Éticos, Cenários, Personas e Análise de Tarefas | 07/09 a 27/09/2026 | Concluída (autoinspeção, inspeção do Grupo 03 e apresentação registradas) |
| **3** | Princípios Gerais de Projeto, Metas de Usabilidade e Guia de Estilo | 28/09 a 06/10/2026 | Concluída (inspeção do Grupo 06 e apresentação registradas) |
| **4** | Storyboards e Planejamento da Avaliação (Nível 1) | 07/10 a 13/10/2026 | Artefatos concluídos; apresentação e inspeção da etapa não realizadas |
| **5** | Relatos do Nível 1 e Planejamento do Protótipo de Papel (Nível 2) | 14/10 a 25/10/2026 | Concluída (5 relatos do Nível 1, 7 planejamentos do Nível 2, piloto, inspeções e apresentação) |
| **6** | Relatos do Protótipo de Papel e Planejamento da Alta Fidelidade (Nível 3) | 26/10 a 03/11/2026 | Concluída (7 relatos do Nível 2, 7 planejamentos do Nível 3, inspeções e apresentação) |
| **7** | Relatos da Avaliação do Protótipo de Alta Fidelidade (Nível 3) | 04/11 a 15/11/2026 | Concluída (teste-piloto, 7 relatos do Nível 3, inspeção do Grupo +1 e apresentação) |
| **8** | Verificação dos Artefatos e Inspeção Geral (Método de Fagan) | 16/11 a 24/11/2026 | Listas v2.0 e [Inspeção Geral](inspecao-geral.md) concluídas; apresentação final em consolidação |

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base em cronograma.md e contribuicoes/index.md.</em></p>
</div>

---

## 4. Execução do Projeto por Etapa do Ciclo de Vida

A execução seguiu rigorosamente as fases da **Engenharia de Usabilidade de Mayhew**, integrando verificações cruzadas ao final das entregas:

1. **Diagnóstico Inicial (Instalação / Etapa 1):** A equipe configurou a infraestrutura do repositório em MkDocs/GitHub Pages, inspecionou portais governamentais candidatos, selecionou o portal da SEMOB-DF com base em problemas heurísticos concretos e definiu o ciclo de vida, as ferramentas e o cronograma ([Planejamento](../planejamento/escolha-semob.md)).
2. **Análise de Requisitos — Usuários e Tarefas (Etapa 2):** Foram definidos os [Aspectos Éticos e o TCLE](../analise-de-requisitos/aspectos-eticos.md) e aplicadas técnicas de elicitação empírica ([Entrevistas](../analise-de-requisitos/entrevistas.md), [Brainstorming](../analise-de-requisitos/brainstorm.md) e [Análise de Documentos](../analise-de-requisitos/analise-de-documentos.md)). A partir dos dados, construíram-se **3 Perfis de Usuário** (Primário, Secundário e Terciário), **8 Personas**, **11 Cenários de Uso** e **9 Análises de Tarefas** utilizando HTA, CTT e GOMS ([Análise de Requisitos](../analise-de-requisitos/index.md)).
3. **Análise de Requisitos — Princípios, Metas e Guia de Estilo (Etapa 3):** Estabeleceram-se as [Metas de Usabilidade](../analise-de-requisitos/principios-gerais/metas-de-usabilidade.md), analisaram-se **9 Princípios Gerais de Projeto** aplicados ao portal e consolidou-se o [Guia de Estilo](../analise-de-requisitos/guia-de-estilo/introducao.md) (elementos de interface, interação, ação e vocabulário).
4. **Design, Avaliação e Desenvolvimento — Nível 1 (Etapas 4 e 5):** Elaboraram-se os [Storyboards](../design-avaliacao-desenvolvimento/nivel1/storyboards.md) e os planejamentos individuais de avaliação e relato (Framework DECIDE), calibrados pelo [Teste-Piloto do Nível 1](../design-avaliacao-desenvolvimento/nivel1/planejamento-e-protocolo-do-teste-piloto.md) ([Ata 7](../atas/ata7.md)). Na sequência, cinco integrantes conduziram e relataram entrevistas de validação dos storyboards e análises de tarefas com usuários reais.
5. **Design, Avaliação e Desenvolvimento — Nível 2 (Etapas 5 e 6):** Todos os sete integrantes planejaram, confeccionaram e avaliaram **protótipos de baixa fidelidade em papel** para suas respectivas tarefas, precedidos pelo [Teste-Piloto do Nível 2](../design-avaliacao-desenvolvimento/nivel2/teste-piloto.md) ([Ata 9](../atas/ata9.md)), consolidando os problemas de usabilidade e as diretrizes para a prototipação digital.
6. **Design, Avaliação e Desenvolvimento — Nível 3 (Etapas 6 e 7):** A partir dos aprendizados do papel e do Guia de Estilo, foram desenvolvidos e avaliados **7 protótipos interativos de alta fidelidade** (em **Figma** e em **HTML5/CSS3/JS** navegável), calibrados pelo [Teste-Piloto do Nível 3](../design-avaliacao-desenvolvimento/nivel3/teste-piloto.md) ([Ata 12](../atas/ata12.md)). Todos os sete relatos individuais de alta fidelidade foram publicados com gravações, TCLEs e planos de reprojeto.
7. **Verificação e Inspeção Geral (Etapa 8):** As listas de verificação das Entregas 1 a 7 foram padronizadas na [Versão 2.0](../verificacao/index.md), e o grupo executou a [Inspeção Geral do Projeto](inspecao-geral.md) baseada no método de Fagan (1976), registrando não conformidades, itens incompletos e encaminhamentos de retrabalho.

---

## 5. Resultados Alcançados

Em relação ao objetivo central do projeto — diagnosticar as barreiras de interação do portal da SEMOB-DF e propor soluções centradas no usuário que atendam às metas de usabilidade e acessibilidade — o projeto alcançou os seguintes resultados concretos:

* **Mapeamento Abrangente do Domínio:** Consolidação de 3 perfis de usuário, 8 personas, 11 cenários realistas e 9 análises de tarefas (HTA, CTT e GOMS) cobrindo passageiros, pessoas com mobilidade reduzida, trabalhadores usuários de Vale-Transporte, motoristas e equipe técnica.
* **Padronização Visual e Comportamental:** Definição de um [Guia de Estilo](../analise-de-requisitos/guia-de-estilo/introducao.md) orientado a *mobile-first*, contraste WCAG AA, rótulos expressivos no padrão `[Verbo + Ação]` e redução de carga cognitiva.
* **Validação Iterativa em Três Níveis:**
  * **Nível 1:** 5 avaliações empíricas de storyboards e modelos de tarefas com usuários reais, validando a pertinência das funcionalidades propostas.
  * **Nível 2:** 7 protótipos de papel avaliados com 7 usuários externos (1 por funcionalidade), permitindo correções rápidas de fluxos, rótulos e mensagens antes da implementação digital.
  * **Nível 3:** 7 protótipos de alta fidelidade avaliados com **18 participantes externos** no total, alcançando elevadas taxas de conclusão sem ajuda e identificando apenas ajustes pontuais de severidade leve a moderada (como arredondamento de componentes, suavização de transições de alertas e refinamento de hierarquia visual).
* **Garantia de Qualidade e Rastreabilidade:** Execução de inspeções cruzadas com outros grupos (Grupos 03, 06 e 07), autoinspeções gravadas e uma [Inspeção Geral](inspecao-geral.md) pelo método de Fagan que identificou **20 ocorrências** (12 não conformidades e 8 itens incompletos) com plano de retrabalho documentado.

---

## 6. Ferramentas Utilizadas em Cada Etapa do Projeto

A **Tabela 2** sintetiza as ferramentas adotadas pelo Grupo 05, sua finalidade e as etapas em que foram efetivamente utilizadas, consolidando e atualizando o catálogo de [Ferramentas do Projeto](../planejamento/Ferramentas_do_Projeto.md).

<div align="center">
<p><strong>Tabela 2</strong> — Ferramentas Utilizadas e Etapas de Aplicação</p>
</div>

| Ferramenta | Finalidade no Projeto | Etapas de Utilização |
| :--- | :--- | :---: |
| **GitHub / GitHub Pages** | Versionamento de código e documentação, hospedagem do site estático e rastreabilidade de contribuições. | Etapas 1 a 8 e Final |
| **MkDocs (Material)** | Geração da documentação estática em Markdown para publicação no GitHub Pages. | Etapas 1 a 8 e Final |
| **VS Code** | Editor principal para redação em Markdown, manutenção do `mkdocs.yml` e desenvolvimento de protótipos HTML. | Etapas 1 a 8 e Final |
| **Microsoft Teams** | Reuniões síncronas de alinhamento, inspeções do próprio grupo e de grupos alternados, e gravação de sessões. | Etapas 1 a 8 |
| **WhatsApp** | Comunicação ágil diária, alinhamento de prazos e coordenação de revisões. | Etapas 1 a 8 e Final |
| **When2meet** | Cruzamento de disponibilidade de horários dos integrantes (*heatmap*). | Etapa 1 |
| **Google Docs** | Rascunho colaborativo de roteiros, TCLEs e textos preliminares. | Etapas 1 a 8 |
| **LaTeX / Overleaf** | Apoio à formatação de documentos e relatórios acadêmicos auxiliares. | Etapas 1 a 8 |
| **YouTube** | Hospedagem (como "não listado") das gravações de apresentações, inspeções, entrevistas, testes-piloto e avaliações. | Etapas 1 a 8 e Final |
| **123APPS / OBS / Gravador de Tela** | Captura de tela e áudio para apresentações assíncronas e testes de usabilidade. | Etapas 1 a 8 |
| **CapCut** | Edição, cortes, sincronização de câmeras (rosto + tela) e ajustes de áudio dos vídeos. | Etapas 1 a 8 |
| **Figma** | Criação de protótipos interativos de alta fidelidade (TAR-01, TAR-02, TAR-07, TAR-08) e validação visual do Guia de Estilo. | Etapas 6 e 7 |
| **HTML5 / CSS3 / JavaScript** | Desenvolvimento de protótipos navegáveis de alta fidelidade publicados no GitHub Pages (TAR-03, TAR-06, TAR-09). | Etapas 6 e 7 |
| **Google Gemini** | Revisão textual, estruturação de tabelas Markdown, geração de imagens de personas e apoio à organização de dados. | Etapas 1 a 8 e Final |
| **Claude / Claude Code (Anthropic)** | Apoio à implementação de protótipos HTML navegáveis, auditoria de links internos e revisão textual/estrutural. | Etapas 5, 6, 7 e 8 |

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base em Ferramentas_do_Projeto.md e nos registros do repositório.</em></p>
</div>

---

## 7. Técnicas Utilizadas e Participantes do Grupo

A **Tabela 3** sintetiza as técnicas de elicitação, modelagem, design, avaliação e verificação aplicadas durante o projeto e os respectivos integrantes do Grupo 05 que as executaram.

<div align="center">
<p><strong>Tabela 3</strong> — Técnicas Utilizadas na Execução do Projeto por Integrante</p>
</div>

| Técnica | Categoria | Participantes do Grupo que Utilizaram | Evidência / Artefato |
| :--- | :--- | :--- | :--- |
| **Inspeção Heurística (Nielsen)** | Avaliação / Diagnóstico | Carlos Henrique, Rodrigo Carvalho (e apoio na seleção de sites pelo grupo) | [Site Selecionado](../planejamento/escolha-semob.md) e [Sites Avaliados](../planejamento/selecao_v2.md) |
| **Entrevista Semiestruturada** | Elicitação / Avaliação | Carlos Henrique, Rodrigo Carvalho, Igor Dantas, Gabriel Melo, Lucas Araújo, Arthur Mariani, Tomás Garcia | [Entrevistas](../analise-de-requisitos/entrevistas.md) e Relatos (Níveis 1, 2 e 3) |
| **Brainstorming** | Elicitação | Lucas Araújo, Arthur Mariani (revisão: Carlos Henrique) | [Brainstorming](../analise-de-requisitos/brainstorm.md) |
| **Análise de Documentos** | Elicitação | Gabriel Melo e Igor Dantas | [Análise de Documentos](../analise-de-requisitos/analise-de-documentos.md) |
| **Perfis de Usuário** | Modelagem de Usuários | Gabriel Melo, Igor Dantas, Carlos Henrique, Rodrigo Carvalho (revisão: Arthur Mariani) | [Perfis de Usuário](../analise-de-requisitos/perfis-de-usuario/index.md) |
| **Personas** | Modelagem de Usuários | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Personas](../analise-de-requisitos/personas/index.md) |
| **Cenários de Uso** | Modelagem de Tarefas | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Cenários](../analise-de-requisitos/cenarios/index.md) |
| **Análise Hierárquica de Tarefas (HTA)** | Análise de Tarefas | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Análise de Tarefas](../analise-de-requisitos/analise-de-tarefas/index.md) |
| **ConcurTaskTrees (CTT)** | Análise de Tarefas | Igor Dantas, Gabriel Melo, Carlos Henrique, Arthur Mariani, Lucas Araújo, Tomás Garcia | [Análise de Tarefas](../analise-de-requisitos/analise-de-tarefas/index.md) |
| **GOMS / KLM** | Análise de Tarefas | Carlos Henrique, Rodrigo Carvalho (GOMS); Lucas Araújo (KLM no Nível 3) | [TAR-06](../analise-de-requisitos/analise-de-tarefas/tar-06-df-no-ponto.md#4-goms) e [TAR-08](../analise-de-requisitos/analise-de-tarefas/tar-08-reclamacao-onibus.md#3-goms) |
| **Storyboarding** | Design Conceitual (Nível 1) | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Storyboards](../design-avaliacao-desenvolvimento/nivel1/storyboards.md) |
| **Framework DECIDE** | Planejamento de Avaliação | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Design, Avaliação e Desenvolvimento](../design-avaliacao-desenvolvimento/index.md) |
| **Teste-Piloto** | Calibração de Avaliação | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Ata 7](../atas/ata7.md), [Ata 9](../atas/ata9.md) e [Ata 12](../atas/ata12.md) |
| **Prototipação em Papel** | Design e Avaliação (Nível 2) | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Nível 2](../design-avaliacao-desenvolvimento/index.md) |
| **Prototipação de Alta Fidelidade** | Design e Avaliação (Nível 3) | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Nível 3](../design-avaliacao-desenvolvimento/index.md) |
| **Teste de Usabilidade e *Think Aloud*** | Avaliação Empírica | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | Relatos Individuais (Níveis 2 e 3) |
| **Inspeção por Lista de Verificação e Método de Fagan** | Verificação e Qualidade | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Verificação](../verificacao/index.md) e [Inspeção Geral](inspecao-geral.md) |

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base nos artefatos publicados no repositório.</em></p>
</div>

---

## 8. Artefatos e Atividades Realizados no Projeto por Integrante

A **Tabela 4** reproduz a estrutura da aba **Exemplo IHC** da planilha de afinamento de participações (*Tabela 1*), mantendo as mesmas colunas (Etapa, Artefato/Atividade e os 7 integrantes do Grupo 05) e as mesmas linhas por etapa, com hiperlinks diretos para o artefato ou trecho específico de cada integrante, considerando tanto a autoria efetiva quanto a presença registrada nas atas de inspeção e verificação.

> **Dica de visualização:** A tabela possui rolagem horizontal para facilitar a navegação em telas menores. Cada número com hiperlink direciona diretamente para o artefato (ou seção específica da página) produzido ou avaliado por aquele integrante. Para a listagem completa de contribuições, consulte também [Contribuições da Equipe](../contribuicoes/index.md).

<div align="center">
<p><strong>Tabela 4</strong> — Afinamento de Participações: Artefatos e Atividades por Etapa e por Integrante (Modelo Tabela 1)</p>
</div>

<div style="overflow-x: auto;" markdown="1">

| Etapa | Artefato / Atividade | Arthur Mariani | Carlos Henrique | Gabriel Melo | Igor Dantas | Lucas Araújo | Rodrigo Carvalho | Tomás Garcia |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Etapa 1** | Sites avaliados | [1](../planejamento/selecao_v2.md) | 2 ([1](../planejamento/selecao_v2.md), [2](../planejamento/escolha-semob.md)) | [1](../planejamento/selecao_v2.md) | [1](../planejamento/selecao_v2.md) | [1](../planejamento/selecao_v2.md) | [1](../planejamento/selecao_v2.md) | [1](../planejamento/selecao_v2.md) |
|  | Processo de design | 0 | 0 | 0 | 0 | 0 | 0 | [1](../planejamento/ProcessoDesign.md) |
|  | Cronograma | 0 | 0 | 0 | [1](../planejamento/cronograma.md#3-entrega-1-planejamento-do-projeto) | 0 | 0 | 0 |
|  | **Total de documentos criados:** | **1** | **2** | **1** | **2** | **1** | **1** | **2** |
| | **Total de documentos revisados:** | **6** | **3** | **1** | **3** | **0** | **1** | **2** |
| **Etapa 2** | Atas e apresentações (artefatos) | 2 ([1](../atas/ata3.md), [2](../apresentacoes/index.md#32-apresentacao-da-entrega-2-perfil-do-usuario-e-analise-de-tarefas)) | 2 ([1](../atas/ata3.md), [2](../apresentacoes/index.md#32-apresentacao-da-entrega-2-perfil-do-usuario-e-analise-de-tarefas)) | 2 ([1](../atas/ata3.md), [2](../apresentacoes/index.md#32-apresentacao-da-entrega-2-perfil-do-usuario-e-analise-de-tarefas)) | 2 ([1](../atas/ata3.md), [2](../apresentacoes/index.md#32-apresentacao-da-entrega-2-perfil-do-usuario-e-analise-de-tarefas)) | 2 ([1](../atas/ata3.md), [2](../apresentacoes/index.md#32-apresentacao-da-entrega-2-perfil-do-usuario-e-analise-de-tarefas)) | 2 ([1](../atas/ata3.md), [2](../apresentacoes/index.md#32-apresentacao-da-entrega-2-perfil-do-usuario-e-analise-de-tarefas)) | 2 ([1](../atas/ata3.md), [2](../apresentacoes/index.md#32-apresentacao-da-entrega-2-perfil-do-usuario-e-analise-de-tarefas)) |
|  | Cronograma | 0 | 0 | 0 | [1](../planejamento/cronograma.md#4-entrega-2-perfil-do-usuario-e-analise-de-tarefas) | 0 | 0 | 0 |
|  | Aspectos Éticos | 0 | 0 | 0 | [1](../analise-de-requisitos/aspectos-eticos.md) | 0 | 0 | 0 |
|  | Análise de Tarefas - GOMS | 0 | [1](../analise-de-requisitos/analise-de-tarefas/tar-06-df-no-ponto.md#4-goms) | 0 | 0 | 0 | [1](../analise-de-requisitos/analise-de-tarefas/tar-08-reclamacao-onibus.md#3-goms) | 0 |
|  | Análise de Tarefas - HTA | [1](../analise-de-requisitos/analise-de-tarefas/tar-07-credito-vale-transporte.md#3-analise-hierarquica-de-tarefas-hta) | 2 ([1](../analise-de-requisitos/analise-de-tarefas/analise-hta-ctt-motorista.md#3-parte-i-analise-hierarquica-de-tarefas-hta), [2](../analise-de-requisitos/analise-de-tarefas/tar-06-df-no-ponto.md#3-analise-hierarquica-de-tarefas-hta)) | [1](../analise-de-requisitos/analise-de-tarefas/tar-02-df-acessivel.md#3-analise-hierarquica-de-tarefas-hta) | [1](../analise-de-requisitos/analise-de-tarefas/tar-01-alerta-saida.md#3-analise-hierarquica-de-tarefas-hta) | [1](../analise-de-requisitos/analise-de-tarefas/tar-03-planejamento-rota.md#3-analise-hierarquica-de-tarefas-hta) | [1](../analise-de-requisitos/analise-de-tarefas/tar-08-reclamacao-onibus.md#2-analise-hierarquica-de-tarefas-hta) | [1](../analise-de-requisitos/analise-de-tarefas/tar-09-limite-vale-transporte.md#3-analise-hierarquica-de-tarefas-hta) |
|  | Análise de Tarefas - CTT | [1](../analise-de-requisitos/analise-de-tarefas/tar-07-credito-vale-transporte.md#4-concurtasktrees-ctt) | [1](../analise-de-requisitos/analise-de-tarefas/analise-hta-ctt-motorista.md#4-parte-ii-arvores-de-tarefas-concorrentes-concurtasktrees-ctt) | [1](../analise-de-requisitos/analise-de-tarefas/tar-02-df-acessivel.md#4-concurtasktrees-ctt) | [1](../analise-de-requisitos/analise-de-tarefas/tar-01-alerta-saida.md#4-concurtasktrees-ctt) | [1](../analise-de-requisitos/analise-de-tarefas/tar-03-planejamento-rota.md#4-concurtasktrees-ctt) | 0 | [1](../analise-de-requisitos/analise-de-tarefas/tar-09-limite-vale-transporte.md#4-concurtasktrees-ctt) |
|  | Perfil de Usuário | 0 | [1](../analise-de-requisitos/perfis-de-usuario/perfil-motorista.md) | [1](../analise-de-requisitos/perfis-de-usuario/perfil-primario.md) | [1](../analise-de-requisitos/perfis-de-usuario/perfil-primario.md) | 0 | [1](../analise-de-requisitos/perfis-de-usuario/perfil-secundario.md) | 0 |
|  | Perfil de Usuário - Técnica de Elicitação | [1](../analise-de-requisitos/brainstorm.md) | 2 ([1](../analise-de-requisitos/entrevistas.md#41-entrevista-01-potencial-usuario-do-semob-df-motorista-de-onibus), [2](../analise-de-requisitos/entrevistas.md#42-entrevista-02-desenvolvedores-semob-df)) | 2 ([1](../analise-de-requisitos/entrevistas.md#44-entrevista-04-usuario-primario-semob-df), [2](../analise-de-requisitos/analise-de-documentos.md#21-pesquisa-distrital-por-amostra-de-domicilios-pdad-2021)) | 2 ([1](../analise-de-requisitos/entrevistas.md#43-entrevista-03-usuario-primario-semob-df), [2](../analise-de-requisitos/analise-de-documentos.md#22-relatorio-de-ouvidoria-1o-trimestre-de-2026-parte-geral)) | [1](../analise-de-requisitos/brainstorm.md) | 2 ([1](../analise-de-requisitos/entrevistas.md#42-entrevista-02-desenvolvedores-semob-df), [2](../analise-de-requisitos/entrevistas.md#41-entrevista-01-potencial-usuario-do-semob-df-motorista-de-onibus)) | [1](../analise-de-requisitos/entrevistas.md#45-entrevista-05-usuario-primario-semob-df) |
|  | Cenários | [1](../analise-de-requisitos/cenarios/cenario-4-credito-vale-transporte.md) | 4 ([1](../analise-de-requisitos/cenarios/cenario-5-consulta-escala.md), [2](../analise-de-requisitos/cenarios/cenario-6-alerta-desvio.md), [3](../analise-de-requisitos/cenarios/cenario-7-duvida-passageiro.md), [4](../analise-de-requisitos/cenarios/cenario-8-conflito-catraca.md)) | [1](../analise-de-requisitos/cenarios/cenario-1-pre-agendamento-df-acessivel.md) | [1](../analise-de-requisitos/cenarios/cenario-2-viagem-matutina.md) | [1](../analise-de-requisitos/cenarios/cenario-3-planejamento-origem-destino.md) | 2 ([1](../analise-de-requisitos/cenarios/cenario-10-viagem-ideal.md), [2](../analise-de-requisitos/cenarios/cenario-11-reclamacao-onibus.md)) | [1](../analise-de-requisitos/cenarios/cenario-9-limite-vale-transporte.md) |
|  | Personas | [1](../analise-de-requisitos/personas/maria-eduarda-santos.md) | [1](../analise-de-requisitos/personas/valdir-soares.md) | [1](../analise-de-requisitos/personas/larissa-ferreira-lima.md) | [1](../analise-de-requisitos/personas/joao-pedro-carvalho.md) | [1](../analise-de-requisitos/personas/marcos-paulo-vieira.md) | 2 ([1](../analise-de-requisitos/personas/mariana-borges-almeida.md), [2](../analise-de-requisitos/personas/claudia-regina-santos.md)) | [1](../analise-de-requisitos/personas/heitor-santos-junior.md) |
|  | Verificação do grupo | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) |
|  | Verificação do grupo + 1 | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) | [1](../atas/ata4.md) |
|  | **Total de documentos elaborados:** | **9** | **16** | **11** | **13** | **9** | **13** | **9** |
| **Etapa 3** | Atas e apresentações (artefatos) | 2 ([1](../atas/ata5.md), [2](../apresentacoes/index.md#33-apresentacao-da-entrega-3-principios-gerais-metas-e-guia-de-estilo)) | [1](../apresentacoes/index.md#33-apresentacao-da-entrega-3-principios-gerais-metas-e-guia-de-estilo) | 2 ([1](../atas/ata5.md), [2](../apresentacoes/index.md#33-apresentacao-da-entrega-3-principios-gerais-metas-e-guia-de-estilo)) | 2 ([1](../atas/ata5.md), [2](../apresentacoes/index.md#33-apresentacao-da-entrega-3-principios-gerais-metas-e-guia-de-estilo)) | 2 ([1](../atas/ata5.md), [2](../apresentacoes/index.md#33-apresentacao-da-entrega-3-principios-gerais-metas-e-guia-de-estilo)) | 2 ([1](../atas/ata5.md), [2](../apresentacoes/index.md#33-apresentacao-da-entrega-3-principios-gerais-metas-e-guia-de-estilo)) | 2 ([1](../atas/ata5.md), [2](../apresentacoes/index.md#33-apresentacao-da-entrega-3-principios-gerais-metas-e-guia-de-estilo)) |
|  | Cronograma | 0 | 0 | 0 | [1](../planejamento/cronograma.md#5-entrega-3-principios-metas-e-guia-de-estilo) | 0 | 0 | 0 |
|  | Características da Plataforma | 0 | 0 | [1](../analise-de-requisitos/guia-de-estilo/resultados-de-analise.md) | [1](../analise-de-requisitos/guia-de-estilo/resultados-de-analise.md) | 0 | 0 | [1](../analise-de-requisitos/guia-de-estilo/resultados-de-analise.md) |
|  | Princípios Gerais do Projeto | [1](../analise-de-requisitos/principios-gerais/promocao-da-eficiencia-do-usuario.md) | 2 ([1](../analise-de-requisitos/principios-gerais/equilibrio-controle-liberdade.md), [2](../analise-de-requisitos/principios-gerais/simplicidade-nas-estruturas-das-tarefas.md)) | [1](../analise-de-requisitos/principios-gerais/visibilidade-e-reconhecimento.md) | [1](../analise-de-requisitos/principios-gerais/consistencia-e-padronizacao.md) | 2 ([1](../analise-de-requisitos/principios-gerais/conteudo-relevante-e-expressao-adequada.md), [2](../analise-de-requisitos/principios-gerais/correspondencia-com-as-expectativas-dos-usuarios.md)) | 0 | 2 ([1](../analise-de-requisitos/principios-gerais/antecipacao.md), [2](../analise-de-requisitos/principios-gerais/projeto-para-erros.md)) |
|  | Guia de Estilo | 2 ([1](../analise-de-requisitos/guia-de-estilo/elementos-de-acao.md), [2](../analise-de-requisitos/guia-de-estilo/vocabulario-e-padroes.md)) | 0 | 3 ([1](../analise-de-requisitos/guia-de-estilo/introducao.md), [2](../analise-de-requisitos/guia-de-estilo/resultados-de-analise.md), [3](../analise-de-requisitos/guia-de-estilo/elementos-de-interface.md)) | [1](../analise-de-requisitos/guia-de-estilo/resultados-de-analise.md) | 0 | 2 ([1](../analise-de-requisitos/guia-de-estilo/elementos-de-interacao.md), [2](../analise-de-requisitos/guia-de-estilo/elementos-de-interface.md)) | [1](../analise-de-requisitos/guia-de-estilo/resultados-de-analise.md) |
|  | Metas de Usabilidade | [1](../analise-de-requisitos/principios-gerais/metas-de-usabilidade.md) | 0 | 0 | 0 | 0 | 0 | 0 |
|  | Verificação do grupo | [1](../verificacao/v2/verif3.md) | [1](../verificacao/v2/verif3.md) | [1](../verificacao/v2/verif3.md) | [1](../verificacao/v2/verif3.md) | [1](../verificacao/v2/verif3.md) | [1](../verificacao/v2/verif3.md) | 0 |
|  | Verificação do grupo + 1 | [1](../atas/ata6.md) | [1](../atas/ata6.md) | [1](../atas/ata6.md) | [1](../atas/ata6.md) | 0 | [1](../atas/ata6.md) | [1](../atas/ata6.md) |
|  | **Total de Participação nos documentos Criados:** | **8** | **5** | **9** | **8** | **5** | **6** | **7** |
| | **Total de documentos revisados:** | **6** | **6** | **2** | **3** | **2** | **5** | **0** |
| **Etapa 4** | Planejamento da avaliação do storyboard | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Arthur/arthur-planejamento-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Carlos/carlos-planejamento-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Gabriel/gabriel-planejamento-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Igor/igor-planejamento-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Lucas/planejamento-individual-lucas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Rodrigo/rodrigo-planejamento-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Tomas/tomas-planejamento-avaliacao.md) |
|  | Cronograma | 0 | 0 | 0 | [1](../planejamento/cronograma.md#6-entrega-4-planejamento-da-avaliacao) | 0 | 0 | 0 |
|  | Planejamento Resultado da avaliação do Storyboard | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Arthur/planejamento-relato-analise-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Carlos/planejamento-avaliacao-analise-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Gabriel/gabriel-planejamento-relato-resultados-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Igor/igor-planejamento-relato-resultados-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Lucas/questoes-praticas-e-eticas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Rodrigo/rodrigo-planejamento-relato-resultados-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Tomas/tomas-planejamento-relato-resultados-avaliacao.md) |
|  | Storyboards | [1](../design-avaliacao-desenvolvimento/nivel1/storyboards.md#37-storyboard-07-regularizacao-de-credito-de-vale-transporte) | 2 ([1](../design-avaliacao-desenvolvimento/nivel1/storyboards.md#34-storyboard-04-consulta-de-escala-e-alertas-operacionais), [2](../design-avaliacao-desenvolvimento/nivel1/storyboards.md#38-storyboard-08-consulta-do-onibus-em-tempo-real-no-df-no-ponto)) | [1](../design-avaliacao-desenvolvimento/nivel1/storyboards.md#32-storyboard-02-pre-agendamento-no-programa-df-acessivel) | [1](../design-avaliacao-desenvolvimento/nivel1/storyboards.md#31-storyboard-01-alerta-inteligente-de-saida-de-casa) | [1](../design-avaliacao-desenvolvimento/nivel1/storyboards.md#33-storyboard-03-planejamento-de-rota-por-origem-e-destino-com-monitoramento-em-tempo-real) | [1](../design-avaliacao-desenvolvimento/nivel1/storyboards.md#36-storyboard-06-reclamacao-sobre-onibus-a-partir-do-site-da-semob) | [1](../design-avaliacao-desenvolvimento/nivel1/storyboards.md#35-storyboard-05-pedido-de-aumento-do-limite-diario-do-vale-transporte) |
|  | Planejamento da avaliação da análise de tarefas | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Arthur/arthur-planejamento-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Carlos/planejamento-avaliacao-analise-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Gabriel/gabriel-planejamento-avaliacao.md) | 2 ([1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Igor/igor-planejamento-avaliacao.md), [2](../design-avaliacao-desenvolvimento/nivel1/planejamento-e-protocolo-do-teste-piloto.md)) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Lucas/planejamento-individual-lucas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Rodrigo/rodrigo-planejamento-avaliacao.md) | [1](../design-avaliacao-desenvolvimento/nivel1/planejamentos-individuais/Tomas/tomas-planejamento-avaliacao.md) |
|  | HTA | [1](../analise-de-requisitos/analise-de-tarefas/tar-07-credito-vale-transporte.md#3-analise-hierarquica-de-tarefas-hta) | 2 ([1](../analise-de-requisitos/analise-de-tarefas/analise-hta-ctt-motorista.md#3-parte-i-analise-hierarquica-de-tarefas-hta), [2](../analise-de-requisitos/analise-de-tarefas/tar-06-df-no-ponto.md#3-analise-hierarquica-de-tarefas-hta)) | [1](../analise-de-requisitos/analise-de-tarefas/tar-02-df-acessivel.md#3-analise-hierarquica-de-tarefas-hta) | [1](../analise-de-requisitos/analise-de-tarefas/tar-01-alerta-saida.md#3-analise-hierarquica-de-tarefas-hta) | [1](../analise-de-requisitos/analise-de-tarefas/tar-03-planejamento-rota.md#3-analise-hierarquica-de-tarefas-hta) | [1](../analise-de-requisitos/analise-de-tarefas/tar-08-reclamacao-onibus.md#2-analise-hierarquica-de-tarefas-hta) | [1](../analise-de-requisitos/analise-de-tarefas/tar-09-limite-vale-transporte.md#3-analise-hierarquica-de-tarefas-hta) |
|  | CTT | [1](../analise-de-requisitos/analise-de-tarefas/tar-07-credito-vale-transporte.md#4-concurtasktrees-ctt) | [1](../analise-de-requisitos/analise-de-tarefas/analise-hta-ctt-motorista.md#4-parte-ii-arvores-de-tarefas-concorrentes-concurtasktrees-ctt) | [1](../analise-de-requisitos/analise-de-tarefas/tar-02-df-acessivel.md#4-concurtasktrees-ctt) | [1](../analise-de-requisitos/analise-de-tarefas/tar-01-alerta-saida.md#4-concurtasktrees-ctt) | [1](../analise-de-requisitos/analise-de-tarefas/tar-03-planejamento-rota.md#4-concurtasktrees-ctt) | 0 | [1](../analise-de-requisitos/analise-de-tarefas/tar-09-limite-vale-transporte.md#4-concurtasktrees-ctt) |
|  | Verificação do grupo (inclui planejamento da verificação) | [1](../verificacao/v2/verif4.md) | [1](../verificacao/v2/verif4.md) | [1](../verificacao/v2/verif4.md) | [1](../verificacao/v2/verif4.md) | [1](../verificacao/v2/verif4.md) | [1](../verificacao/v2/verif4.md) | [1](../verificacao/v2/verif4.md) |
|  | Verificação do grupo + 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
|  | **Total de documentos criados:** | **7** | **9** | **7** | **9** | **7** | **6** | **7** |
| | **Total de documentos revisados:** | **6** | **6** | **4** | **5** | **0** | **4** | **0** |
| **Etapa 5** | Execução da Avaliação do Storyboard** | 0 | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/carlos/relato-resultados-storyboard-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/gabriel/relato-resultados-storyboard-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/igor/relato-resultados-storyboard-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/lucas/relato-resultados-storyboard-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/rodrigo/relato-resultados-storyboard-tarefas.md) | 0 |
|  | Cronograma | 0 | 0 | 0 | [1](../planejamento/cronograma.md#7-entrega-5-relatos-e-planej-prototipo-de-papel) | 0 | 0 | 0 |
|  | Avaliação da Análise de Tarefas | 0 | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/carlos/relato-resultados-storyboard-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/gabriel/relato-resultados-storyboard-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/igor/relato-resultados-storyboard-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/lucas/relato-resultados-storyboard-tarefas.md) | [1](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/rodrigo/relato-resultados-storyboard-tarefas.md) | 0 |
|  | Planejamento da Avaliação do Protótipo de Papel | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Arthur/arthur-planejamento-avaliacao-prototipo-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Carlos/carlos-planejamento-av-prototipo-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Gabriel/gabriel-planejamento-av-prototipo-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Igor/igor-planejamento-av-prototipo-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Lucas/lucas-planejamento-av-prototipo-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Rodrigo/rodrigo-planejamento-av-prototipo-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Tomas/tomas-planejamento-av-prototipo-papel.md) |
|  | Planejamento do Relato do Protótipo de Papel | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Arthur/arthur-planejamento-relato-prototipo-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Carlos/carlos-planejamento-relato-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Gabriel/gabriel-planejamento-relato-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Igor/igor-planejamento-relato-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Lucas/lucas-planejamento-relato-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Rodrigo/rodrigo-planejamento-relato-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/planejamentos-individuais/Tomas/tomas-planejamento-relato-prot-papel.md) |
|  | Protótipo de Papel | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/arthur/relato-resultados-prototipo-papel.md#4-prototipo-de-papel-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/carlos/relato-resultados-prot-papel.md#4-prototipo-utilizado) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/gabriel/relato-resultado-prot-papel.md#21-telas-do-prototipo-de-papel) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/igor/relato-resultados-prot-papel.md#2-o-prototipo-de-papel-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/lucas/relato-resultados-prot-papel.md#21-registro-visual-das-telas-e-widgets-confeccionados-tar-03) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/rodrigo/relato-resultado-prot-papel.md#21-telas-do-prototipo-de-papel-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/tomas/relato-resultados-prot-papel.md) |
|  | Verificação do grupo (inclui planejamento da verificação) | [1](../inspecoes/index.md#6-inspecao-da-entrega-5-relatos-e-prototipo-de-papel) | [1](../inspecoes/index.md#6-inspecao-da-entrega-5-relatos-e-prototipo-de-papel) | [1](../inspecoes/index.md#6-inspecao-da-entrega-5-relatos-e-prototipo-de-papel) | [1](../inspecoes/index.md#6-inspecao-da-entrega-5-relatos-e-prototipo-de-papel) | [1](../inspecoes/index.md#6-inspecao-da-entrega-5-relatos-e-prototipo-de-papel) | [1](../inspecoes/index.md#6-inspecao-da-entrega-5-relatos-e-prototipo-de-papel) | [1](../inspecoes/index.md#6-inspecao-da-entrega-5-relatos-e-prototipo-de-papel) |
|  | Verificação do grupo + 1 | [1](../atas/ata8.md) | [1](../atas/ata8.md) | [1](../atas/ata8.md) | 0 | [1](../atas/ata8.md) | 0 | [1](../atas/ata8.md) |
|  | **Total de documentos criados:** | **5** | **7** | **7** | **7** | **7** | **6** | **5** |
| | **Total de documentos revisados:** | **10** | **5** | **3** | **5** | **0** | **3** | **0** |
| **Etapa 6** | Atas e apresentações | [1](../apresentacoes/index.md#36-apresentacao-da-entrega-6-relato-do-prototipo-de-papel-e-planejamento-da-alta-fidelidade) | [1](../apresentacoes/index.md#36-apresentacao-da-entrega-6-relato-do-prototipo-de-papel-e-planejamento-da-alta-fidelidade) | [1](../apresentacoes/index.md#36-apresentacao-da-entrega-6-relato-do-prototipo-de-papel-e-planejamento-da-alta-fidelidade) | [1](../apresentacoes/index.md#36-apresentacao-da-entrega-6-relato-do-prototipo-de-papel-e-planejamento-da-alta-fidelidade) | [1](../apresentacoes/index.md#36-apresentacao-da-entrega-6-relato-do-prototipo-de-papel-e-planejamento-da-alta-fidelidade) | [1](../apresentacoes/index.md#36-apresentacao-da-entrega-6-relato-do-prototipo-de-papel-e-planejamento-da-alta-fidelidade) | [1](../apresentacoes/index.md#36-apresentacao-da-entrega-6-relato-do-prototipo-de-papel-e-planejamento-da-alta-fidelidade) |
|  | Cronograma | 0 | 0 | 0 | [1](../planejamento/cronograma.md#8-entrega-6-relato-prot-papel-e-planej-alta-fidelidade) | 0 | 0 | 0 |
|  | Relato dos Resultados do Protótipo de Papel | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/arthur/relato-resultados-prototipo-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/carlos/relato-resultados-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/gabriel/relato-resultado-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/igor/relato-resultados-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/lucas/relato-resultados-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/rodrigo/relato-resultado-prot-papel.md) | [1](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/tomas/relato-resultados-prot-papel.md) |
|  | Planejamento da Avaliação do Protótipo de Alta Fidelidade | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/Arthur/arthur-planejamento-avaliacao-prototipo-alta-fidelidade.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/carlos/carlos-planejamento-av-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/gabriel/planejamento-av-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/igor/planejamento-av-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/lucas/planejamento-av-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/rodrigo/rodrigo-planejamento-av-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/tomas/tomas-planejamento-av-prot-alta-fidel.md) |
|  | Planejamento do Relato dos Resultados da Avaliação do Protótipo de Alta Fidelidade | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/Arthur/arthur-planejamento-relato-prototipo-alta-fidelidade.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/carlos/carlos-planejamento-relato-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/gabriel/planejamento-relato-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/igor/planejamento-relato-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/lucas/planejamento-relato-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/rodrigo/rodrigo-planejamento-relato-prot-alta-fidel.md) | [1](../design-avaliacao-desenvolvimento/nivel3/planejamentos-individuais/tomas/tomas-planejamento-relato-prot-alta-fidel.md) |
|  | Verificação do grupo (inclui planejamento da verificação) | [1](../atas/ata10.md) | [1](../atas/ata10.md) | [1](../atas/ata10.md) | [1](../atas/ata10.md) | [1](../atas/ata10.md) | [1](../atas/ata10.md) | [1](../atas/ata10.md) |
|  | Verificação do grupo + 1 | [1](../atas/ata11.md) | [1](../atas/ata11.md) | [1](../atas/ata11.md) | [1](../atas/ata11.md) | 0 | [1](../atas/ata11.md) | 0 |
|  | **Total de documentos criados:** | **6** | **6** | **6** | **7** | **5** | **6** | **5** |
| | **Total de documentos revisados:** | **13** | **6** | **5** | **3** | **0** | **3** | **0** |
| **Etapa 7** | Atas e apresentações | 2 ([1](../atas/ata12.md), [2](../apresentacoes/index.md#37-apresentacao-da-entrega-7-relato-dos-resultados-do-prototipo-de-alta-fidelidade)) | 2 ([1](../atas/ata12.md), [2](../apresentacoes/index.md#37-apresentacao-da-entrega-7-relato-dos-resultados-do-prototipo-de-alta-fidelidade)) | 2 ([1](../atas/ata12.md), [2](../apresentacoes/index.md#37-apresentacao-da-entrega-7-relato-dos-resultados-do-prototipo-de-alta-fidelidade)) | 2 ([1](../atas/ata12.md), [2](../apresentacoes/index.md#37-apresentacao-da-entrega-7-relato-dos-resultados-do-prototipo-de-alta-fidelidade)) | 2 ([1](../atas/ata12.md), [2](../apresentacoes/index.md#37-apresentacao-da-entrega-7-relato-dos-resultados-do-prototipo-de-alta-fidelidade)) | 2 ([1](../atas/ata12.md), [2](../apresentacoes/index.md#37-apresentacao-da-entrega-7-relato-dos-resultados-do-prototipo-de-alta-fidelidade)) | 2 ([1](../atas/ata12.md), [2](../apresentacoes/index.md#37-apresentacao-da-entrega-7-relato-dos-resultados-do-prototipo-de-alta-fidelidade)) |
|  | Cronograma | 0 | 0 | 0 | [1](../planejamento/cronograma.md#9-entrega-7-relato-da-avaliacao-do-prototipo-de-alta-fidelidade) | 0 | 0 | 0 |
|  | Relato dos Resultados do Protótipo de Alta fidelidade | [1](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/arthur/relato-resultados-prot-alta-fidel.md#9-telas-do-prototipo-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/carlos/relato-resultados-prot-alta-fidel.md#11-prototipo-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/gabriel/relato-resultados-prot-alta-fidel.md#1-o-prototipo-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/igor/relato-resultados-prot-alta-fidel.md#1-o-prototipo-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/lucas/relato-resultados-prot-alta-fidel.md#11-prototipo-de-alta-fidelidade-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/rodrigo/relato-resultados-prot-alta-fidel.md#1-o-prototipo-avaliado) | [1](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/tomas/relato-resultados-prot-alta-fidel.md#11-prototipo-avaliado) |
|  | Verificação do grupo (inclui planejamento da verificação) | [1](../verificacao/v2/verif7.md) | [1](../verificacao/v2/verif7.md) | [1](../verificacao/v2/verif7.md) | [1](../verificacao/v2/verif7.md) | [1](../verificacao/v2/verif7.md) | [1](../verificacao/v2/verif7.md) | [1](../verificacao/v2/verif7.md) |
|  | Verificação do grupo + 1 | [1](../inspecoes/index.md#8-inspecao-da-entrega-7-resultados-do-prototipo-de-alta-fidelidade) | [1](../inspecoes/index.md#8-inspecao-da-entrega-7-resultados-do-prototipo-de-alta-fidelidade) | [1](../inspecoes/index.md#8-inspecao-da-entrega-7-resultados-do-prototipo-de-alta-fidelidade) | [1](../inspecoes/index.md#8-inspecao-da-entrega-7-resultados-do-prototipo-de-alta-fidelidade) | [1](../inspecoes/index.md#8-inspecao-da-entrega-7-resultados-do-prototipo-de-alta-fidelidade) | [1](../inspecoes/index.md#8-inspecao-da-entrega-7-resultados-do-prototipo-de-alta-fidelidade) | [1](../inspecoes/index.md#8-inspecao-da-entrega-7-resultados-do-prototipo-de-alta-fidelidade) |
|  | **Total de documentos criados:** | **5** | **5** | **5** | **6** | **5** | **5** | **5** |
| | **Total de documentos revisados:** | **5** | **1** | **2** | **0** | **0** | **2** | **1** |
| **Etapa 8** | V&V - Cenários | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Personas | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Guia de Estilo | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Metas de Usabilidade | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Elenco de Personas | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - HTA | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - GOMS | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Plan. Av. Análise de Tarefas | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Plan. Exec. Av. Análise de Tarefas | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Storyboard | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Plan. Av. Storyboard | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Plan. Exec. Av. Storyboard | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Exec. Av. Storyboard | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Plan. Av. Protótipo de Papel | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Plan. Relato do Protótipo de Papel | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Exec. Av. Protótipo de Papel | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Plan. Av. Protótipo de Alta Fidelidade | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Plan. Relato do Protótipo de Alta Fidelidade | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | V&V - Exec. Av. do Protótipo de Alta Fidelidade | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) | [1](inspecao-geral.md) |
|  | Cronograma | 0 | 0 | 0 | [1](../planejamento/cronograma.md#10-entrega-8-verificacao-dos-artefatos) | 0 | 0 | 0 |
|  | Verificação do grupo + 1 | [1](../inspecoes/index.md) | [1](../inspecoes/index.md) | [1](../inspecoes/index.md) | [1](../inspecoes/index.md) | [1](../inspecoes/index.md) | [1](../inspecoes/index.md) | [1](../inspecoes/index.md) |
|  | **Total de documentos criados:** | **20** | **20** | **20** | **21** | **20** | **20** | **20** |
| | **Total de documentos revisados:** | **9** | **5** | **1** | **1** | **1** | **2** | **1** |

</div>

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base nos artefatos, atas de presença e históricos de versão do repositório.</em></p>
</div>

---

## 9. Avaliações dos Protótipos (Entrevistadores, Participantes e Equipe)

A **Tabela 5** sintetiza todas as avaliações realizadas nos três níveis do ciclo de design (Storyboards/Tarefas, Protótipos de Papel e Protótipos de Alta Fidelidade), incluindo os testes-piloto, os entrevistadores/condutores, o número de participantes externos e os integrantes do Grupo 05 que participaram de cada avaliação.

<div align="center">
<p><strong>Tabela 5</strong> — Síntese das Avaliações dos Protótipos (Níveis 1, 2 e 3)</p>
</div>

<div style="overflow-x: auto;" markdown="1">

| Nível / Tipo | Tarefa | Entrevistador / Condutor | Integrantes do Grupo Participantes | Nº de Participantes Externos | Artefato do Relato |
| :---: | :---: | :--- | :--- | :---: | :--- |
| **Nível 1** (Piloto) | Calibração N1 | Equipe do Grupo 05 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | 0 *(simulação interna)* | [Ata 7](../atas/ata7.md) |
| **Nível 1** (Storyboard / Tarefas) | TAR-01 | Igor Dantas | Igor Dantas | 1 | [Relato N1 — Igor](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/igor/relato-resultados-storyboard-tarefas.md) |
| **Nível 1** (Storyboard / Tarefas) | TAR-02 | Gabriel Melo | Gabriel Melo | 1 | [Relato N1 — Gabriel](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/gabriel/relato-resultados-storyboard-tarefas.md) |
| **Nível 1** (Storyboard / Tarefas) | TAR-03 | Lucas Araújo | Lucas Araújo | 1 | [Relato N1 — Lucas](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/lucas/relato-resultados-storyboard-tarefas.md) |
| **Nível 1** (Storyboard / Tarefas) | TAR-06 | Carlos Henrique | Carlos Henrique | 1 | [Relato N1 — Carlos](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/carlos/relato-resultados-storyboard-tarefas.md) |
| **Nível 1** (Storyboard / Tarefas) | TAR-08 | Rodrigo Carvalho | Rodrigo Carvalho | 1 | [Relato N1 — Rodrigo](../design-avaliacao-desenvolvimento/nivel1/relatos-individuais/rodrigo/relato-resultados-storyboard-tarefas.md) |
| **Nível 2** (Piloto) | Calibração Papel | Equipe do Grupo 05 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | 0 *(simulação interna)* | [Teste-Piloto N2](../design-avaliacao-desenvolvimento/nivel2/teste-piloto.md) |
| **Nível 2** (Protótipo de Papel) | TAR-01 | Igor Dantas | Igor Dantas | 1 | [Relato N2 — Igor](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/igor/relato-resultados-prot-papel.md) |
| **Nível 2** (Protótipo de Papel) | TAR-02 | Gabriel Melo | Gabriel Melo | 1 | [Relato N2 — Gabriel](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/gabriel/relato-resultado-prot-papel.md) |
| **Nível 2** (Protótipo de Papel) | TAR-03 | Lucas Araújo | Lucas Araújo (condutor), Arthur Mariani (observador/revisor) | 1 | [Relato N2 — Lucas](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/lucas/relato-resultados-prot-papel.md) |
| **Nível 2** (Protótipo de Papel) | TAR-06 | Carlos Henrique | Carlos Henrique (condutor), Arthur Mariani (observador) | 1 | [Relato N2 — Carlos](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/carlos/relato-resultados-prot-papel.md) |
| **Nível 2** (Protótipo de Papel) | TAR-07 | Arthur Mariani | Arthur Mariani | 1 | [Relato N2 — Arthur](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/arthur/relato-resultados-prototipo-papel.md) |
| **Nível 2** (Protótipo de Papel) | TAR-08 | Rodrigo Carvalho | Rodrigo Carvalho | 1 | [Relato N2 — Rodrigo](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/rodrigo/relato-resultado-prot-papel.md) |
| **Nível 2** (Protótipo de Papel) | TAR-09 | Tomás Garcia | Tomás Garcia | 1 | [Relato N2 — Tomás](../design-avaliacao-desenvolvimento/nivel2/relatos-individuais/tomas/relato-resultados-prot-papel.md) |
| **Nível 3** (Piloto) | Calibração Alta Fidel. | Rodrigo Carvalho (facilitador) | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás *(piloto com Tomás)* | 0 *(simulação interna)* | [Teste-Piloto N3](../design-avaliacao-desenvolvimento/nivel3/teste-piloto.md) |
| **Nível 3** (Alta Fidel. — Figma) | TAR-01 | Igor Dantas | Igor Dantas | 3 | [Relato N3 — Igor](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/igor/relato-resultados-prot-alta-fidel.md) |
| **Nível 3** (Alta Fidel. — Figma) | TAR-02 | Gabriel Melo | Gabriel Melo | 3 | [Relato N3 — Gabriel](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/gabriel/relato-resultados-prot-alta-fidel.md) |
| **Nível 3** (Alta Fidel. — HTML) | TAR-03 | Lucas Araújo | Lucas Araújo (condutor), Arthur Mariani (observador) | 3 | [Relato N3 — Lucas](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/lucas/relato-resultados-prot-alta-fidel.md) |
| **Nível 3** (Alta Fidel. — HTML) | TAR-06 | Carlos Henrique | Carlos Henrique (condutor), Tomás Garcia (observador) | 1 | [Relato N3 — Carlos](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/carlos/relato-resultados-prot-alta-fidel.md) |
| **Nível 3** (Alta Fidel. — Figma) | TAR-07 | Arthur Mariani | Arthur Mariani | 3 | [Relato N3 — Arthur](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/arthur/relato-resultados-prot-alta-fidel.md) |
| **Nível 3** (Alta Fidel. — Figma) | TAR-08 | Rodrigo Carvalho | Rodrigo Carvalho | 3 | [Relato N3 — Rodrigo](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/rodrigo/relato-resultados-prot-alta-fidel.md) |
| **Nível 3** (Alta Fidel. — HTML) | TAR-09 | Tomás Garcia | Tomás Garcia | 2 | [Relato N3 — Tomás](../design-avaliacao-desenvolvimento/nivel3/relatos-individuais/tomas/relato-resultados-prot-alta-fidel.md) |

</div>

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), a partir dos relatos individuais dos Níveis 1, 2 e 3.</em></p>
</div>

---

## 10. Vídeos das Verificações, Inspeções e Reuniões (Atas e Testes-Piloto)

A **Tabela 6** reúne todos os registros de reuniões, inspeções (do próprio grupo e de grupos alternados), testes-piloto e a inspeção geral, indicando a data, os integrantes do grupo presentes e os links para as atas e vídeos.

<div align="center">
<p><strong>Tabela 6</strong> — Vídeos das Verificações, Inspeções e Reuniões do Grupo 05</p>
</div>

<div style="overflow-x: auto;" markdown="1">

| Etapa | Tipo / Atividade | Data | Integrantes do Grupo Presentes | Ata / Registro | Link do Vídeo |
| :---: | :--- | :---: | :--- | :--- | :---: |
| **Etapa 1** | Reunião de Alinhamento Inicial | 03/09/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 1](../atas/ata1.md) | *Presencial (sem vídeo)* |
| **Etapa 1** | Inspeção da Entrega 1 (Grupo 06) | 07/09/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 2](../atas/ata2.md) | [Vídeo](https://www.youtube.com/watch?v=I8lpMLe0A3o) |
| **Etapa 2** | Reunião de Alinhamento — Etapa 2 | 17/09/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 3](../atas/ata3.md) | *Presencial (sem vídeo)* |
| **Etapa 2** | Autoinspeção do Grupo 05 (Entrega 2) | 29/09/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 4](../atas/ata4.md) | [Vídeo](https://youtu.be/xcDPa3tNT-A) |
| **Etapa 2** | Inspeção do Grupo 03 (Entrega 2) | 29/09/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 4](../atas/ata4.md) | [Vídeo](https://youtu.be/fL6La7j0urA) |
| **Etapa 3** | Reunião de Alinhamento — Etapa 3 | 06/10/2026 | Arthur, Gabriel, Igor, Lucas, Rodrigo, Tomás *(ausente: Carlos)* | [Ata 5](../atas/ata5.md) | *Presencial (sem vídeo)* |
| **Etapa 3** | Inspeção da Entrega 3 (Grupo 06) | 10/10/2026 | Arthur, Carlos, Gabriel, Igor, Rodrigo, Tomás *(ausente: Lucas)* | [Ata 6](../atas/ata6.md) | [Vídeo](https://youtu.be/OwEfaXah5HY) |
| **Etapa 5** | Teste-Piloto e Calibração (Nível 1) | 20/10/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 7](../atas/ata7.md) | [Parte 1](https://youtu.be/oaupf8AUGd8) · [Parte 2](https://youtu.be/E0GChZc3c9U) |
| **Etapa 5** | Autoinspeção do Grupo 05 (Entrega 5) | 25/10/2026 | Equipe do Grupo 05 | [Inspeções](../inspecoes/index.md#6-inspecao-da-entrega-5-relatos-e-prototipo-de-papel) | [Vídeo](https://youtu.be/d_vy4RCpSbE) |
| **Etapa 5** | Inspeção da Entrega 5 (Grupo +1) | 26/10/2026 | Arthur, Carlos, Gabriel, Lucas, Tomás *(ausente: Rodrigo)* | [Ata 8](../atas/ata8.md) | [Vídeo](https://youtu.be/vZrUBGEte7U) |
| **Etapa 5** | Teste-Piloto do Protótipo de Papel (N2) | 29/10/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 9](../atas/ata9.md) | [Vídeo](https://www.youtube.com/watch?v=-TKDwNGCNfw) |
| **Etapa 6** | Autoinspeção do Grupo 05 (Entrega 6) | 03/11/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 10](../atas/ata10.md) | [Vídeo](https://youtu.be/7Uvmxk-r-WI) |
| **Etapa 6** | Inspeção da Entrega 6 (Grupo 07) | 04/11/2026 | Arthur, Carlos, Gabriel, Igor, Rodrigo *(ausentes: Lucas, Tomás)* | [Ata 11](../atas/ata11.md) | [Vídeo](https://www.youtube.com/watch?v=a6FCJuvzO7g) |
| **Etapa 7** | Teste-Piloto de Alta Fidelidade (N3) | 12/11/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Ata 12](../atas/ata12.md) | [Vídeo](https://youtu.be/NIBJ3A2Xfkk) |
| **Etapa 7** | Inspeção da Entrega 7 (Grupo +1) | 15/11/2026 | Equipe do Grupo 05 | [Inspeções](../inspecoes/index.md#8-inspecao-da-entrega-7-resultados-do-prototipo-de-alta-fidelidade) | [Vídeo](https://youtu.be/3qBnZovTQ8s) |
| **Etapa 8** | Inspeção Geral do Projeto (Método de Fagan) | 22/11/2026 | Arthur, Carlos, Gabriel, Igor, Lucas, Rodrigo, Tomás | [Inspeção Geral](inspecao-geral.md) | [Vídeo](https://www.youtube.com/watch?v=a6wJpc3Op3w) |

</div>

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base nas Atas 1 a 12, em inspecoes/index.md e em inspecao-geral.md.</em></p>
</div>

---

## 11. Vídeos das Apresentações de Cada Etapa

A **Tabela 7** sintetiza os vídeos das apresentações de cada etapa do projeto, seus conteúdos, datas de referência e os integrantes do grupo participantes, conforme registrado em [Apresentações](../apresentacoes/index.md) e [Contribuições](../contribuicoes/index.md).

<div align="center">
<p><strong>Tabela 7</strong> — Vídeos das Apresentações por Etapa do Projeto</p>
</div>

| Etapa | Conteúdo da Apresentação | Período / Data | Integrantes Participantes da Gravação | Link do Vídeo |
| :---: | :--- | :---: | :--- | :---: |
| **1** | Planejamento, Equipe, Lista de Sites, Ferramentas, Processo de Design e Cronogramas | 06/09/2026 | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Apresentação 1](https://youtu.be/BhAlLermHBs) |
| **2** | Perfil do Usuário, Aspectos Éticos, Cenários, Personas e Análise de Tarefas | 26/09 a 27/09/2026 | Arthur Mariani, Carlos Henrique, Gabriel Melo, Igor Dantas, Lucas Araújo, Rodrigo Carvalho, Tomás Garcia | [Apresentação 2](https://youtu.be/yKAAOLNhg4o) |
| **3** | Princípios Gerais de Projeto, Metas de Usabilidade e Guia de Estilo | 05/10 a 06/10/2026 | Equipe do Grupo 05 (edição/publicação: Carlos Henrique) | [Apresentação 3](https://youtu.be/Mce8ORCaBGQ) |
| **4** | Planejamento da Avaliação do Storyboard e da Análise de Tarefas | 12/10 a 13/10/2026 | — | *Não realizada* |
| **5** | Relatos (Storyboard/Tarefas) e Planejamento do Protótipo de Papel | 24/10 a 25/10/2026 | Equipe do Grupo 05 | [Apresentação 5](https://youtu.be/Ej7td2TSM6s) |
| **6** | Relato do Protótipo de Papel e Planejamento da Alta Fidelidade | 02/11 a 03/11/2026 | Equipe do Grupo 05 | [Apresentação 6](https://youtu.be/geXJDeWITiY) |
| **7** | Relato dos Resultados do Protótipo de Alta Fidelidade | 14/11 a 15/11/2026 | Equipe do Grupo 05 | [Apresentação 7](https://youtu.be/AcOoHthqrAg) |
| **8** | Verificação dos Artefatos | 23/11 a 24/11/2026 | Equipe do Grupo 05 | *Pendente* |
| **Final** | Apresentação do Projeto Final (Seminário ao vivo) | 25/11 a 30/11/2026 | Equipe do Grupo 05 | *Pendente* |

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base em apresentacoes/index.md e contribuicoes/index.md.</em></p>
</div>

---

## 12. Facilidades e Dificuldades Encontradas por Integrante

A **Tabela 8** sintetiza as principais facilidades e dificuldades relatadas e observadas na atuação de cada integrante ao longo do desenvolvimento do projeto.

<div align="center">
<p><strong>Tabela 8</strong> — Facilidades e Dificuldades Encontradas na Realização do Projeto por Integrante</p>
</div>

| Integrante | Facilidades Encontradas | Dificuldades Encontradas |
| :--- | :--- | :--- |
| **[Arthur Mariani](https://github.com/arthur-mariani)** | Boa familiaridade com GitHub/MkDocs, estruturação das listas de verificação (v1 e v2), revisões cruzadas e organização visual dos artefatos de metas e prototipação da TAR-07. | Acúmulo de papéis (condutor e observador) nas avaliações dos Níveis 2 e 3 por restrição de tempo e agenda, além da conciliação de prazos entre entregas consecutivas. |
| **[Carlos Henrique](https://github.com/carloshfgit)** | Domínio da documentação técnica, inspeções (moderação no método de Fagan), condução de entrevistas de elicitação e implementação ágil do protótipo navegável em HTML da TAR-06. | Recrutamento de múltiplos participantes externos dentro da janela da Entrega 7 (conseguiu 1 participante no Nível 3) e gestão de grande volume de artefatos e revisões. |
| **[Gabriel Melo](https://github.com/gabriellcardone-06)** | Organização do Guia de Estilo, análise de documentos públicos da SEMOB-DF, criação do protótipo de alta fidelidade da TAR-02 no Figma e auditoria de vínculos e contribuições no site. | Recrutamento do perfil prioritário (pessoas com mobilidade reduzida) para o teste da TAR-02, exigindo uso de perfil alternativo, além do acúmulo das funções de condutor e observador. |
| **[Igor Dantas](https://github.com/IgorDARAUJO)** | Facilidade no planejamento do cronograma, definição dos aspectos éticos/TCLE, condução das entrevistas presenciais da TAR-01 e elaboração dos protótipos (papel e Figma) com alta aceitação dos usuários. | Conciliação de horários para gravação simultânea de câmera de rosto e tela nos testes de alta fidelidade, e adequação rigorosa de todos os artefatos aos critérios das listas de verificação. |
| **[Lucas Araújo](https://github.com/Lucasaraujoszz)** | Agilidade no registro das atas de reunião e inspeção, condução do brainstorming e desenvolvimento do protótipo interativo da TAR-03 em HTML5/CSS3/JS com métricas KLM. | Curva de detalhamento exigida na rastreabilidade dos relatos (vários vídeos, TCLEs e evidências por sub-tarefa) e alinhamento de disponibilidade para todas as reuniões síncronas. |
| **[Rodrigo Carvalho](https://github.com/RodrigoCBarbosa)** | Condução de entrevistas de elicitação (motoristas e passageiros), relato estruturado na inspeção geral de Fagan e prototipação da TAR-08 (papel e Figma) com 3 participantes no Nível 3. | Atuação como avaliador único nas sessões individuais de prototipação e necessidade de intervenção pontual quando participantes apresentaram dúvidas em campos opcionais. |
| **[Tomás Garcia](https://github.com/TomasRocho)** | Fundamentação teórica do Processo de Design (Mayhew), implementação do protótipo navegável da TAR-09 em HTML e verificação da Entrega 7. | Dificuldade em recrutar todos os participantes previstos nas janelas de teste (2 de 3 no Nível 3), atuação como avaliador único sem cronometragem separada e cobertura de estados de exceção não acionados pelos usuários. |

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base nos relatos individuais e registros do projeto.</em></p>
</div>

---

## 13. Ferramentas de IA Generativa: Vantagens e Desvantagens

Em conformidade com as diretrizes do Plano de Ensino da disciplina, o Grupo 05 declarou o uso de ferramentas de Inteligência Artificial Generativa no histórico de versão e nas seções específicas de cada artefato. A **Tabela 9** sintetiza as ferramentas efetivamente utilizadas no repositório, suas vantagens (facilidades) e desvantagens (dificuldades).

<div align="center">
<p><strong>Tabela 9</strong> — Síntese das Ferramentas de IA Generativa Utilizadas no Projeto</p>
</div>

| Ferramenta de IA Generativa | Uso Principal no Projeto | Vantagens (Facilidades Encontradas) | Desvantagens (Dificuldades Encontradas) |
| :--- | :--- | :--- | :--- |
| **Google Gemini** | Apoio na revisão gramatical e sintática, formatação de tabelas complexas em Markdown, estruturação textual de atas e relatos, e geração de imagens ilustrativas para personas (citado em mais de 110 documentos do repositório). | • Agilidade na formatação de tabelas extensas em Markdown e padronização visual entre documentos.<br>• Rapidez na revisão ortográfica e melhoria de clareza formal dos textos.<br>• Facilidade na criação de avatares realistas para as personas do projeto. | • Tendência a gerar textos prolixos ou genéricos caso o *prompt* não seja restrito aos dados empíricos reais.<br>• Risco de inventar referências bibliográficas, datas ou detalhes de entrevistas se não houver conferência humana rigorosa.<br>• Necessidade de revisão manual constante de caminhos relativos e links internos do MkDocs. |
| **Claude / Claude Code (Anthropic)** | Apoio à implementação dos protótipos de alta fidelidade em HTML5/CSS3/JS, auditoria automatizada de links internos, reconstrução de tabelas de autoria e revisão estrutural de documentos (citado em mais de 85 documentos do repositório). | • Alta precisão na geração de código HTML/CSS/JS fiel ao Guia de Estilo e pronto para publicação no GitHub Pages.<br>• Excelente desempenho em auditorias em lote no repositório (verificação de links quebrados, padronização de históricos de versão e consolidação de dados).<br>• Boa aderência a restrições metodológicas e tom objetivo em relatos técnicos. | • Exige validação manual em navegador e em dispositivos móveis para garantir que interações, contrastes e alvos de toque funcionem conforme o especificado.<br>• Limites de contexto/uso em sessões longas e necessidade de supervisão cuidadosa para não sobrescrever conteúdos autorais durante refatorações em lote.<br>• Dependência de instruções precisas sobre convenções do projeto (como diferenciação entre maiúsculas e minúsculas em caminhos de `PDFs/` no GitHub Pages). |

<div align="center">
<p><em>Fonte: Elaborado pelo Grupo 05 (2026), com base nas declarações de uso de IA registradas no repositório.</em></p>
</div>

---

## 14. Referências Bibliográficas

* BARBOSA, Simone Diniz Junqueira; SILVA, Bruno Santana da; SILVEIRA, Milene Selbach; GASPARINI, Isabela; DARIN, Ticianne; BARBOSA, Gabriel Diniz Junqueira. **Interação Humano-Computador e Experiência do Usuário**. Rio de Janeiro: Autopublicação, 2021. ISBN 978-65-00-19677-1.
* FAGAN, Michael E. Design and code inspections to reduce errors in program development. **IBM Systems Journal**, v. 15, n. 3, p. 182–211, 1976.
* MAYHEW, Deborah J. **The Usability Engineering Lifecycle: A Practitioner's Handbook for User Interface Design**. San Francisco: Morgan Kaufmann, 1999.
* NIELSEN, Jakob. **Usability Engineering**. San Diego: Academic Press, 1994.
* SALES, André Barros de. **Plano de Ensino: Interação Humano Computador**. Brasília: Universidade de Brasília, Faculdade UnB Gama (FCTE/UnB), 2026.

---
**Autor:** [Igor Dantas Araújo](https://github.com/IgorDARAUJO)  
**Revisor:** [Gabriel Melo](https://github.com/gabriellcardone-06)
