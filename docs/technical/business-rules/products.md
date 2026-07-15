# Regras de Negócio — Produtos

← [Índice](index.md)

---

## Criação de Produto

**RN-P01:** Apenas usuários com `role: SELLER` podem criar produtos.

**RN-P02:** O produto é automaticamente vinculado ao `seller_profile` do usuário autenticado. O `seller_id` nunca vem do request body.

**RN-P03:** Campos obrigatórios: `name`, `price`, `stock_quantity`. `category_id` e `description` são opcionais.

**RN-P04:** `price` deve ser maior que 0, com no máximo 2 casas decimais.

**RN-P05:** `stock_quantity` deve ser maior ou igual a 0 (inteiro).

**RN-P06:** Ao criar, `status` é sempre `ACTIVE` se `stock_quantity > 0`, ou `OUT_OF_STOCK` se `stock_quantity = 0`.

---

## Edição de Produto

**RN-P07:** Somente o vendedor dono do produto pode editá-lo. ADMINs também podem.

**RN-P08:** O `seller_id` nunca pode ser alterado após a criação.

**RN-P09:** Ao atualizar `stock_quantity` para 0, o `status` deve mudar automaticamente para `OUT_OF_STOCK`.

**RN-P10:** Ao atualizar `stock_quantity` para > 0 em um produto `OUT_OF_STOCK`, o `status` deve voltar a `ACTIVE`.

**RN-P11:** O vendedor pode manualmente mudar `status` de `ACTIVE` para `INACTIVE` (tirar da vitrine). Não pode mudar de `OUT_OF_STOCK` para `ACTIVE` sem aumentar o estoque.

---

## Exclusão de Produto

**RN-P12:** Produtos com pedidos associados **não podem ser deletados** — apenas marcados como `INACTIVE`.

**RN-P13:** Produtos sem pedidos associados podem ser deletados fisicamente.

---

## Catálogo Público

**RN-P14:** O endpoint público `GET /products` retorna apenas produtos com `status: ACTIVE`.

**RN-P15:** O catálogo suporta os seguintes filtros:
- `category_id` — filtrar por categoria
- `seller_id` — filtrar por loja
- `min_price` / `max_price` — faixa de preço
- `search` — busca por nome (full-text search)

**RN-P16:** Paginação obrigatória no catálogo. Parâmetros: `page` (default: 1) e `limit` (default: 20, máximo: 100).

**RN-P17:** A busca por `search` usa a coluna com índice GIN (`to_tsvector`) para performance.

---

## Imagens

**RN-P18:** Um produto pode ter de 0 a 10 imagens.

**RN-P19:** A imagem com `position: 0` é a imagem principal.

**RN-P20:** Neste projeto de estudos, as imagens são URLs externas (não há upload de arquivo). Em produção, haveria integração com S3 ou similar.

---

## Estoque

**RN-P21:** O estoque só é decrementado na confirmação do pagamento, nunca ao adicionar ao carrinho.

**RN-P22:** Se o estoque chega a 0 após uma venda, o status muda automaticamente para `OUT_OF_STOCK`.

**RN-P23:** Em cancelamentos, o estoque é devolvido ao produto.

**RN-P24:** O decréscimo de estoque deve acontecer dentro de uma transação SQL, junto com a criação do pedido, para evitar overselling (vender mais do que tem).

---

## Próximos documentos

- [Regras de Pedidos →](orders.md)
- [Fase 4 do Guia →](../../learning-guide/phase-4-products.md)
