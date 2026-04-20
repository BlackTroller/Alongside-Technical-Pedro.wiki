this page contains the architecture diagram for this challenge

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