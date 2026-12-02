# Registro de decisões, pendências e divergências — LAB05

**Criado em 02/12/2026**, para substituir o `FONTE_DA_VERDADE.md` antigo (excluído pelo grupo), que guardava este registro.
O conteúdo do arquivo antigo continua no histórico do git: `git show cc11436:FONTE_DA_VERDADE.md` (última versão, 3.10, de 26/11/2026).
Os requisitos do enunciado estão em `LAB05_FONTE_DA_VERDADE.md` (raiz), que **não** registra o estado do projeto.

Regras de uso:

1. Mudança em horizonte, mínimo por célula, definições ou testes é decisão metodológica: registrar na §5 deste arquivo, no mesmo commit.
2. Pendência obsoleta é marcada, não apagada. Pendência só vira "encerrada" com evidência citada.
3. Não inventar números, fontes, aprovações ou resultados.

---

## 1. Objeto de estudo (decisão do grupo, ver `docs/metodologia.md` §1–§2)

O software estudado é o **Portal de Serviços (plataforma SYDLE ONE) e o aplicativo PBH APP**, parte da plataforma BH Digital da PBH.
O estudo observa esse software **em operação**, pelas solicitações que ele registra e que a PBH publica como dados abertos.
O Telefone 156 e o atendimento presencial (BH Resolve) entram como **canais de comparação**, porque registram suas solicitações no mesmo sistema (a base traz uma coluna de canal de captação). Detalhe e justificativa: `docs/documento_final.md` §1.

## 2. Definições da análise (devem ser mudadas só com registro na §5)

Detalhe em `docs/metodologia.md` §6 e no cabeçalho de `scripts/estatistica.py`.

1. **Estados:** encerrada, aberta, inconsistente. Aberta nunca recebe tempo 0.
2. **Elegível:** não inconsistente, canal comparável (Portal, PBH APP, Telefone 156, Presencial) e seguimento ≥ 90 dias (coorte madura; decisão do grupo, P16).
3. **Tempo:** dias entre criação e encerramento, só de encerradas. **Taxa:** % encerrada em ≤ 90 dias (proporção testada) e até o corte (descritiva).
4. **Mesmo serviço:** estratificação por serviço; célula serviço × canal precisa de ≥ 30 registros (P16).
5. **Testes:** qui-quadrado/Fisher, Mann–Whitney, Kruskal–Wallis, CMH, van Elteren e teste dos sinais; efeitos (diferença de risco, OR, h de Cohen, delta de Cliff, ε², V de Cramér); Holm por família; sensibilidade em 30 e 180 dias e do delta combinado (peso alternativo n_A·n_B/(n_A+n_B) e mediana por serviço; o tempo do par é inconclusivo quando os sinais discordam).
6. Com n ≥ 10⁵ o p quase sempre é minúsculo: interpretar por tamanho de efeito e consistência entre serviços.

**Sobre "fixadas antes de olhar os resultados" (ameaça C6).** O grupo informa que as definições 1 a 4 e os testes da 5 foram fixados antes de ver os resultados; a sensibilidade do delta combinado (peso alternativo e mediana por serviço) foi acrescentada em 25/11/2026, **depois** de ver os resultados (D14). **O histórico do git não comprova a ordem:** `scripts/estatistica.py`, `resultados/resultados.json`, `resultados/resumo.md` e `docs/metodologia.md` entram no mesmo commit, `b48967b` (24/11/2026). A afirmação depende do relato do grupo, e as hipóteses H0/H1 foram escritas depois (`docs/metodologia.md` §3.1).

## 3. Pendências

P1–P14 vêm do projeto original; P15–P17 são da metodologia v3.0. Não renumerar.

