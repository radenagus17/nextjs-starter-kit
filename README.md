# 🧑‍💻 Next.js Starter - Radenagus17 Edition 🚀

This is a **Next.js starter kit** built with modern tooling and production-ready configurations:

✅ **Next.js + TypeScript**  
✅ **pnpm package manager**  
✅ **Prettier + ESLint** for consistent code style  
✅ **Husky + lint-staged + Commitlint** for clean commits

---

## ✨ Features

- ⚡ **Next.js** latest version
- 🛡️ **TypeScript** for type safety
- 🎨 **Prettier** automatic formatting
- 🔍 **ESLint** linting with TypeScript rules
- 🔒 **Husky** git hooks
- 🚦 **lint-staged** pre-commit checks
- 📝 **Commitlint** enforcing Conventional Commits

---

## 🚀 Getting Started

### 🟢 Install Dependencies

Using [pnpm](https://pnpm.io):

```bash
pnpm install
```

### 🟢 Development

Start dev server:

```bash
pnpm dev
```

### 🟢 Linting

Run ESLint:

```bash
pnpm lint --fix
```

### 🟢 Formatting

Run Prettier:

```bash
pnpm format
```

### 🟢 Husky Initialization

If you haven't set up Husky yet, run:

```bash
pnpm husky install
```

---

## **🔟 Environment Variables**

```markdown
## ⚙️ Environment Variables

The project supports multiple `.env` files:

| File               | Usage                                   |
| ------------------ | --------------------------------------- |
| `.env`             | Default variables                       |
| `.env.local`       | Overrides `.env` for local development  |
| `.env.production`  | Used during `next build` / `next start` |
| `.env.development` | Specific for development                |
| `.env.test`        | For testing environments                |
```

## 🔒 Commit Conventions

This project enforces **Conventional Commits**.  
✅ Example valid commit messages:

- `feat(auth): add login endpoint`
- `fix(home): handle undefined props`
- `chore: update dependencies`

Invalid commit messages will be rejected.

## 🧑‍💻 Scripts

| Command       | Description              |
| ------------- | ------------------------ |
| `pnpm dev`    | Start development server |
| `pnpm build`  | Build production bundle  |
| `pnpm start`  | Start production server  |
| `pnpm lint`   | Run ESLint               |
| `pnpm format` | Run Prettier             |
| `pnpm test`   | (Optional) Run tests     |

## ✨ Credits

Created with ❤️ by [Radenagus17](https://radenagus17.web.id)

## 📄 License

MIT License
