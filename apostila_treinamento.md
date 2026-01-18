# Desafio da Produção & Manutenção

**Manual Oficial do Jogo de Negócios**

---

## 1. Introdução

O **Desafio da Produção & Manutenção** é um jogo corporativo de imersão, desenhado para simular de forma prática e dinâmica o ambiente real de gestão de frotas pesadas em operações de mineração. Este manual serve como guia completo para todos os participantes, detalhando as regras, objetivos e mecânicas que regem o desafio. O jogo permite que as equipes vivenciem o ciclo completo de gerenciamento: planejamento, programação, execução, análise de indicadores de desempenho (KPIs) e tomada de decisão sob pressão, enfrentando eventos aleatórios que impactam diretamente a produção, os custos e a disponibilidade dos ativos. O objetivo final é maximizar os resultados da operação, equilibrando as metas de produção com um orçamento limitado e a saúde da frota.

---

## 2. Objetivos do Jogo

Ao final deste treinamento, os participantes estarão mais aptos a:

- **Desenvolver uma Visão Sistêmica:** Compreender a interconexão entre as áreas de manutenção, operação e planejamento, e como as decisões em uma área afetam o resultado global.
- **Exercitar Planejamento e Programação:** Aplicar diferentes estratégias de manutenção (MCC, Preditiva, Preventiva, Corretiva) e planejar a alocação de recursos de forma eficaz.
- **Simular a Execução sob Incerteza:** Lidar com eventos inesperados, como falhas não planejadas, problemas logísticos e variações climáticas, ajustando os planos em tempo real.
- **Avaliar KPIs Reais:** Monitorar e interpretar indicadores de performance chave, como Disponibilidade Física (DF), Tempo Médio para Reparo (MTTR), Tempo Médio Entre Falhas (MTBF), e utilizá-los para fundamentar decisões.
- **Tomar Decisões Estratégicas:** Balancear trade-offs críticos entre custo, risco e performance, como a decisão de investir em uma manutenção preventiva para evitar uma corretiva mais cara no futuro.
- **Trabalhar em Equipe:** Colaborar dentro dos times, distribuindo papéis e responsabilidades para otimizar o fluxo de trabalho e a comunicação.
- **Entregar Produção com Custo Controlado:** Atingir as metas de produção estabelecidas, mantendo os custos de manutenção dentro do orçamento definido.

---

## 3. Estrutura dos Times

Para simular a estrutura organizacional de uma operação real, os participantes serão divididos em 4 equipes, cada uma responsável por uma frota. Cada equipe será composta por 5 membros, desempenhando os seguintes papéis:

| Papel | Responsabilidades Principais |
| :--- | :--- |
| **Gerente de Manutenção** | Define o orçamento (budget) da manutenção, alinha a equipe com a estratégia e garante o cumprimento das metas de custo e produtividade. |
| **Engenheiro de Planejamento** | Define a estratégia de manutenção para a frota, avalia os resultados dos KPIs e propõe ações de melhoria contínua. |
| **Inspetor** | Realiza as inspeções nos equipamentos, abre as Ordens de Serviço (OS) para inspeção e para cada anomalia (backlog) encontrada. |
| **Mecânico de Preventiva** | Executa as manutenções preventivas planejadas e registra as Ordens de Serviço correspondentes. |
| **Mecânico de Corretiva** | Atua nas manutenções corretivas quando as falhas ocorrem e documenta as intervenções em Ordens de Serviço. |

Um participante adicional atuará como **Gerente Geral**, representando a alta gestão da companhia, responsável por definir as metas globais e cobrar os resultados de todas as frotas.

---

## 4. As Frotas

Cada equipe será responsável por gerenciar uma frota de equipamentos de mineração, composta por diferentes classes de ativos, cada um com sua criticidade e impacto na produção.

| Frota | Quantidade | Criticidade | Impacto da Falha na Produção Mensal |
| :--- | :--- | :--- | :--- |
| Perfuratriz | 1 | **A** | **-4.000 toneladas** (parada total da frota) |
| Carregadeiras | 2 | **B** | **-2.000 toneladas** (parada de 2 caminhões) |
| Tratores | 2 | **B** | **-2.000 toneladas** (parada de 2 caminhões) |
| Caminhões | 4 | **C** | **-3.000 toneladas** (perda do próprio equipamento) |

---

## 5. Regras Gerais

O jogo é regido por um conjunto de regras financeiras e operacionais que devem ser estritamente seguidas.

### Regras Financeiras e de Produção

