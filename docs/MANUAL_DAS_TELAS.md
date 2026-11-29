# Manual das telas: 123 Consórcio

Este manual explica, tela por tela, como usar o sistema. Vale para a versão v1.0 (contrato v3.3). Os nomes de campos, botões e mensagens são os que aparecem na tela.

> ⚠️ Todos os dados e decisões são fictícios. O sistema é um protótipo de estudo e **não** faz análise de crédito real.

## 1. Como entrar

- **Endereço do app:** https://consorcio123-demo.streamlit.app
- **Entrada:** clique para entrar com a sua conta Microsoft pessoal. Ao voltar, você já estará dentro do sistema.
- **Modo demonstração (sem login):** quando o sistema roda no computador com `LOGIN_ATIVO = False`, ele entra sozinho como "Usuário de demonstração" (`demo@local`). É o plano B da apresentação.
- **Avisos fixos na tela:** (1) os dados e a decisão são fictícios; (2) o e-mail do login fica registrado no banco de dados.
- **Se o app estiver "dormindo":** apps ficam inativos depois de um tempo sem uso. Abra o endereço e aguarde alguns instantes até ele acordar. Na primeira avaliação, o modelo de IA pode demorar um pouco mais.

## 2. Navegação

O menu lateral tem 6 páginas:

| Página | Para que serve |
| --- | --- |
| Meu perfil | Informar os seus dados e pedir a avaliação |
| Resultado | Ver a decisão, os motivos, os indicadores e os consórcios recomendados |
| Simulador | Testar mudanças no perfil e ver o efeito, sem gravar nada |
| Catálogo | Ver, adicionar, editar e excluir consórcios |
| Acompanhamento | Ver números gerais do sistema |
| Minha conta | Ver os dados guardados e excluir tudo |

O caminho normal é: **Meu perfil → Resultado → Simulador**.

## 3. Meu perfil

Preencha o formulário e clique em **Avaliar perfil**. Se você já avaliou antes, os campos vêm preenchidos com o seu último perfil salvo.

| Campo na tela | O que informar | Limites |
| --- | --- | --- |
| Renda mensal líquida (R$) | O que você recebe por mês, já descontados os impostos | de 0,01 a 200.000 |
| Tipo de vínculo | CLT, Servidor público, Autônomo/MEI, Empresário ou Aposentado/Pensionista | uma das opções |
| Tempo no vínculo atual (meses) | Meses no vínculo atual | de 0 a 600 |
| Parcelas e dívidas mensais atuais (R$) | Soma do que você já paga por mês (financiamentos, cartões etc.) | de 0 a 100.000 |
| Possui restrição no nome? | Não ou Sim | |
| Objetivo do consórcio | Imóvel, Veículo ou Serviço | uma das opções |
| Valor de crédito desejado (R$) | Valor do crédito | de 5.000 a 600.000 |
| Valor disponível para entrada/lance (R$) | Quanto você paga de entrada (pode ser zero) | de 0 até menos que o crédito |
| Prazo preferido (meses) | 36, 60, 80, 120 ou 180 | uma das opções |

**Erro de preenchimento não é recusa.** Se algum valor estiver fora dos limites, aparecem mensagens em vermelho explicando o que corrigir, junto com *"O perfil não foi salvo. Corrija os pontos acima e envie de novo."* Nada é gravado. Corrija e clique em **Avaliar perfil** de novo.

**Quando o perfil é válido**, aparece *"Perfil salvo com sucesso!"* e a seção **Seus indicadores**:

| Indicador | O que significa |
| --- | --- |
| Parcela estimada | (crédito − entrada) × 1,15 ÷ prazo |
| Comprometimento | (dívidas mensais + parcela estimada) ÷ renda |
| Entrada / crédito | Quanto a entrada representa do crédito |
| Crédito / renda anual | Crédito dividido por 12 vezes a renda mensal |

Em seguida, abra a página **Resultado** para ver a decisão. O sistema não pede (e não usa) idade, gênero, estado civil, cidade nem nome.

## 4. Resultado

Mostra a decisão sobre o último perfil avaliado. Se você ainda não avaliou nenhum, aparece: *"Você ainda não avaliou nenhum perfil. Abra a página Meu perfil, preencha os campos e clique em Avaliar perfil."*

**O que aparece sempre**
- **✅ Perfil aprovado** (verde) ou **❌ Perfil recusado** (vermelho).
- **Probabilidade de aprovação** e uma barra com o mesmo valor.
- **Decisão feita por:** *Política* (uma regra fixa decidiu) ou *Modelo* (a IA estimou a chance).
- **Motivo:** uma frase explicando.
- Uma lista de fatores, com um destes títulos:
  - **Motivos da recusa:** quando decidiu a política. Mostra o que bloqueou: restrição no nome, renda abaixo de R$ 1.500 ou comprometimento da renda acima de 40%.
  - **O que mais pesou no seu caso:** quando decidiu o modelo. Mostra até 3 fatores do seu perfil, cada um dizendo se ajuda na aprovação ou pesa contra.
