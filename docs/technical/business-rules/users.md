# Regras de Negócio — Usuários

← [Índice](index.md) | [Autenticação](../api/authentication.md)

---

## Cadastro

**RN-U01:** O e-mail deve ser único no sistema. Tentativa de cadastro com e-mail existente retorna `409 Conflict`.

**RN-U02:** A senha deve ter no mínimo 8 caracteres, ao menos 1 letra maiúscula e 1 número.

**RN-U03:** A senha nunca é armazenada em texto puro. Sempre hashear com bcrypt (salt rounds: 12) antes de salvar.

**RN-U04:** Todo novo usuário é criado com `role: CUSTOMER` e `status: ACTIVE`.

**RN-U05:** O campo `name` é obrigatório e deve ter entre 2 e 100 caracteres.

---

## Status de Conta

**RN-U06:** Um usuário com `status: SUSPENDED` não pode fazer login. A mensagem de erro deve ser distinta (para o usuário saber por que não consegue entrar), mas o e-mail/senha podem ser válidos.

**RN-U07:** Somente um ADMIN pode suspender ou reativar uma conta.

**RN-U08:** Um ADMIN não pode suspender outro ADMIN.

**RN-U09:** Um usuário suspenso mantém seus dados, produtos e pedidos históricos intactos. A suspensão é reversível.

---

## Upgrade para Vendedor

**RN-U10:** Um usuário com `role: CUSTOMER` pode solicitar upgrade para `SELLER` via `POST /users/become-seller`.

**RN-U11:** Para virar SELLER, o usuário deve fornecer `store_name` (obrigatório) e `description` (opcional).

**RN-U12:** `store_name` deve ser único no sistema.

**RN-U13:** O upgrade é imediato (sem aprovação de admin neste escopo de estudo). O `role` do usuário muda para `SELLER` e um `seller_profile` é criado.

**RN-U14:** Um usuário já com `role: SELLER` não pode fazer essa requisição novamente.

---

## Atualização de Perfil

**RN-U15:** Um usuário só pode atualizar seu próprio perfil.

**RN-U16:** E-mail não pode ser alterado (simplificação de escopo). Para mudar e-mail, precisaria de verificação — fora do escopo de estudo.

**RN-U17:** Para alterar a senha, o usuário deve fornecer a senha atual para confirmação.

---

## Exclusão de Conta

Fora do escopo deste projeto de estudos. Em produção, implicaria anonimização de dados por LGPD, regras de retenção de pedidos, etc.

---

## Próximos documentos

- [Regras de Produtos →](products.md)
- [Autenticação →](../api/authentication.md)
