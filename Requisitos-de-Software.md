
### ✅ Funcionalidades Mínimas (Requisitos Funcionais – RF)  

- **RF-01:** O sistema deve permitir o **cadastro de usuários** (clientes e lojistas).  
- **RF-02:** O sistema deve permitir o **login de usuários**.  
- **RF-03:** O sistema deve permitir a **recuperação de senha** quando o usuário esquecer sua credencial.  
- **RF-04:** O sistema deve disponibilizar um **catálogo de produtos** para os clientes.  
- **RF-05:** O sistema deve permitir **aplicar filtros** no catálogo (ex: categoria, preço, etc.).  
- **RF-06:** O sistema deve permitir o **gerenciamento do carrinho de compras** (adicionar, remover, alterar quantidade).  
- **RF-07:** O sistema deve permitir que o cliente **faça um pedido** a partir dos itens do carrinho.  
- **RF-08:** O sistema deve permitir a **confirmação do pagamento via PIX simulado**.  
- **RF-09:** O sistema deve permitir que o lojista **acompanhe os pedidos realizados** pelos clientes.  
- **RF-10:** O sistema deve permitir que o lojista **cadastre produtos**.  
- **RF-11:** O sistema deve disponibilizar ao cliente um **histórico de compras**.  

---

### ⚙️ Requisitos Não Funcionais (RNF)  

- **Usabilidade:** navegação fluida e intuitiva.  
- **Desempenho:** o sistema deve carregar páginas e processar requisições em até **5 segundos** em 90% das operações.  
- **Segurança:** proteção de dados e transações, com **timeout de 30s** após 5 tentativas de login.  
- **Escalabilidade:** capacidade de suportar o crescimento no número de usuários e produtos.  

---

### 🛠️ Detalhes de Engenharia e Regras de Negócio  

#### Modelo de Processo de Software  
- Desenvolvimento Incremental  

#### Tecnologias Utilizadas  
- **Frontend:** Next.js (React)  
- **Backend:** Python (FastAPI)  
- **Banco de Dados:** PostgreSQL  

#### Restrições Técnicas  
A plataforma deve usar a stack definida (Next.js, Python, PostgreSQL) e a comunicação entre frontend e backend deve ser via API REST.  

---

### 📑 Regras de Negócio (RN)  

- **RN1:** A plataforma deve permitir a existência de múltiplos vendedores.  
- **RN2:** Cada produto deve estar obrigatoriamente associado a um vendedor.  
- **RN3:** O pagamento deve ser simplificado e rápido, utilizando preferencialmente PIX.  
- **RN4:** O catálogo deve ser organizado por categorias (ex: camisetas, calçados, acessórios).  
- **RN5:** Todos os produtos devem passar por curadoria básica antes da publicação.  

---