- **Seus indicadores:** os mesmos 4 números da página Meu perfil.

**Se o perfil foi recusado** (pela política ou pelo modelo)
- A seção **Como melhorar este perfil** traz sugestões com valores concretos (por exemplo, aumentar a entrada, escolher um prazo maior, reduzir o crédito ou as dívidas). Se há restrição no nome, a primeira sugestão é regularizá-la.
- Um aviso lembra que **cada sugestão vale sozinha**, a menos que o texto diga o contrário, e manda testar as mudanças na página Simulador.
- Nesse caso **não aparecem cartões de consórcios**.

**Se o perfil foi aprovado**
- A seção **Consórcios recomendados** mostra até 5 cartões, em ordem de aderência. Cada cartão tem a posição, o nome, a categoria, uma justificativa, o crédito, o prazo, a parcela e uma barra **Aderência: N/100**.
- Se nenhum consórcio do catálogo combinar com o objetivo, aparece *"Nenhum consórcio do catálogo corresponde ao objetivo escolhido."*
- As recomendações são gravadas no banco uma vez por perfil. Abrir o Resultado de novo não as duplica.

## 5. Simulador

Serve para responder: *"e se eu mudasse isto?"*. **Nada aqui é salvo**, e o perfil guardado não muda. Os controles começam nos valores do seu último perfil (arredondados).

**Controles**

| Controle | Faixa |
| --- | --- |
| Crédito desejado (R$) | de 5.000 a 600.000, de mil em mil |
| Prazo (meses) | 36, 60, 80, 120 ou 180 |
| Entrada (% do crédito) | de 0% a 60% |
| Dívidas mensais (R$) | qualquer valor a partir de 0 |

Não é preciso clicar em nenhum botão: ao mexer num controle, tudo se atualiza na hora. Se o cenário ficar inválido, aparecem mensagens de erro em vez dos resultados.

**Resultado do cenário**
- **Parcela estimada**, **Comprometimento** e **Probabilidade de aprovação**, com uma seta mostrando a diferença para o seu perfil salvo (*"As setas comparam o cenário com o seu perfil salvo."*).
- **✅ Neste cenário o perfil seria aprovado** ou **❌ Neste cenário o perfil seria recusado**, com o **Motivo** e a lista de fatores (**Motivos da recusa:** ou **O que mais pesou no seu caso:**).
- Enquanto o resultado for recusado, aparece **O que tentar para reverter** (cada sugestão vale sozinha, salvo indicação em contrário).

**E se o prazo fosse outro?** Tabela com os cinco prazos e, para cada um, a parcela, o comprometimento, a probabilidade e a decisão, mantendo o resto do cenário.

**Probabilidade de aprovação conforme o crédito.** Gráfico de linha que varia só o crédito (de 50% a 200% do valor simulado), mantendo prazo, entrada em % e dívidas.

Sem perfil salvo, o Simulador mostra a mesma mensagem do Resultado, pedindo que você preencha a página Meu perfil.

## 6. Catálogo

**Lista.** O filtro **Filtrar por categoria** (Todas, Imóvel, Veículo ou Serviço) controla a tabela, que tem as colunas ID, Nome, Categoria, Crédito, Prazo e Parcela. Abaixo aparece a contagem (*"N consórcios no catálogo (o contrato prevê de 8 a 12)."*). A página não impede passar desses limites; é só uma indicação.

**Adicionar consórcio.** Preencha **Nome do consórcio**, **Categoria**, **Crédito (R$)** e **Prazo (meses)** e clique em **Adicionar**. A parcela é calculada automaticamente (crédito × 1,15 ÷ prazo). Aparece *"Consórcio adicionado."* e o formulário é limpo. Se faltar o nome ou o crédito for zero, aparecem *"Informe o nome do consórcio."* ou *"O crédito deve ser maior que zero."* e nada é gravado.

**Editar ou excluir.** Escolha o consórcio em **Escolha o consórcio** (aparece como "id - nome (categoria)").
- **Editar:** altere Nome, Categoria, Crédito ou Prazo e clique em **Salvar alterações**. A parcela é recalculada. Aparece *"Consórcio atualizado."*
- **Excluir:** marque **Confirmo a exclusão deste consórcio** (o botão só fica ativo depois disso) e clique em **Excluir consórcio**. Aparece *"Consórcio excluído."* As recomendações antigas ligadas a esse consórcio também são apagadas.

