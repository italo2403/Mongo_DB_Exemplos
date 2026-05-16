<div align="center">

<img src="https://www.svgrepo.com/show/331488/mongodb.svg" alt="MongoDB Logo" width="100"/>

# MongoDB — Guia de Referência Prática

*Material de estudo com os principais comandos do MongoDB, do básico ao intermediário.*

![MongoDB](https://img.shields.io/badge/MongoDB-7.0-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow?style=flat-square)
![Licença](https://img.shields.io/badge/Licença-MIT-blue?style=flat-square)

</div>

---

## 📋 Índice

1. [Sobre o Projeto](#-sobre-o-projeto)
2. [Conceitos Fundamentais](#-conceitos-fundamentais)
3. [Gerenciando Bancos e Coleções](#-gerenciando-bancos-e-coleções)
4. [Inserindo Documentos](#-inserindo-documentos)
5. [Consultando Documentos](#-consultando-documentos)
6. [Operadores](#-operadores)
7. [Atualizando Documentos](#-atualizando-documentos)
8. [Removendo Documentos](#-removendo-documentos)
9. [Ordenação, Paginação e Contagem](#-ordenação-paginação-e-contagem)
10. [Arrays e Documentos Embutidos](#-arrays-e-documentos-embutidos)
11. [Operações Destrutivas](#-operações-destrutivas)
12. [Exercício Prático](#-exercício-prático)
13. [Arquivos do Repositório](#-arquivos-do-repositório)
14. [Referências](#-referências)

---

## 📌 Sobre o Projeto

Este repositório reúne exemplos práticos dos principais comandos do **MongoDB**, organizados de forma progressiva para facilitar o aprendizado. Todo o material usa um banco fictício chamado `escola` com a coleção `alunos`, tornando os exemplos consistentes e fáceis de acompanhar.

> Este material foi produzido como parte dos estudos de **Banco de Dados NoSQL**.

---

## 💡 Conceitos Fundamentais

O MongoDB é um banco de dados **orientado a documentos**. Em vez de tabelas e linhas, ele usa **coleções** e **documentos** no formato JSON/BSON.

| Conceito MongoDB | Equivalente SQL | Descrição |
|:---|:---|:---|
| `Database` | Database | Conjunto de coleções |
| `Collection` | Table (tabela) | Grupo de documentos |
| `Document` | Row (linha) | Um registro individual |
| `Field` | Column (coluna) | Um campo do documento |

**Exemplo de documento:**

```json
{
  "_id": ObjectId("..."),
  "nome": "Carlos",
  "idade": 20,
  "curso": "ADS",
  "ativo": true
}
```

> 💬 Diferente de bancos relacionais, não há esquema fixo. Documentos da mesma coleção podem ter campos distintos, e novos campos podem ser adicionados a qualquer momento.

---

## 🗄️ Gerenciando Bancos e Coleções

```js
show dbs                            // Lista todos os bancos existentes
use escola                          // Cria ou acessa o banco "escola"
db                                  // Exibe o banco em uso

show collections                    // Lista as coleções do banco atual
db.createCollection("alunos")       // Cria a coleção "alunos"
```

> ⚠️ O banco só aparece no `show dbs` após a inserção de ao menos um documento.

---

## ✏️ Inserindo Documentos

```js
// Inserir um único documento
db.alunos.insertOne({
  nome: "Carlos",
  idade: 20,
  curso: "ADS"
})

// Inserir vários documentos de uma vez
db.alunos.insertMany([
  { nome: "Ana",     idade: 21, curso: "SI"  },
  { nome: "Pedro",   idade: 19, curso: "ADS" },
  { nome: "Lucas",   idade: 22, curso: "EC"  },
  { nome: "Marina",  idade: 20, curso: "SI"  },
  { nome: "Juliana", idade: 23, curso: "ADS" }
])
```

> 💬 O campo `_id` é gerado automaticamente pelo MongoDB (tipo `ObjectId`) caso não seja informado.

---

## 🔍 Consultando Documentos

```js
db.alunos.find()                        // Retorna todos os documentos
db.alunos.find().pretty()               // Retorna com formatação indentada
db.alunos.findOne()                     // Retorna apenas o primeiro documento
db.alunos.findOne({ curso: "ADS" })     // Primeiro documento que atende o filtro

// Filtro por campo
db.alunos.find({ nome: "Carlos" })

// Filtro com múltiplas condições (equivale a AND implícito)
db.alunos.find({ curso: "ADS", idade: 20 })
```

### Projeção de Campos

Controla quais campos aparecem no resultado: `1` para incluir, `0` para excluir.

```js
// Exibir apenas nome e curso
db.alunos.find({}, { nome: 1, curso: 1 })

// Exibir nome e curso, sem o _id
db.alunos.find({}, { _id: 0, nome: 1, curso: 1 })

// Ocultar apenas a idade
db.alunos.find({}, { idade: 0 })
```

---

## ⚙️ Operadores

### Comparação

| Operador | Significado       | Exemplo |
|:---:|:---|:---|
| `$gt`  | Maior que         | `{ idade: { $gt: 18 } }` |
| `$gte` | Maior ou igual a  | `{ idade: { $gte: 20 } }` |
| `$lt`  | Menor que         | `{ idade: { $lt: 21 } }` |
| `$lte` | Menor ou igual a  | `{ idade: { $lte: 20 } }` |
| `$ne`  | Diferente de      | `{ curso: { $ne: "ADS" } }` |

```js
// Alunos com mais de 20 anos
db.alunos.find({ idade: { $gt: 20 } })

// Alunos com idade entre 19 e 22 (inclusive)
db.alunos.find({ idade: { $gte: 19, $lte: 22 } })

// Alunos que NÃO fazem ADS
db.alunos.find({ curso: { $ne: "ADS" } })
```

### Lógicos

```js
// $or — retorna documentos que atendem ao menos uma condição
db.alunos.find({
  $or: [{ curso: "ADS" }, { idade: { $lt: 20 } }]
})

// $and — explícito (útil quando o mesmo campo tem dois filtros)
db.alunos.find({
  $and: [{ idade: { $gte: 19 } }, { idade: { $lte: 21 } }]
})

// $not — nega o operador
db.alunos.find({ idade: { $not: { $gt: 21 } } })
```

### $in e $nin

```js
// Buscar cursos dentro de uma lista
db.alunos.find({ curso: { $in: ["ADS", "SI"] } })

// Excluir cursos de uma lista
db.alunos.find({ curso: { $nin: ["EC"] } })
```

---

## 🔄 Atualizando Documentos

| Operador  | O que faz |
|:---:|:---|
| `$set`    | Define ou atualiza o valor de um campo |
| `$unset`  | Remove um campo do documento |
| `$inc`    | Incrementa ou decrementa um número |
| `$rename` | Renomeia um campo |

```js
// Atualizar um campo (primeiro documento encontrado)
db.alunos.updateOne(
  { nome: "Carlos" },
  { $set: { idade: 25 } }
)

// Adicionar um campo a todos os documentos
db.alunos.updateMany(
  {},
  { $set: { ativo: true } }
)

// Incrementar (+1) ou decrementar (-1)
db.alunos.updateOne({ nome: "Ana" },   { $inc: { idade:  1 } })
db.alunos.updateOne({ nome: "Pedro" }, { $inc: { idade: -1 } })

// Remover um campo
db.alunos.updateMany({}, { $unset: { ativo: "" } })

// Renomear um campo
db.alunos.updateMany({}, { $rename: { "curso": "graduacao" } })
```

---

## 🗑️ Removendo Documentos

```js
// Remover o primeiro documento que corresponde ao filtro
db.alunos.deleteOne({ nome: "Pedro" })

// Remover todos os documentos que correspondem ao filtro
db.alunos.deleteMany({ curso: "ADS" })

// Remover TODOS os documentos (a coleção continua existindo)
db.alunos.deleteMany({})
```

> ⚠️ `deleteMany({})` é irreversível. Use com cuidado.

---

## 📊 Ordenação, Paginação e Contagem

```js
// Ordenar crescente (1) ou decrescente (-1)
db.alunos.find().sort({ idade: 1 })
db.alunos.find().sort({ idade: -1 })

// Ordenar por múltiplos campos
db.alunos.find().sort({ curso: 1, idade: -1 })

// Limitar resultados
db.alunos.find().limit(3)

// Pular documentos (útil para paginação)
db.alunos.find().skip(3).limit(3)   // Página 2, 3 itens por página

// Contar documentos
db.alunos.countDocuments()
db.alunos.countDocuments({ curso: "ADS" })  // Com filtro
```

---

## 🗂️ Arrays e Documentos Embutidos

```js
// Documento com array
db.alunos.insertOne({
  nome: "Lucas",
  telefones: ["99999-9999", "88888-8888"]
})

// Buscar por valor dentro do array
db.alunos.find({ telefones: "99999-9999" })

// Array deve conter TODOS os valores informados
db.alunos.find({ telefones: { $all: ["99999-9999", "88888-8888"] } })

// Adicionar elemento ao array
db.alunos.updateOne({ nome: "Lucas" }, { $push: { telefones: "77777-7777" } })

// Remover elemento do array
db.alunos.updateOne({ nome: "Lucas" }, { $pull: { telefones: "88888-8888" } })

// Documento com subdocumento (objeto embutido)
db.alunos.insertOne({
  nome: "Marina",
  endereco: { rua: "Rua A", numero: 100, cidade: "Recife" }
})

// Buscar por campo de subdocumento (notação de ponto entre aspas)
db.alunos.find({ "endereco.cidade": "Recife" })
```

---

## 💣 Operações Destrutivas

```js
db.alunos.drop()     // Remove a coleção inteira (documentos + estrutura)
db.dropDatabase()    // Remove o banco de dados atual
```

> ⚠️ Essas operações são **permanentes** e não podem ser desfeitas.

---

## 🏋️ Exercício Prático

Coloque em prática o que aprendeu seguindo os passos abaixo:

```js
// 1. Acessar o banco
use escola

// 2. Criar a coleção
db.createCollection("alunos")

// 3. Inserir 5 alunos
db.alunos.insertMany([
  { nome: "Alice",   idade: 20, curso: "ADS" },
  { nome: "Bruno",   idade: 22, curso: "SI"  },
  { nome: "Camila",  idade: 19, curso: "EC"  },
  { nome: "Diego",   idade: 21, curso: "ADS" },
  { nome: "Eduarda", idade: 23, curso: "SI"  }
])

// 4. Buscar todos
db.alunos.find()

// 5. Filtrar alunos do curso ADS com mais de 20 anos
db.alunos.find({ curso: "ADS", idade: { $gt: 20 } })

// 6. Atualizar a idade de um aluno
db.alunos.updateOne({ nome: "Alice" }, { $set: { idade: 21 } })

// 7. Adicionar campo "ativo" para todos
db.alunos.updateMany({}, { $set: { ativo: true } })

// 8. Deletar um aluno
db.alunos.deleteOne({ nome: "Diego" })

// 9. Listar por idade decrescente, exibindo só nome e idade
db.alunos.find({}, { _id: 0, nome: 1, idade: 1 }).sort({ idade: -1 })

// 10. Contar alunos restantes
db.alunos.countDocuments()
```

---

## 📂 Arquivos do Repositório

| Arquivo | Descrição |
|:---|:---|
| `MongoDB_Exemplos.md` | Lista original de comandos com exemplos |
| `MongoDB_Developer_Blueprint.pptx` | Apresentação de slides sobre MongoDB |
| `README.md` | Este guia de referência |

---

## 🔗 Referências

- [Documentação oficial do MongoDB](https://www.mongodb.com/docs/)
- [MongoDB University — cursos gratuitos](https://learn.mongodb.com/)
- [MongoDB Playground — teste no navegador](https://mongoplayground.net/)

---

<div align="center">
  <sub>Feito com 📖 para fins acadêmicos</sub>
</div>
