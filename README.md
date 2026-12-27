# Desafio Prático de SQL — Base `educacursos`
## [Site Desafio Pratico clique aqui](https://danielkremes.github.io/Desafio_Pratico_2-_SQL/)

Este repositório documenta a resolução do **Desafio Prático de SQL** desenvolvido no **Databricks** (`challenger_02`).

* **Autor:** Daniel Kremes
* **Data:** 27/12/2026
* **Versão:** 1.0
* **Base de dados:** `educacursos` (tabelas: `cursos`, `alunos`, `matriculas`, `aulas`)

---

## Nível Fácil

### Questão 1 — Top 10 cursos por preço
Listar os 10 cursos mais caros da plataforma.

```sql
SELECT
  curso_id,
  titulo,
  preco
FROM educacursos.cursos
ORDER BY preco DESC
LIMIT 10;
```

### Questão 2 — Títulos de aula
Listar os títulos das aulas disponíveis.

```sql
SELECT
  aula_id,
  titulo
FROM educacursos.aulas;
```

### Questão 3 — 5 matrículas mais recentes
Listar as 5 matrículas mais recentes com base na `data_matricula`.

```sql
SELECT
  matricula_id,
  aluno_id,
  curso_id,
  data_matricula,
  status
FROM educacursos.matriculas
ORDER BY data_matricula DESC
LIMIT 5;
```

### Questão 4 — 5 cursos mais caros
Listar os 5 cursos de maior valor.

```sql
SELECT
  curso_id,
  titulo,
  preco
FROM educacursos.cursos
ORDER BY preco DESC
LIMIT 5;
```

### Questão 5 — 5 alunos com cadastro mais recente (por `data_nascimento`)
Listar os 5 alunos ordenados pela data de nascimento mais recente.

```sql
SELECT
  aluno_id,
  nome,
  data_nascimento
FROM educacursos.alunos
ORDER BY data_nascimento DESC
LIMIT 5;
```

### Questão 6 — Cursos da categoria `id = 1`
Filtrar os cursos pertencentes à categoria de ID 1.

```sql
SELECT
  *
FROM educacursos.cursos
WHERE categoria_id = 1;
```

---

## Nível Médio

### Questão 7 — Canais de aquisição distintos
Listar todos os canais de aquisição únicos registrados.

```sql
SELECT DISTINCT
  canal_aquisicao
FROM educacursos.alunos
WHERE canal_aquisicao IS NOT NULL;
```

### Questão 8 — Cursos com preço superior a 400
Listar os cursos com valor acima de R$ 400,00 ordenados do maior para o menor.

```sql
SELECT
  curso_id,
  titulo,
  preco
FROM educacursos.cursos
WHERE preco > 400
ORDER BY preco DESC;
```

### Questão 9 — Alunos *Premium* em `SP` ou `MG`
Filtrar alunos com plano *Premium* residentes em São Paulo (`SP`) ou Minas Gerais (`MG`), normalizando texto.

```sql
SELECT
  aluno_id,
  nome,
  uf,
  plano
FROM educacursos.alunos
WHERE lower(trim(plano)) = 'premium'
  AND upper(trim(uf)) IN ('SP', 'MG');
```

### Questão 10 — Matrículas ativas
Listar todas as matrículas com status ativo.

```sql
SELECT
  matricula_id,
  aluno_id,
  curso_id,
  data_matricula,
  status
FROM educacursos.matriculas
WHERE lower(trim(status)) = 'ativa';
```

### Questão 11 — Cursos com preço entre 300 e 600
Filtrar cursos cuja faixa de preço esteja entre R$ 300,00 e R$ 600,00.

```sql
SELECT
  curso_id,
  titulo,
  preco
FROM educacursos.cursos
WHERE preco BETWEEN 300 AND 600
ORDER BY preco DESC;
```

### Questão 12 — Aulas entre 10 e 20 minutos
Listar as aulas com duração entre 10 e 20 minutos em ordem crescente.

```sql
SELECT
  aula_id,
  titulo,
  duracao_minutos
FROM educacursos.aulas
WHERE duracao_minutos BETWEEN 10 AND 20
ORDER BY duracao_minutos ASC;
```

### Questão 13 — Alunos cujo plano não é *Básico*
Filtrar alunos que possuem planos diferentes de *Básico* (ex.: *Premium*, *VIP*).

```sql
SELECT
  aluno_id,
  nome,
  plano
FROM educacursos.alunos
WHERE lower(trim(plano)) <> 'básico';
```

### Questão 14 — Alunos com `"Ana"` no nome
Buscar alunos cujo nome contenha `"Ana"`, ignorando maiúsculas/minúsculas.

```sql
SELECT
  aluno_id,
  nome
FROM educacursos.alunos
WHERE lower(trim(nome)) LIKE '%ana%';
```

---

## Nível Difícil

### Questão 15 — Alunos sem `data_nascimento`
Identificar registros de alunos com a data de nascimento nula.

```sql
SELECT
  aluno_id,
  nome,
  data_nascimento
FROM educacursos.alunos
WHERE data_nascimento IS NULL;
```

### Questão 16 — Matrículas sem `data_conclusao`
Listar matrículas que ainda não possuem data de conclusão registrada.

```sql
SELECT
  matricula_id,
  aluno_id,
  curso_id,
  status,
  data_conclusao
FROM educacursos.matriculas
WHERE data_conclusao IS NULL;
```

### Questão 17 — Matrículas de 2025 ativas *(Corrigida)*
Filtrar matrículas realizadas no ano de **2025** e que estejam com status **Ativa**.

> **Nota de correção:** Na exportação original, foi usado `data_matricula LIKE '%25%'` sem filtro de `status`. O uso de `YEAR(data_matricula) = 2025` evita falsos positivos (como o dia 25 de outros anos).

```sql
SELECT
  matricula_id,
  aluno_id,
  curso_id,
  data_matricula,
  status
FROM educacursos.matriculas
WHERE YEAR(data_matricula) = 2025
  AND lower(trim(status)) = 'ativa'
ORDER BY data_matricula DESC;
```

---

## Boas Práticas e Observações Técnicas
* **Normalização de texto:** O uso de `lower(trim(...))` evita falhas de filtragem causadas por espaços extras ou diferenças entre maiúsculas e minúsculas.
* **Datas:** Prefira funções de data (`YEAR(...)` ou intervalos `>= '2025-01-01' AND < '2026-01-01'`) em vez de `LIKE` em colunas temporais.
* **Próximos passos sugeridos:** Evoluir o desafio com consultas envolvendo `JOIN` entre `alunos`, `matriculas` e `cursos`, além de agregações com `GROUP BY`.
