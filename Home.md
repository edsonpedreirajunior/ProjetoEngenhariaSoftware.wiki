# 📘 Visão Geral do Projeto

O **BAXEIN WEAR** é um marketplace de moda para a venda de roupas, calçados e acessórios.  
O objetivo é criar uma plataforma acessível e intuitiva que conecta pequenos lojistas e marcas independentes diretamente ao público final, resolvendo a dificuldade que eles enfrentam para vender online.

---

## 🎯 Requisitos e Funcionalidades

**Problema a ser resolvido:** oferecer uma solução digital de baixo custo e com boa usabilidade para lojistas emergentes.  

### Usuários Finais
- **Clientes:** interessados em moda que buscam variedade e boas ofertas.  
- **Lojistas e Vendedores:** empreendedores que precisam de uma plataforma para divulgar seus produtos de forma simples.  

### Funcionalidades Mínimas (Requisitos Funcionais - RF)
- Cadastro e login de usuários (clientes e lojistas).  
- Cadastro de produtos por lojistas.  
- Catálogo com filtros por categorias.  
- Carrinho de compras.  
- Checkout com pagamento via Pix simulado.  
- Perfil de usuário com histórico de compras.  
- Painel para gerenciamento de produtos e pedidos por lojistas.  

---

## ⚙️ Requisitos Não Funcionais (RNF)
- **Usabilidade:** navegação fluida e intuitiva.  
- **Desempenho:** – O sistema deve carregar páginas e processar requisições em até 2 segundos em 90% das operações.  
- **Segurança:** proteção de dados e transações, com timeout de 30s após 5 tentativas de login.  
- **Escalabilidade:** capacidade de suportar o crescimento no número de usuários e produtos.  

---

## 🛠️ Detalhes de Engenharia e Regras de Negócio

**Modelo de Processo de Software:** Desenvolvimento Incremental.  

**Tecnologias Utilizadas:**  
- Frontend: **Next.js (React)**  
- Backend: **Python (FastAPI)**  
- Banco de Dados: **PostgreSQL**  

**Restrições Técnicas:** a plataforma deve usar a stack definida (Next.js, Python, PostgreSQL) e a comunicação entre frontend e backend deve ser via **API REST**.  

### Regras de Negócio (RB)
- Estrutura de multi-vendedores.  
- Cada produto deve ser associado a um vendedor.  
- Pagamento inicial simplificado via Pix.  
- O catálogo é organizado por categorias.  
- Curadoria básica dos produtos para manter a qualidade.  
- A plataforma aplica um timeout de 30 segundos após 5 tentativas de login falhas.  

---

## 👥 Equipe do Projeto
- **Henrique Bassan** – Desenvolvimento / Gerenciamento de Git  
- **Diogo Linna** – Desenvolvimento  
- **João Guilherme Rogante** – Desenvolvimento  
- **Matheo Campanelli de Aquino Esteves** – Desenvolvimento  
- **Edson Pedreira de Oliveira Junior** – Desenvolvimento  
