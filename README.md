# BE-revisaoSQL 🚀🧠

Bem-vindo(a)! Este repositório contém material de revisão e exercícios focados em SQL para backend — queries, exemplos, scripts e dicas para melhorar seu domínio de bancos de dados relacionais. Ideal para quem está estudando SQL, preparando entrevistas ou reforçando conceitos de modelagem e performance. 💾📚

---

## 📂 Estrutura do repositório
- /sql — scripts e queries de exemplo (CREATE, INSERT, SELECT, JOIN, AGGREGATE, etc.)
- /exemplos — consultas práticas e casos de uso
- /docs — anotações e cheatsheets
- README.md — você está aqui 😉

> Observação: a estrutura pode variar conforme a evolução do projeto.

---

## 🔎 O que tem aqui
- Exercícios de SELECT, JOIN, GROUP BY, HAVING e subqueries 🧩
- Exemplos de modelagem (tabelas, chaves, relacionamentos) 🧱
- Dicas de otimização e índices ⚡
- Scripts de seed para facilitar testes 🧪

---

## ⚙️ Pré-requisitos
- Um SGBD relacional (PostgreSQL, MySQL, SQLite, etc.) 🗄️
- Ferramenta para executar scripts SQL (psql, mysql, DBeaver, DataGrip, TablePlus, etc.) 🛠️
- (Opcional) Docker, se você preferir subir um banco rapidamente 🐳

---

## 🏁 Como começar (exemplo rápido)
1. Clone o repositório:
```bash
git clone https://github.com/leandroFilipy/BE-revisaoSQL.git
cd BE-revisaoSQL
```

2. Abra seus arquivos SQL em `sql/` no seu SGBD favorito e execute-os:
```sql
-- exemplo: criar tabela e inserir dados
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100) UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (name, email) VALUES ('Maria', 'maria@example.com');
```

3. Teste queries de revisão:
```sql
-- JOIN e agregação
SELECT u.name, COUNT(o.id) AS total_orders
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.name
ORDER BY total_orders DESC;
```

---

## 🐳 Exemplo rápido com Docker (opcional)
Se quiser rodar um PostgreSQL via Docker:
```bash
docker run --name revisao-sql -e POSTGRES_PASSWORD=senha -p 5432:5432 -d postgres:15
# depois, conecte com psql ou DBeaver e execute os .sql do diretório sql/
```

---

## 💡 Dicas de estudo
- Pratique transformar perguntas do mundo real em queries SQL ✅
- Priorize entender planos de execução (EXPLAIN) para otimizar consultas 🔍
- Revise índices e quando criar/chave primária/estratégias de normalização 🧾
- Faça pequenos projetos (sistema de pedidos, blog, inventário) para exercitar modelagem 🛠️

---

## 🤝 Contribuições
Contribuições são bem-vindas! Abra uma issue ou envie um pull request com:
- Novos exercícios ou resoluções ✔️
- Correções em scripts ✔️
- Cheatsheets e explicações claras ✔️

Siga boas práticas: código limpo, comentários nos scripts e exemplos reproduzíveis. 🙌

---

## 📜 Licença
Sinta-se livre para usar o conteúdo para estudo pessoal. Se quiser reutilizar publicamente, por favor atribua o autor. 📝

---

## 👤 Autor
Leandro Filipy — obrigado por visitar! Se quiser sugerir exercícios ou melhorias, abra uma issue. ✉️

---

Deseja que eu gere exemplos de exercícios/prática para um nível específico (iniciante, intermediário ou avançado)? 🔁😉
