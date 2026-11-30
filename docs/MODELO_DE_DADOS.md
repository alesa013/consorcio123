# Modelo de dados: 123 Consórcio

Este documento descreve como os dados são guardados e circulam no sistema. Vale para a versão v1.0 (contrato v3.3). Todos os dados são fictícios.

## 1. Visão geral

- **Banco:** SQLite, num único arquivo (`consorcio.db`) na pasta do projeto. O arquivo é criado na primeira execução e **não vai para o GitHub**.
- **Quem cuida dele:** só o `banco.py`. As páginas e as regras de negócio nunca escrevem SQL; chamam as funções do `banco.py`.
- **Tabelas:** 4 (`usuarios`, `perfis`, `consorcios` e `recomendacoes`).
- **Chaves estrangeiras:** ficam ligadas (`PRAGMA foreign_keys = ON`, a cada conexão). O banco recusa apagar algo de que outra tabela depende.

## 2. Diagrama

```mermaid
erDiagram
    usuarios ||--o{ perfis : "avalia"
    perfis ||--o{ recomendacoes : "gera"
    consorcios ||--o{ recomendacoes : "e recomendado em"

    usuarios {
        INTEGER id PK
        TEXT email UK
        TEXT nome
        TEXT criado_em
    }
    perfis {
        INTEGER id PK
        INTEGER usuario_id FK
        TEXT criado_em
        REAL renda
        TEXT vinculo
        INTEGER tempo_vinculo
        REAL dividas_mensais
        INTEGER restricao
        REAL entrada
        TEXT objetivo
        REAL credito
        INTEGER prazo
        TEXT status
        REAL probabilidade
        TEXT origem
        TEXT motivo
    }
    consorcios {
        INTEGER id PK
        TEXT categoria
        REAL credito
        INTEGER prazo
        REAL parcela
        TEXT nome
    }
    recomendacoes {
        INTEGER id PK
        INTEGER perfil_id FK
        INTEGER consorcio_id FK
        REAL score
        TEXT justificativa
        TEXT criado_em
    }
```

Em palavras: um **usuário** tem vários **perfis** (cada avaliação gera um perfil novo); cada **perfil** aprovado gera várias **recomendações**; cada **recomendação** aponta para um **consórcio** do catálogo.

## 3. Tabelas

### 3.1 `usuarios`

| Coluna | Tipo | Regra | Conteúdo |
| --- | --- | --- | --- |
| `id` | INTEGER | chave primária, automática | identificador do usuário |
| `email` | TEXT | obrigatório, **único** | e-mail vindo do login Microsoft |
| `nome` | TEXT | | nome vindo do login |
| `criado_em` | TEXT | | data e hora de criação, como texto (ex.: `2026-11-19T21:30:00`) |

Se o e-mail já existe, a função `upsert_usuario` só atualiza o nome e devolve o mesmo `id`.

### 3.2 `perfis`

Guarda o perfil informado **junto com a decisão** tomada naquele momento.

| Coluna | Tipo | Conteúdo |
| --- | --- | --- |
| `id` | INTEGER | chave primária, automática |
| `usuario_id` | INTEGER | **chave estrangeira** para `usuarios.id` (obrigatória) |
| `criado_em` | TEXT | data e hora da avaliação |
| `renda` | REAL | renda líquida mensal, em R$ |
| `vinculo` | TEXT | CLT, Servidor público, Autônomo/MEI, Empresário ou Aposentado/Pensionista |
| `tempo_vinculo` | INTEGER | meses no vínculo atual |
| `dividas_mensais` | REAL | parcelas já existentes, em R$ por mês |
| `restricao` | INTEGER | **1** se há restrição no nome, **0** se não |
| `entrada` | REAL | valor disponível para entrada ou lance, em R$ |
| `objetivo` | TEXT | `Imóvel`, `Veículo` ou `Serviço` |
| `credito` | REAL | crédito desejado, em R$ |
| `prazo` | INTEGER | meses: 36, 60, 80, 120 ou 180 |
| `status` | TEXT | `Aprovado` ou `Recusado` |
| `probabilidade` | REAL | chance de aprovação, de 0 a 1 |
| `origem` | TEXT | `Política` (com acento) ou `Modelo` |
| `motivo` | TEXT | frase curta explicando a decisão |

**Observações**
- O SQLite não tem verdadeiro/falso: a restrição é guardada como 1 ou 0. A função `ultimo_perfil` devolve de novo `True`/`False`.
- Os **fatores individuais** (até 3 textos) **não são guardados**: a página Resultado os recalcula a partir do perfil.
- Os indicadores (parcela estimada, comprometimento etc.) também **não são guardados**: são calculados quando preciso.
- Cada avaliação cria **uma linha nova**. A tela usa o perfil mais recente (`ultimo_perfil`), mas o histórico fica no banco e conta no Acompanhamento.

### 3.3 `consorcios`

O catálogo de produtos fictícios.

| Coluna | Tipo | Conteúdo |
| --- | --- | --- |
| `id` | INTEGER | chave primária |
| `categoria` | TEXT | igual a um dos objetivos (Imóvel, Veículo ou Serviço) |
| `credito` | REAL | valor do crédito, em R$ |
| `prazo` | INTEGER | meses (36, 60, 80, 120 ou 180) |
| `parcela` | REAL | `credito × (1 + TAXA_ADMIN) ÷ prazo`, com 2 casas |
| `nome` | TEXT | nome do consórcio |

