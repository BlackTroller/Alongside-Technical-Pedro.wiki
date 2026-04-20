# Use Cases / Casos de Uso

> 🇵🇹 Esta página descreve os casos de uso do sistema, organizados por domínio funcional.  
> 🇬🇧 This page describes the system use cases, organized by functional domain.

---

## Diagrama de Casos de Uso / Use Case Diagram

```mermaid
flowchart LR
    Merchant(["👤 Merchant"])

    subgraph Auth["🔐 Autenticação / Authentication"]
        A1(["Login"])
        A2(["Logout"])
        A3(["Signup"])
        A4(["Ver Perfil / View Profile"])
        A5(["Editar Perfil / Edit Profile"])
    end

    subgraph Stores["🏪 Gestão de Lojas / Store Management"]
        S1(["Ver Lojas / View Stores"])
        S2(["Criar Loja / Create Store"])
        S3(["Editar Loja / Edit Store"])
        S4(["Eliminar Loja / Delete Store"])
        S5(["Ativar / Desativar\nActivate / Deactivate"])
    end

    subgraph Products["📦 Gestão de Produtos / Product Management"]
        P1(["Ver Produtos / View Products"])
        P2(["Criar Produto / Create Product"])
        P3(["Editar Produto / Edit Product"])
        P4(["Eliminar Produto / Delete Product"])
        P5(["Vincular a Loja / Link to Store"])
    end

    Merchant --> A1
    Merchant --> A2
    Merchant --> A3
    Merchant --> A4
    Merchant --> A5

    Merchant --> S1
    Merchant --> S2
    Merchant --> S3
    Merchant --> S4
    Merchant --> S5

    Merchant --> P1
    Merchant --> P2
    Merchant --> P3
    Merchant --> P4
    Merchant --> P5

    A3 -.->|"«include»"| A1
    S2 -.->|"«include»"| A1
    P2 -.->|"«include»"| A1
    P5 -.->|"«include»"| S1
```

---

## Ator / Actor

### Merchant

🇵🇹 O único ator do sistema é o **Merchant** — um utilizador autenticado com conta de comerciante. Todas as operações disponíveis no sistema requerem autenticação prévia. Não existem utilizadores anónimos nem papéis de administrador nesta versão.

🇬🇧 The only actor in the system is the **Merchant** — an authenticated user with a merchant account. All operations available in the system require prior authentication. There are no anonymous users or admin roles in this version.

---

## Domínios Funcionais / Functional Domains

### 🔐 Autenticação / Authentication

🇵🇹  
Cobre o ciclo de vida da sessão do utilizador. O **Signup** cria uma nova conta e redireciona automaticamente para **Login**. O **Login** é um pré-requisito implícito para todas as restantes operações do sistema — representado no diagrama com relações `«include»`. O merchant pode ainda consultar e editar o seu perfil, incluindo avatar e dados pessoais.

🇬🇧  
Covers the user session lifecycle. **Signup** creates a new account and automatically redirects to **Login**. **Login** is an implicit prerequisite for all other system operations — represented in the diagram with `«include»` relationships. The merchant can also view and edit their profile, including avatar and personal details.

---

### 🏪 Gestão de Lojas / Store Management

🇵🇹  
O merchant pode gerir as suas lojas de forma completa. A criação de uma loja requer autenticação ativa (`«include»` → Login). A operação de **Ativar/Desativar** funciona como um soft delete — a loja não é eliminada da base de dados, apenas fica invisível para operações públicas. A **Eliminação** é uma operação permanente e irreversível.

🇬🇧  
The merchant can fully manage their stores. Creating a store requires an active session (`«include»` → Login). The **Activate/Deactivate** operation acts as a soft delete — the store is not removed from the database, it simply becomes invisible to public operations. **Deletion** is a permanent and irreversible operation.

---

### 📦 Gestão de Produtos / Product Management

🇵🇹  
Os produtos são geridos de forma independente das lojas, mas podem ser vinculados a uma ou mais lojas através da operação **Vincular a Loja**, que depende de existirem lojas criadas (`«include»` → Ver Lojas). Esta separação reflete a relação muitos-para-muitos entre `Product` e `Store` via tabela de junção `Store_Product`, descrita no diagrama de classes.

🇬🇧  
Products are managed independently of stores, but can be linked to one or more stores through the **Link to Store** operation, which depends on existing stores being available (`«include»` → View Stores). This separation reflects the many-to-many relationship between `Product` and `Store` via the `Store_Product` junction table, described in the class diagram.

---

## Relações / Relationships

| Relação / Relation | Tipo / Type | Descrição / Description |
|---|---|---|
| `Signup` → `Login` | `«include»` | 🇵🇹 O registo implica autenticação imediata / 🇬🇧 Registration implies immediate login |
| `Criar Loja` → `Login` | `«include»` | 🇵🇹 Requer sessão ativa / 🇬🇧 Requires active session |
| `Criar Produto` → `Login` | `«include»` | 🇵🇹 Requer sessão ativa / 🇬🇧 Requires active session |
| `Vincular a Loja` → `Ver Lojas` | `«include»` | 🇵🇹 Requer lojas existentes / 🇬🇧 Requires existing stores |