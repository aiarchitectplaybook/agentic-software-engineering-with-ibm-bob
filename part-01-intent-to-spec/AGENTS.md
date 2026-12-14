# AGENTS.md

[`docs/spec.md`](docs/spec.md) is the design source of truth; 
[`docs/intent.md`](docs/intent.md) defines scope. Don't add out-of-scope items.

## Commands

```bash
npm run dev | migrate | seed | test | lint
```

- `dev`, `migrate`, `seed` use the **remote Db2 VM** 

- never read .env file.
