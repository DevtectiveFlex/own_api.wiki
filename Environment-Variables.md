

## Основные переменные

`.env.example`

```
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_PUBLIC_ROLE_KEY=
```

## Переменные для тестов

`.env.test`

```
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_PUBLIC_ROLE_KEY=
```

---

# Local Development

```bash
npm install
npm run dev
```

---

# Build & Preview

```bash
npm run build
npm run preview
```

Собранный проект сохраняется в `./.output`.

---

# Linting & Formatting

```bash
npm run lint
npm run lint:fix
npm run prettier
npm run prettier:fix
```

---

# Testing

```bash
npm run test        # Однократный запуск Vitest
npm run test:watch  # Watch-режим Vitest
npm run test:ui     # Vitest с UI
```

---