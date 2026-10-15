# Automação RMO — Documentação

> Repositório: [`github.com/leobruzzi/Automacao_RMO`](https://github.com/leobruzzi/Automacao_RMO)
> Notebook principal: `Gerador_Report_RMO_VP.ipynb`
> Este documento tem duas partes independentes — leia só a que te interessa:
> **Parte 1** é para quem quer entender *o que* a automação faz e *por que* ela existe, sem jargão técnico.
> **Parte 2** é para quem vai manter, revisar ou estender o código.
> **Parte 3** explica como versionar (inclusive esta própria documentação) — via Claude Code (padrão) ou manualmente com Git + VSCode.

## Índice

- [Parte 1 — Visão de Negócio](#parte-1--visão-de-negócio)
  - [1.1 O que é isto](#11-o-que-é-isto)
  - [1.2 Problema que resolve](#12-problema-que-resolve)
  - [1.3 Como funciona, em linguagem simples](#13-como-funciona-em-linguagem-simples)
  - [1.4 O que cada VP recebe](#14-o-que-cada-vp-recebe)
  - [1.5 Quem tem acesso a quê](#15-quem-tem-acesso-a-quê)
  - [1.6 Benefícios](#16-benefícios)
  - [1.7 Cuidados e limites](#17-cuidados-e-limites)
- [Parte 2 — Visão Técnica](#parte-2--visão-técnica)
  - [2.1 Arquitetura geral](#21-arquitetura-geral)
  - [2.2 Por que uma célula única](#22-por-que-uma-célula-única)
  - [2.3 Mapa das 11 seções do código](#23-mapa-das-11-seções-do-código)
  - [2.4 Fonte e formato dos dados](#24-fonte-e-formato-dos-dados)
  - [2.5 Pipeline de agregação (liderado → VP)](#25-pipeline-de-agregação-liderado--vp)
  - [2.6 Seções do report e MoM/YoY](#26-seções-do-report-e-momyoy)
  - [2.7 Filtro de liderados no HTML (client-side)](#27-filtro-de-liderados-no-html-client-side)
  - [2.8 Insights com IA](#28-insights-com-ia)
  - [2.9 Envio de e-mail](#29-envio-de-e-mail)
  - [2.10 Colab Secrets usados](#210-colab-secrets-usados)
  - [2.11 Como rodar / testar localmente sem dados reais](#211-como-rodar--testar-localmente-sem-dados-reais)
  - [2.12 Dicionário de métricas](#212-dicionário-de-métricas-regras-de-cálculo-oficiais)
  - [2.13 Report consolidado da Empresa (por n1_vp)](#213-report-consolidado-da-empresa-por-n1_vp)
- [Parte 3 — Versionamento (Git + GitHub)](#parte-3--versionamento-git--github)
  - [3.1 Princípio: nada vai direto para `main`](#31-princípio-nada-vai-direto-para-main)
  - [3.2 Versionando com Claude Code](#32-versionando-com-claude-code)
  - [3.3 Versionando pelo VSCode (recomendado para documentação)](#33-versionando-pelo-vscode-recomendado-para-documentação)
  - [3.4 Convenções de branch e commit](#34-convenções-de-branch-e-commit)
  - [3.5 Checklist antes de abrir um PR](#35-checklist-antes-de-abrir-um-pr)
- [Anexo — Glossário rápido](#anexo--glossário-rápido)

---

## Parte 1 — Visão de Negócio

### 1.1 O que é isto

Um processo automatizado que gera, todo mês, **um relatório de indicadores de RH para cada Vice-Presidência (VP)** — headcount, attrition, horas extras, vagas em aberto, diversidade e remuneração — já comparado com o mês anterior e com o mesmo mês do ano passado, com uma leitura em texto (gerada por IA) explicando o que os números significam.

Cada VP recebe o **seu próprio arquivo**, por e-mail, contendo só os dados da sua área e dos seus liderados diretos.

### 1.2 Problema que resolve

Consolidar indicadores de pessoas por liderança, mês a mês, é um trabalho repetitivo: puxar a base, cruzar com o organograma, calcular variações, montar gráficos, escrever uma leitura executiva e distribuir para quem precisa ver aquilo — tudo de novo a cada ciclo. Além de tomar tempo, esse processo manual tem mais chance de inconsistência (um cálculo feito diferente de um mês para o outro, por exemplo).

A automação resolve isso rodando o mesmo cálculo, da mesma forma, todo mês — e ainda escreve uma primeira leitura dos números, que a VP pode usar como ponto de partida.

### 1.3 Como funciona, em linguagem simples

```
Base de dados (RMO)  ──┐
                        ├─▶  Processamento  ──▶  1 arquivo por VP  ──▶  E-mail para
Lista de quem recebe   ┘     (contas, comparações,                      quem tem
o quê (permissionamento)      leitura por IA)                           permissão
```

1. **Entrada:** a base consolidada de indicadores (`REPORT_MENSAL_CONSOLIDADO_RMO`) e uma lista dizendo qual e-mail pode receber o relatório de qual VP.
2. **Processamento:** os números de cada liderado direto são somados/combinados no nível da VP, comparados com o mês anterior (MoM) e com o mesmo mês do ano passado (YoY), e uma IA escreve uma leitura curta de cada bloco de indicadores.
3. **Saída:** um arquivo HTML interativo por VP — pode ser aberto em qualquer navegador, sem precisar de acesso a nenhum sistema — que é enviado por e-mail só para quem está autorizado a ver aquela VP.

### 1.4 O que cada VP recebe

Um único arquivo, com seis blocos de indicadores:

| Bloco | O que mostra |
|---|---|
| Visão Geral | Headcount ativo, attrition acumulado no ano, horas extras acumuladas, vagas abertas |
|  ↳ sub-página **Vagas** | Vagas fechadas acumuladas no ano (YTD) com comparativo YoY e origem do fechamento (externo, interno, encarreiramento, efetivação); diversidade das vagas concluídas (% de mulheres, étnico minorizado, PCD, 50+ sobre o total); vagas abertas, pendentes de aprovação, suspensas/congeladas e canceladas; SLA médio (dias) do mês com a evolução mês a mês no ano; resultados da pesquisa de gestores (favorabilidades e NPS Gestor) |
| Desligamentos | Volume e tipo de desligamento (voluntário, involuntário, fim de contrato), recortes por perfil |
| Diversidade | Composição do time (gênero, PCD, +50 anos, minorias), tempo médio de casa, modelo de trabalho |
| Horas Extras & Jornada | Horas extras do mês e acumuladas, valor, quantidade de eventos |
| Remuneração | Massa salarial, headcount considerado, indicador de posicionamento salarial (IPS) |
| Vagas & Movimentações | Vagas abertas, concluídas, canceladas, prazo médio (SLA), origem da contratação |

Cada bloco mostra o número atual, a variação para o mês anterior e para o mesmo mês do ano passado, e uma leitura curta escrita pela IA. Dentro do arquivo, a VP também pode **filtrar por liderado direto** — os números e gráficos se recalculam na hora, sem precisar gerar um novo arquivo.

#### Arquivo consolidado da Empresa

Além dos arquivos por VP, o processo gera **um arquivo consolidado da Empresa**: mesma base e mesmos blocos, mas somando todas as VPs (os números batem com a soma dos arquivos por VP) e, no lugar da quebra por liderado direto, trazendo a **quebra por n1_vp** (filtro, gráficos de ranking e tabelas de detalhamento por VP). Como o total já é a Empresa, o consolidado não mostra o comparativo "vs. Empresa" dos cards da Visão Geral (só MoM/YoY).

### 1.5 Quem tem acesso a quê

O acesso é controlado por uma lista simples de "e-mail autorizado × VP" (o permissionamento). Uma pessoa autorizada em mais de uma VP recebe um e-mail separado para cada uma — nunca um arquivo combinado. O consolidado da Empresa é liberado por uma linha especial no mesmo arquivo de permissionamento, com `n1_vp = EMPRESA` (valor configurável em `NOME_EMPRESA_PERMISSAO`). Se uma VP não tiver ninguém cadastrado na lista, o arquivo é gerado normalmente (fica disponível para download manual), mas nenhum e-mail é disparado automaticamente.

### 1.6 Benefícios

- **Padronização:** o mesmo cálculo, com a mesma lógica de negócio, todo mês — elimina divergência entre ciclos.
- **Tempo:** o que levaria horas de montagem manual roda em minutos.
- **Leitura pronta:** a IA já entrega uma primeira interpretação dos números, que a VP pode aproveitar ou ajustar.
- **Rastreabilidade:** o próprio código do processo é versionado no GitHub (ver [Parte 3](#parte-3--versionamento-git--github)) — dá para ver exatamente o que mudou, quando e por quê, em qualquer ponto do tempo.
- **Granularidade sob controle da própria VP:** o filtro por liderado dentro do arquivo evita ter que gerar uma versão diferente para cada recorte.

### 1.7 Cuidados e limites

- O conteúdo trata de **dados de pessoas** (desligamentos, remuneração, diversidade) — o acesso é sempre restrito por permissionamento, e o e-mail só é disparado quando isso é ligado deliberadamente (ver `ENVIAR_EMAILS` na Parte 2).
- A leitura em texto é gerada por IA a partir dos números do próprio relatório — é um apoio à interpretação, não substitui o julgamento de quem lê o relatório.
- Qualquer mudança no código do processo (inclusive nesta documentação) passa por **revisão humana antes de valer** — ver [Parte 3](#parte-3--versionamento-git--github). Nada é publicado no repositório "oficial" sem alguém aprovar antes.

---

## Parte 2 — Visão Técnica

### 2.1 Arquitetura geral

```
┌─────────────────────────────┐      ┌──────────────────────────────┐      ┌───────────────────────┐
│  Google Drive (compartilhado)│◀────▶│  Google Colab                 │      │  GitHub                │
│  pasta "Automacao_RMO"       │      │  Gerador_Report_RMO_VP.ipynb  │      │  leobruzzi/Automacao_RMO│
│  = raiz do repositório git   │      │  (execução, 1 célula única)   │      │  (branch main protegida │
└─────────────────────────────┘      └──────────────────────────────┘      │   na prática, por processo)│
                                                       ▲                    └───────────────────────┘
                                                       │ branch + commit + PR
                                                  Claude Code
```

- O **Google Drive compartilhado** guarda os arquivos de trabalho (notebook, template HTML) e é, ao mesmo tempo, a pasta local do repositório git — não existe uma cópia separada "só de código".
- O **Colab** é o ambiente de execução: monta o Drive, processa os dados, gera os HTMLs e dispara e-mail. Ele não versiona a si mesmo em git.
- O versionamento (branch, commit, Pull Request) é feito via **Claude Code** (ver Parte 3), não pelo próprio notebook.
- O **GitHub** guarda o histórico oficial. Nada chega a `main` sem passar por um Pull Request revisado manualmente (ver Parte 3).

### 2.2 Por que uma célula única

O notebook foi consolidado em **uma única célula de código** (mais duas células de markdown: introdução e esta documentação de apoio). O motivo: com muitas células pequenas, a manutenção fica difícil de acompanhar (é fácil perder a ordem de execução, esquecer de rodar uma célula, etc.). Com tudo em uma célula, existe uma ordem de execução única e óbvia, e um índice comentado no topo (`[1]` a `[11]`) permite navegar por `Ctrl+F` sem depender da divisão em células.

### 2.3 Mapa das 11 seções do código

| # | Seção | O que faz |
|---|---|---|
| 1 | Template HTML | Grava `template_report_vp.html` em disco a partir de uma string Python (`TEMPLATE_HTML`), já com a identidade visual TOTVS (ver nota abaixo) |
| 2 | Imports + configurações | Bibliotecas, secrets de e-mail e IA, flags globais (`ENVIAR_EMAILS`, `GERAR_INSIGHTS_IA`, `TOP_N_LIDERADOS`) |
| 3 | `SECTIONS_CONFIG` | Mapeia cada seção do report (overview, desligamentos, diversidade, horas_extras, remuneracao, vagas) para as colunas da base e a estratégia de cálculo de cada KPI |
| 4 | Carregamento dos dados | Upload interativo (`.csv`/`.xlsx`) da base e do permissionamento; cai para dados simulados se o upload for cancelado |
| 5 | Agregação | `calcular_kpi`, `calcular_variacao` — funções puras que agregam do nível "liderado direto" para o nível "VP" e calculam MoM/YoY |
| 6 | IA | `gerar_insights_secao` — monta um resumo textual dos números da seção e pede à IA até 3 bullets de leitura executiva |
| 7 | Montagem por VP | `construir_reports_por_vp` — percorre as VPs da base e monta o dicionário final de cada uma, já no formato esperado pelo template |
| 8 | Injeção no template | Substitui o bloco `@@REPORT_DATA_START@@ ... @@REPORT_DATA_END@@` do HTML pelo JSON do report daquela VP |
| 9 | E-mail | `enviar_email_com_anexo` — envia o HTML como anexo via SMTP do Gmail |
| 10 | `main()` | Orquestra tudo: carrega dados → monta reports → gera 1 HTML por VP → envia e-mail para quem está autorizado |
| 11 | Download | Compacta todos os HTMLs gerados em `resultados_RMO_VP.zip` e dispara o download |

**Identidade visual (dentro da seção `[1]`):** as cores do `TEMPLATE_HTML` (variáveis CSS em `:root`) e a paleta de gráficos (`PALETTE`, no JavaScript) seguem a marca TOTVS — fundo em tons de Azul Escuro (`#002233`), Azul (`#00DBFF`) e Roxo (`#A44DFF`) como cores estruturais, com Rosa/Verde/Laranja/Limão como destaques pontuais em gráficos e badges. A tipografia é Verdana. O logo oficial (`assets/totvs/logo-versao-cromatica-azul.png`) vai embutido em base64 na constante `TOTVS_LOGO_AZUL_B64`, para que o HTML final continue autocontido como anexo de e-mail. Qualquer ajuste de cor deve partir da paleta oficial em `assets/totvs/` — nunca inventar tons novos sem derivá-los dela.

### 2.4 Fonte e formato dos dados

Duas entradas, ambas via upload interativo (`files.upload()` do Colab; se cancelado, usa dados simulados para teste):

1. **Base de indicadores** — export de `REPORT_MENSAL_CONSOLIDADO_RMO`, em `.csv` ou `.xlsx`, uma linha por `(periodo, nome_vice_presidente, nome_liderado_direto)`, com as colunas de indicadores (prefixos `desl_`, `he_`, `div_`, `remun_`, `vg_`).
2. **Permissionamento** — `email × n1_vp`, define quem recebe o report de qual VP.

### 2.5 Pipeline de agregação (liderado → VP)

A base vem no nível "liderado direto". `calcular_kpi()` combina isso para o nível "VP" usando uma das seis estratégias abaixo (definidas por KPI em `SECTIONS_CONFIG`):

| Estratégia | Cálculo | Quando usar |
|---|---|---|
| `sum` | soma da coluna entre os liderados | contagens, valores absolutos (ex.: headcount, horas extras) |
| `ratio` | soma(numerador) / soma(denominador) × 100 | percentuais calculados a partir de dois totais |
| `vp_any` | valor já pré-calculado a nível de VP (repetido em toda linha) | métricas que já vêm prontas do SQL de origem |
| `vp_any_perc` | igual a `vp_any`, mas × 100 (campo vem como fração 0–1) | percentuais pré-calculados |
| `mean` | média simples entre os liderados | indicadores onde não faz sentido ponderar |
| `wavg` | média ponderada por outra coluna (peso) | ex.: IPS médio ponderado por headcount |
| `vp_pesquisa` | resultado de pesquisa já pronto por VP (fração 0–1 vira %); a Empresa é a média das VPs ponderada pelo nº de respondentes | pesquisa de gestores (sub-página Vagas); VP sem respondentes mostra "-" |

`calcular_variacao()` usa isso para MoM (`var_tipo='perc'`: variação relativa) e YoY, e decide se um aumento é "ruim" (`is_bad=True`, badge vermelho) ou neutro/bom, conforme a decisão de negócio registrada nos comentários de `SECTIONS_CONFIG`.

### 2.6 Seções do report e MoM/YoY

`SECTION_TITLES` define as seis seções do report e seus títulos amigáveis:

```python
SECTION_TITLES = {
    'overview':       'Visão Geral',
    'desligamentos':  'Desligamentos',
    'diversidade':    'Diversidade',
    'horas_extras':   'Horas Extras & Jornada',
    'remuneracao':    'Remuneração',
    'vagas':          'Vagas & Movimentações',
}
```

Cada seção pode ter `kpis` (indicadores com badge de variação), `trend` (série histórica dos últimos 4 meses), `ranking` (Top N liderados, controlado por `TOP_N_LIDERADOS`), `bars` (barras fixas) e `tabela` (quebra por liderado, sempre com todos, sem limite de Top N).

**Vagas acumuladas (YTD):** a base de vagas é mensal. `adicionar_colunas_ytd_vagas()` deriva colunas `vg_ytd_*` (acumulado do ano por liderado) e, por serem colunas comuns, o YoY compara o YTD atual com o YTD do mesmo mês do ano anterior — exige que a base tenha as linhas do ano anterior (sem elas o card mostra "sem base"). "Vagas Fechadas" = **total de vagas concluídas, de todos os tipos** (`vg_vagas_concluidas_total`), decomposto em externo, interno, encarreiramento e efetivação. Limitação: liderados que não existem mais no mês de referência não entram no YTD da VP (~1% das vagas concluídas na base de Set/26).

### 2.7 Filtro de liderados no HTML (client-side)

Cada seção exporta, além do valor agregado da VP, os dados **crus por liderado** (`raw_liderados`) e a estratégia usada para recombiná-los (`kpi_meta`/`bars_meta`/`ips_meta`). Isso permite que o JavaScript do próprio arquivo HTML recalcule KPIs, variações, gráficos e distribuição de IPS **exatamente como o notebook calcularia**, quando alguém desmarca liderados no filtro — sem precisar gerar um novo arquivo para cada recorte. Só estratégias `vp_any`/`vp_any_perc` (pré-calculadas a nível de VP no SQL de origem) não são decomponíveis por liderado, e por isso ficam marcadas como `'fixed'` — mostram sempre o total da VP, mesmo com o filtro aplicado.

### 2.8 Insights com IA

`gerar_insights_secao()` monta um resumo textual dos números de cada seção (KPIs + variações + tabela por liderado) e pede a um modelo de IA, via um cliente compatível com a API da OpenAI, até 3 bullets de leitura executiva — sem inventar dados, baseado só no que foi fornecido no prompt. Controlado por `GERAR_INSIGHTS_IA` (`True`/`False`) — pode ser desligado para testar rápido sem gastar chamadas de API.

### 2.9 Envio de e-mail

`enviar_email_com_anexo()` usa SMTP do Gmail (`smtp.gmail.com:587`, com STARTTLS) para enviar o HTML da VP como anexo — o conteúdo não vai inline no corpo do e-mail porque depende de JavaScript/CDN para renderizar os gráficos. Controlado por `ENVIAR_EMAILS` (`True`/`False`) — com `False`, os arquivos são gerados normalmente, mas nenhum e-mail sai.

### 2.10 Colab Secrets usados

Todas as credenciais vêm de [Colab Secrets](https://colab.research.google.com/notebooks/snippets/data_scraping.ipynb) (ícone de chave 🔑 na barra lateral) — nunca em texto puro no notebook:

| Secret | Uso |
|---|---|
| `EMAIL_LEO` | Remetente do e-mail |
| `SENHA_APLICATIVO_GMAIL` | Senha de app do Gmail, para autenticar no SMTP |
| `API_BASE_URL_DTA` / `API_KEY_DTA` | Endpoint e chave do cliente de IA (`client_ia`) |

Cada secret precisa ter o toggle **"Notebook access"** ligado especificamente para este notebook — é comum esse pedido de permissão aparecer na primeira vez que um secret novo é lido.

### 2.11 Como rodar / testar localmente sem dados reais

Ao rodar a célula, se você **cancelar** os dois uploads (base de indicadores e permissionamento), o notebook usa dados simulados (`_simular_dados_flat()`, 13 meses de histórico, 2 VPs fictícias) — útil para testar mudanças de código sem precisar de um export real. Para testar sem gastar chamadas de IA, defina `GERAR_INSIGHTS_IA = False` antes de rodar.

### 2.12 Dicionário de métricas (regras de cálculo oficiais)

A descrição completa de cada coluna da base (origem, filtros, memória de cálculo) está em [`docs/COLUNAS_REPORT_MENSAL_CONSOLIDADO_RMO.md`](docs/COLUNAS_REPORT_MENSAL_CONSOLIDADO_RMO.md) — é a referência para qualquer ajuste de fórmula. Regras adotadas no report, e por quê:

| Métrica | Fórmula no report | Observação |
|---|---|---|
| **Mês de referência** | Último mês com RH preenchido (`desl_hc_ativos` não nulo) | O consolidado traz o mês corrente só com vagas abertas, com RH vazio; esses períodos são ignorados (`filtrar_periodos_com_rh`) |
| **Attrition mensal** | `desl_hc_demitidos` ÷ `desl_hc_ativos_mes_anterior` | Mesma fórmula em todas as telas (sub-abas e seção Desligamentos). `desl_hc_demitidos` inclui todos os tipos (voluntário, involuntário e término de contrato) |
| **Attrition YTD** (geral, voluntário, involuntário, PCD) | Valor pronto por VP (`desl_attrition_*_acumulado_vp`); Empresa recalculada: `Σ desligados do ano ÷ (Σ ativos mensais ÷ nº de meses)` | Colunas `*_vp` não somam entre VPs |
| **Retenção mensal** (L Superior e Destaques) | `1 − desligados do mês ÷ ativos do mês anterior` | Decomponível por liderado/VP |
| **Retenção YTD** (L Superior Geral, ILP Destaques) | VP: valor pronto (`*_acumulado_vp`); Empresa: `1 − Σ desligados do ano ÷ (Σ ativos mensais ÷ nº de meses)` | |
| **Retenção L Superior Analista III+** | "Nova fórmula" (ano corrido, ativos médios, **só folha, sem Metas de Gente**): VP usa `desl_retencao_l_superior_analista3_acima_novaformula_vp`; Empresa: `1 − Σ desligados acum. ÷ (Σ ativos acum. ÷ mês do período)` | Substitui a antiga "Meta por semestre". Para a Empresa são necessárias duas colunas acumuladas da folha (constantes `COL_LSUP_A3_ATIVOS_ANO` e `COL_LSUP_A3_DESLIG_ANO`), ainda não expostas na view `INDICAD_DESLIG_N1`; sem elas o card da Empresa mostra "-" |
| **Representatividade (mulheres, minorias, PCD, 50+, aprendizes)** | `div_*` ÷ `desl_hc_ativos` | Atenção: `div_pcd` conta ativos **e afastados**, enquanto o denominador conta só ativos — a taxa de PCD pode ficar levemente acima do real (mantido por decisão; ver o schema) |
| **% de pessoas com HE** | `he_qtd_colaboradores_com_he` ÷ `he_qtd_totvers` | `he_qtd_totvers` = ativos que batem ponto; vazio antes de 2025-01 |
| **Vagas Fechadas (YTD)** | `vg_vagas_concluidas_total` acumulado do ano, decomposto por tipo | Total = externo + interno + encarreiramento + efetivação |
| **Diversidade nas vagas** (% mulheres, étnico minorizado, PCD, 50+) | marcador (YTD) ÷ **vagas externas concluídas** (`vg_ytd_vagas_concl_rec_ext`) | Os marcadores da view são só de vagas externas; o denominador nunca é o total de concluídas |
| **% Canceladas** | `vg_ytd_vagas_canceladas` ÷ (`vg_ytd_vagas_concluidas_total` + `vg_ytd_vagas_canceladas`), acumulado do ano | As canceladas compõem o denominador (vagas encerradas = concluídas de todos os tipos + canceladas) |
| **Vagas dentro do SLA** | `vg_qtd_posicoes_sla_ok` (mês) | |
| **SLA médio (dias)** | **Média simples** dos SLAs dos liderados que têm vaga concluída interna/externa (sem ponderar por nº de vagas) | `vg_sla_medio` já é a média das vagas internas+externas do liderado; liderado sem SLA fica de fora (nunca conta como 0). Na Empresa é a média simples de todos os liderados com SLA |

### 2.13 Report consolidado da Empresa (por n1_vp)

Seção `[7b]` do código. Reaproveita todo o pipeline dos reports por VP, trocando só a dimensão de quebra: `agregar_df_por_vp()` colapsa a base de `(periodo × VP × liderado)` para `(periodo × VP)` e coloca o próprio VP em `nome_liderado_direto` — assim cards, gráficos, tabela, filtro e IA passam a operar "por VP" sem código novo. `construir_report_empresa()` monta o report e `main()` grava `RMO_Report_EMPRESA_consolidado.html` (desligável com `GERAR_REPORT_EMPRESA = False`).

Regras de agregação das colunas, por tipo:

| Tipo de coluna | Tratamento no consolidado |
|---|---|
| Contagens, valores e acumulados (`desl_*`, `he_*`, `div_*`, `remun_massa`, `vg_*`, `exc_*`) | Soma entre os liderados do VP (e, nos cards, entre os VPs) |
| Médias (IPS médio geral/feminino/masculino, SLA médio) | Reponderadas pelo peso original (`remun_headcount_ips*`, vagas concluídas) |
| `*_vp` e `pesq_*` (já calculadas por VP no SQL) | Mantém o valor do próprio VP em cada linha; pesquisa da Empresa = média dos VPs ponderada pelos respondentes (`vp_pesquisa`) |
| Attrition acumulado (geral, voluntário, involuntário, PCD), Retenção L Superior Geral e Retenção ILP Destaques | **Recalculadas da base bruta** (não somáveis): `Σ desligados do ano ÷ (Σ ativos mensais ÷ nº de meses)`, calculada por VP e somada, com a mesma fórmula do SQL (`_colunas_ytd_vp_para_empresa`). Retenção = 1 − taxa. Por serem razões de somas, também respondem ao filtro de VPs |
| Tempo médio de empresa | Média dos VPs ponderada pelo headcount ativo |
| Retenção L Superior Analista III+ (folha) | Recalculada a partir dos dois acumulados do ano da folha (ver 2.12); sem essas colunas na base, mostra "-" |
| SLA médio | Média simples de todos os liderados com SLA (não ponderada) |
| Razões/variações por liderado (`*_mom_*`, `*_yoy_*`, `desl_attrition_*`, `desl_retencao_*`) | Descartadas (o pipeline recalcula MoM/YoY a partir dos valores) |

Ranking ("Top N") dos gráficos usa `TOP_N_VPS` (padrão = `TOP_N_LIDERADOS`). Os rótulos "liderado direto" do template viram "VP (n1_vp)" na injeção (`ROTULOS_EMPRESA`) quando o report tem `modo = 'empresa'`.

---

## Parte 3 — Versionamento (Git + GitHub)

### 3.1 Princípio: nada vai direto para `main`

O processo de versionamento deste projeto — seja via Claude Code, seja por qualquer outra ferramenta (VSCode incluído) — segue uma regra única: **nenhuma mudança é commitada diretamente na branch `main`.** Toda mudança nasce numa branch nova, é enviada ao GitHub e vira um **Pull Request (PR)**, que precisa ser revisado e aprovado manualmente antes de ser mesclado. Isso vale tanto para o código do notebook quanto para esta própria documentação.

### 3.2 Versionando com Claude Code

Este é o caminho padrão hoje: peça a mudança (no código do notebook, nesta documentação, etc.) numa sessão do Claude Code apontada para este repositório. A própria sessão cria a branch, comita e dá push, e abre o Pull Request — você só precisa revisar e aprovar/mesclar no GitHub.

O notebook **não** versiona mais a si mesmo (a antiga seção `[12]`, que fazia `git init`/commit/push/PR a partir da própria execução no Colab, foi removida — essa automação ficava duplicada com o que o Claude Code já faz). Rodar a célula gera os reports e (opcionalmente) envia os e-mails, mas não mexe em git.

### 3.3 Versionando pelo VSCode (recomendado para documentação)

Editar `.md` no Colab é incômodo (sem preview lado a lado, sem autocomplete de Markdown). Como a pasta do repositório é a própria pasta do Google Drive compartilhado, dá para trabalhar nela com o VSCode local, desde que o Drive esteja acessível como uma pasta comum do computador.

**Passo 0 — pré-requisitos (uma vez só):**

1. Instale o **[Google Drive para Desktop](https://www.google.com/drive/download/)** e faça login com a conta que tem acesso ao Drive compartilhado "People Analytics". Isso faz o Shared Drive aparecer como uma pasta normal no seu computador (no Windows, geralmente uma letra de unidade, algo como `G:\Drives compartilhados\People Analytics\...`; no macOS, em `/Volumes/GoogleDrive/...` ou similar, dependendo da versão do app).
2. Instale o **[Git](https://git-scm.com/downloads)** no computador, se ainda não tiver.
3. Instale o **[VSCode](https://code.visualstudio.com/)** e, de preferência, a extensão **GitHub Pull Requests and Issues** (facilita abrir/revisar PRs sem sair do editor).

**Passo 1 — abrir o repositório no VSCode:**

1. Abra o VSCode → `File > Open Folder...`
2. Navegue até a pasta do repositório dentro do Drive montado: `.../People Analytics/Colab/Automações/Automacao_RMO`
3. Se essa pasta ainda não for um repositório git local, rode `git clone https://github.com/leobruzzi/Automacao_RMO.git` nela (ou `git init` + `git remote add origin ...`, se preferir aproveitar os arquivos já existentes no Drive). Uma vez configurada, o VSCode reconhece automaticamente — você verá o ícone de "Source Control" (branch) na barra lateral esquerda com o status do repositório.

**Passo 2 — sincronizar antes de começar:**

Abra o terminal integrado do VSCode (`` Ctrl+` `` ou `Terminal > New Terminal`) e rode:

```bash
git checkout main
git pull origin main
```

Isso garante que você está partindo da versão mais recente — evita conflitos desnecessários depois.

**Passo 3 — criar uma branch nova:**

```bash
git checkout -b docs/atualiza-documentacao-rmo
```

(troque o nome pela mudança que você está fazendo — ver convenções na seção 3.4)

**Passo 4 — editar:**

Edite o(s) arquivo(s) `.md` normalmente no VSCode. Para pré-visualizar o Markdown renderizado, abra o arquivo e use `Ctrl+Shift+V` (ou clique no ícone de preview no canto superior direito do editor).

**Passo 5 — revisar e commitar:**

1. Clique no ícone de "Source Control" na barra lateral — ele lista os arquivos alterados.
2. Clique em cada arquivo para ver o diff (o que mudou, linha a linha) antes de commitar.
3. Escreva uma mensagem de commit clara (ver 3.4) e confirme (o botão de check ✓, ou `Ctrl+Enter`).

Ou, pelo terminal:

```bash
git add DOCUMENTACAO.md
git commit -m "docs: atualiza documentação do RMO com a seção X"
```

**Passo 6 — enviar a branch para o GitHub:**

```bash
git push origin docs/atualiza-documentacao-rmo
```

Na primeira vez que você faz push de uma branch nova, o VSCode (ou o terminal) pode te dar um comando exato com `--set-upstream` — pode copiar e colar direto.

**Passo 7 — abrir o Pull Request:**

- **Pelo navegador:** o GitHub costuma mostrar um link "Compare & pull request" assim que você acessa o repositório logo após o push. Clique nele, revise o título/descrição e confirme.
- **Pelo VSCode:** com a extensão "GitHub Pull Requests and Issues" instalada, um ícone de PR aparece na barra lateral — permite criar o PR sem sair do editor.

**Passo 8 — aprovar e mesclar:**

Revise o diff do PR no GitHub (mesmo que você mesmo tenha escrito — é a etapa de revisão) e clique em **Merge pull request**. Só nesse momento a mudança entra de fato em `main`.

**Passo 9 — limpar (opcional):**

```bash
git checkout main
git pull origin main
git branch -d docs/atualiza-documentacao-rmo
```

### 3.4 Convenções de branch e commit

| Tipo de mudança | Prefixo de branch | Exemplo |
|---|---|---|
| Documentação | `docs/` | `docs/atualiza-documentacao-rmo` |
| Correção de bug | `fix/` | `fix/corrige-calculo-attrition` |
| Nova funcionalidade | `feature/` | `feature/adiciona-secao-clima` |
| Ajuste de automação/git | `chore/` | `chore/ajusta-fluxo-de-pr` |

Mensagens de commit: comece com o tipo (`docs:`, `fix:`, `feat:`, `chore:`), no imperativo, curto — o "porquê", se precisar, vai na descrição do PR, não no título do commit.

### 3.5 Checklist antes de abrir um PR

- [ ] Revisei o diff completo (nenhuma mudança não intencional)
- [ ] Nenhuma credencial, token ou dado sensível de pessoa entrou no arquivo
- [ ] O Markdown renderiza corretamente no preview (`Ctrl+Shift+V`)
- [ ] A branch está atualizada com `main` (sem conflitos)
- [ ] Título e descrição do PR explicam o que mudou e por quê

---

## Anexo — Glossário rápido

| Termo | Explicação simples |
|---|---|
| **Repositório (repo)** | A "pasta" onde o histórico completo do projeto vive, com todas as versões salvas |
| **Branch** | Uma linha paralela de trabalho — permite mudar algo sem afetar a versão principal (`main`) até estar pronto |
| **Commit** | Um "salvamento" com descrição — registra exatamente o que mudou naquele momento |
| **Push** | Enviar os commits da sua cópia local para o GitHub |
| **Pull / Fetch** | Trazer para a sua cópia local o que já está no GitHub |
| **Pull Request (PR)** | Um pedido formal de "mesclar minha branch em `main`" — abre espaço para revisão antes de valer |
| **Merge** | A ação de efetivamente juntar uma branch em outra (geralmente feita ao aprovar um PR) |
| **Main** | A branch principal — a versão "oficial" do projeto |
