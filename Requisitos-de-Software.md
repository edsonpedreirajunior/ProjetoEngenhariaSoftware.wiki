# 🎯 Requisitos e Funcionalidades

## Problema a ser resolvido
Oferecer uma solução digital de baixo custo e com boa usabilidade para lojistas emergentes.

---

## 👥 Usuários Finais
- **Clientes:** interessados em moda que buscam variedade e boas ofertas.  
- **Lojistas e Vendedores:** empreendedores que precisam de uma plataforma para divulgar seus produtos de forma simples.  

---

## ✅ Funcionalidades Mínimas (Requisitos Funcionais - RF)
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
- **Desempenho:** o sistema deve carregar páginas e processar requisições em até **5 segundos** em 90% das operações.  
- **Segurança:** proteção de dados e transações, com **timeout de 30s após 5 tentativas de login**.  
- **Escalabilidade:** capacidade de suportar o crescimento no número de usuários e produtos.  

---

## 🛠️ Detalhes de Engenharia e Regras de Negócio

### Modelo de Processo de Software
- **Desenvolvimento Incremental**

### Tecnologias Utilizadas
- **Frontend:** Next.js (React)  
- **Backend:** Python (FastAPI)  
- **Banco de Dados:** PostgreSQL  

### Restrições Técnicas
A plataforma deve usar a stack definida (Next.js, Python, PostgreSQL) e a comunicação entre frontend e backend deve ser via **API REST**.  

---

## 📌 Regras de Negócio (RN)
- **RN1:** A plataforma deve permitir a existência de múltiplos vendedores.  
- **RN2:** Cada produto deve estar obrigatoriamente associado a um vendedor.  
- **RN3:** O pagamento deve ser simplificado e rápido, utilizando preferencialmente Pix.  
- **RN4:** O catálogo deve ser organizado por categorias (ex.: camisetas, calçados, acessórios).  
- **RN5:** Todos os produtos devem passar por curadoria básica antes da publicação.  