> Nesta versão não há papéis de usuário: qualquer pessoa logada vê e altera o catálogo. Isso é adequado para a demonstração, mas não para uso real.

## 7. Acompanhamento

Painel com números gerais, **sem dados individuais** (nada de e-mail, nome ou renda de ninguém).

- **Perfis avaliados**, **Usuários**, **Taxa de aprovação** e **Probabilidade média**.
- **Aprovados e recusados por objetivo:** um gráfico de barras (verde para aprovados, vermelho para recusados) e uma tabela com Aprovados, Recusados, Total e Taxa de aprovação para Imóvel, Veículo e Serviço.
- O botão **Atualizar números** recarrega a página com os dados mais recentes.

Os números incluem 4 perfis de demonstração que o banco cria sozinho quando está vazio. Se não houver nenhuma avaliação, aparece *"Ainda não há avaliações registradas. Avalie um perfil na página Meu perfil."*

## 8. Minha conta

- Mostra o **Nome** e o **E-mail** da conta.
- **Dados guardados sobre você:** explica o que o sistema guarda (nome e e-mail do login, os perfis avaliados, as decisões e as recomendações). Um quadro **Ver meu último perfil salvo** abre os dados do último perfil. Sem perfil, aparece *"Você ainda não salvou nenhum perfil."*
- **Excluir meus dados:** leia o aviso, marque **Entendo que a exclusão é definitiva** (o botão só fica ativo depois disso) e clique em **Excluir meus dados**. Isso apaga o seu usuário, todos os seus perfis e as recomendações, **tudo ou nada**. A ação não pode ser desfeita.
- Com login, você é desconectada logo depois. Ao entrar de novo, a conta é recriada vazia: o Resultado diz que você ainda não avaliou nenhum perfil. Sem login (modo demonstração), aparece *"Dados excluídos. Atualize a página para recomeçar."*

## 9. Perfis de referência para testar

| # | Renda | Vínculo | Meses | Dívidas | Restrição | Entrada | Objetivo | Crédito | Prazo | Resultado esperado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 8.000 | Servidor público | 96 | 500 | Não | 40.000 | Imóvel | 200.000 | 180 | Aprovado, cerca de 98% |
| 2 | 4.500 | CLT | 36 | 500 | Não | 20.000 | Imóvel | 120.000 | 120 | Recusado, cerca de 45% (fronteira) |
| 3 | igual ao 1 | | | | Sim | | | | | Recusado pela política (restrição) |
| 4 | 1.200 | CLT | 36 | 0 | Não | 4.000 | Imóvel | 20.000 | 60 | Recusado pela política (renda) |
| 5 | 4.500 | CLT | 36 | 500 | Não | 0 | Imóvel | 400.000 | 36 | Recusado pela política (comprometimento de 295,1%) |
| 6 | 6.000 | Servidor público | 60 | 400 | Não | 20.000 | Veículo | 80.000 | 60 | Aprovado, cerca de 95% |
| 7 | 5.000 | CLT | 48 | 300 | Não | 5.000 | Serviço | 20.000 | 36 | Aprovado, cerca de 99,5% |

Dica de demonstração: comece pelo perfil 1 (aprovado claro) e depois pelo perfil 2, que é recusado. No Simulador, aumente a entrada ou o prazo do perfil 2 até ele virar aprovado.

## 10. Como a decisão é tomada

1. **Política (regras fixas).** Recusa se houver restrição no nome, renda abaixo de R$ 1.500 ou comprometimento da renda acima de 40%.
2. **Modelo de IA.** Nos demais casos, um modelo de regressão logística estima a chance de aprovação. Aprovado se a chance for de 50% ou mais.

**Limitação:** o modelo aprende a fórmula usada para rotular os dados fictícios, e não a realidade do crédito.

## 11. Problemas comuns

| O que aconteceu | O que fazer |
| --- | --- |
| Mensagens em vermelho ao avaliar o perfil | Corrija o campo indicado. Nada foi gravado. |
| "Você ainda não avaliou nenhum perfil" | Preencha e avalie a página Meu perfil. |
| Aviso dizendo que uma função "ainda não existe", ou dados de EXEMPLO / TESTE | O código está desatualizado: rode `git pull` e reinicie o app (Ctrl + C e rodar de novo). |
| O app demora para abrir | Ele estava dormindo; espere o carregamento. O primeiro uso também treina o modelo. |
| O login Microsoft não volta ao app | Tente em outra aba. Na apresentação, use o plano B (`LOGIN_ATIVO = False`). |
| Os meus perfis sumiram | No site publicado, o servidor pode ter reiniciado e recriado o banco. Avalie o perfil de novo. |

Problemas novos devem ser registrados em `docs/PROBLEMAS.md`.
