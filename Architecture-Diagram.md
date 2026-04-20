# Architecture

> 🇵🇹 Esta página descreve a arquitetura geral do projeto, incluindo as camadas de cliente, servidor e base de dados.  
> 🇬🇧 This page describes the overall project architecture, including the client, server and database layers.

---

## Diagrama de Arquitetura / Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Cliente (Browser)"]
        direction TB
        Next["Next.js 16 App Router"]
        React["React 19"]
        Tailwind["Tailwind CSS + shadcn/ui"]
        Components["Components<br/>Stores, Auth, Profile, Products"]
    end
    
    subgraph Server["Server (Next.js)"]
        API["API Routes<br/>/api/user, /api/stores<br/>/api/products, /api/profile"]
        Actions["Server Actions<br/>login, logout, signup<br/>createStore, createProduct"]
    end
    
    subgraph Supabase["Supabase"]
        DB["PostgreSQL<br/>Database"]
        Auth["Auth<br/>Authentication"]
        Storage["Storage<br/>Avatars"]
    end
    
    Client --> |HTTPS| Server
    Server --> |Supabase Client| Supabase
```

---

## Visão Geral / Overview

🇵🇹  
O projeto segue uma arquitetura de três camadas, típica de aplicações web modernas:

- **Cliente** — responsável pela interface visual e experiência do utilizador
- **Servidor** — gere a lógica de negócio, rotas e ações
- **Supabase** — fornece base de dados, autenticação e armazenamento de ficheiros

🇬🇧  
The project follows a three-tier architecture, typical of modern web applications:

- **Client** — responsible for the visual interface and user experience
- **Server** — handles business logic, routes and actions
- **Supabase** — provides database, authentication and file storage

---

## Camadas / Layers

### Cliente / Client

🇵🇹  
O cliente é uma aplicação **Next.js 16** com **App Router**, construída com **React 19**. O estilo é feito com **Tailwind CSS** em conjunto com **shadcn/ui**, uma biblioteca de componentes acessíveis e customizáveis. Os componentes estão organizados por domínio funcional: autenticação, perfil, lojas e produtos.

🇬🇧  
The client is a **Next.js 16** application using the **App Router**, built with **React 19**. Styling is handled by **Tailwind CSS** together with **shadcn/ui**, a library of accessible and customizable components. Components are organized by functional domain: authentication, profile, stores and products.

---

### Servidor / Server

🇵🇹  
O servidor corre dentro do próprio **Next.js**, tirando partido de duas abordagens complementares:

- **API Routes** — endpoints REST para operações de leitura de dados (`/api/user`, `/api/stores`, `/api/products`, `/api/profile`)
- **Server Actions** — funções assíncronas executadas no servidor, usadas para mutações como autenticação (`login`, `logout`, `signup`) e criação de recursos (`createStore`, `createProduct`)

🇬🇧  
The server runs within **Next.js** itself, taking advantage of two complementary approaches:

- **API Routes** — REST endpoints for data read operations (`/api/user`, `/api/stores`, `/api/products`, `/api/profile`)
- **Server Actions** — async functions executed on the server, used for mutations such as authentication (`login`, `logout`, `signup`) and resource creation (`createStore`, `createProduct`)

---

### Supabase

🇵🇹  
O Supabase é a camada de backend-as-a-service e agrega três serviços principais:

- **PostgreSQL** — base de dados relacional com Row Level Security (RLS) ativo, garantindo que cada merchant só acede aos seus próprios dados
- **Auth** — gestão de sessões, registo e autenticação de utilizadores
- **Storage** — armazenamento de ficheiros para avatares de perfil

🇬🇧  
Supabase is the backend-as-a-service layer and bundles three core services:

- **PostgreSQL** — relational database with Row Level Security (RLS) enabled, ensuring each merchant only accesses their own data
- **Auth** — session management, user registration and authentication
- **Storage** — file storage for profile avatars

---

## Fluxo de Dados / Data Flow

🇵🇹  
1. O browser comunica com o servidor Next.js via **HTTPS**
2. O servidor processa os pedidos e comunica com o Supabase através do **Supabase Client**
3. O Supabase aplica as políticas de segurança (RLS) antes de devolver os dados ao servidor
4. O servidor devolve a resposta ao cliente para renderização

🇬🇧  
1. The browser communicates with the Next.js server over **HTTPS**
2. The server processes requests and communicates with Supabase via the **Supabase Client**
3. Supabase enforces security policies (RLS) before returning data to the server
4. The server returns the response to the client for rendering