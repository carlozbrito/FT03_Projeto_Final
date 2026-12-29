# Final Project — Data Pipeline com Arquitetura Medallion

Pipeline de dados ponta a ponta no Databricks que extrai dados de APIs públicas (BACEN, IBGE, WeatherAPI), aterrissa o JSON bruto em um Unity Catalog Volume e o processa pelas camadas **Bronze → Silver → Gold** até tabelas de negócio prontas para análise.

**Autor:** carlos.brito@compasso.com.br

## Arquitetura

Tudo vive no catálogo `ft03`:

| Camada | Schema | Descrição |
| --- | --- | --- |
| Pouso (landing) | Volume `ft03.prj_final.prj_final_volume` | JSONs brutos das extrações |
| Bronze | `ft03.camada_bronze` | Carga raw dos JSONs como Delta, com `ingestion_timestamp` e `source_file` |
| Silver | `ft03.camada_silver` | Dados limpos, tipados e com colunas padronizadas |
| Gold | `ft03.camada_gold` | Agregados de negócio prontos para consumo |

## Notebooks (ordem de execução)

1. **Config_Ambiente** — cria a infraestrutura: catálogo `ft03`, volume `prj_final_volume` e schemas `camada_bronze`, `camada_silver`, `camada_gold` (inclui células comentadas de drop, para teardown).
2. **Extrações_Pouso** — extrai os dados das APIs e salva o JSON bruto no volume:
   * **BACEN PTAX** (cotação do dólar, Olinda) → `ptax_dolar/ptax_dolar_YYYY-MM.json`
   * **BACEN PIX por município** (OData, base 2026) → `bacen_pix/pix_YYYY-MM-DD.json`
   * **IBGE média de moradores em domicílios** (agregado 579, variável 246) → `ibge_residencias/ibge_YYYY-MM-DD.json`
   * **WeatherAPI** (current.json para as 27 capitais; API key no secret scope `final_project`, chave `api_k`) → `clima/capitais_YYYY-MM-DD.json`
   * Também cria `df_estados` (27 UFs: codigo_ibge, estado, sigla, capital, regiao) a partir de CSV embutido e grava `ft03.camada_bronze.estadosuf_raw`.
3. **Camada_Bronze** — lê cada JSON do volume com `inferSchema` + `multiLine`, adiciona `ingestion_timestamp` e `source_file`, e grava em modo append nas tabelas `ft03.camada_bronze.pix_raw`, `ibge_raw` e `clima_raw`.
4. **Camada_Silver** — limpeza e padronização:
   * Função `padronizar_colunas()`: remove acentos, separa CamelCase, converte para snake_case.
   * **pix_silver**: explode do array `value`, casts conforme schema explícito, chave `id_ano_mes_municipio`, e upsert (MERGE) deduplicado por chave primária.
   * **ibge_silver**: explode de `resultados` → `series`, achatamento ano → valor, upsert incremental.
   * **clima_silver**: achata o struct `current` com schema explícito, mapeia capital → `codigo_ibge` da UF, grava com overwrite (última coleta).
   * **estadouf_silver**: seleção direta das colunas da dimensão de estados.
5. **Camada_Gold** — tabelas de negócio a partir da Silver:
   * **tb_pix_pf**: agregados PIX de pessoas físicas por `ano_mes`/estado/região, incluindo valor e quantidade de transações e pessoas pagadoras/recebedoras, e métricas por residência (usando a média de moradores do IBGE).
   * **tb_pix_pj**: mesmas agregações para pessoas jurídicas (empresas pagadoras/recebedoras).
   * **tb_media_moradores_residencias**: dimensão distinta de média de moradores por localidade (IBGE).
   * **tb_clima_capitais**: leitura de clima por capital (`codigo_ibge`, `capital_consultada`, `temp_c`, `feelslike_c`).
   * Células de **versionamento** com `DESCRIBE HISTORY` para auditar as versões das tabelas Delta.

## Fontes de dados

| Fonte | API | Conteúdo |
| --- | --- | --- |
| BACEN | Olinda PTAX | Cotação do dólar (PTAX) |
| BACEN | Olinda Pix_DadosAbertos | Transações PIX por município (PF/PJ) |
| IBGE | API v3 agregados (579/246) | Média de moradores em domicílios por UF |
| WeatherAPI | current.json | Clima atual das 27 capitais |

## Como executar

1. Rodar **Config_Ambiente** (uma vez, para criar catálogo/schemas/volume).
2. Rodar **Extrações_Pouso** para extrair e aterrissar os JSONs do dia no volume.
3. Rodar **Camada_Bronze** para carregar os JSONs do volume para as tabelas bronze.
4. Rodar **Camada_Silver** para limpar, tipar e padronizar os dados.
5. Rodar **Camada_Gold** para materializar as tabelas de negócio (Delta, com histórico de versões).

> A API key do WeatherAPI é lida do secret scope `final_project` (chave `api_k`) — não fica em texto claro no código.
