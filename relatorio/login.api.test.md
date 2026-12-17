# Relatório de Qualidade — `exemplos/login.api.test.js`

## a. Nota final

**14 / 100 — Classificação: Crítico**

Cálculo: soma de `(nota ÷ 5) × peso` = 3 + 4 + 0 + 3 + 0 + 4 + 0 + 0 = **14**

## b. Tabela de critérios

| ID | Critério                  | Peso | Nota (0–5) | Pontos |
| -- | ------------------------- | ---- | ---------- | ------ |
| C1 | Clareza de intenção       | 15   | 1          | 3      |
| C2 | Asserções significativas  | 20   | 1          | 4      |
| C3 | Independência             | 15   | 0          | 0      |
| C4 | Determinismo (anti-flaky) | 15   | 1          | 3      |
| C5 | Dados de teste            | 10   | 0          | 0      |
| C6 | Manutenibilidade          | 10   | 2          | 4      |
| C7 | Cobertura de cenários     | 10   | 0          | 0      |
| C8 | Higiene                   | 5    | 0          | 0      |
|    | **Total**                 | 100  |            | **14** |

## c. Evidências

### C1 — Clareza de intenção (1/5)
- linha 14: `it('teste 1', ...)` — o nome não diz o que é verificado.
- linha 23: `it('teste 2', ...)` — nome genérico.
- linha 42: `it('teste 4', ...)` — nome genérico.
- linha 30: `it.only('atualiza usuario', ...)` — único nome descritivo, mas não diz o resultado esperado.

### C2 — Asserções significativas (1/5)
- linha 20: `expect(res.status).to.equal(200);` — só valida o status; não verifica se o token foi retornado.
- linha 27: `expect(res.body).to.exist;` — asserção fraca, passa com qualquer corpo.
- linha 36: `expect(res.status).to.not.equal(500);` — aceita 400, 401, 404 etc. como sucesso.
- linhas 31–39: `try { ... } catch (e) { console.log(e); }` — o bloco catch engole a falha da asserção, então o teste nunca falha.

### C3 — Independência (0/5)
- linhas 6–7: `let token; let idUsuario;` — estado compartilhado entre os testes.
- linha 19: `token = res.body.token;` — preenchido no teste 1 e usado nas linhas 25, 34 e 43.
- linha 26: `idUsuario = res.body.id;` — preenchido no teste 2 e usado nas linhas 33 e 43.
- linha 30: `it.only` — o teste roda sozinho com `token` e `idUsuario` iguais a `undefined`, o que mostra a dependência de ordem.

### C4 — Determinismo (1/5)
- linha 24: `await sleep(3000);` — espera fixa.
- linha 35: `'Fulano ' + Math.random()` — dado aleatório.
- linha 44: `new Date().toISOString().slice(0, 10)` — o resultado depende da data em que o teste roda e do fuso (UTC).
- linha 5: `request('https://api.minhaloja.com.br')` — depende de um ambiente externo e real.

### C5 — Dados de teste (0/5)
- linha 17: `{ email: 'admin@minhaloja.com.br', password: 'Admin@2024' }` — credencial de administrador escrita no código.
- linha 5: `'https://api.minhaloja.com.br'` — parece ser a URL de produção e está fixa no código.
- linha 24: `sleep(3000)` — número mágico.

### C6 — Manutenibilidade (2/5)
- linhas 25, 34 e 43: `.set('Authorization', 'Bearer ' + token)` — o mesmo trecho está repetido 3 vezes.
- linhas 33 e 43: `'/usuarios/' + idUsuario` — rota montada por concatenação em mais de um lugar.
- Ponto positivo, linha 5: a URL base está em uma única constante (`api`).

### C7 — Cobertura de cenários (0/5)
- linhas 47–50: o único cenário negativo (`login invalido`) está comentado.
- linhas 14–45: só há caminho feliz, sem cenários de limite, sem autenticação, com senha errada ou com campos obrigatórios ausentes.

### C8 — Higiene (0/5)
- linha 30: `it.only` esquecido, o que impede os outros testes de rodar na pipeline.
- linhas 18 e 38: `console.log(res.body);` e `console.log(e);`.
- linhas 47–50: código comentado.

## d. Plano de melhoria

### Prioridade ALTA (afeta a confiança no resultado)

1. **Remover o `it.only` (linha 30).** Hoje só um teste roda, e com dados indefinidos.
2. **Remover o `try/catch` que engole erros (linhas 31–39).** Sem ele, uma asserção que falha faz o teste falhar.
3. **Fortalecer as asserções (linhas 20, 27, 36).** Validar o status exato e o conteúdo do corpo.
   ```js
   expect(res.status).to.equal(200);
   expect(res.body).to.have.property('token').that.is.a('string').and.not.empty;
   ```
4. **Tornar os testes independentes (linhas 6–7, 19, 26).** Obter token e usuário em `beforeEach` ou em helpers, em vez de passar estado entre os `it`.
   ```js
   let token, idUsuario;
   beforeEach(async () => {
     token = await obterToken(credenciais);
     idUsuario = (await api.get('/usuarios/me').set(auth(token))).body.id;
   });
   ```
5. **Eliminar o não determinismo (linhas 24, 35, 44).** Remover o `sleep`, usar um dado fixo ou um id controlado no lugar de `Math.random()` e não comparar com `new Date()`. Validar o formato ou um valor conhecido do fixture.
   ```js
   expect(res.body.criadoEm).to.match(/^\d{4}-\d{2}-\d{2}/);
   ```

### Prioridade MÉDIA

6. **Tirar credenciais e URL do código (linhas 5 e 17).** Usar variáveis de ambiente e um usuário de teste dedicado, fora de produção.
   ```js
   const api = request(process.env.API_BASE_URL);
   const credenciais = { email: process.env.TEST_USER_EMAIL, password: process.env.TEST_USER_PASSWORD };
   ```
7. **Cobrir cenários negativos e de limite (linhas 47–50).** Reativar o teste de login inválido (401) e adicionar: acesso sem token, token inválido, atualização com payload inválido e usuário inexistente (404).
8. **Dar nomes descritivos (linhas 14, 23, 42).** Por exemplo: `'retorna token ao logar com credenciais válidas'`, `'retorna dados do usuário autenticado em /usuarios/me'`.

### Prioridade BAIXA (estilo)

9. **Centralizar o header de autorização (linhas 25, 34, 43)** em um helper, por exemplo `const auth = (t) => ({ Authorization: `Bearer ${t}` });`.
10. **Remover `console.log` (linhas 18 e 38) e o código comentado (linhas 47–50).**
