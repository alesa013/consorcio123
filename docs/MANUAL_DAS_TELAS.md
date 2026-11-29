# Manual das telas: 123 Consórcio

Este manual explica, tela por tela, como usar o sistema. Vale para a versão v1.0 (contrato v3.3).

> ⚠️ Todos os dados e decisões são fictícios. O sistema é um protótipo de estudo e **não** faz análise de crédito real.

## 1. Como entrar

- **Endereço do app:** https://consorcio123-demo.streamlit.app
- **Entrada:** clique para entrar com a sua conta Microsoft pessoal. Ao voltar, você já estará dentro do sistema.
- **Modo demonstração (sem login):** quando o sistema roda no computador com `LOGIN_ATIVO = False`, ele entra sozinho como "Usuário de demonstração" (`demo@local`). É o plano B da apresentação.
- **Avisos fixos na tela:** (1) os dados e a decisão são fictícios; (2) o e-mail do login fica registrado no banco de dados.
- **Se o app estiver "dormindo":** apps ficam inativos depois de um tempo sem uso. Abra o endereço e aguarde alguns instantes até ele acordar.

## 2. Navegação

O menu lateral tem 6 páginas, nesta ordem lógica de uso:

| Página | Para que serve |
| --- | --- |
| Meu perfil | Informar os seus dados e pedir a avaliação |
| Resultado | Ver a decisão, os motivos e os consórcios recomendados |
| Simulador | Testar mudanças no perfil e ver o efeito na decisão |
| Catálogo | Ver, adicionar, editar e excluir consórcios |
| Acompanhamento | Ver números gerais do sistema |
| Minha conta | Ver o seu perfil salvo e excluir os seus dados |

O caminho normal é: **Meu perfil → Resultado → Simulador**.

## 3. Meu perfil

Aqui você preenche 9 informações e clica em **Avaliar perfil**.

| Campo | O que informar | Limites |
| --- | --- | --- |
| Renda | Renda líquida por mês, em R$ | de 0,01 a 200.000 |
| Vínculo | CLT, Servidor público, Autônomo/MEI, Empresário ou Aposentado/Pensionista | uma das opções |
| Tempo de vínculo | Meses no vínculo atual | de 0 a 600 |
| Dívidas mensais | Soma das parcelas que você já paga por mês, em R$ | de 0 a 100.000 |
| Restrição no nome | Sim ou Não | |
| Entrada | Valor disponível para entrada ou lance, em R$ | de 0 até menos que o crédito |
| Objetivo | Imóvel, Veículo ou Serviço | uma das opções |
| Crédito desejado | Valor do crédito, em R$ | de 5.000 a 600.000 |
| Prazo | Meses: 36, 60, 80, 120 ou 180 | uma das opções |

**Erro de preenchimento não é recusa.** Se algum valor estiver fora dos limites, a tela mostra uma mensagem explicando o que corrigir e o perfil **não é gravado**. Corrija e clique em Avaliar perfil de novo.

Quando o perfil é válido, ele é avaliado e gravado. Em seguida, abra a página **Resultado**.

O sistema não pede (e não usa) idade, gênero, estado civil, cidade nem nome.

## 4. Resultado

Mostra a decisão sobre o último perfil avaliado. Se você ainda não avaliou nenhum, aparece: *"Você ainda não avaliou nenhum perfil"*.

**O que aparece sempre**
- **Decisão:** Aprovado ou Recusado.
- **Probabilidade** de aprovação.
- **Origem da decisão:** *Política* (uma regra fixa decidiu) ou *Modelo* (a inteligência artificial estimou a chance).
- **Motivo**, em uma frase.
- **O que mais pesou no seu caso:** até 3 fatores do seu perfil, cada um dizendo se ajuda na aprovação ou pesa contra.

**Se foi recusado pela política** (origem *Política*, probabilidade 0%)
- A seção **Motivos da recusa:** lista o que bloqueou: restrição no nome, renda abaixo de R$ 1.500 ou comprometimento da renda acima de 40%.
- A seção **Como melhorar este perfil** traz sugestões. Se há restrição, a primeira é regularizá-la.

**Se foi recusado pelo modelo**
- A seção **Como melhorar este perfil** traz sugestões com valores concretos (por exemplo, aumentar a entrada, escolher um prazo maior, reduzir o crédito ou as dívidas). **Cada sugestão vale sozinha**, a menos que o texto diga o contrário.

