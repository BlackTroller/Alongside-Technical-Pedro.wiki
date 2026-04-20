# Database Schema v2

> 🇵🇹 Segunda versão do esquema de classes, atualizada para refletir com maior precisão as relações reais da base de dados.  
> 🇬🇧 Second version of the class schema, updated to more accurately reflect the actual database relationships.

---

## Diagrama de Classes / Class Diagram

```mermaid
classDiagram
    class Merchant {
        +UUID id
        +UUID user_id
        +string email
        +string name
        +timestamp created_at
        +create()
        +update()
        +delete()
        +getStores()
    }
    
    class Store {
        +UUID id
        +UUID merchant_id
        +string name
        +string phone
        +string street
        +string city
        +string state
        +string zip
        +string timezone
        +boolean is_active
        +float latitude
        +float longitude
        +timestamp created_at
        +create()
        +update()
        +delete()
        +toggleActive()
        +getProducts()
    }
    
    class Product {
        +UUID id
        +string name
        +string description
        +decimal price
        +boolean is_available
        +timestamp created_at
        +create()
        +update()
        +delete()
        +toggle()
    }
    
    class Store_Product {
        +UUID store_id
        +UUID product_id
    }
    
    Merchant "1" -- "*" Store : has
    Store "*" -- "*" Product : linked through
    Product "1" -- "*" Store_Product : has
    Store "1" -- "*" Store_Product : has
```

---

## O que mudou e porquê / What changed and why

### 🇵🇹 Métodos nas classes

A v1 apenas listava atributos. A v2 acrescenta métodos (`create()`, `update()`, `delete()`, etc.) a cada classe, tornando o diagrama mais próximo de um modelo orientado a objetos real — útil para perceber que operações cada entidade expõe, por exemplo nos Server Actions do Next.js.

### 🇬🇧 Methods on classes

v1 only listed attributes. v2 adds methods (`create()`, `update()`, `delete()`, etc.) to each class, making the diagram closer to a real object-oriented model — useful for understanding what operations each entity exposes, for example in Next.js Server Actions.

---

### 🇵🇹 Tabela de junção `Store_Product` — a mudança mais importante

A principal alteração estrutural foi introduzir a classe `Store_Product`. Na v1, a relação entre `Store` e `Product` era representada como uma simples associação `*` — `*`, o que é concetualmente correto mas **não reflete o que acontece na base de dados**.

Na prática, uma relação muitos-para-muitos em PostgreSQL não existe diretamente: é sempre implementada através de uma **tabela de junção** com as chaves estrangeiras de ambos os lados (`store_id` e `product_id`). Ignorar esta tabela no diagrama esconderia uma parte real do schema e dificultaria a leitura para quem trabalha diretamente com a base de dados.

A `Store_Product` também abre espaço para futuramente adicionar atributos à relação, como por exemplo stock por loja ou preço específico por loja.

### 🇬🇧 Junction table `Store_Product` — the most important change

The main structural change was introducing the `Store_Product` class. In v1, the relationship between `Store` and `Product` was represented as a simple `*` — `*` association, which is conceptually correct but **does not reflect what actually happens in the database**.

In practice, a many-to-many relationship in PostgreSQL does not exist directly: it is always implemented through a **junction table** holding the foreign keys from both sides (`store_id` and `product_id`). Omitting this table from the diagram would hide a real part of the schema and make it harder to read for anyone working directly with the database.

`Store_Product` also leaves room to add relationship-level attributes in the future, such as per-store stock levels or store-specific pricing.

---

### 🇵🇹 Novos campos em `Store`

Foram adicionados `latitude` e `longitude` à `Store`. Estes campos não estavam presentes na v1 mas são necessários para funcionalidades de geolocalização, como ordenação de lojas por proximidade ou integração com mapas.

### 🇬🇧 New fields on `Store`

`latitude` and `longitude` were added to `Store`. These fields were absent in v1 but are needed for geolocation features, such as sorting stores by proximity or map integrations.

---

### 🇵🇹 `store_id` removido de `Product`

Na v1, `Product` tinha um `store_id` direto, o que implicava uma relação 1:N — um produto pertencia a uma única loja. A v2 elimina esse campo e delega a relação para `Store_Product`, permitindo que o mesmo produto esteja associado a várias lojas, o que é a modelação correta para um sistema multi-loja.

### 🇬🇧 `store_id` removed from `Product`

In v1, `Product` had a direct `store_id`, implying a 1:N relationship — a product belonged to a single store. v2 removes that field and delegates the relationship to `Store_Product`, allowing the same product to be associated with multiple stores, which is the correct model for a multi-store system.