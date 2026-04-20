# Sequence Diagrams / Diagramas de Sequência

> 🇵🇹 Esta página descreve o fluxo detalhado de interações entre os componentes do sistema para as operações principais.  
> 🇬🇧 This page describes the detailed interaction flow between system components for the main operations.

---

## Criar Produto / Create Product

```mermaid
sequenceDiagram
    actor U as 👤 Utilizador / User
    participant P as 🖥️ Página Produtos<br/>Products Page
    participant V as ⚙️ Validação Cliente<br/>Client Validation
    participant A as 📤 Server Action<br/>createProduct()
    participant SC as 📡 Supabase Client<br/>(server.ts)
    participant Auth as 🔐 Supabase Auth
    participant DB as 🗄️ PostgreSQL<br/>+ RLS

    U->>P: Aceder /dashboard/products/new
    P-->>U: Renderizar formulário / Render form

    U->>P: Preencher campos (nome, preço, descrição)
    U->>P: Clicar 'Criar Produto' / Click 'Create Product'

    P->>V: Validar campos no cliente
    alt ❌ Campos inválidos / Invalid fields
        V-->>P: Erros de validação
        P-->>U: Mostrar erros inline / Show inline errors
    else ✅ Campos válidos / Valid fields
        V-->>P: OK
        P->>A: createProduct(formData)

        A->>SC: Obter cliente SSR / Get SSR client
        SC->>Auth: Verificar sessão / Verify session
        alt ❌ Sessão inválida / Invalid session
            Auth-->>SC: Unauthorized
            SC-->>A: Erro de autenticação
            A-->>P: Redirect /login
            P-->>U: Redirecionar para login / Redirect to login
        else ✅ Sessão válida / Valid session
            Auth-->>SC: user + merchant_id
            SC-->>A: Cliente autenticado / Authenticated client

            A->>DB: INSERT INTO products (name, price, description, store_id, ...)
            note over DB: RLS verifica merchant_id<br/>RLS checks merchant_id

            alt ❌ Erro na DB / DB Error
                DB-->>A: Error
                A-->>P: Mensagem de erro / Error message
                P-->>U: Mostrar erro de servidor / Show server error
            else ✅ Produto inserido / Product inserted
                DB-->>A: product_id
                A-->>P: Redirect /dashboard/products
                P-->>U: Lista atualizada / Updated list
            end
        end
    end
```

---

### 🇵🇹 Descrição

Este diagrama detalha todas as interações entre os participantes do sistema durante a criação de um produto, desde o momento em que o utilizador acede ao formulário até à confirmação final.

**Validação em duas fases**

O processo começa com uma validação no cliente — campos obrigatórios em falta, preço negativo ou formato inválido são detetados imediatamente sem qualquer chamada ao servidor. Isto reduz latência e melhora a experiência do utilizador. Só após esta validação passar é que a **Server Action `createProduct()`** é invocada.

**Verificação de sessão**

Antes de qualquer operação na base de dados, a Server Action obtém um cliente SSR do Supabase (`server.ts`) e verifica se existe uma sessão ativa. Se a sessão expirou ou for inválida, o utilizador é redirecionado para `/login`. Este passo é crítico para garantir que nenhuma operação de escrita chega à base de dados sem autenticação válida.

**RLS na base de dados**

Mesmo que a sessão seja válida, a base de dados aplica automaticamente as políticas de **Row Level Security (RLS)**. O PostgreSQL verifica se o `merchant_id` associado ao produto pertence ao utilizador autenticado via `auth.uid()`. Isto garante que um merchant nunca consegue criar produtos fora do seu próprio contexto, mesmo que a Server Action seja invocada de forma inesperada.

**Resposta ao utilizador**

Em caso de sucesso, a Server Action emite um redirect para `/dashboard/products`, onde o utilizador vê a lista atualizada com o novo produto. Em caso de erro na base de dados, a mensagem de erro é devolvida à página para ser apresentada inline, sem perda do estado do formulário.

---

### 🇬🇧 Description

This diagram details all interactions between system participants during product creation, from the moment the user accesses the form to the final confirmation.

**Two-phase validation**

The process starts with client-side validation — missing required fields, negative prices or invalid formats are caught immediately without any server call. This reduces latency and improves user experience. Only after this validation passes is the **Server Action `createProduct()`** invoked.

**Session verification**

Before any database operation, the Server Action obtains a Supabase SSR client (`server.ts`) and verifies that an active session exists. If the session has expired or is invalid, the user is redirected to `/login`. This step is critical to ensure no write operation reaches the database without valid authentication.

**RLS at the database level**

Even with a valid session, the database automatically applies **Row Level Security (RLS)** policies. PostgreSQL checks whether the `merchant_id` associated with the product belongs to the authenticated user via `auth.uid()`. This ensures a merchant can never create products outside their own context, even if the Server Action is invoked unexpectedly.

**User response**

On success, the Server Action issues a redirect to `/dashboard/products`, where the user sees the updated list with the new product. On a database error, the error message is returned to the page to be displayed inline, without losing the form state.

---

## Notas Técnicas / Technical Notes

| | 🇵🇹 | 🇬🇧 |
|---|---|---|
| **`server.ts`** | Cliente Supabase para contexto SSR — lê cookies do pedido HTTP para reconstituir a sessão | Supabase client for SSR context — reads HTTP request cookies to reconstruct the session |
| **RLS** | Aplicado automaticamente pelo PostgreSQL em cada `INSERT`, `SELECT`, `UPDATE`, `DELETE` | Automatically enforced by PostgreSQL on every `INSERT`, `SELECT`, `UPDATE`, `DELETE` |
| **Redirect** | Emitido pela Server Action via `next/navigation` — não requer resposta JSON | Issued by the Server Action via `next/navigation` — no JSON response required |
| **Erro inline** | O estado do formulário é preservado em caso de erro, evitando que o utilizador repita o preenchimento | Form state is preserved on error, preventing the user from re-entering data |