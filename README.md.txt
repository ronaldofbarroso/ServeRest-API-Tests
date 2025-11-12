# 🧪 Testes de API - ServeRest

Este repositório contém uma coleção de testes de API criada no **Postman** para validar os principais endpoints do ambiente de testes [ServeRest](https://serverest.dev/).

## 🚀 Tecnologias utilizadas
- **Postman** – criação e execução dos testes manuais
- **Newman** – execução automatizada em linha de comando (opcional)
- **Node.js** – necessário apenas se for usar o Newman

---

## 📁 Estrutura do projeto
- `collections/` → coleção principal com requisições
- `environment/` → variáveis de ambiente
- `results/` → relatórios de execução (caso utilize o Newman)

---

## 📋 Endpoints testados

### 🔐 Login
- **POST** `/login` → autenticação do usuário

### 👤 Usuários
- **POST** `/usuarios` → criação de usuário  
- **GET** `/usuarios` → listagem de usuários

### 📦 Produtos
- **GET** `/produtos` → listar produtos  
- **POST** `/produtos` → cadastrar produto  
- **DELETE** `/produtos/:id` → deletar produto

---

## ▶️ Como executar via Newman
Se quiser rodar os testes fora do Postman, instale o [Newman](https://www.npmjs.com/package/newman):

```bash
npm install -g newman
newman run collections/ServeRest.postman_collection.json -e environment/ServeRest.postman_environment.json