| ID | Descrição | Situação em 02/12/2026 |
|---|---|---|
| P1 | Tempo da tarefa abandonada antes de 300 s / pedido de ajuda (RQ2) | **Obsoleta** (metodologia anterior) |
| P2 | Regra provisória de fechamento dos blocos | **Obsoleta** |
| P3 | Critério de exclusão por proporção de tarefas no teto de 300 s | **Obsoleta** |
| P4 | Teste inferencial da RQ4 (violações WCAG × erros) | **Obsoleta** (RQ4 descontinuada) |
| P5 | Conversão do impacto em horas | **Aberta** (grupo). Não feita: sem métrica compatível (`docs/impacto.md` §7) |
| P6 | n mínimo abaixo de 32 | **Obsoleta** (hoje o critério é o mínimo por célula, P16) |
| P7 | Como foi obtido o HTML da página inicial | **Encerrada em 20/11/2026** (`docs/evidencias/S01_criterios_do_software.md` §2) |
| P8 | Leitura dos termos de uso do Portal | **Encerrada em 20/11/2026**; o pipeline atual não acessa o Portal |
| P9 | Habitantes de BH (IBGE) | **Encerrada em 20/11/2026** (2.315.560, Censo 2022) |
| P10 | Pedido via LAI (acessos ao Portal) | Enviado em 22/11/2026; protocolo a anexar; **opcional** (só contexto de impacto) |
| P11 | Comitê de ética | **Obsoleta** como pendência de participantes (sem participantes; colunas de endereço descartadas) |
| P12 | Aceite de axe DevTools e Lighthouse frente ao robots.txt | **Obsoleta** (auditoria fora do escopo; arquivos em `docs/arquivo/`) |
| P13 | Datas de S02, S03 e entrega final | **Aberta** |
| P14 | Link do repositório/Projects; nomes completos | Links preenchidos em 02/12/2026. Nomes preenchidos a partir dos **perfis do GitHub** (Marcos Alberto Ferreira Pinto, Guilherme Vieira, Arthur Soares) e papéis A/B/C a partir das issues da S01 (#16–#17 Marcos; #18–#19 Guilherme; #20, #25 Arthur). **Confirmar** com os integrantes se são os nomes completos |
| P15 | Mudança de metodologia (dados abertos de operação no lugar de experimento com participantes) | **Aprovada verbalmente em aula** pelo professor, segundo o grupo (informado em 02/12/2026). **Sem registro escrito** (registro opcional) |
| P16 | Decisões de desenho: coorte de 90 dias, mínimo de 30 por célula, estratificação por serviço, não interpretar "situações" | **Sem validação específica do professor** |
| P17 | Confirmar com a PBH (SUMOG) se há dados após jul/2023, a data de extração dos CSVs e o significado de "Integração entre Sistemas", "Origem Interna" e das situações | **Aberta** (grupo; opcional) |
| P18 | Cada integrante confirmar por escrito que apagou os CSVs brutos e o cache (`~/.cache/lab05` ou a pasta de `--cache-dir`/`--entrada`) | **Aberta** (grupo); tabela em `docs/evidencias/etica_robots_ckan.md` §5 |

## 4. Divergências e inconsistências

| ID | Descrição | Tratamento |
|---|---|---|
| D1 | Poder simulado v3.2 ausente; reconstrução v4 divergente | **Encerrada por descontinuação** (24/11/2026): sem sentido na nova metodologia; arquivos removidos (histórico no git) |
| D2 | PDF da proposta, v2_pre_FINAL e original_S01 citados no relatório, ausentes | Mantida como registro histórico |
| D3 | Limite de 1 req/s do enunciado ausente da proposta antiga | **Encerrada**: o novo pipeline implementa e testa o limite |
| D4–D9 | Piloto não executado; RQ4; autoavaliação do relatório; aceite não comprovado; autoria; títulos de notícias | Histórico da proposta antiga. D8 (autoria) segue em P14; D9 vale para as citações de `docs/evidencias/` |
| D10 | Notebook `.py` e Holm à mão por falta de statsmodels | **Superada**: Holm e testes em `scripts/estatistica.py`, conferidos por testes |
| D11 | O pedido inicial supunha dados de 2024–2026; a fonte termina em **jul/2023** | **Resolvida pela fonte**: escopo ajustado; P17 pergunta à PBH |
| D12 | Auditoria Lighthouse de 24/11/2026 gerada antes do aceite (P12) | Arquivada em `docs/arquivo/`, fora da análise |
| D13 | `metadata_modified` do dataset (10/06/2026) não corresponde à data dos arquivos (jul/ago 2023) | Registrada; não indica dados novos |
| D14 | O delta de Cliff combinado pondera cada serviço por n_A × n_B. Nos pares com Presencial, o Tapa-Buraco (217 encerradas presenciais) recebe 44% a 68% do peso e define o sinal; com peso n_A·n_B/(n_A+n_B) ou pela mediana por serviço o sinal se inverte | **Encerrada** em 25/11/2026 (#39): sensibilidade no pipeline; análise principal inalterada; pares com Presencial marcados inconclusivos |

## 5. Mudanças metodológicas (resumo; detalhe no histórico do git)

| Data | Mudança |
|---|---|
| 24/11/2026 | **Mudança de metodologia (v3.0):** do experimento com 32 participantes (celular × computador, SUS/SEQ, sessões, auditoria Lighthouse) para análise de dados abertos de operação da PBH por canal. Motivo: recrutamento e sessões inviáveis para o grupo. Aprovada em aula, sem registro escrito (P15) |
| 25/11/2026 | Hipóteses H0/H1, variáveis e design formalizados (`docs/metodologia.md` §3.1), depois dos resultados (C6) |
| 25/11/2026 | Sensibilidade do delta combinado incorporada ao pipeline (#39, D14); só colunas acrescentadas, análise principal inalterada |
| 25/11/2026 | 7 categorias revisadas; "longitudinal retrospectivo" passou a "retrospectivo; coorte retrospectiva com análise agregada no período" (#27) |
| 02/12/2026 | **7 categorias ajustadas à Aula 8** (slides 5–12): objetivos = descritiva (+ exploratória); procedimentos = documental; tempo = longitudinal retrospectivo; controle = não experimental; evidência = intermediária, limite inferior (julgamento do grupo). Substitui a revisão de 25/11 ("coorte retrospectiva") |
| 02/12/2026 | Ética: `robots.txt` e URLs do CKAN conferidos; dados pessoais transitórios, hash sem sal e Lighthouse declarados (`docs/evidencias/etica_robots_ckan.md`); frase "nunca chegam ao disco" corrigida (o CSV bruto é baixado inteiro) |
| 02/12/2026 | **Correção da comparação "efeito ~10× menor dentro do serviço" (auditoria P08).** A comparação misturava populações (V global de todos os serviços × mediana dos 58 serviços). Passa a haver `composicao_global_vs_servico` (`scripts/estatistica.py`, `resultados/tabelas/composicao_global_vs_servico.csv`), com e sem Presencial, nos mesmos serviços. Resultado: na proporção a queda é do Presencial/JARI (V sem Presencial 0,056 → 0,040); no tempo é grande mesmo sem o Presencial (ε² 0,123 → 0,005). Análise principal, testes e demais tabelas inalterados (conferido: reexecução do zero idêntica); mudança **pós-resultados**, por isso registrada |
| 02/12/2026 | Aprovação em aula registrada nos documentos (P15); objeto de estudo justificado (§1); referências ao `FONTE_DA_VERDADE.md` antigo substituídas por este arquivo |

## 6. Estado da revisão dos documentos

O registro da revisão está em `docs/revisao_trio.md` (criado em 02/12/2026, **ainda sem nenhuma linha preenchida**). Todos os documentos foram produzidos em 24–26/11/2026 **sem revisão do trio** (issue #50 aberta): `docs/interpretacao_resultados.md`, `docs/metodologia.md` §8, `docs/impacto.md`, `docs/conclusoes_limitacoes.md`, `docs/documento_final.md`, `docs/apresentacao/`. O pipeline foi reexecutado do zero em 25/11/2026 por um agente de IA, a pedido de um integrante, e não por um integrante (`docs/evidencias/verificacao_pipeline.md`).
