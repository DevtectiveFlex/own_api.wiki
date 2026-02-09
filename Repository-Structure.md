```
server/
├─ api/                     # HTTP слой (Nitro endpoints)
│  ├─ users/
│  │  └─ [telegramId].get.ts
│  │
│  ├─ categories/
│  │  ├─ index.get.ts
│  │  └─ [id].get.ts
│  │
│  ├─ questions/
│  │  ├─ index.get.ts
│  │  └─ [id].get.ts
│  │
│  └─ hello.get.ts
│
├─ services/                # Бизнес-логика
│  └─ users.service.ts
│
├─ db/                      # Слой доступа к данным
│  ├─ supabase.ts
│  │
│  ├─ users/
│  │  └─ users.repo.ts
│  │
│  ├─ categories/
│  │  └─ categories.repo.ts
│  │
│  └─ questions/
│     └─ questions.repo.ts
│
├─ domain/                  # Доменные типы и контракты
│  ├─ user.ts
│  ├─ category.ts
│  └─ question.ts
│
test/
├─ unit/                    # Unit-тесты
│  ├─ db/
│  │  └─ categories.repo.spec.ts
│  │
│  └─ init.spec.ts
│
├─ .gitignore
├─ .prettierrc              # Конфигурация Prettier
├─ eslint.config.ts         # Конфигурация ESLint
├─ nitro.config.ts          # Конфигурация Nitro
├─ package-lock.json
├─ package.json
├─ README.md
├─ tsconfig.json            # Конфигурация TypeScript
└─ vitest.config.ts         # Конфигурация Vitest
```