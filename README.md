# DONAMICPICDAV

Fábrica de agentes de imagem baseada em uma aplicação web TypeScript com React, Vite, Tailwind CSS e componentes Radix UI.

## Estrutura

- `client/`: aplicação web e componentes de interface.
- `drizzle/`: metadados e configuração relacionados ao banco de dados.
- `patches/`: patches de dependências usados pelo pnpm.
- `domi.zip`: pacote auxiliar incluído na distribuição.
- `package.json`: scripts e dependências do projeto.
- `pnpm-lock.yaml`: lockfile para instalações reproduzíveis.

As dependências instaladas em `node_modules/` e arquivos de ambiente locais não fazem parte do controle de versão.

## Requisitos

- Node.js 20 ou superior.
- pnpm 10 ou superior.

## Instalação

```bash
pnpm install
```

## Desenvolvimento

```bash
pnpm dev
```

## Verificação e build

```bash
pnpm check
pnpm build
```

## Testes

```bash
pnpm test
```

## Formatação

```bash
pnpm format
```

## Licença

MIT.
