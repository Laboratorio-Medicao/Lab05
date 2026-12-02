# Pendências da entrega final, por issue (kanban)

Criado em **02/12/2026**. Lista o que falta para fechar cada issue aberta do repositório. Nada abaixo está feito: cada item só vira `[x]` com a evidência citada. Detalhes das decisões em [decisoes.md](./decisoes.md); registro da revisão em [revisao_trio.md](./revisao_trio.md).

| Issue | Responsável no kanban | Situação |
|---|---|---|
| #30 Entrega Final: documento e apresentação | marcosffp | Aberta (fecha quando #31, #32, #40 e #50 fecharem) |
| #31 Entrega Final: documento final | GuilhermeVieira05 | Aberta |
| #32 Entrega Final: apresentação de 10 minutos | ALuiz19 | Aberta |
| #40 Entrega Final: pendências com professor e grupo | ALuiz19 | Aberta |
| #50 Entrega Final: revisão do trio | sem responsável | Aberta |

## #31, Documento final

- [ ] Revisão do documento final por Marcos (#50) e remoção do aviso "não foi revisado" do cabeçalho de `documento_final.md`, só depois da revisão
- [ ] Conferir as referências 9 (Romano et al., 2006) e 13 (Aula 8; o texto diz 2º/2025, a disciplina é 2026/2)
- [ ] Atualizar versão e data em `README.md` e `docs/metodologia.md` (o README ainda diz "Atualizado em 25/11/2026")
- [ ] Confirmar com o professor os rótulos de **Tempo** (longitudinal) e **Nível de evidência** (`metodologia.md` §7); a justificativa de Tempo diz que a evolução não é estudada
- [ ] Exportar o PDF do documento final (Pandoc ou impressão do navegador) e conferir tabelas e figuras
- [ ] Sensibilidade do tempo (30 e 180 dias) e do mínimo por célula (20, 30, 50), ainda não feitas (`interpretacao_resultados.md` §6)
- [ ] Opcional: cenário de impacto com número público, rotulado como suposição (`impacto.md`)

## #32, Apresentação

- [ ] Dois ensaios cronometrados, cada um com no máximo 10:00 (a fala atual soma cerca de 8,4 a 9,7 minutos; o bloco 2 está denso)
- [ ] Cada integrante responde 5 perguntas sorteadas do banco, sem consultar, inclusive dos blocos que não apresenta
- [ ] Abrir `slides.html` no projetor da sala e testar a exportação em PDF (os slides 2 e 7 ganharam texto e podem não caber)
- [ ] Combinar o plano B do roteiro (§2.1) com o grupo, caso alguém falte
- [ ] Marcar o checklist de `docs/apresentacao/banco_perguntas.md`

## #40, Pendências com professor e grupo

- [ ] **P15/P16:** registro escrito do professor sobre a mudança de metodologia e sobre o desenho (90 dias, mínimo de 30, estratificação por serviço)
- [ ] **Unicidade:** confirmar com o professor que nenhum outro grupo estuda a PBH/SYDLE
- [ ] **Software como objeto:** perguntar ao professor se o estudo de atendimento do Portal, app, 156 e BH Resolve é aceito como "software em operação" (K6)
- [ ] **Incidente Lighthouse:** ler e arquivar o `robots.txt` do Portal (uma abertura, no navegador), registrar quem, quando e quantos acessos (8, em 24/11/2026) em `etica_robots_ckan.md` §6 e comunicar o professor por escrito
- [ ] **P18:** cada integrante apaga CSVs brutos e cache (`~/.cache/lab05` e as pastas de `--entrada` e `--cache-dir`) e preenche a tabela de `etica_robots_ckan.md` §5 com nome completo e data
- [ ] **P13:** datas de S02, S03 e entrega final
- [ ] **P14:** confirmar os nomes completos dos integrantes
- [ ] **P10:** anexar o protocolo do pedido LAI (sem CPF, senha ou token) ou registrar que o envio não pode ser comprovado
- [ ] **P17 (opcional):** consulta à PBH sobre dados após jul/2023 e o significado das situações
- [ ] **Manifesto:** um integrante (não IA) reexecuta o pipeline (`python scripts/pipeline.py --cache-dir ...`, antes relendo o `robots.txt` do CKAN), commita o `manifesto_coleta.json` com `origem` e URL no lugar de `pasta_local` e registra o nome em `verificacao_pipeline.md`; apagar o cache ao final

## #50, Revisão do trio

- [ ] Marcos lê todos os documentos (ordem em `revisao_trio.md` §0.1), roda os comandos da §3 e preenche "Revisor", "Data" e "Resultado" das 8 linhas da §2, com as correções em commits
- [ ] Os documentos que Marcos escreveu em parte (`metodologia.md` §3.1 e §8) ficam sem segundo revisor: anotar em "Observações"
- [ ] Guilherme e Arthur, quando puderem, leem o documento final e o banco de perguntas e preenchem a linha deles (a revisão deles não é registrada por terceiros)
- [ ] Atualizar `decisoes.md` §6 e fechar a issue

## #30, Entrega final (agregadora)

- [ ] Fecha quando #31, #32, #40 e #50 estiverem fechadas, com link da evidência em cada uma
- [ ] Higiene do quadro: reclassificar como "obsoleta, não executada" as issues antigas fechadas como concluídas (#3, #4, #5, #7, #8) em vez de "concluída"
- [ ] Preencher "Link do repositório/GitHub Projects" na versão de entrega (já consta em `documento_final.md`)
