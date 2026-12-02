# Ética, dados pessoais e robots.txt — coleta no CKAN da PBH

Registro de **02/12/2026** · Responde ao enunciado §2b (caixa "Cuidados de ética") e §10 · Pendência de auditoria: robots.txt, termos de uso e dados pessoais.

## 1. `robots.txt` do CKAN (conferido em 02/12/2026)

Leitura feita com 1 requisição a `https://ckan.pbh.gov.br/robots.txt` (HTTP 200), com o user-agent do projeto (`Lab05-PUCMinas-pesquisa-academica (dados abertos; https://github.com/Laboratorio-Medicao/Lab05)`). Conteúdo integral:

```
# Bloqueia o Bingbot completamente no site inteiro
User-agent: bingbot
Disallow: /

# Bloqueia o Bingbot completamente no site inteiro
User-agent: sleepbot
Disallow: /

User-agent: *
Disallow: /datastore/dump/
Disallow: */resource/*/view/
```

Para o nosso user-agent vale o grupo `*`. Só dois caminhos são vedados: `/datastore/dump/` e `*/resource/*/view/`.

## 2. URLs que o pipeline acessa × regras do `robots.txt`

Conferido com 1 chamada a `package_show` em 02/12/2026.

| Acesso do pipeline | Padrão da URL | Vedado pelo `robots.txt`? |
|---|---|---|
| Metadados do dataset (API) | `https://ckan.pbh.gov.br/api/3/action/package_show?id=…` | **Não** (`/api/` não consta) |
| Download dos 10 CSVs mensais/anuais | `https://ckan.pbh.gov.br/dataset/<id>/resource/<id>/download/dadosabertos_bhdigital_*.csv` | **Não** (`/download/`, não `/view/` nem `/datastore/dump/`) |
| Dicionário em PDF (consulta manual, não pelo pipeline) | `…/resource/<id>/download/sumog-dicionario-de-dados-solicitacoes-bhdigital.pdf` | **Não** |

O pipeline **não** usa `/datastore/dump/` nem as páginas `/resource/*/view/`.
**Conclusão:** os acessos do pipeline são compatíveis com o `robots.txt` do CKAN. Se a PBH mudar o arquivo, é preciso reler (a regra do grupo é conferir antes de rodar o pipeline de novo).

## 3. Termos de uso

| Item | Situação |
|---|---|
| Licença do dataset | **Creative Commons Attribution (`cc-by`)**, informada na API (`license_url`: opendefinition.org/licenses/cc-by). Permite uso com **atribuição**; a atribuição está em `docs/documento_final.md` §12 (referência 8) |
| Termos de uso do portal de dados abertos, além da licença | **Não localizados** pelo grupo até esta data (nenhum texto separado foi encontrado nas leituras feitas). **Não é afirmado** que não existam; se o professor ou a PBH indicarem um, registrar aqui |
| Termos de uso do **Portal de Serviços** (`servicos.pbh.gov.br`) | Lidos em 20/11/2026 (P8, `docs/decisoes.md`); o pipeline atual **não acessa** o Portal |

## 4. Limite de requisições e identificação

| Requisito (enunciado) | Como é atendido | Evidência |
|---|---|---|
| ≤ 1 requisição por segundo | Intervalo mínimo de 1,0 s entre requisições, com relógio de alta resolução | `scripts/config.py` (`INTERVALO_MIN_REQUISICOES_S`), `scripts/coleta.py`, `tests/test_coleta.py` (74 testes passam) |
| Medir "como usuário comum"; sem teste de carga | Download sequencial de 10 arquivos, sem paralelismo | `scripts/coleta.py` |
| Identificação do acesso | User-agent com nome do projeto e link do repositório | `scripts/config.py:32-35` |

As leituras desta página (1 `robots.txt` e 1 `package_show`) também respeitaram o intervalo (≥ 2 s entre elas).

## 5. Dados pessoais

**O que a fonte contém.** Os CSVs originais da PBH têm colunas de **endereço** (logradouro, número, bairro, regional) e **coordenadas** das solicitações (`dados/dicionario_de_dados.md` §2). O arquivo CSV só pode ser baixado **inteiro**; não há como pedir só algumas colunas.

**O que o pipeline faz.**
- Lê com **lista branca** de 8 colunas: as demais (inclusive endereço e coordenadas) **nunca são carregadas** na memória do pipeline nem gravadas na base.
- Descarta o CSV bruto ao final, **exceto** se o usuário usar `--cache-dir` (ver abaixo).
- Pseudonimiza o `Id Ticket` (SHA-256 truncado em 16 hexadecimais, **sem sal**).
- A base analítica e os CSVs brutos **não entram no git** (`.gitignore`); só entram tabelas agregadas, manifesto (hashes dos CSVs) e relatório de qualidade.
- Recusa pastas de CSV bruto dentro do repositório.

**Limitações reconhecidas (honestidade).**
1. **Os arquivos brutos, com endereços, passam pelas máquinas dos integrantes** durante o download. O dado já é público (dados abertos da PBH, CC-BY), mas contém localização de pedidos de cidadãos.
2. Com `--cache-dir` (por exemplo `~/.cache/lab05`, sugerido no README), **os CSVs brutos ficam guardados no disco**. A verificação de 25/11 deixou os arquivos no cache "para o #39", com a instrução de apagar ao final, **sem registro de que foram apagados**.
3. O `id_hash` não tem sal. Se o `Id Ticket` for sequencial, a pseudonimização pode ser revertida por enumeração. O risco é reduzido porque a base **não é publicada**; a base não deve ser divulgada sem repensar essa etapa.
4. O estudo **não tem participantes** e **não obtém** dados diretamente de pessoas (consentimento e contas reais: não se aplicam, enunciado R8 e R9).

**Compromissos do grupo (a confirmar por cada integrante).**
- Apagar os CSVs brutos e qualquer cache fora do repositório: `rm -rf ~/.cache/lab05` e a pasta usada em `--entrada` / `--cache-dir`.
- Não publicar nem compartilhar CSV bruto nem a base processada.
- Não tentar reidentificar solicitações.

| Integrante | Confirmou que apagou o cache? | Data |
|---|---|---|
| (preencher com o nome completo) | | |
| (preencher com o nome completo) | | |
| (preencher com o nome completo) | | |

## 6. Auditorias do Lighthouse (arquivadas)

Em 24/11/2026 foram gerados 8 relatórios Lighthouse sobre páginas do Portal de Serviços (`docs/arquivo/s01-metodologia-participantes/auditoria-lighthouse/`). O Portal tem `Disallow: /` no `robots.txt` (registrado na proposta antiga) e o aceite do professor para essas ferramentas não existia (P12). Os relatórios pertencem à metodologia descontinuada, estão **fora da análise** e **não são usados** nos resultados. Ficam registrados para transparência (D12 em `docs/decisoes.md`).
