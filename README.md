# 🛒 Projeto E-commerce - Modelo Conceitual

Bem-vindo(a) ao meu projeto de **E-commerce**, onde você poderá visualizar um **diagrama conceitual completo**, pensado para registrar clientes, produtos, pedidos e pagamentos de forma organizada e funcional.

Este projeto foi criado para demonstrar a modelagem de dados de um sistema de E-commerce, desde a **criação de contas** até a **gestão de pedidos e entregas**, incluindo múltiplas formas de pagamento e rastreio de entregas.

---

## 🎯 Objetivo do Projeto

O objetivo deste projeto é:

1. **Mapear o fluxo de um E-commerce** de forma clara e visual.  
2. **Criar um modelo conceitual** que represente clientes, contas, pedidos, produtos e pagamentos.  
3. **Preparar uma base de dados inicial** que pode ser utilizada para implementação prática.  
4. Adicional: Ajudar iniciantes a **entenderem a estrutura de um banco de dados** de E-commerce.  

---

## 🗂️ Estrutura do Modelo

O modelo inclui as seguintes entidades:

### 1️⃣ Cliente
- Representa uma pessoa ou empresa que possui uma conta no E-commerce.  
- Pode ser **Pessoa Física (PF)** ou **Pessoa Jurídica (PJ)**.  
- Campos principais:
  - `ID_Cliente`: Identificador único.
  - `Nome` e `Email`.
  - `Tipo`: PF ou PJ.
  - `CPF` (só PF) ou `CNPJ` (só PJ).
  - `Telefone` e `Data_Cadastro`.

### 2️⃣ Conta
- Cada cliente possui **uma conta** para realizar pedidos.  
- Campos principais:
  - `ID_Conta`
  - `FK_Cliente` (relaciona a conta ao cliente)
  - `Data_Criacao`
  - `Status` (Ativa, Suspensa, Inativa)

### 3️⃣ Pedido
- Representa cada compra feita pelo cliente.  
- Campos principais:
  - `ID_Pedido`
  - `FK_Conta`
  - `Data_Pedido`
  - `Status_Entrega` (Pendente, Em trânsito, Entregue)
  - `Codigo_Rastreio`
  - `Valor_Total`

### 4️⃣ Pagamento
- Cada conta pode ter **múltiplos métodos de pagamento**.  
- Campos principais:
  - `ID_Pagamento`
  - `FK_Conta`
  - `Tipo_Pagamento` (Cartão, Boleto, Pix, etc.)
  - `Detalhes`
  - `Status` (Pago, Pendente, Cancelado)
  - `Data_Vencimento`

### 5️⃣ Produto
- Armazena as informações de cada produto disponível no E-commerce.  
- Campos principais:
  - `ID_Produto`
  - `Nome` e `Descricao`
  - `Preco`
  - `Estoque`
  - `Categoria`

### 6️⃣ Pedido_Produto
- Tabela associativa que liga **pedidos aos produtos**, permitindo múltiplos produtos por pedido.  
- Campos principais:
  - `FK_Pedido` e `FK_Produto`
  - `Quantidade`

---

## 🔗 Como visualizar o diagrama

Para facilitar ainda mais, você pode acessar o **diagrama interativo** diretamente no dbdiagram.io e explorar todas as tabelas e relacionamentos de forma visual:

> 🌟 Clique aqui para ver o diagrama: [📊 Diagrama E-commerce Interativo](https://dbdiagram.io/d/Diagrama_E-com_Dio-68ba5b8861a46d388e8fa831)  

Dica: ao abrir, você pode **clicar nas tabelas** e ver todos os campos, chaves primárias (PK) e estrangeiras (FK) de cada entidade.

---

## 🧩 Por que esse modelo é útil?

1. Facilita o **entendimento do fluxo de dados** em um E-commerce.  
2. Permite criar **bancos de dados reais** usando SQL.  
3. Serve como base para projetos de **sistemas de vendas online**.  
4. Ajuda iniciantes a **visualizar a ligação entre tabelas** (relacionamentos).  

---

## 💡 Dica de Exploração

Mesmo que você seja iniciante:

1. Comece olhando a tabela **Cliente** e veja como se relaciona com **Conta**.  
2. Observe que **Conta → Pedido → Pedido_Produto → Produto**, formando o ciclo de vendas.  
3. Experimente **clicar nas FKs** no dbdiagram.io para entender como as tabelas se conectam.  

---

## 🎨 Considerações finais

Esse projeto é uma **porta de entrada** para quem quer entender modelagem de dados de E-commerce de forma prática e visual que eu acabei de fazer pela Dio. (eu super recomendo a Dio)
Com ele, você consegue visualizar o **fluxo de informações**, entender **relacionamentos e regras de negócio**, e ainda preparar o terreno para **implementações reais em SQL ou sistemas web**.

---

**Bora explorar o diagrama e mergulhar no mundo dos dados de E-commerce! 🚀**
