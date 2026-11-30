# Backlog: 123 Consórcio

Melhorias e ideias para depois da versão v1.0. Os problemas encontrados durante os testes ficam em `docs/PROBLEMAS.md`.

**Prioridade:** Alta (reduz risco ou limita o uso real), Média (melhora bastante) ou Baixa (acabamento).
**Esforço:** P (horas), M (alguns dias) ou G (semanas).

## Produto e funcionalidades

| # | Melhoria | Motivo | Prioridade | Esforço |
| --- | --- | --- | --- | --- |
| 1 | Papel de administrador para editar o catálogo | Hoje qualquer usuário logado cria, edita e exclui consórcios | Alta | M |
| 2 | Mostrar o histórico de avaliações do usuário (não só a última) | O banco já guarda todos os perfis; a tela só usa o mais recente | Média | M |
| 3 | Limitar o catálogo ao intervalo previsto (8 a 12 consórcios) | Hoje o limite é só uma indicação na tela | Baixa | P |
| 4 | Taxa de administração por consórcio, em vez de uma constante (15%) | Consórcios reais têm taxas diferentes | Média | M |
| 5 | Exportar o resultado e as recomendações em PDF | Facilita guardar e compartilhar | Baixa | M |
| 6 | Mostrar as barras do Acompanhamento na mesma ordem da tabela | Sugestão registrada no `PROBLEMAS.md` | Baixa | P |

## Inteligência artificial

| # | Melhoria | Motivo | Prioridade | Esforço |
| --- | --- | --- | --- | --- |
| 7 | Validar o modelo com dados reais, anonimizados e com autorização | O modelo atual aprende a fórmula que rotulou os dados fictícios, e não o crédito real | Alta | G |
| 8 | Análise de justiça e de viés dos resultados | Um modelo com dados reais pode discriminar grupos sem que isso apareça nos campos usados | Alta | G |
| 9 | Comparar outros modelos (por exemplo, floresta aleatória e gradient boosting) com técnicas de explicação | A regressão logística é simples; outros modelos podem acertar mais perto da fronteira | Média | M |
| 10 | Calibrar as probabilidades e acompanhar o desempenho ao longo do tempo | Probabilidades confiáveis ajudam na decisão e nas sugestões | Média | M |
| 11 | Guardar os fatores da decisão no banco | Hoje a tela Resultado os recalcula a cada abertura | Baixa | P |

## Dados e banco

| # | Melhoria | Motivo | Prioridade | Esforço |
| --- | --- | --- | --- | --- |
| 12 | Banco permanente na nuvem (por exemplo, PostgreSQL) | No site publicado, o SQLite pode ser recriado quando o app reinicia | Alta | M |
| 13 | Usar `AUTOINCREMENT` no `id` dos consórcios | Evita reaproveitar o número de um consórcio apagado | Baixa | P |
| 14 | Sistema de migração e índices no banco | Hoje mudar uma tabela exige recriar o `consorcio.db` | Média | M |

## Qualidade e manutenção

| # | Melhoria | Motivo | Prioridade | Esforço |
| --- | --- | --- | --- | --- |
| 15 | Testes automáticos com `pytest` e execução a cada envio ao GitHub | Hoje os testes são scripts rodados à mão e um plano manual | Média | M |
| 16 | Remover os textos de reserva das páginas (por exemplo, "da Pessoa B ainda não existe") e o `import altair` duplicado no `simulador.py` | Código de desenvolvimento que não é mais necessário | Baixa | P |
| 17 | Publicar direto do repositório oficial | Hoje o site vem de uma cópia privada, porque o Streamlit exige acesso de administradora ao repositório | Média | P |
| 18 | Guardar os segredos do login em um gerenciador de segredos e planejar a troca periódica | Reduz o risco de vazamento | Média | M |
| 19 | Revisar acessibilidade e o uso no celular | As telas foram testadas no computador | Baixa | M |
