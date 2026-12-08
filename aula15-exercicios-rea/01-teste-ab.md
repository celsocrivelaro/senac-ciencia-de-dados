# Lista 1 — Preparação de um Teste A/B

Exercícios de apoio para a prova REA. Em todos eles, a resposta vale pela **interpretação no contexto do problema**, e não só pela definição decorada.

Para decidir um teste A/B, olhe sempre **duas coisas**:

1. **Significância estatística**: o p-valor é menor que $\alpha$? Com confiança de 95%, $\alpha = 0{,}05$.
2. **Significância prática**: o ganho observado é pelo menos o **efeito mínimo detectável (MDE)**, o ganho mínimo que a empresa definiu *antes* do teste para compensar o custo da mudança?

Com confiança de 95% e poder de 80%, o tamanho de amostra informado em cada exercício já foi calculado para detectar o MDE.

---

## Exercício 1 — Loja online e o banner de frete grátis

Uma **loja online de roupas** mostra o aviso "frete grátis acima de R$ 199" só na tela do carrinho. A equipe de produto propõe exibir o aviso num banner fixo no topo de todas as páginas.

- **Grupo A (controle)**: aviso só no carrinho.
- **Grupo B (tratamento)**: banner fixo em todas as páginas.

A taxa de compra por visita é hoje de **5%**. O banner ocupa um espaço hoje usado por campanhas pagas de marcas parceiras, e a equipe só considera a troca compensadora se o ganho for de **pelo menos 1 ponto percentual**. Confiança de 95%, poder de 80%. O cálculo de amostra pediu **8.200 visitantes por grupo**. A loja recebe **2.000 visitantes por dia**.

a) Defina o teste de hipótese com $H_0$ e $H_a$.

b) Defina em palavras o que representa o **p-valor** no contexto deste problema.

c) Qual o impacto do **Erro Tipo I** e do **Erro Tipo II** neste problema? Diga, para cada um, o que a loja perde.

d) Por quantos dias o teste precisa rodar?

e) O teste foi executado até o fim:

|     | Compraram | Total do grupo |  %  |
| :-: | :-------: | :------------: | :-: |
|  A  |    410    |     8.200      | 5,0 |
|  B  |    508    |     8.200      | 6,2 |

O teste qui-quadrado devolveu **p-valor de 0,001**. Qual é a sua recomendação: manter A ou seguir com B? Justifique.

---

## Exercício 2 — App de academia e o lembrete de treino

Uma **rede de academias** tem um aplicativo que pode mandar notificações. A equipe quer testar um lembrete enviado às 7h nos dias em que o aluno costuma treinar.

- **Grupo A (controle)**: sem lembrete.
- **Grupo B (tratamento)**: lembrete às 7h.

Hoje, **30%** dos alunos treinam pelo menos 3 vezes na semana. Notificações demais fazem o aluno desligar todas as notificações do app, e a equipe só considera o lembrete compensador se o ganho for de **pelo menos 5 pontos percentuais**. Confiança de 95%, poder de 80%. O cálculo de amostra pediu **1.400 alunos por grupo**.

a) Defina o teste de hipótese com $H_0$ e $H_a$.

b) Qual o impacto do **Erro Tipo I** e do **Erro Tipo II** neste problema?

c) O teste foi executado até o fim:

|     | Treinaram 3+ vezes | Total do grupo |  %   |
| :-: | :----------------: | :------------: | :--: |
|  A  |        420         |     1.400      | 30,0 |
|  B  |        455         |     1.400      | 32,5 |

O teste qui-quadrado devolveu **p-valor de 0,154**. Qual é a sua recomendação: manter A ou seguir com B?

d) Um colega conclui: "o teste provou que o lembrete não faz diferença nenhuma". Você concorda? Justifique.

---

## Exercício 3 — Cupom na primeira compra de um aplicativo de mercado

Um **aplicativo de compras de supermercado** quer testar a troca do cupom de boas-vindas de **R$ 10 de desconto** por **frete grátis na primeira compra**.

- **Grupo A (controle)**: cupom de R$ 10.
- **Grupo B (tratamento)**: frete grátis na primeira compra.

Hoje, **15%** dos usuários que instalam o app fazem a primeira compra em até 7 dias. O frete grátis custa à empresa, em média, mais do que o cupom, e a equipe só considera a troca compensadora se o ganho for de **pelo menos 4 pontos percentuais**. Confiança de 95%, poder de 80%. O cálculo de amostra pediu **1.400 usuários por grupo**, mas a equipe preferiu rodar o teste por duas semanas completas e acabou com mais gente.

a) Defina o teste de hipótese com $H_0$ e $H_a$.

b) Defina em palavras o que representa o **p-valor** no contexto deste problema.

c) O teste foi executado até o fim:

|     | Compraram em 7 dias | Total do grupo |  %   |
| :-: | :-----------------: | :------------: | :--: |
|  A  |         450         |     3.000      | 15,0 |
|  B  |         525         |     3.000      | 17,5 |

O teste qui-quadrado devolveu **p-valor de 0,009**. Considerando a confiança de 95% e o critério que a equipe definiu no início, qual é a sua recomendação: manter A ou seguir com B? Justifique.

d) Por que um teste com amostra maior que a planejada consegue dar p-valor baixo para um efeito pequeno? Isso torna o efeito mais importante para o negócio?

---

## Exercício 4 — Duração do teste e a tentação de parar antes

Um **site de reservas de hotel** quer testar uma nova página de pagamento. A taxa de conclusão da reserva é hoje de **8%**, o MDE é de **2 pontos percentuais**, com confiança de 95% e poder de 80%. O cálculo de amostra pediu **3.250 visitantes por grupo**. O site recebe **500 visitantes por dia** na página de pagamento. O comportamento de quem reserva muda bastante entre dias úteis e fim de semana.

a) Por quantos dias o teste precisa rodar? Você arredondaria esse número? Para quanto, e por quê?

b) No terceiro dia, o painel mostrou **p-valor de 0,03** a favor da página nova, e o diretor pediu para encerrar o teste e lançar a página. O que você responde a ele? Justifique.

c) No sétimo dia, o p-valor estava em **0,40**. Um analista sugere desistir do teste porque "não vai dar nada". O que você responde?

d) Por que olhar o p-valor todos os dias e parar na primeira vez que ele fica abaixo de 0,05 aumenta a chance de cometer o **Erro Tipo I**?

e) Os usuários do grupo B podem clicar mais na página nova só porque ela é **nova** (efeito novidade). Como esse efeito afeta a leitura de um teste curto, e o que fazer a respeito?
