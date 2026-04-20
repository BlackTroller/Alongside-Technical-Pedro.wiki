# Entity-Relationship Diagram / Diagrama Entidade-Relação

> 🇵🇹 Esta página descreve o modelo de dados relacional do sistema, incluindo todas as entidades, atributos e relações entre tabelas.  
> 🇬🇧 This page describes the relational data model of the system, including all entities, attributes and relationships between tables.

---

## Diagrama ERD

```mermaid
erDiagram
    MERCHANTS ||--o{ STORES : "has / tem"
    STORES ||--o{ STORE_PRODUCTS : "has / tem"
    PRODUCTS ||--o{ STORE_PRODUCTS : "linked / associado"

    MERCHANTS {
        uuid id PK
        uuid user_id FK "→ auth.users"
        text email "UNIQUE"
        text name "NOT NULL"
        timestamptz created_at "DEFAULT now()"
    }

    STORES {
        uuid id PK
        uuid merchant_id FK "→ merchants"
        text name "NOT NULL"
        text phone "NOT NULL"
        text street
        text city
        text state
        text zip
        text timezone "ex: America/SP"
        boolean is_active "soft delete"
        float latitude
        float longitude
        timestamptz created_at "DEFAULT now()"
    }

    PRODUCTS {
        uuid id PK
        text name "NOT NULL"
        text description "nullable"
        numeric price "numeric(10,2)"
        boolean is_available
        timestamptz created_at "DEFAULT now()"
    }

    STORE_PRODUCTS {
        uuid store_id FK "→ stores"
        uuid product_id FK "→ products"
    }
```

---

## Entidades / Entities

### `MERCHANTS`

🇵🇹  
Representa a conta do comerciante no sistema. É a entidade raiz — todas as outras entidades dependem dela direta ou indiretamente. O campo `user_id` cria a ponte entre o sistema de autenticação (`auth.users` do Supabase) e o modelo de negócio. O `email` é único por merchant e serve também como identificador de contacto.

🇬🇧  
Represents the merchant account in the system. It is the root entity — all other entities depend on it directly or indirectly. The `user_id` field bridges the authentication system (`auth.users` from Supabase) and the business model. The `email` is unique per merchant and also serves as a contact identifier.

---

### `STORES`

🇵🇹  
Representa uma loja física ou virtual pertencente a um merchant. Cada store tem dados de contacto, endereço completo e coordenadas geográficas (`latitude`, `longitude`) para integração com mapas. O campo `timezone` permite suportar lojas em múltiplas regiões com fusos horários diferentes. O campo `is_active` implementa um **soft delete** — a loja não é apagada da base de dados, apenas desativada, preservando o histórico e os produtos associados.

🇬🇧  
Represents a physical or virtual store belonging to a merchant. Each store has contact details, a full address and geographic coordinates (`latitude`, `longitude`) for map integration. The `timezone` field supports stores in multiple regions with different time zones. The `is_active` field implements a **soft delete** — the store is not removed from the database, only deactivated, preserving history and associated products.

---

### `PRODUCTS`

🇵🇹  
Representa um produto do catálogo. Note-se que `PRODUCTS` **não tem `store_id`** — ao contrário de um modelo simples 1:N, um produto pode estar associado a várias lojas. O preço usa `numeric(10,2)` em vez de `float` para evitar erros de arredondamento em operações monetárias. O campo `is_available` controla a visibilidade do produto, funcionando como um toggle de disponibilidade sem eliminar o registo.

🇬🇧  
Represents a product in the catalogue. Note that `PRODUCTS` **has no `store_id`** — unlike a simple 1:N model, a product can be associated with multiple stores. The price uses `numeric(10,2)` instead of `float` to avoid rounding errors in monetary operations. The `is_available` field controls product visibility, acting as an availability toggle without deleting the record.

---

### `STORE_PRODUCTS`

🇵🇹  
Tabela de junção que implementa a relação muitos-para-muitos entre `STORES` e `PRODUCTS`. Em PostgreSQL, relações N:N não existem de forma nativa — são sempre representadas por uma tabela intermédia com as chaves estrangeiras de ambos os lados. A chave primária composta `(store_id, product_id)` garante que a mesma associação não pode ser duplicada. Esta tabela pode ser estendida no futuro com atributos específicos da relação, como stock por loja ou preço diferenciado por loja.

🇬🇧  
Junction table that implements the many-to-many relationship between `STORES` and `PRODUCTS`. In PostgreSQL, N:N relationships do not exist natively — they are always represented by an intermediate table holding the foreign keys from both sides. The composite primary key `(store_id, product_id)` ensures the same association cannot be duplicated. This table can be extended in the future with relationship-specific attributes, such as per-store stock or per-store pricing.

---

## Relações / Relationships

| Relação / Relationship | Cardinalidade / Cardinality | 🇵🇹 Descrição | 🇬🇧 Description |
|---|---|---|---|
| `MERCHANTS` → `STORES` | 1 : N | Um merchant pode ter zero ou mais stores | A merchant can have zero or more stores |
| `STORES` → `STORE_PRODUCTS` | 1 : N | Uma store pode ter zero ou mais associações a produtos | A store can have zero or more product associations |
| `PRODUCTS` → `STORE_PRODUCTS` | 1 : N | Um produto pode estar associado a zero ou mais stores | A product can be associated with zero or more stores |
| `STORES` ↔ `PRODUCTS` | N : N | Relação muitos-para-muitos via `STORE_PRODUCTS` | Many-to-many relationship via `STORE_PRODUCTS` |

---

## Decisões de Design / Design Decisions

### 🇵🇹

- **`uuid` como chave primária** — em vez de `integer` auto-incrementado, o uso de UUIDs gerados com `gen_random_uuid()` evita colisões em ambientes distribuídos e não expõe a sequência de registos a utilizadores externos.
- **`numeric(10,2)` para preços** — tipos de vírgula flutuante (`float`, `double`) introduzem erros de representação binária em operações monetárias. `numeric` garante precisão exata.
- **Soft delete com `is_active`** — eliminar stores permanentemente quebraria referências em `STORE_PRODUCTS` e perderia histórico. A desativação preserva a integridade referencial.
- **Separação de `PRODUCTS` e `STORES`** — um produto não pertence a uma única loja. Esta separação permite reutilizar o mesmo produto em múltiplas lojas sem duplicar dados.

### 🇬🇧

- **`uuid` as primary key** — instead of auto-incremented `integer`, UUIDs generated with `gen_random_uuid()` avoid collisions in distributed environments and do not expose the record sequence to external users.
- **`numeric(10,2)` for prices** — floating point types (`float`, `double`) introduce binary representation errors in monetary operations. `numeric` guarantees exact precision.
- **Soft delete with `is_active`** — permanently deleting stores would break references in `STORE_PRODUCTS` and lose history. Deactivation preserves referential integrity.
- **Separation of `PRODUCTS` and `STORES`** — a product does not belong to a single store. This separation allows the same product to be reused across multiple stores without duplicating data.

---

## Segurança / Security

🇵🇹  
Todas as tabelas têm **Row Level Security (RLS)** ativo. As políticas garantem que um merchant autenticado só consegue ler e escrever os seus próprios dados, mesmo que as queries não incluam filtros explícitos. O `auth.uid()` do Supabase é usado como âncora de segurança em todas as políticas, encadeando `auth.users → merchants → stores → products`.

🇬🇧  
All tables have **Row Level Security (RLS)** enabled. The policies ensure that an authenticated merchant can only read and write their own data, even if queries do not include explicit filters. Supabase's `auth.uid()` is used as the security anchor in all policies, chaining `auth.users → merchants → stores → products`.