# Lumen — Plataforma Educacional Interativa (MVP)

Protótipo funcional de um workspace de estudos para ENEM, vestibulares, ITA, IME, EFOMM e AFA, construído a partir do `prd.md`.

## Como rodar

```bash
npm install          # instala client + server (npm workspaces)
npm run dev          # API em http://localhost:3333 + app em http://localhost:5173
```

Abra **http://localhost:5173** e clique em **"Entrar como estudante demonstrativo"**
(ou use `demo@lumen.app` / `demo1234`). Novas contas também recebem dados demonstrativos.

Outros comandos:

| Comando | O que faz |
|---|---|
| `npm run seed` | recria os dados do usuário demo |
| `npm run typecheck` | checagem de tipos de server e client |
| `npm run build` | build de produção do client |

Requer **Node 22.13+** (usa o SQLite embutido `node:sqlite`; testado no Node 24).

**Modo offline:** se a API não estiver rodando, o app entra automaticamente em modo local
(selo "Modo offline" no topo) e executa as mesmas regras de negócio sobre o `localStorage`.

## Arquitetura

```
shared/            Regras de domínio e dados — usados pelo server E pelo client
  types.ts         Tipos de domínio
  catalog/         Conteúdos, questões, laboratórios, exames, disciplinas (catálogo)
  domain/          Lógica: questões, simulados, flashcards (SM-2), mapas, estatísticas,
                   tutor demonstrativo, gamificação, seed. Opera sobre uma interface Store.
server/            Express + SQLite (node:sqlite) + zod
  src/db/          Conexão, schema, Store SQLite por usuário
  src/services/    Autenticação (scrypt + token de sessão)
  src/routes/      REST /api/* — cada rota delega ao domínio compartilhado
client/            React 18 + TypeScript + Vite + Tailwind
  src/app/         App, rotas, navegação
  src/components/  ui/ (design system), data/ (gráficos e indicadores),
                   learning/ (questão, alternativas, flashcard, KaTeX), layout/ (shell)
  src/modules/     Partes de domínio: labs (simulações), planning, flashcards, tutor, settings
  src/pages/       Uma página por rota
  src/services/    http.ts (API), localStore.ts (offline), api.ts (fachada única)
  src/store/       Zustand: sessão, preferências, UI, invalidação de cache
  src/hooks/       useApi, breakpoints, atalhos, cronômetro, undo/redo
```

A camada `client/src/services/api.ts` é o único ponto de acesso a dados: trocar o backend
por outro (ou por uma API de IA real no tutor) não exige mexer nas páginas.

## Módulos entregues

M0 fundação · M0b backend · M1 design system (`/design-system`) · M2 shell (sidebar recolhível,
drawer no tablet, navegação inferior no mobile, busca global Ctrl+K, notificações, tema) ·
M3 visão geral · M4 planejamento · M5 conteúdos · M6 questões · M7 simulados · M8 laboratórios
(lançamento oblíquo, gases ideais, função quadrática) · M9 flashcards · M10 mapas mentais ·
M11 desempenho · M12 tutor (demonstrativo) · M13 preferências, perfil e conquistas.

## Fora do escopo (conforme o PRD)

IA real (o tutor usa respostas roteirizadas e identifica isso na interface), pagamentos,
recuperação de senha, ranking e sincronização multiusuário. As questões são autorais,
no estilo de cada exame — não reproduzem provas oficiais.