| Regra | Descrição |
| :--- | :--- |
| **Budget Mensal** | Cada frota possui um orçamento de **R$ 1.000** por mês para cobrir todos os custos de manutenção. |
| **Custo da Preventiva** | Cada intervenção de manutenção preventiva planejada custa **R$ 100**. |
| **Custo da Corretiva** | Cada intervenção de manutenção corretiva (falha) custa **R$ 250**. |
| **Meta de Produção Anual** | A meta de produção para cada frota é de **144.000 toneladas** ao final dos 12 meses. |
| **Produção por Caminhão** | Cada caminhão em operação durante um mês completo contribui com **1.000 toneladas** para a produção. |
| **Perda por Dia de Falha** | Cada dia que um equipamento permanece parado para reparo representa uma perda de **100 toneladas**. |

---

## 6. Estratégias de Manutenção

No início de cada rodada, o Engenheiro de Planejamento deve escolher uma das quatro estratégias de manutenção para guiar as ações da equipe durante o mês.

- **Manutenção Centrada em Confiabilidade (MCC):** Foco em análises de falha e otimização de planos para garantir a máxima confiabilidade dos componentes críticos.
- **Manutenção Baseada na Condição (On Condition):** As intervenções são realizadas com base no monitoramento e diagnóstico da condição real dos equipamentos, utilizando dados de inspeção e análise de fluidos.
- **Manutenção Preventiva (Before Failure):** As manutenções são programadas em intervalos fixos (tempo ou horas de uso) para substituir componentes antes que eles falhem.
- **Manutenção Corretiva (After Failure):** A equipe atua apenas após a ocorrência da falha. É a estratégia mais reativa e, geralmente, a mais cara.

---

## 7. Mecânica do Jogo e Rodadas

O jogo simula 12 meses de operação em 12 rodadas. Cada rodada é dividida em três fases:

1.  **Planejamento (15 minutos):** A equipe se reúne para analisar os resultados do mês anterior, definir a estratégia de manutenção para o mês corrente e decidir sobre a política de estoque de peças (Críticos XYZ).
2.  **Execução (15 minutos):**
    *   **Dado de Manutenção:** A equipe joga um dado. Um resultado pré-definido como "sucesso" significa que a manutenção planejada foi bem-sucedida (custo de preventiva, R$100). Um "erro" simula uma complicação, transformando a intervenção em uma corretiva (R$250).
    *   **Sorteio de Carta:** A equipe sorteia uma carta do baralho de eventos, que pode trazer desafios ou bônus (ex: falha inesperada, sucesso operacional, problema logístico).
    *   **Atualização:** Os resultados (produção, custos, backlog, KPIs) são atualizados nas fichas da equipe.
3.  **Avaliação (10 minutos):** A equipe analisa os KPIs do mês, compara com as metas e discute lições aprendidas e melhorias para a próxima rodada.

---

## 8. KPIs e Critérios de Vitória

O sucesso no jogo é medido por um conjunto de indicadores de desempenho. A equipe vencedora será aquela que obtiver a maior pontuação ponderada ao final das 12 rodadas.

### KPIs Monitorados

- **Disponibilidade Física (DF)**
- **MTTR (Tempo Médio para Reparo)**
- **MTBF (Tempo Médio Entre Falhas)**
- **Backlog (Pendências de Manutenção)**
- **Produção Total vs. Meta**
- **Custo Total de Manutenção**

### Critérios de Vitória e Pontuação

| Critério | Peso na Pontuação Final |
| :--- | :--- |
| **Produção Total** | 40% |
| **Custo Total** | 20% |
| **Disponibilidade Física (DF) Média** | 20% |
| **Backlog Final** | 10% |
| **Número de Falhas Críticas** | 10% |

---

## 9. Encerramento e Reflexão

Ao final do jogo, haverá uma sessão de encerramento (30 minutos) para debriefing, onde as equipes compartilharão as lições aprendidas. Serão discutidas as seguintes questões:

- Quais foram os maiores desafios enfrentados?
- Qual estratégia de manutenção se mostrou mais eficaz e por quê?
- Como a análise de dados (análise de fluidos, KPIs) influenciou as decisões?
- **Centralização vs. Descentralização:** Quais os prós e contras de ter um inspetor dedicado por frota versus um inspetor para todas as frotas?
- **Crítica ao Budget Fixo:** O orçamento de R$1.000/mês foi realista? Como um budget variável ou baseado em performance poderia mudar o jogo?
