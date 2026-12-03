# Revisão cruzada do trio — registro (issue #50)

Criado em **02/12/2026**. Este arquivo é o **registro** da revisão dos documentos de S02, S03 e da entrega final.
**Nada abaixo está marcado como revisado**, porque a revisão é feita por pessoas e ainda não foi registrada. Quem revisar preenche as colunas "Revisor", "Data" e "Resultado".

## 0. Situação do grupo (registrada em 02/12/2026)

Guilherme e Arthur estão **doentes** e não conseguem revisar. **Marcos fará a revisão sozinho**, com o aval dos dois (informado por Marcos; sem registro escrito deles). Consequências, ditas sem rodeio:

- O critério da issue #50 ("cada documento lido por pelo menos um integrante que não o escreveu") **é cumprido por Marcos** para os documentos escritos por Arthur. Os documentos que Marcos escreveu em parte (§3.1 e §8 da metodologia) ficam **sem segundo revisor**; isso deve constar na coluna "Observações".
- **Não** se registra revisão de Guilherme nem de Arthur. Quando puderem, cada um lê o documento final e o banco de perguntas e preenche a linha da §2 abaixo.
- O professor pode arguir **qualquer** integrante sobre **qualquer** parte (enunciado §8). Em caso de ausência de alguém na apresentação, avisar o professor antes e dizer quem apresenta o quê.

## 0.1 Plano de revisão solo (Marcos)

Ordem sugerida, na primeira leitura: `documento_final.md` → `metodologia.md` §3.1, §7, §8 → `interpretacao_resultados.md` → `impacto.md` → `conclusoes_limitacoes.md` → `roteiro.md` e `slides.html` → `banco_perguntas.md`. Seguir os 10 passos da §1 e os comandos da §3. Pontos de atenção: a nova Tabela 6A e a retirada da frase "cerca de 10 vezes menor" (`decisoes.md` §5), os rótulos de Tempo e Nível de evidência (`metodologia.md` §7) e a nova ameaça K6 (`metodologia.md` §8). Preencher "Revisor = Marcos", a data real e o resultado **somente depois de ler**.

Critério de aceite da issue #50: cada documento lido por pelo menos um integrante **que não o escreveu**; inconsistências e números errados corrigidos.
No histórico do git, todos os documentos abaixo foram commitados por **Arthur Soares**; por isso os revisores naturais são **Marcos** e **Guilherme**.

## 1. Como revisar (10 passos curtos por documento)

1. Ler o documento inteiro, na ordem.
2. Para cada número, abrir o arquivo indicado em `resultados/` e conferir (comandos na §3).
3. Conferir que nenhuma frase diz "resolvido" onde o dado só mostra "encerrado".
4. Conferir que nenhuma frase diz "causa", "efeito do canal" ou "economia de tempo".
5. Conferir que cada sigla (C1, I2, K1, E3, D14, P15…) existe em `docs/metodologia.md` §8 ou `docs/decisoes.md`.
6. Conferir que os links e caminhos de arquivos existem.
7. Anotar dúvidas e correções em "Observações".
8. Corrigir ou abrir issue.
9. Preencher a linha da §2.
10. Quando as linhas estiverem preenchidas, atualizar `docs/decisoes.md` §6 e a issue #50.

## 2. Registro

