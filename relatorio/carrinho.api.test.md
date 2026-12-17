# Relatório de qualidade: `exemplos/carrinho.api.test.js`

## Nota final: **87 / 100 (Excelente)**

## Tabela de critérios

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
| **Total** |                    | 100  |            | **87** |

## Evidências

### C1: Clareza de intenção (5/5)
- Os nomes descrevem o comportamento e o resultado esperado. Exemplos: linha 23 `it('deve adicionar um produto ao carrinho e recalcular o total'`, linha 35 `it('deve retornar 422 quando a quantidade excede o estoque'`, linha 55 `it('deve retornar 401 quando não há token'`.
- Cada teste verifica um único cenário.

### C2: Asserções significativas (4/5)
- Ponto positivo: o caminho feliz valida status, quantidade de itens, conteúdo do item e total calculado (linhas 29–32).
- Ponto positivo: o teste de 422 compara a mensagem exata (linha 42).
- linha 58: `expect(res.status).to.equal(401);` só confere o status code. O corpo da resposta não é verificado.
- linha 52: `expect(res.body.mensagem).to.match(/quantidade/i);` é uma asserção fraca. Qualquer mensagem que tenha a palavra "quantidade" passa.

### C3: Independência (4/5)
- Ponto positivo: `token` e `produto` são recriados a cada teste no `beforeEach` (linhas 14–17), e o produto é removido no `afterEach` (linhas 19–21).
- linhas 19–21: o `afterEach` remove o produto, mas não limpa o carrinho do cliente. A linha 30 (`expect(res.body.itens).to.have.lengthOf(1);`) supõe que o carrinho começa vazio. Se `obterTokenDeCliente` (linha 15) devolver sempre o mesmo cliente, o resultado pode depender do estado deixado por outros testes. O código do helper não estava disponível para leitura, então isso é um risco e não uma falha confirmada.

### C4: Determinismo (5/5)
- Não aparece `sleep`, `waitForTimeout`, `new Date()` nem `Math.random()`. Todas as chamadas são `await` diretos.

### C5: Dados de teste (4/5)
- Ponto positivo: a URL vem de variável de ambiente (linha 8 `request(process.env.BASE_URL)`), o preço vem de fixture (linha 6 `require('./fixtures/carrinho.json')`) e não há senha nem token no código (linha 4 usa um helper).
- linha 16: `estoque: 5` é um número mágico.
- linha 39: `quantidade: 6` depende de forma implícita do estoque 5 da linha 16. Se o estoque mudar, o teste passa a verificar outra coisa sem avisar.

### C6: Manutenibilidade (4/5)
- Ponto positivo: autenticação, criação e remoção de produto ficam em helpers (linhas 4–5).
- linhas 25–26, 37–38, 47–48 e 56: o trecho `.post('/carrinho/itens')` e o `.set('Authorization', ...)` aparecem repetidos em todos os testes. Se a rota ou o esquema de autenticação mudar, é preciso alterar em vários lugares.

### C7: Cobertura de cenários (4/5)
- Ponto positivo: cobre o caminho feliz (linha 23), o estoque excedido (linha 35), a quantidade zero (linha 45) e a ausência de token (linha 55).
- Cenários que faltam: quantidade exatamente igual ao estoque (limite de 5), quantidade negativa, `produtoId` inexistente e token inválido ou expirado.

### C8: Higiene (5/5)
- Não há `.only`, `.skip`, `console.log` nem código comentado. A linha 1 tem só um comentário descritivo.

## Plano de melhoria

### Prioridade alta
1. **Garantir que o carrinho comece vazio (C3).** Hoje a linha 30 supõe um carrinho vazio. Limpe o carrinho no `beforeEach`/`afterEach` ou crie um cliente novo por teste.
   ```js
   afterEach(async () => {
     await api.delete('/carrinho').set('Authorization', `Bearer ${token}`);
     await removerProduto(produto.id);
   });
   ```
2. **Fortalecer as asserções negativas (C2).** Verifique o corpo no teste de 401 (linha 58) e use a mensagem exata no teste de 400 (linha 52). A estrutura da resposta de 401 não aparece no arquivo, então ajuste o trecho abaixo ao contrato real da API.
   ```js
   expect(res.status).to.equal(401);
   expect(res.body).to.have.property('mensagem');
   ```

### Prioridade média
3. **Tirar o número mágico do estoque (C5).** Ligue a quantidade excedente ao estoque declarado (linhas 16 e 39).
   ```js
   const ESTOQUE = dados.estoquePadrao; // ou constante nomeada
   produto = await criarProduto({ preco: dados.precoPadrao, estoque: ESTOQUE });
   // ...
   .send({ produtoId: produto.id, quantidade: ESTOQUE + 1 });
   ```
4. **Adicionar cenários de limite e negativos (C7).** Quantidade igual ao estoque (deve aceitar), quantidade negativa, produto inexistente e token inválido.

### Prioridade baixa
5. **Juntar a chamada repetida em um helper (C6).** Assim a rota e o cabeçalho ficam em um lugar só (linhas 25–26, 37–38, 47–48, 56).
   ```js
   const adicionarItem = (body, auth = token) => {
     const req = api.post('/carrinho/itens');
     if (auth) req.set('Authorization', `Bearer ${auth}`);
     return req.send(body);
   };
   ```
