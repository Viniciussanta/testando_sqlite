# 📦 Gerenciador de Produtos com SQLite e Python

Este projeto é um sistema de **CRUD (Create, Read, Update, Delete)** simples e eficiente desenvolvido em Python, utilizando o banco de dados nativo **SQLite**.

O objetivo foi aplicar conceitos fundamentais de manipulação de banco de dados, tratamento de exceções e boas práticas de código limpo.

## 🚀 Funcionalidades

O sistema permite gerenciar uma tabela de produtos com as seguintes operações:

* **Inserir Produto:** Adiciona novos itens ao banco (com validação de unicidade).
* **Listar Produto Específico:** Busca detalhes de um produto pelo nome.
* **Atualizar Preço:** Modifica o valor de um produto existente.
* **Deletar Produto:** Remove registros do banco de dados.
* **Listar Todos:** Exibe o catálogo completo de produtos cadastrados.

## 🛠️ Tecnologias e Conceitos Aplicados

* **Python 3**
* **SQLite3** (Banco de dados relacional leve)
* **SQL Injection Prevention:** Uso de *placeholders* (`?`) nas queries para garantir a segurança dos dados.
* **Tratamento de Erros:** Blocos `try/except` para capturar falhas de integridade (ex: duplicidade de nomes) e erros de conexão.
* **Clean Output:** Uso do operador de desempacotamento (`*`) para exibir tuplas de forma limpa no terminal.

## 📋 Pré-requisitos

Você precisa ter o **Python 3** instalado em sua máquina. Nenhuma biblioteca externa é necessária, pois o `sqlite3` é nativo.

## ▶️ Como Executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/Viniciussanta/NOME-DO-SEU-REPO.git](https://github.com/Viniciussanta/NOME-DO-SEU-REPO.git)
