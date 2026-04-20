# Activity Diagrams / Diagramas de Atividades

> 🇵🇹 Esta página descreve o fluxo de atividades para as operações principais do sistema.  
> 🇬🇧 This page describes the activity flow for the main system operations.

---

## Login

```mermaid
flowchart TD
    Start([▶ Início / Start]) --> P1

    P1["🖥️ Visualizar página de Login\nView Login page"] --> P2
    P2["✏️ Introduzir email e password\nEnter email and password"] --> P3
    P3["🖱️ Submeter formulário\nSubmit form"] --> D1

    D1{"⚙️ Validar campos\nValidate fields"}
    D1 -->|"❌ Inválido / Invalid"| E1
    D1 -->|"✅ Válido / Valid"| P4

    E1["⚠️ Mostrar erro de validação\nShow validation error"] --> P2

    P4["📤 Chamar login()\nCall login() action"] --> D2

    D2{"🔐 Supabase Auth"}
    D2 -->|"❌ Falha / Failure"| E2
    D2 -->|"✅ Sucesso / Success"| P5

    E2["⚠️ Mostrar erro de autenticação\nShow auth error"] --> P2

    P5["🍪 Criar sessão\nCreate session"] --> P6
    P6["↩️ Redirecionar para /dashboard\nRedirect to /dashboard"] --> End1

    End1([⏹ Fim / End])
```

### 🇵🇹 Descrição

O fluxo de login começa com o utilizador a introduzir as suas credenciais. Antes de qualquer chamada ao servidor, o formulário é **validado no cliente** — campos vazios ou email mal formatado são rejeitados imediatamente, sem consumir recursos de rede.

Se a validação passar, é invocada a **Server Action `login()`**, que delega a autenticação ao **Supabase Auth**. Em caso de sucesso, o Supabase cria uma sessão segura com base em cookies HTTP-only, e o utilizador é redirecionado para o dashboard. Em caso de falha (credenciais erradas, conta inexistente), é apresentada uma mensagem de erro e o utilizador pode tentar novamente.

### 🇬🇧 Description

The login flow begins with the user entering their credentials. Before any server call, the form is **validated on the client** — empty fields or malformed emails are rejected immediately, without consuming network resources.

If validation passes, the **Server Action `login()`** is invoked, which delegates authentication to **Supabase Auth**. On success, Supabase creates a secure session based on HTTP-only cookies and the user is redirected to the dashboard. On failure (wrong credentials, non-existent account), an error message is shown and the user can try again.

---

## Criar Loja / Create Store

```mermaid
flowchart TD
    Start([▶ Início / Start]) --> P1

    P1["🖥️ Dashboard — /dashboard"] --> P2
    P2["🖱️ Clicar 'Nova Loja' / Click 'New Store'"] --> P3
    P3["📝 Preencher formulário\nFill in form"] --> D1

    D1{"📍 Selecionar localização\nSelect location"}
    D1 -->|"🗺️ Mapa / Map"| P4
    D1 -->|"⌨️ Manual"| P5

    P4["🗺️ Selecionar ponto no mapa\nSelect point on map"] --> P6
    P6["🔄 Geocodificar coordenadas\nGeocode coordinates"] --> P7

    P5["✏️ Introduzir morada manualmente\nEnter address manually"] --> P7

    P7["🖱️ Clicar 'Guardar' / Click 'Save'"] --> D2

    D2{"⚙️ Validar formulário\nValidate form"}
    D2 -->|"❌ Inválido / Invalid"| E1
    D2 -->|"✅ Válido / Valid"| P8

    E1["⚠️ Mostrar erros no formulário\nShow form errors"] --> P3

    P8["📤 Chamar createStore()\nCall createStore() action"] --> D3

    D3{"🗄️ Base de dados / Database"}
    D3 -->|"❌ Erro / Error"| E2
    D3 -->|"✅ Sucesso / Success"| P9

    E2["⚠️ Mostrar erro de servidor\nShow server error"] --> P3

    P9["✅ Loja criada / Store created"] --> P10
    P10["↩️ Redirecionar para /dashboard/stores\nRedirect to /dashboard/stores"] --> End

    End([⏹ Fim / End])
```

### 🇵🇹 Descrição

O fluxo de criação de loja apresenta um **caminho duplo para a geolocalização**, refletindo as duas formas que o utilizador tem de definir o endereço da loja.

No **modo mapa**, o utilizador interage com o componente `MapSelector` para selecionar um ponto geográfico. As coordenadas são depois **geocodificadas** para obter a morada estruturada (rua, cidade, estado, zip), que preenche automaticamente os campos do formulário.

No **modo manual**, o utilizador introduz os campos de endereço diretamente, sem interação com o mapa. Este modo é útil quando o endereço exato é conhecido mas a localização no mapa não é necessária.

Em ambos os casos, o formulário passa por uma **validação final** antes de ser submetido. A submissão invoca a **Server Action `createStore()`**, que usa o cliente SSR do Supabase para inserir a nova loja na base de dados com o `merchant_id` correto, garantido pela sessão ativa. Em caso de sucesso, o utilizador é redirecionado para a listagem de lojas.

### 🇬🇧 Description

The store creation flow features a **dual path for geolocation**, reflecting the two ways a user can define the store's address.

In **map mode**, the user interacts with the `MapSelector` component to select a geographic point. The coordinates are then **geocoded** to obtain a structured address (street, city, state, zip), which automatically populates the form fields.

In **manual mode**, the user enters the address fields directly, without any map interaction. This mode is useful when the exact address is known but map placement is not needed.

In both cases, the form goes through a **final validation step** before submission. Submission invokes the **Server Action `createStore()`**, which uses the Supabase SSR client to insert the new store into the database with the correct `merchant_id`, guaranteed by the active session. On success, the user is redirected to the store listing.

---

## Notas Gerais / General Notes

| | 🇵🇹 | 🇬🇧 |
|---|---|---|
| **Validação** | Feita em duas fases: cliente (imediata) e servidor (antes de escrever na DB) | Done in two phases: client (immediate) and server (before writing to DB) |
| **Erros** | Sempre devolvem o utilizador ao passo anterior sem perder o estado | Always return the user to the previous step without losing state |
| **Sessão** | Gerida por cookies HTTP-only via Supabase Auth | Managed by HTTP-only cookies via Supabase Auth |
| **RLS** | Aplicado automaticamente em todas as operações de base de dados | Applied automatically on all database operations |