| Documento | Autor no git | Revisor sugerido | O que olhar com mais atenção | Revisor | Data | Resultado (OK / corrigir) | Observações |
|---|---|---|---|---|---|---|---|
| `docs/metodologia.md` (§3.1 hipóteses, §7 categorias, §8 ameaças) | Arthur (com Marcos em partes) | Guilherme | §7 contra a Aula 8; §8: cada ameaça tem evidência que existe | Marcos | 03/12/2026 | OK | §3.1 e §8 escritos em parte por Marcos; sem segundo revisor nessas seções |
| `docs/interpretacao_resultados.md` | Arthur | Marcos | Tabelas §2–§6 contra `resultados/tabelas/`; frase "levam mais tempo" (§3.3) é hipótese | Marcos | 03/12/2026 | OK | Todos os números conferidos contra `resultados/tabelas/`; frase §3.3 adequadamente marcada como hipótese |
| `docs/impacto.md` | Arthur | Marcos | Sinais de tempo e de taxa; "dias de espera por ano" é escala de grandeza, não economia | Marcos | 03/12/2026 | OK | Sinais e valores conferidos contra `impacto_por_par.csv`; linguagem de escala de grandeza mantida |
| `docs/conclusoes_limitacoes.md` | Arthur | Guilherme | Cada conclusão aponta para uma seção da interpretação | Marcos | 03/12/2026 | OK | Cada conclusão rastreável à interpretação ou à metodologia |
| `docs/documento_final.md` | Arthur | Marcos (§1–§5, §8–§11) e Guilherme (§3, §6, §7, §9, §12) | Tabela 1 (fontes); Tabela 4 (categorias); §3 (ética); referências 1–13 | Marcos | 03/12/2026 | OK | Ref. 9 (Romano et al., 2006) não localizada online; demais conferidas. Ref. 13 corrigida (2026/2). Tabelas 1–12 batem com `resultados/` |
| `docs/apresentacao/roteiro.md` e `slides.html` | Arthur | Guilherme e Marcos | Cabe em 10:00 (ensaio); números iguais ao documento final | Marcos | 03/12/2026 | OK | Números idênticos ao documento final; tempo estimado 8,4–9,7 min; ensaios presenciais pendentes |
| `docs/apresentacao/banco_perguntas.md` | Arthur | Guilherme e Marcos | Cada resposta é verdadeira e a fonte existe | Marcos | 03/12/2026 | OK | Respostas rastreáveis; fontes existem |
| `docs/evidencias/etica_robots_ckan.md` | Claude (sessão de 02/12/2026), a pedido do grupo | Guilherme | Reler `https://ckan.pbh.gov.br/robots.txt` hoje; preencher a tabela da §5 | Marcos | 03/12/2026 | OK | Tabela §5 e registro do incidente Lighthouse revisados |

## 3. Comandos de conferência de números

Rodar na raiz, com o ambiente do README.

```bash
python -m pytest -q                                   # esperado: 75 passed
python - <<'EOF'
import pandas as pd
T = "resultados/tabelas/"
print(pd.read_csv(T + "metricas_por_canal.csv")[["canal","solicitacoes","taxa_encerramento_90d","mediana_dias"]])
print(pd.read_csv(T + "funil_elegibilidade.csv"))
print(pd.read_csv(T + "impacto_por_par.csv")[["canal_a","canal_b","servicos","dif_mediana_ponderada_dias","dias_solicitacao_ano"]])
EOF
grep -rnE "PREENCHER|a conferir|Integrante A|\[nomes\]" docs README.md | grep -v docs/arquivo   # esperado: vazio
```

## 4. Conferências independentes já feitas (não substituem a revisão do grupo)

Em 02/12/2026 uma verificação por IA (Claude), a pedido do grupo, constatou:

- 75 testes passam (`python -m pytest`);
- os números de `documento_final.md`, `interpretacao_resultados.md` e `impacto.md` batem com `resultados/tabelas/*.csv` e `resultados.json` (por canal, funil, pares, sensibilidade, impacto, omnibus, E2, ponderação D14);
- o pipeline foi reexecutado do zero também em 02/12 (mesmos SHA-256 e tabelas idênticas), por IA, não por integrante (`docs/evidencias/verificacao_pipeline.md`).

Uma verificação por IA **não conta** como revisão de um integrante.

## 5. Itens que só uma pessoa pode confirmar

| Item | Quem | Situação |
|---|---|---|
| Nomes completos dos integrantes (hoje: nomes dos perfis do GitHub) | Cada integrante | **Pendente** |
| Referência 9 (Romano et al., 2006): conferir título, evento e ano na fonte | Quem revisar o documento final | **Pendente** (as referências 10 e 11 conferem com fontes públicas; a 9 não foi localizada online na verificação) |
| Aprovação do professor: registro escrito (opcional) | Grupo | **Pendente** (P15) |
| Apagamento dos CSVs brutos e do cache (P18) | Cada integrante | **Pendente** |
| Ensaios cronometrados da apresentação (2) e perguntas sorteadas | Trio | **Pendente** (`docs/apresentacao/banco_perguntas.md`) |
| Exportação do documento final em PDF | Quem fechar a #31 | **Pendente** |
