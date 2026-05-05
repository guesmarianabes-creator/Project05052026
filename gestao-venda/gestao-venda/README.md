# Gestao Venda - APIs Spring Boot + H2

Projeto composto por duas APIs REST independentes:

## Estrutura

```
gestao-venda/
├── api-funcionario/   -> porta 8081
└── api-venda/         -> porta 8082
```

---

## API Funcionario (porta 8081)

### Endpoints

| Metodo | URL                      | Descricao              |
|--------|--------------------------|------------------------|
| GET    | /funcionarios            | Lista todos            |
| GET    | /funcionarios/{id}       | Busca por ID           |
| POST   | /funcionarios            | Cadastra funcionario   |
| PUT    | /funcionarios/{id}       | Atualiza funcionario   |
| DELETE | /funcionarios/{id}       | Remove funcionario     |

### Exemplo POST /funcionarios
```json
{
  "nome": "Joao Silva",
  "telefone": "16999990000",
  "email": "joao@email.com",
  "endereco": "Rua A, 123",
  "cidade": "Araraquara",
  "salario": 3500.00,
  "dataNasc": "1990-05-15",
  "dataCadas": "2024-01-10"
}
```

---

## API Venda (porta 8082)

### Regra de Negocio
O campo `valorTotalVenda` e calculado automaticamente:
> `valorTotalVenda = valorProduto * qtd`

Nao e necessario informar `valorTotalVenda` na requisicao.

### Endpoints

| Metodo | URL              | Descricao       |
|--------|------------------|-----------------|
| GET    | /vendas          | Lista todas     |
| GET    | /vendas/{id}     | Busca por ID    |
| POST   | /vendas          | Cadastra venda  |
| PUT    | /vendas/{id}     | Atualiza venda  |
| DELETE | /vendas/{id}     | Remove venda    |

### Exemplo POST /vendas
```json
{
  "descricao": "Venda de notebook",
  "dataVenda": "2024-05-05",
  "nomeProduto": "Notebook Dell",
  "valorProduto": 2500.00,
  "qtd": 2
}
```
Resposta: `valorTotalVenda` sera 5000.00 automaticamente.

---

## Como executar

### API Funcionario
```bash
cd api-funcionario
./mvnw spring-boot:run
```

### API Venda
```bash
cd api-venda
./mvnw spring-boot:run
```

---

## Console H2

- API Funcionario: http://localhost:8081/h2-console  (JDBC URL: `jdbc:h2:mem:funcionariodb`)
- API Venda:        http://localhost:8082/h2-console  (JDBC URL: `jdbc:h2:mem:vendadb`)

## Swagger UI

- API Funcionario: http://localhost:8081/swagger-ui.html
- API Venda:        http://localhost:8082/swagger-ui.html
