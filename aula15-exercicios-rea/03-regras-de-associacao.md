# Lista 3 — Regras de Associação

Exercícios de apoio para a prova REA. Em todos eles, cada cálculo vale junto com a **interpretação no contexto do problema**: o número sozinho não responde à pergunta.

As fórmulas, que também estarão na prova:

```
Suporte (A -> B)   = Transações com A e B / Total de transações
Confiança (A -> B) = Suporte (A e B) / Suporte (A)
Lift (A -> B)      = Confiança (A -> B) / Suporte (B)
Convicção (A -> B) = (1 - Suporte (B)) / (1 - Confiança (A -> B))
```

Como ler cada uma:

- **Suporte**: com que frequência a combinação aparece no total de compras.
- **Confiança**: entre quem compra A, que fração também compra B.
- **Lift**: quanto comprar A muda a chance de comprar B. Maior que 1, a associação é positiva; igual a 1, não há relação; menor que 1, a associação é negativa.
- **Convicção**: quanto a regra erra menos do que erraria se A e B fossem independentes. Também se compara com 1.

---

## Exercício 1 — Cafeteria

| Transação | Itens Comprados            |
| --------- | -------------------------- |
| 1         | Café, Pão de queijo        |
| 2         | Café, Pão de queijo, Água  |
| 3         | Suco, Bolo                 |
| 4         | Café, Bolo                 |
| 5         | Café, Pão de queijo, Bolo  |
| 6         | Suco, Pão de queijo        |
| 7         | Água                       |
| 8         | Café, Pão de queijo        |
| 9         | Suco, Bolo, Água           |
| 10        | Café                       |
| 11        | Café, Pão de queijo, Suco  |
| 12        | Bolo, Água                 |
| 13        | Café, Pão de queijo        |
| 14        | Suco                       |
| 15        | Café, Bolo                 |

Para a regra {Café} $\Rightarrow$ {Pão de queijo}:

a) Calcule o suporte, a confiança, o *lift* e a convicção. Interprete cada um no contexto da cafeteria.

b) Calcule a confiança da regra inversa, {Pão de queijo} $\Rightarrow$ {Café}. Por que ela é diferente da confiança do item a? E o *lift* da regra inversa, muda?

c) A cafeteria deve criar um combo café + pão de queijo? Justifique.

---

## Exercício 2 — Loja de eletrônicos

| Transação | Itens Comprados                  |
| --------- | -------------------------------- |
| 1         | Celular, Capinha, Carregador     |
| 2         | Fone, Cabo USB                   |
| 3         | Pilha                            |
| 4         | Carregador, Cabo USB             |
| 5         | Celular, Capinha                 |
| 6         | Fone                             |
| 7         | Pilha, Cabo USB                  |
| 8         | Capinha, Fone                    |
| 9         | Carregador                       |
| 10        | Celular, Capinha, Fone           |
| 11        | Cabo USB                         |
| 12        | Pilha, Fone                      |
| 13        | Carregador, Cabo USB             |
| 14        | Fone, Pilha                      |
| 15        | Celular, Capinha, Cabo USB       |
| 16        | Cabo USB, Pilha                  |
| 17        | Fone, Carregador                 |
| 18        | Pilha                            |
| 19        | Cabo USB, Fone                   |
| 20        | Carregador, Pilha                |

Para a regra {Celular} $\Rightarrow$ {Capinha}:

a) Calcule o suporte, a confiança, o *lift* e a convicção. Interprete cada um no contexto da loja.

b) O que acontece com a convicção quando a confiança é de 100%? O que isso diz sobre a regra?

c) O suporte desta regra é baixo. Isso é motivo para descartá-la? Justifique.

d) A loja deve oferecer a capinha a todo cliente que compra um celular? Justifique.

---

## Exercício 3 — Papelaria

| Transação | Itens Comprados              |
| --------- | ---------------------------- |
| 1         | Caderno, Caneta              |
| 2         | Caderno, Caneta, Lápis       |
| 3         | Caneta, Borracha             |
| 4         | Caderno, Cola                |
| 5         | Caneta                       |
| 6         | Caderno, Caneta, Borracha    |
| 7         | Caneta, Lápis                |
| 8         | Lápis, Borracha              |
| 9         | Caderno, Caneta              |
| 10        | Caneta, Cola                 |
| 11        | Caderno, Caneta, Cola        |
| 12        | Caneta, Lápis, Borracha      |
| 13        | Caderno, Lápis               |
| 14        | Caneta                       |
| 15        | Caderno, Caneta, Lápis       |
| 16        | Cola                         |
| 17        | Caneta, Borracha             |
| 18        | Caderno, Caneta              |
| 19        | Caneta, Cola                 |
| 20        | Caderno, Caneta, Borracha    |

O gerente da papelaria viu que **80% de quem compra caderno também compra caneta** e quer montar uma promoção "leve caderno e ganhe desconto na caneta".

Para a regra {Caderno} $\Rightarrow$ {Caneta}:

a) Calcule o suporte, a confiança, o *lift* e a convicção. Interprete cada um no contexto da papelaria.

b) A confiança de 80% é alta. Por que, mesmo assim, ela não mostra que comprar caderno leva a comprar caneta?

c) A promoção deve ser feita? Justifique.

---

## Exercício 4 — Empório de vinhos e queijos (sem a lista de transações)

Um empório registrou **1.000 compras** no mês:

- **200** compras tiveram vinho;
- **150** compras tiveram queijo;
- **90** compras tiveram vinho e queijo.

a) Para a regra {Vinho} $\Rightarrow$ {Queijo}, calcule o suporte, a confiança, o *lift* e a convicção, e interprete cada um.

b) Faça o mesmo para a regra {Queijo} $\Rightarrow$ {Vinho}. Quais medidas mudaram e quais ficaram iguais? Por quê?

c) O empório quer pôr um cartaz numa das duas seções sugerindo o outro produto. Em qual seção o cartaz deve ficar: na de vinhos ou na de queijos? Justifique com os números.