**Se foi aprovado**
- Aparecem **cartões de consórcios** do catálogo, na categoria do seu objetivo, em ordem de aderência. Cada cartão tem uma barra de aderência (de 0 a 100) e uma justificativa.
- Se nenhum consórcio combinar, a tela avisa que não há recomendação.

As recomendações são gravadas no banco. Abrir o Resultado de novo não as duplica.

## 5. Simulador

Serve para responder: *"e se eu mudasse isto?"*. Parte do seu último perfil salvo.

1. Ajuste os controles (por exemplo, aumente a entrada ou o prazo, ou reduza o crédito).
2. A probabilidade e a decisão se atualizam na hora, sem precisar clicar em avaliar.
3. Enquanto o resultado for **Recusado**, aparece **O que tentar para reverter** (cada sugestão vale sozinha, salvo indicação em contrário).
4. A seção **O que mais pesou no seu caso:** acompanha as mudanças.

Os controles devem responder em menos de um segundo. Se a página ficar lenta, recarregue-a.

Sem perfil salvo, o Simulador pede que você preencha primeiro a página Meu perfil.

## 6. Catálogo

Lista os consórcios disponíveis (colunas: id, categoria, crédito, prazo, parcela e nome) e mostra quantos há. O contrato prevê de 8 a 12 consórcios.

**Adicionar consórcio:** informe categoria (Imóvel, Veículo ou Serviço), crédito, prazo e nome. A **parcela é calculada automaticamente** (crédito × 1,15 ÷ prazo).

**Editar ou excluir:**
1. Escolha o consórcio na lista.
2. Para editar, altere os campos; a parcela é recalculada.
3. Para excluir, confirme a exclusão. As recomendações antigas ligadas a esse consórcio também são apagadas.

Se faltar um dado (nome vazio, crédito ou prazo zerados), a tela mostra a mensagem de erro e não grava.

> Nesta versão não há papéis de usuário: qualquer pessoa logada vê e altera o catálogo. Isso é adequado para a demonstração, mas não para uso real.

## 7. Acompanhamento

Painel com números gerais, **sem dados individuais** (nada de e-mail, nome ou renda de ninguém):

- total de perfis e total de usuários;
- taxa de aprovação e probabilidade média;
- total e aprovados por objetivo (Imóvel, Veículo e Serviço).

Os números incluem 4 perfis de demonstração que o banco cria sozinho quando está vazio.

## 8. Minha conta

- Mostra a sua conta e o seu perfil salvo. Sem perfil, aparece que não há perfil salvo.
- **Excluir meus dados:** marque a caixa de confirmação e clique em **Excluir meus dados**. Isso apaga as suas recomendações, os seus perfis e o seu usuário, **tudo ou nada**.
- Depois da exclusão, você é desconectada. Ao entrar de novo, o Resultado diz que você ainda não avaliou nenhum perfil.

**Atenção:** a exclusão não pode ser desfeita.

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

1. **Política (regras fixas).** Recusa se houver restrição no nome, renda abaixo de R$ 1.500 ou comprometimento da renda acima de 40%. O comprometimento é (dívidas + parcela estimada) ÷ renda.
2. **Modelo de IA.** Nos demais casos, um modelo de regressão logística estima a chance de aprovação. Aprovado se a chance for de 50% ou mais.

**Limitação:** o modelo aprende a fórmula usada para rotular os dados fictícios, e não a realidade do crédito.

## 11. Problemas comuns

| O que aconteceu | O que fazer |
| --- | --- |
| Mensagem de erro ao avaliar o perfil | Corrija o campo indicado. Nada foi gravado. |
| "Você ainda não avaliou nenhum perfil" | Preencha e avalie a página Meu perfil. |
| Aviso de "função pendente" ou "ainda não existe" em alguma página | O arquivo `banco.py` ou `recomendador.py` está desatualizado: rode `git pull` e reinicie o app. |
| O app demora para abrir | Ele estava dormindo; espere o carregamento. O primeiro uso também treina o modelo. |
| O login Microsoft não volta ao app | Tente em outra aba. Na apresentação, use o plano B (`LOGIN_ATIVO = False`). |
| Os meus perfis sumiram | O servidor pode ter reiniciado e recriado o banco. Avalie o perfil de novo. |

Problemas novos devem ser registrados em `docs/PROBLEMAS.md`.
