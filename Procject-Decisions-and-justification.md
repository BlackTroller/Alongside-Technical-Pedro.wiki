# Decisões do Projeto / Project Decisions

## Stack Tecnológico / Technology Stack

- **Framework**: Next.js 16 (App Router)
- **Linguagem / Language**: TypeScript
- **UI**: shadcn/ui (Radix + Tailwind CSS)
- **Base de dados / Database**: Supabase (PostgreSQL)
- **Autenticação / Auth**: Supabase Auth
- **Mapas / Maps**: OpenStreetMap via Nominatim API
- **Idioma padrão / Default language**: Português (pt)

## Decisões de Design / Design Decisions

### UI/UX
- Tema claro/escuro / Light/dark theme via CSS variables
- Interface adaptável / Responsive (mobile-first + desktop sidebar)
- Verde como cor de ação / Green as primary action color (`bg-green-600`)
- Icons: Lucide React

### Estrutura de Dados / Data Structure

#### Lojas / Stores
- `name`: Nome da loja / Store name
- `phone`: Contacto telefónico / Phone contact
- `street`, `city`, `state`, `zip`: Morada / Address
- `latitude`, `longitude`: Coordenadas / Coordinates (auto-filled via map)
- `timezone`: Fuso horário / Timezone (default: Europe/Lisbon)
- `is_active`: Visibilidade pública / Public visibility

#### Produtos / Products
- `name`: Nome do produto / Product name
- `description`: Descrição opcional / Optional description
- `price`: Preço em euros / Price in euros
- `is_available`: Disponibilidade / Availability

#### Associação Lojas ↔ Produtos / Store ↔ Product Association
- Relação N:N (várias lojas = vários produtos / N:N relation)
- Cada produto pode ter preço/estoque específico por loja / Product can have store-specific price/stock

### Fluxo de Autenticação / Auth Flow
- Login/Registo via email + password (Supabase Auth)
- Sessão gerida por cookies HTTP / Session via HTTP cookies
- Redirect para `/dashboard` após login / Redirect to `/dashboard` after login

### Páginas e Rotas / Pages and Routes
- `/` → Redirect para `/dashboard` ou `/login`
- `/login` → Login
- `/signup` → Registo / Signup
- `/dashboard` → Home do dashboard
- `/dashboard/stores` → Lista de lojas / Stores list
- `/dashboard/stores/new` → Criar loja / Create store
- `/dashboard/stores/[storeId]` → Detalhes da loja / Store details
- `/dashboard/stores/[storeId]/edit` → Editar loja / Edit store
- `/dashboard/stores/[storeId]/products` → Produtos da loja / Store products
- `/dashboard/stores/[storeId]/products/new` → Criar produto (loja específica)
- `/dashboard/products` → Todos os produtos / All products
- `/dashboard/products/[productId]` → Editar produto (global)
- `/dashboard/profile` → Perfil do utilizador / User profile
- `/dashboard/settings` → Definições / Settings (tema/theme, idioma/language)

### Decisões de Funcionalidade / Feature Decisions

#### Mapa de Lojas / Store Map
- Usa Nominatim (OpenStreetMap) para geocoding
- Pesquisa automática ao alterar morada / Auto-search on address change
- Clique no mapa para selecionar coordenadas / Click map to select coordinates

#### Validações / Validations
- Nome e telefone obrigatórios em lojas / Name and phone required for stores
- Nome e preço obrigatórios em produtos / Name and price required for products
- Preview de coordenadas antes de guardar / Coordinate preview before save

### Internacionalização / Internationalization
- Arquivos / Files: `messages/pt.json`, `messages/en.json`
- Hook: `useTranslations()`
- Selector de idioma nas definições e páginas de auth / Language selector in settings and auth pages
- 404 traduzido / Translated 404 page

### O que Foi Removido / What Was Removed
- Tab de produtos na página de edição / Products tab in edit page (not implemented)
- Campos desnecessários / Unnecessary fields (addressQuery, storeProducts local state)

---

## Políticas RLS / RLS Policies

### Tabela: `profiles`
- **SELECT**: Próprio utilizador / Own user (`auth.uid() = id`)
- **INSERT**: Próprio utilizador / Own user (`auth.uid() = id`)
- **UPDATE**: Próprio utilizador / Own user (`auth.uid() = id`)
- **SELECT (all)**: Qualquer utilizador autenticado / Any authenticated user (`using (true)`)

### Tabela: `merchants`
- **SELECT**: Apenas o próprio merchant / Only own merchant (`auth.uid() = user_id`)

### Tabela: `stores`
- **ALL**: Apenas lojas do merchant autenticado / Only own stores

### Tabela: `products`
- **ALL**: Apenas produtos de lojas do merchant / Only products from own stores

### Tabela: `store_products` (N:N)
- **ALL**: Apenas relações de lojas próprias / Only own store relations

### Storage: `avatars`
- **SELECT**: Público / Public
- **INSERT**: Qualquer um / Anyone
- **UPDATE**: Dono do avatar / Avatar owner

### Triggers
- `handle_new_user`: Cria automaticamente profile e merchant ao fazer signup / Auto-creates profile and merchant on signup

---

## Notas / Notes
- Tabelas / Tables: `profiles`, `merchants`, `stores`, `products`, `store_products`
- Autenticação / Auth: Supabase Auth
- Todas as tabelas têm RLS habilitado / All tables have RLS enabled