- Na primeira execução, a tabela é carregada do arquivo `consorcios.csv` (colunas na ordem `id,categoria,credito,prazo,parcela,nome`).
- Depois disso, o catálogo é editado pelas funções `criar_consorcio`, `editar_consorcio` e `excluir_consorcio`. A **parcela é sempre calculada pelo `banco.py`** (`TAXA_ADMIN` = 0,15, fictícia).
- Comportamento conhecido: se todos os consórcios forem apagados, o `iniciar_banco()` recarrega o CSV na próxima abertura.

### 3.4 `recomendacoes`

Quais consórcios foram indicados a cada perfil aprovado.

| Coluna | Tipo | Conteúdo |
| --- | --- | --- |
| `id` | INTEGER | chave primária, automática |
| `perfil_id` | INTEGER | **chave estrangeira** para `perfis.id` (obrigatória) |
| `consorcio_id` | INTEGER | **chave estrangeira** para `consorcios.id` (obrigatória) |
| `score` | REAL | nota de aderência, de 0 a 100 |
| `justificativa` | TEXT | texto explicando a recomendação |
| `criado_em` | TEXT | data e hora da gravação |

A função `salvar_recomendacoes` **troca** o ranking anterior do perfil pelo novo, então chamá-la duas vezes não duplica nada.

## 4. Funções que acessam o banco

| Função | O que faz |
| --- | --- |
| `iniciar_banco()` | cria as tabelas; se estiverem vazias, carrega o catálogo (CSV) e 4 perfis de demonstração |
| `upsert_usuario(email, nome)` | cria ou atualiza o usuário; devolve o `id` |
| `salvar_perfil(usuario_id, perfil, decisao)` | grava o perfil com a decisão; devolve o `id` |
| `ultimo_perfil(usuario_id)` | devolve o perfil mais recente (dicionário) ou `None` |
| `listar_consorcios()` | devolve o catálogo (tabela do pandas) |
| `salvar_recomendacoes(perfil_id, df)` | grava o ranking do perfil, sem duplicar |
| `excluir_dados_usuario(usuario_id)` | apaga recomendações, perfis e usuário, **tudo ou nada** |
| `resumo_dashboard()` | totais para a página Acompanhamento, sem dados individuais |
| `criar_consorcio(dados)` | adiciona um consórcio; a parcela é calculada na função |
| `editar_consorcio(id, dados)` | atualiza um consórcio e recalcula a parcela |
| `excluir_consorcio(id)` | apaga o consórcio e as recomendações que apontam para ele |

Todas abrem e fecham a própria conexão. A função interna `_conexao()` salva (`commit`) se deu certo, desfaz (`rollback`) se deu erro e sempre fecha.

## 5. Regras de integridade

- **Ordem de exclusão:** recomendações, depois perfis, depois usuário. Para um consórcio: recomendações, depois o consórcio. Cada exclusão acontece numa **única transação** (tudo ou nada).
- **Valores fixos:** `objetivo` e `categoria` aceitam só `Imóvel`, `Veículo` e `Serviço`; `origem` é exatamente `Política` ou `Modelo`.
- **Segurança dos comandos:** os valores entram no SQL sempre por parâmetros (`?`), nunca colados no texto do comando.
- **Validação antes de gravar:** o perfil passa por `validar_perfil` (limites de renda, crédito, entrada etc.) e o consórcio por `_validar_consorcio`. **Erro de preenchimento não grava nada.**
- **Sem dados sensíveis na decisão:** o sistema não coleta idade, gênero, estado civil, cidade nem nome do usuário como entrada do modelo.

## 6. Dados de demonstração

Quando o banco está vazio, o `iniciar_banco()` cria 4 usuários (`demo1@exemplo.com` a `demo4@exemplo.com`) com um perfil cada, de resultados variados (1 aprovado e 3 recusados). Isso evita que o Acompanhamento fique vazio na apresentação. Esses perfis **entram nos totais** da página.

## 7. Dados de treino do modelo (fora do banco)

Os 10.000 perfis usados para treinar a IA **não ficam no banco**. São gerados por `dados_sinteticos.py` (função `gerar_perfis`) como uma tabela com os 9 campos do perfil mais a coluna `aprovado` (o rótulo). Detalhes em `docs/IA.md` e `docs/conferencias_dados_sinteticos.md`.

## 8. O que não vai para o GitHub

`consorcio.db`, `modelo_v3_2.joblib`, `dados_treino.csv` e `.streamlit/secrets.toml` (o `.gitignore` os protege). No GitHub fica só o `.streamlit/secrets.toml.example`, com valores falsos.

## 9. Limitações conhecidas

- O SQLite é suficiente para um protótipo, mas não para muitos usuários simultâneos.
- No site publicado (Streamlit Community Cloud), o arquivo do banco fica no servidor e pode ser recriado quando o app reinicia. Os dados gravados lá não são permanentes.
- O `id` de `consorcios` é uma chave primária simples: depois de apagar o consórcio de maior `id`, o número pode ser reutilizado numa inclusão nova.
- Não há índices adicionais nem sistema de migração: mudar a estrutura de uma tabela exige apagar o `consorcio.db` e recriá-lo.
