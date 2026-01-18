# Análise dos Documentos - Treinamento Desafio da Produção & Manutenção

## Resumo Executivo

O material fornecido descreve um **jogo de negócios corporativo** para treinamento em gestão de manutenção e produção em ambiente de mineração, utilizando miniaturas (LEGO) e simulação de 12 meses de operação.

## Elementos-Chave Identificados

### 1. Contexto e Cliente
- **Cliente**: DELTA GOLD Empreendimentos SA
- **Objetivo**: Treinamento presencial e interativo (4h a 8h)
- **Participantes**: 20-40 pessoas divididas em 4 grupos (frotas)
- **Duração**: 12 rodadas mensais simulando 1 ano de operação

### 2. Regras Fundamentais do Jogo

#### Regras Financeiras
- Budget mensal por frota: R$ 1.000
- Custo de manutenção preventiva: R$ 100
- Custo de manutenção corretiva: R$ 250

#### Regras de Produção
- Meta anual: 144.000 toneladas (50% do potencial de 288.000 t)
- Produção base: 1.000 t/mês por caminhão ativo
- Perda por dia de falha: -100 toneladas

#### Criticidade dos Equipamentos
- **Crítico A (Perfuratriz)**: Para toda a frota → -4.000 t/mês
- **Crítico B (Tratores/Carregadeiras)**: Para 2 caminhões → -2.000 t/mês
- **Crítico C (Caminhões)**: Perda estimada de -3.000 t/mês do próprio equipamento

### 3. Estrutura das Frotas

Cada grupo gerencia uma frota composta por:
- 1 Perfuratriz de pneus (Crítico A)
- 2 Carregadeiras de pneu (Crítico B)
- 2 Tratores de esteira (Crítico B)
- 4 Caminhões de pneu (Crítico C)

### 4. Papéis nos Times

Cada grupo de 5 pessoas representa:
1. **Inspetor**: Realiza inspeções e abre ordens de serviço
2. **Mecânico de Preventiva**: Executa manutenções preventivas
3. **Mecânico de Corretiva**: Executa manutenções corretivas
4. **Engenheiro de Planejamento**: Define estratégias e avalia KPIs
5. **Gerente de Manutenção**: Define budget e mantém alinhamento estratégico

Adicionalmente: **Gerente Geral** (Alta Gerência) supervisiona todos os grupos.

### 5. Estratégias de Manutenção

Os grupos podem escolher entre 4 estratégias:
1. **MCC (Manutenção Centrada em Confiabilidade)**
2. **On Condition (Baseada na Condição)**
3. **Preventiva (Before Failure)**
4. **Corretiva (After Failure)**

### 6. KPIs Monitorados

- **DF (Disponibilidade Física)**: Target varia por equipamento (70-90%)
- **MTTR (Mean Time To Repair)**: 3-6 horas
- **MTBS (Mean Time Between Services)**: 20-75 horas
- **MTBF (Mean Time Between Failures)**: 125 horas
- **Utilização**: 50-100%
- **Produção Total vs. Meta**
- **Custo Total (Preventiva + Corretiva)**
- **Backlog de Manutenção**

### 7. Mecânica do Jogo

Cada rodada (mês) segue o fluxo:
1. **Planejamento** (15 min): Definir estratégia e política de estoque XYZ
2. **Execução** (15 min):
   - Rolar "dado de manutenção": acerto = preventiva (R$100), erro = corretiva (R$250)
   - Sortear carta de evento (6 categorias)
   - Atualizar produção, custos, backlog e KPIs
3. **Avaliação** (10 min): Checar meta mensal e decidir melhorias

### 8. Sistema de Cartas (60 cartas em 6 categorias)

1. **Falha Não Planejada**
2. **Sucesso Operacional**
3. **Logística/Suprimentos**
4. **Clima/Ambiente**
5. **Gestão/Pessoas**
6. **Risco Operacional**

### 9. Integração com Dados Reais de Fluidos

O jogo incorpora análise de fluidos com:
- Status: Normal / Atenção / Anormal / Crítico
- Elementos químicos: Fe, Al, Si
- Contagem de partículas e Classe ISO
- FTIR (oxidação, nitração, sulfatação, água, fuligem)
- TBN/TAN e Viscosidade

### 10. Critérios de Vitória

Pontuação baseada em:
- Produção total (40%)
- Custo total (20%)
- DF médio (20%)
- Backlog final (10%)
- Número de falhas críticas (10%)

## Materiais a Serem Desenvolvidos

### 1. Apostila de Treinamento (Word/PDF)
- Introdução ao jogo
- Objetivos de aprendizagem
- Estrutura dos times e frotas
- Regras detalhadas
- Estratégias de manutenção
- KPIs e cálculos
- Exemplo de rodada completa
- Critérios de vitória
- Perguntas de reflexão

### 2. Dinâmica de Jogo Completa
- Tabuleiro (12 meses)
- Baralho de 60 cartas
- Fichas dos times (4 frotas)
- Planilha de pontuação e ranking
- Roteiro do facilitador
- Apresentação PowerPoint (20-30 slides)

### 3. Estilo Visual
- **Cores**: Amarelo (#F2C200), Preto, Cinza Metálico (#2B2B2B)
- **Ícones**: Máquinas, ferramentas, clima, pessoas, risco
- **Tom**: Prático, técnico, motivador

## Perguntas de Reflexão Propostas

1. Impactos positivos e negativos de centralização vs. descentralização de inspetores
2. Crítica à Regra 1 (budget fixo de R$ 1.000/mês)
3. Trade-offs de estoque XYZ (local, fornecedor, fábrica)

## Dados Disponíveis nas Planilhas

- **LegoTrainingProductionStrategy.xlsx**: Exemplos de produção, cálculo de DF, KPIs mensais, gestão de backlog
- **Apontamento-ProducaoMineração.xlsx**: Dados reais de paradas, manutenções corretivas, tempos de reparo
