# Database Schema

> 🇵🇹 Esquema da base de dados do sistema de gestão de merchants, stores e products.  
> 🇬🇧 Database schema for the merchant, store and product management system.

---

## Diagrama de Classes / Class Diagram

```mermaid
classDiagram
    class merchants {
        +uuid id PK
        +uuid user_id FK
        +text email UNIQUE
        +text name NOT NULL
        +timestamptz created_at
    }

    class stores {
        +uuid id PK
        +uuid merchant_id FK
        +text name NOT NULL
        +text phone NOT NULL
        +text street
        +text city
        +text state
        +text zip
        +text timezone
        +boolean is_active
    }

    class products {
        +uuid id PK
        +uuid store_id FK
        +text name NOT NULL
        +text description
        +numeric price
        +boolean is_available
    }

    merchants "1" --> "N" stores : merchant_id
    stores "1" --> "N" products : store_id
```

---

## Tabelas / Tables

### `merchants`

🇵🇹 Representa o utilizador com conta de comerciante. Está ligado ao sistema de autenticação via `user_id`.  
🇬🇧 Represents the merchant account. Linked to the authentication system via `user_id`.

| Coluna / Column | Tipo / Type | Notas / Notes |
|---|---|---|
| `id` | `uuid` | Primary Key, gerado automaticamente / auto-generated |
| `user_id` | `uuid` | FK → `auth.users` |
| `email` | `text` | Único / Unique |
| `name` | `text` | Obrigatório / Required |
| `created_at` | `timestamptz` | Default: `now()` |

---

### `stores`

🇵🇹 Cada merchant pode ter várias lojas. Inclui informação de endereço e timezone para suporte a múltiplas regiões.  
🇬🇧 Each merchant can have multiple stores. Includes address and timezone fields to support multi-region setups.

| Coluna / Column | Tipo / Type | Notas / Notes |
|---|---|---|
| `id` | `uuid` | Primary Key |
| `merchant_id` | `uuid` | FK → `merchants` |
| `name` | `text` | Obrigatório / Required |
| `phone` | `text` | Obrigatório / Required |
| `street` | `text` | Endereço / Address |
| `city` | `text` | Endereço / Address |
| `state` | `text` | Endereço / Address |
| `zip` | `text` | Endereço / Address |
| `timezone` | `text` | Ex: `America/Sao_Paulo` |
| `is_active` | `boolean` | Soft delete |

---

### `products`

🇵🇹 Produtos associados a uma loja. O preço usa `numeric(10,2)` para evitar erros de arredondamento com vírgula flutuante.  
🇬🇧 Products associated with a store. Price uses `numeric(10,2)` to avoid floating point rounding errors.

| Coluna / Column | Tipo / Type | Notas / Notes |
|---|---|---|
| `id` | `uuid` | Primary Key |
| `store_id` | `uuid` | FK → `stores` |
| `name` | `text` | Obrigatório / Required |
| `description` | `text` | Opcional / Optional |
| `price` | `numeric(10,2)` | Não float / Not float |
| `is_available` | `boolean` | Visibilidade / Visibility |

---

## Relações / Relationships

🇵🇹
- Um **merchant** pode ter várias **stores**
- Uma **store** pode ter vários **products**
- O acesso é sempre encadeado: `auth.users → merchants → stores → products`

🇬🇧
- A **merchant** can have multiple **stores**
- A **store** can have multiple **products**
- Access is always chained: `auth.users → merchants → stores → products`

---

## Segurança / Security

🇵🇹 A base de dados usa **Row Level Security (RLS)** para garantir que cada merchant só acede aos seus próprios dados. As políticas são definidas ao nível do Supabase/PostgreSQL e não são visíveis na aplicação.  
🇬🇧 The database uses **Row Level Security (RLS)** to ensure each merchant only accesses their own data. Policies are enforced at the Supabase/PostgreSQL level and are transparent to the application layer.