# Visão Geral do Sistema

← [README](../README.md)

---

## O que é

Um marketplace multi-vendor: clientes compram produtos de vendedores cadastrados na plataforma. A plataforma retém uma taxa sobre cada venda e o saldo restante é creditado na carteira do vendedor.

---

## Atores e Responsabilidades

### Cliente (`CUSTOMER`)
- Cria conta e faz login
- Navega no catálogo de produtos
- Adiciona produtos ao carrinho
- Realiza checkout e pagamento
- Acompanha seus pedidos
- Acessa histórico de compras

### Vendedor (`SELLER`)
- Cria conta (que é também uma conta de cliente)
- Cadastra e gerencia seus produtos (preço, estoque, descrição)
- Acompanha pedidos dos seus produtos
- Visualiza saldo na carteira
- Solicita saques da carteira

### Administrador (`ADMIN`)
- Gerencia usuários (suspender, reativar)
- Gerencia categorias de produtos
- Visualiza relatórios da plataforma
- Aprova ou recusa pedidos de saque

---

## Funcionalidades por Módulo

### Autenticação
- Registro de novo usuário
- Login com e-mail e senha
- Geração de access token (JWT) e refresh token
- Renovação de sessão via refresh token
- Logout (invalida refresh token)

### Usuários
- CRUD de perfil
- Upgrade de `CUSTOMER` para `SELLER`
- Suspensão de conta por admin

### Produtos
- CRUD de produto (apenas pelo vendedor dono)
- Upload de imagens
- Categorização
- Controle de estoque
- Filtros e busca paginada

### Carrinho
- Adicionar/remover/atualizar item
- O carrinho persiste no banco (não só no cliente)
- Validação de estoque ao adicionar

### Pedidos
- Criação de pedido a partir do carrinho
- Ciclo de vida: `PENDING → PAID → PROCESSING → SHIPPED → DELIVERED`
- Cancelamento com regras (só antes de `PROCESSING`)
- Pedido pode conter produtos de múltiplos vendedores

### Pagamentos
- Registro do pagamento vinculado ao pedido
- Cálculo da taxa da plataforma (10%)
- Crédito na carteira do vendedor (90% do valor)
- Histórico de transações

### Caixa (Carteira do Vendedor)
- Saldo disponível e bloqueado
- Histórico de créditos e débitos
- Solicitação de saque
- Aprovação de saque por admin

---

## Fluxos Principais

### Fluxo de Compra
```
Cliente navega → adiciona ao carrinho → faz checkout → 
paga → pedido criado → vendedor processa → 
produto enviado → entregue
```

### Fluxo de Pagamento e Caixa
```
Pagamento confirmado → 
  plataforma retém 10% →
  90% creditado na carteira do vendedor (status: BLOCKED) →
  após entrega confirmada → status: AVAILABLE →
  vendedor solicita saque →
  admin aprova → valor debitado da carteira
```

---

## Restrições Importantes

- Um usuário não pode comprar seu próprio produto
- Estoque é decrementado ao confirmar pagamento, não ao adicionar ao carrinho
- Cancelamento devolve estoque e reverte crédito na carteira
- Saque só pode ser feito sobre saldo `AVAILABLE`

---

## Próximos documentos

- [Arquitetura →](architecture.md)
- [Regras de Negócio →](business-rules/index.md)
- [Schema do Banco →](database/schema.md)
