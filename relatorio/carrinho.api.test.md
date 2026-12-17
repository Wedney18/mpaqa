# Relatório de qualidade: `exemplos/carrinho.api.test.js`

## a. Nota final

**87 / 100 — Excelente**

Cálculo: nota final = soma de `(nota ÷ 5) × peso`.

## b. Tabela de critérios

| ID | Critério                  | Peso | Nota (0–5) | Pontos |
| -- | ------------------------- | ---- | ---------- | ------ |
| C1 | Clareza de intenção       | 15   | 5          | 15     |
| C2 | Asserções significativas  | 20   | 4          | 16     |
| C3 | Independência             | 15   | 4          | 12     |
| C4 | Determinismo (anti-flaky) | 15   | 5          | 15     |
| C5 | Dados de teste            | 10   | 4          | 8      |
| C6 | Manutenibilidade          | 10   | 4          | 8      |
| C7 | Cobertura de cenários     | 10   | 4          | 8      |
| C8 | Higiene                   | 5    | 5          | 5      |
|    | **Total**                 | 100  |            | **87** |

## c. Evidências

### C1 — Clareza de intenção (5/5)
- Os nomes dos testes descrevem o comportamento e o resultado esperado: linha 23 `'deve adicionar um produto ao carrinho e recalcular o total'`, linha 35 `'deve retornar 422 quando a quantidade excede o estoque'`, linha 45 `'deve retornar 400 quando a quantidade é zero'` e linha 55 `'deve retornar 401 quando não há token'`.

### C2 — Asserções significativas (4/5)
- Ponto positivo: o caminho feliz verifica o status, a quantidade de itens, o conteúdo do item e o total calculado (linhas 29–32).
- linha 58: `expect(res.status).to.equal(401);`. O cenário sem token só confere o status code e não olha o corpo da resposta.
- linha 52: `expect(res.body.mensagem).to.match(/quantidade/i);`. A regex aceita qualquer mensagem que contenha "quantidade", então não pega uma mensagem errada.
- linhas 41–42, 51–52 e 58: os cenários negativos não confirmam que o carrinho continuou igual depois que a requisição foi recusada.

### C3 — Independência (4/5)
- Ponto positivo: `token` e `produto` são recriados a cada teste no `beforeEach` (linhas 14–17) e o produto é removido no `afterEach` (linhas 19–21). Nenhum teste depende de dados criados por outro.
- linha 30: `expect(res.body.itens).to.have.lengthOf(1);`. A asserção parte do princípio de que o carrinho começa vazio. Porém o `afterEach` (linhas 19–21) só remove o produto e não limpa o carrinho do cliente. Se `obterTokenDeCliente` (linha 15) devolver sempre o mesmo cliente, os itens podem se acumular entre execuções. O helper não foi analisado, então isso é um risco e não uma falha confirmada.

### C4 — Determinismo (5/5)
- Não aparece `sleep`, `waitForTimeout`, `new Date()` nem `Math.random()`. Todas as chamadas usam `await` (linhas 15, 16, 20, 24, 36, 46, 56).

### C5 — Dados de teste (4/5)
- Pontos positivos: a URL vem de `process.env.BASE_URL` (linha 8), os dados vêm de uma fixture (linha 6), não há senha nem token no código e a autenticação passa por um helper (linha 4).
- linha 16: `estoque: 5` e linha 39: `quantidade: 6`. São números mágicos. O 6 só faz sentido como "estoque + 1", mas essa relação não aparece no código.
- linha 42: `'Quantidade indisponível em estoque'`. A mensagem está escrita direto no teste e não vem da fixture.

### C6 — Manutenibilidade (4/5)
- Pontos positivos: usa helpers de autenticação e de produtos (linhas 4–5) e uma instância única de `api` (linha 8).
- linhas 24–27, 36–39, 46–49 e 56: a chamada `.post('/carrinho/itens')` aparece repetida nos quatro testes, e `.set('Authorization', ...)` em três deles. Se o endpoint mudar, é preciso alterar vários lugares.

### C7 — Cobertura de cenários (4/5)
- Pontos positivos: cobre o caminho feliz (linha 23), estoque excedido (linha 35), quantidade zero (linha 45) e falta de autenticação (linha 55).
- linha 39: testa `quantidade: 6` (acima do estoque), mas não o valor exato do limite, `quantidade: 5`, que é igual ao estoque.
- Faltam cenários de quantidade negativa, produto inexistente, `produtoId` ausente e token inválido ou expirado. O teste da linha 55 cobre só a falta de token.

### C8 — Higiene (5/5)
- Não há `.only`, `.skip`, `console.log` nem código comentado. A única linha de comentário é a descrição do arquivo (linha 1).

## d. Plano de melhoria

### Prioridade alta (afeta a confiança no resultado)

1. **Garantir que o carrinho comece vazio (C3).** A asserção da linha 30 depende disso. Limpe o carrinho no `beforeEach` ou no `afterEach`, ou crie um cliente novo a cada teste.
   ```js
   afterEach(async () => {
     await api.delete('/carrinho').set('Authorization', `Bearer ${token}`);
     await removerProduto(produto.id);
   });
   ```
   O endpoint `DELETE /carrinho` é só um exemplo: use o que a API realmente oferecer.

2. **Confirmar que o carrinho não mudou nos cenários negativos (C2).** Isso garante que uma requisição recusada não gravou nada.
   ```js
   const carrinho = await api.get('/carrinho').set('Authorization', `Bearer ${token}`);
   expect(carrinho.body.itens).to.have.lengthOf(0);
   ```

3. **Verificar o corpo da resposta no 401 e deixar a asserção do 400 mais exata (C2).** Linhas 58 e 52.
   ```js
   expect(res.status).to.equal(401);
   expect(res.body.mensagem).to.equal(dados.mensagens.naoAutenticado);
   ```

### Prioridade média

4. **Acrescentar cenários de limite e negativos (C7).** Quantidade igual ao estoque (deve dar certo), quantidade negativa, produto inexistente e token inválido.
   ```js
   it('deve aceitar quantidade igual ao estoque disponível', async () => {
     const res = await adicionarItem(token, { produtoId: produto.id, quantidade: ESTOQUE });
     expect(res.status).to.equal(201);
   });
   ```

5. **Trocar os números mágicos por constantes com nome ou valores da fixture (C5).** Linhas 16 e 39.
   ```js
   const ESTOQUE = dados.estoquePadrao; // 5
   produto = await criarProduto({ preco: dados.precoPadrao, estoque: ESTOQUE });
   // ...
   .send({ produtoId: produto.id, quantidade: ESTOQUE + 1 });
   ```

### Prioridade baixa (estilo e manutenção)

6. **Criar um helper para a chamada repetida (C6).** Linhas 24–27, 36–39, 46–49 e 56.
   ```js
   const adicionarItem = (token, corpo) => {
     const req = api.post('/carrinho/itens');
     if (token) req.set('Authorization', `Bearer ${token}`);
     return req.send(corpo);
   };
   ```

7. **Mover as mensagens esperadas para a fixture (C5).** Por exemplo, a mensagem da linha 42 iria para `dados.mensagens.estoqueInsuficiente`.
