# Component Diagram / Diagrama de Componentes

> 🇵🇹 Esta página descreve a estrutura interna dos componentes do projeto e as suas dependências.  
> 🇬🇧 This page describes the internal component structure of the project and its dependencies.

---

## Diagrama de Componentes / Component Diagram

```mermaid
flowchart BT

    subgraph Supabase["☁️ Supabase Cloud"]
        DB[("PostgreSQL\nDatabase")]
        Auth["🔐 Auth Service"]
        Storage["🗄️ Storage Service"]
    end

    subgraph SupabaseClient["📡 Supabase Client Layer"]
        SC1["lib/supabase/client.ts\n(Browser)"]
        SC2["lib/supabase/server.ts\n(SSR / Server Actions)"]
    end

    subgraph Server["⚙️ Server — Next.js"]
        subgraph Actions["Server Actions"]
            A1["login"]
            A2["logout"]
            A3["signup"]
            A4["createStore"]
            A5["createProduct"]
        end

        subgraph API["API Routes"]
            R1["/api/user"]
            R2["/api/stores"]
            R3["/api/products"]
            R4["/api/profile"]
        end
    end

    subgraph Frontend["🖥️ Frontend — Next.js App Router"]
        subgraph Hooks["Hooks & Utils"]
            H1["useTranslations\n(next-intl)"]
            H2["lib/utils"]
            H3["i18n/messages\n(pt / en)"]
        end

        subgraph Components["Components"]
            direction TB
            C1["Stores/MapView"]
            C2["Stores/MapSelector"]
            C3["ui/Button"]
            C4["ui/Input"]
            C5["ui/Card"]
            C6["ui/Avatar"]
        end

        subgraph Pages["Pages (app/)"]
            direction TB
            P1["(auth)/login"]
            P2["(auth)/signup"]
            P3["dashboard/page"]
            P4["dashboard/stores/*"]
            P5["dashboard/products/*"]
            P6["dashboard/profile"]
            P7["dashboard/settings"]
        end
    end

    Pages -->|"usa / uses"| Components
    Pages -->|"chama / calls"| Actions
    Pages -->|"fetch"| API
    Components -->|"usa / uses"| Hooks
    Actions -->|"SSR client"| SC2
    API -->|"SSR client"| SC2
    SC1 -->|"browser requests"| Supabase
    SC2 -->|"server requests"| Supabase
    Frontend -->|"browser client"| SC1
```

---

## Visão Geral / Overview

🇵🇹  
O projeto está organizado em quatro camadas principais que comunicam de forma clara e unidirecional: **Frontend**, **Server**, **Supabase Client Layer** e **Supabase Cloud**. Esta separação garante que a lógica de negócio nunca fica exposta no cliente e que o acesso à base de dados é sempre mediado pela camada de servidor.

🇬🇧  
The project is organized into four main layers that communicate in a clear, unidirectional flow: **Frontend**, **Server**, **Supabase Client Layer**, and **Supabase Cloud**. This separation ensures that business logic is never exposed on the client and that database access is always mediated by the server layer.

---

## Camadas / Layers

### 🖥️ Frontend

🇵🇹  
O frontend é construído com o **App Router do Next.js**, o que permite misturar Server Components e Client Components na mesma aplicação. Está dividido em três grupos:

- **Pages** — cada rota do `app/` corresponde a uma página. As rotas de autenticação estão agrupadas sob `(auth)/` e as rotas protegidas sob `dashboard/`. As páginas orquestram os componentes e iniciam chamadas ao servidor.
- **Components** — componentes reutilizáveis organizados por domínio. Os componentes `MapView` e `MapSelector` gerem a visualização e seleção de localização geográfica das lojas. Os componentes `ui/` são primitivos de interface baseados em **shadcn/ui**.
- **Hooks & Utils** — lógica partilhada entre componentes. `useTranslations` (via **next-intl**) gere a internacionalização, com mensagens definidas em `i18n/messages` para português e inglês. `lib/utils` contém utilitários genéricos.

🇬🇧  
The frontend is built with the **Next.js App Router**, which allows mixing Server Components and Client Components in the same application. It is divided into three groups:

