# Lista 2 — OLAP e Star Schema

Exercícios de apoio para a prova REA. Em cada exercício há o modelo **OLTP** de uma empresa (as tabelas do sistema que registra o dia a dia) e a **análise** que a diretoria quer fazer.

Para cada exercício, modele um OLAP com **esquema estrela**: desenhe o **diagrama entidade-relacionamento**, identifique as **tabelas de dimensão** e a **tabela de fatos** e **liste as colunas** de cada uma.

Antes de desenhar, responda para você mesmo:

1. **O que é uma linha da tabela de fatos?** Um evento do negócio: uma venda, uma entrega, uma consulta. Não um período.
2. **Quais números a diretoria quer?** Eles viram as **medidas**, colunas numéricas da fato.
3. **Por onde a diretoria quer filtrar?** Cada filtro precisa estar numa **dimensão** ligada diretamente à fato.

No OLTP, as chaves estrangeiras estão marcadas com `→`.

---

## Exercício 1 — Rede de academias

**OLTP:**

| Tabela | Colunas |
|---|---|
| `Aluno` | `alunoID`, `nome`, `dataNascimento`, `sexo`, `planoID →` |
| `Plano` | `planoID`, `nome`, `valorMensal`, `fidelidadeMeses` |
| `Unidade` | `unidadeID`, `nome`, `bairro`, `cidade`, `estado` |
| `CheckIn` | `checkInID`, `alunoID →`, `unidadeID →`, `dataHoraEntrada`, `dataHoraSaida` |

**Análise:** a diretoria quer saber **quantos check-ins** foram feitos e qual o **tempo médio de permanência** na academia, filtrando por unidade, por plano, por faixa etária do aluno e por período — dia, dia da semana, mês e ano.

---

## Exercício 2 — Loja online com itens de pedido

**OLTP:**

| Tabela | Colunas |
|---|---|
| `Cliente` | `clienteID`, `nome`, `email`, `cidade`, `estado` |
| `Pedido` | `pedidoID`, `clienteID →`, `dataPedido`, `formaPagamento`, `valorFrete` |
| `ItemPedido` | `pedidoID →`, `produtoID →`, `quantidade`, `precoUnitario`, `desconto` |
| `Produto` | `produtoID`, `nome`, `marca`, `subcategoriaID →` |
| `Subcategoria` | `subcategoriaID`, `nome`, `categoriaID →` |
| `Categoria` | `categoriaID`, `nome` |

**Análise:** a diretoria quer saber a **quantidade de unidades vendidas**, a **receita** (preço × quantidade − desconto) e o **desconto total concedido**, filtrando por categoria e subcategoria do produto, por marca, por estado do cliente, por forma de pagamento e por período — dia, mês e ano.

*Dica:* a receita e a quantidade dependem do produto. O que precisa ser uma linha da fato para que o filtro por categoria funcione?

---

## Exercício 3 — Empresa de ônibus rodoviários

**OLTP:**

| Tabela | Colunas |
|---|---|
| `Passageiro` | `passageiroID`, `nome`, `cpf`, `dataNascimento` |
| `Cidade` | `cidadeID`, `nome`, `estado`, `regiao` |
| `Onibus` | `onibusID`, `placa`, `tipo` (convencional, executivo, leito), `capacidade` |
| `Viagem` | `viagemID`, `onibusID →`, `cidadeOrigemID →`, `cidadeDestinoID →`, `dataHoraPartida`, `dataHoraChegada` |
| `Passagem` | `passagemID`, `viagemID →`, `passageiroID →`, `poltrona`, `valorPago`, `canalVenda` (site, app, guichê) |

**Análise:** a diretoria quer saber **quantas passagens** foram vendidas e a **receita**, filtrando pela **cidade de origem** e pela **cidade de destino** (também por estado e região de cada uma), pelo tipo de ônibus, pelo canal de venda e por período — dia, mês e ano.

*Dica:* a mesma tabela `Cidade` aparece duas vezes na viagem. Como a fato distingue a origem do destino?

---

## Exercício 4 — Plataforma de streaming de música

**OLTP:**

| Tabela | Colunas |
|---|---|
| `Usuario` | `usuarioID`, `nome`, `pais`, `dataCadastro`, `assinaturaID →` |
| `Assinatura` | `assinaturaID`, `tipo` (gratuita, individual, família), `valorMensal` |
| `Musica` | `musicaID`, `titulo`, `duracaoSegundos`, `albumID →`, `generoID →` |
| `Album` | `albumID`, `titulo`, `anoLancamento`, `artistaID →` |
| `Artista` | `artistaID`, `nome`, `pais` |
| `Genero` | `generoID`, `nome` |
| `Reproducao` | `reproducaoID`, `usuarioID →`, `musicaID →`, `dataHoraInicio`, `segundosOuvidos`, `dispositivo` (celular, computador, TV) |

**Análise:** a diretoria quer saber **quantas reproduções** aconteceram, o **total de horas ouvidas** e o **percentual de reproduções puladas** (ouvidas por menos de 30 segundos), filtrando por gênero, por artista, pelo país do usuário, pelo tipo de assinatura, pelo dispositivo e por período — hora do dia, dia, mês e ano.

*Dica:* no OLTP, `Musica → Album → Artista` é uma cadeia de três tabelas. No esquema estrela, quantas dimensões ela vira?
