# 📘 Projeto: BAXEIN WEAR – Marketplace de Moda  

## Visão Geral  
O **BAXEIN WEAR** é um marketplace de moda que conecta pequenos lojistas e marcas independentes diretamente ao público final.  
Nosso objetivo é oferecer uma solução digital acessível, simples de usar e com foco na experiência do usuário.  

**Problema:** lojistas emergentes têm dificuldade para vender online devido a custos altos e barreiras técnicas.  
**Objetivo:** criar uma plataforma intuitiva, escalável e segura para vendas online de roupas, calçados e acessórios.  

---

## 👥 Stakeholders  
- **Clientes** → compram produtos de moda e buscam variedade/ofertas.  
- **Lojistas/Vendedores** → cadastram produtos e gerenciam pedidos.  
- **Equipe de Desenvolvimento** → Henrique Bassan, Diogo Linna, João Guilherme Rogante, Matheo Campanelli, Edson Pedreira.  
- **Professor/Orientador** → responsável pela validação acadêmica do projeto.  

---

## ✅ Requisitos Funcionais (RF)  
- **RF-01**: Permitir cadastro/login de usuários (cliente e lojista).  
- **RF-02**: Permitir que o lojista gerencie produtos.  
- **RF-03**: Autenticar usuários (login) e permitir recuperação de senha.  
- **RF-04**: Permitir que o lojista gerencie pedidos.  
- **RF-05**: Exibir catálogo de produtos ao cliente.  
- **RF-06**: Disponibilizar filtros de busca no catálogo.  
- **RF-07**: Permitir que o cliente gerencie o carrinho de compras.  
- **RF-08**: Exibir perfil do usuário com histórico de compras.  

---

## ⚙️ Requisitos Não Funcionais (RNF)  
- **RNF-01 (Usabilidade)**: Navegação fluida e intuitiva.  
- **RNF-02 (Desempenho)**: Resposta em até 2 segundos em 90% das requisições.  
- **RNF-03 (Segurança)**: Senhas criptografadas + bloqueio após 5 tentativas de login.  
- **RNF-04 (Escalabilidade)**: Suporte ao crescimento de usuários/produtos.  
- **RNF-05 (Portabilidade)**: Implantação via Docker.  
- **RNF-06 (Confiabilidade)**: Disponibilidade mínima de 99,5%.  
- **RNF-07 (Compatibilidade)**: Suporte a diferentes navegadores e dispositivos.  

---

## 🔒 Restrições Técnicas (RT)  
- **RT-01**: Frontend deve ser desenvolvido em **Next.js (React)**.  
- **RT-02**: Backend deve ser em **Python (FastAPI)**.  
- **RT-03**: Banco de dados deve ser **PostgreSQL**.  
- **RT-04**: Comunicação via **API REST**.  
- **RT-05**: Arquitetura baseada em **microsserviços**.  
- **RT-06**: Pagamento via **PIX simulado**.  

---

## 📏 Regras de Negócio (RB)  
- **RB-01**: Cada produto deve estar vinculado a um lojista.  
- **RB-02**: O catálogo deve ser organizado por categorias.  
- **RB-03**: Produtos devem passar por curadoria antes de publicação.  
- **RB-04**: Checkout apenas via PIX simulado.  
- **RB-05**: Após 5 tentativas de login falhas, aplicar bloqueio temporário de 30s.  

---