- **Pages** — each `app/` route maps to a page. Authentication routes are grouped under `(auth)/` and protected routes under `dashboard/`. Pages orchestrate components and initiate server calls.
- **Components** — reusable components organized by domain. `MapView` and `MapSelector` handle geographic location visualization and selection for stores. `ui/` components are interface primitives based on **shadcn/ui**.
- **Hooks & Utils** — logic shared across components. `useTranslations` (via **next-intl**) handles internationalization, with messages defined in `i18n/messages` for Portuguese and English. `lib/utils` contains generic utilities.

---

### ⚙️ Server

🇵🇹  
O servidor Next.js expõe duas formas de comunicação com o cliente:

- **Server Actions** — funções assíncronas executadas no servidor, invocadas diretamente pelas Pages sem passar por um endpoint HTTP explícito. São usadas para mutações: autenticação (`login`, `logout`, `signup`) e criação de recursos (`createStore`, `createProduct`). Utilizam o cliente SSR do Supabase para garantir que os cookies de sessão são geridos corretamente.
- **API Routes** — endpoints REST tradicionais usados para operações de leitura. Permitem fetch direto do cliente ou de outros serviços, e devolvem JSON.

🇬🇧  
The Next.js server exposes two forms of communication with the client:

- **Server Actions** — async functions executed on the server, invoked directly by Pages without going through an explicit HTTP endpoint. Used for mutations: authentication (`login`, `logout`, `signup`) and resource creation (`createStore`, `createProduct`). They use the Supabase SSR client to ensure session cookies are handled correctly.
- **API Routes** — traditional REST endpoints used for read operations. They allow direct fetch from the client or other services, and return JSON.

---

### 📡 Supabase Client Layer

🇵🇹  
Esta camada abstrai a ligação ao Supabase em dois clientes distintos, conforme o contexto de execução:

- **`client.ts`** — cliente para uso no browser (Client Components). Usa as variáveis públicas `NEXT_PUBLIC_*` e gere a sessão via cookies no lado do cliente.
- **`server.ts`** — cliente para uso em Server Components, Server Actions e API Routes. Lê os cookies do pedido HTTP para reconstituir a sessão do utilizador no servidor, essencial para que o RLS funcione corretamente.

🇬🇧  
This layer abstracts the Supabase connection into two distinct clients, depending on the execution context:

- **`client.ts`** — client for use in the browser (Client Components). Uses public `NEXT_PUBLIC_*` variables and manages the session via client-side cookies.
- **`server.ts`** — client for use in Server Components, Server Actions and API Routes. Reads cookies from the HTTP request to reconstruct the user session on the server, essential for RLS to work correctly.

---

### ☁️ Supabase Cloud

🇵🇹  
A camada de infraestrutura gerida pelo Supabase agrega três serviços:

- **PostgreSQL** — base de dados relacional com RLS ativo. Todas as queries passam pelas políticas de segurança definidas por tabela.
- **Auth Service** — gere o registo, login, sessões e tokens JWT. É a fonte de verdade para `auth.uid()`, usada nas políticas RLS.
- **Storage Service** — armazenamento de ficheiros para avatares de perfil dos merchants.

🇬🇧  
The Supabase-managed infrastructure layer bundles three services:

- **PostgreSQL** — relational database with RLS enabled. All queries pass through the security policies defined per table.
- **Auth Service** — manages registration, login, sessions and JWT tokens. It is the source of truth for `auth.uid()`, used in RLS policies.
- **Storage Service** — file storage for merchant profile avatars.

---

## Fluxo de um Pedido / Request Flow

🇵🇹

```
Page → Server Action / API Route → lib/supabase/server.ts → Supabase (RLS aplicado) → resposta
```

No browser, componentes client-side usam `lib/supabase/client.ts` diretamente para operações em tempo real ou subscrições.

🇬🇧

```
Page → Server Action / API Route → lib/supabase/server.ts → Supabase (RLS applied) → response
```

In the browser, client-side components use `lib/supabase/client.ts` directly for real-time operations or subscriptions.