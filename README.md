# Análise de Vendas (AdventureWorks) com SQL e Power BI

Este é um projeto de portfólio de Business Intelligence que analisa o banco de dados AdventureWorks2022 para extrair insights de Clientes e Produtos.

O objetivo principal foi realizar todo o processo de BI: desde a formulação das perguntas de negócio, passando pela extração de dados com SQL, até a criação de um dashboard interativo e profissional no Power BI.

##  dashboards Finais

### Página 1: Resumo de Clientes
![Dashboard de Clientes](printAnalisedeProdutosPB.png)

### Página 2: Análise de Produtos
![Dashboard de Produtos](printResumoClientesPB.png)


## Ferramentas Utilizadas
* **Banco de Dados:** SQL Server Management Studio (SSMS)
* **Linguagem:** T-SQL
* **Visualização:** Power BI Desktop

---

## O Processo

### 1. (SQL)
Em vez de importar tabelas inteiras para o Power BI (o que seria ineficiente), a análise foi feita diretamente no banco. Criei 8 consultas SQL otimizadas para responder perguntas de negócio específicas.

**Destaques do SQL:**
* Uso de `JOINs` complexos para cruzar dados de vendas, produtos e categorias (até 4 tabelas).
* Uso de `CASE WHEN` para tratar dados (ex: unificar nomes de clientes Pessoa Física e Loja).
* Uso de `GROUP BY`, `SUM()` e `COUNT()` para agregar dados de receita e clientes.

**Exemplo de Consulta (Top 20 Clientes):**
```sql
SELECT TOP 20
    CASE
        WHEN c.StoreID IS NOT NULL THEN s.Name
        ELSE p.FirstName + ' ' + p.LastName
    END AS NomeDoCliente,
    SUM(soh.TotalDue) AS ReceitaTotalCliente
FROM
    Sales.SalesOrderHeader AS soh
JOIN
    Sales.Customer AS c ON soh.CustomerID = c.CustomerID
LEFT JOIN
    Sales.Store AS s ON c.StoreID = s.BusinessEntityID
LEFT JOIN
    Person.Person AS p ON c.PersonID = p.BusinessEntityID
GROUP BY
    CASE
        WHEN c.StoreID IS NOT NULL THEN s.Name
        ELSE p.FirstName + ' ' + p.LastName
    END
ORDER BY
    ReceitaTotalCliente DESC;
