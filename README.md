<p align="center">
  <img src=".github/capa.svg" width="100%" alt="Cantevo: landing page com chat de IA e painel de leads" />
</p>

<p align="center">
  <a href="https://m2-scale-landing-page.vercel.app"><img src="https://img.shields.io/badge/ver%20no%20ar-000000?style=for-the-badge&logo=vercel&logoColor=white&labelColor=000000" alt="Ver no ar" /></a>
  <img src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white&labelColor=000000" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-000000?style=for-the-badge&logo=nodedotjs&logoColor=white&labelColor=000000" alt="Node.js" />
  <img src="https://img.shields.io/badge/Supabase-000000?style=for-the-badge&logo=supabase&logoColor=white&labelColor=000000" alt="Supabase" />
  <img src="https://img.shields.io/badge/Gemini-000000?style=for-the-badge&logo=googlegemini&logoColor=white&labelColor=000000" alt="Gemini" />
  <img src="https://img.shields.io/badge/Docker-000000?style=for-the-badge&logo=docker&logoColor=white&labelColor=000000" alt="Docker" />
</p>

## Sobre
Landing page da Cantevo (antes ZIRA AI), proposta de plataforma para escritórios de arquitetura e engenharia organizarem atendimento, equipe, obras e prazos. O site é estático, mas vem com um backend serverless na Vercel: captura de leads, painel administrativo com login, conexão de WhatsApp via Evolution API e um chat de dúvidas com IA chamado John AI, movido pelo Gemini.

## O que ele faz
- Página única em português e inglês, com blog e mockups de dispositivos animados
- Chat flutuante John AI que responde dúvidas sobre o produto com o Gemini (`gemini-2.5-flash-lite` por padrão), com respostas fixas quando a IA está desligada
- Controle de custo do chat: limite de perguntas por sessão, bloqueio de assuntos fora do tema e limites de chamadas por IP, por hora e por dia
- Formulário de leads gravado no Supabase, com fallback em arquivo local para desenvolvimento
- Painel `/admin` com login por usuário e senha (cookie de sessão assinado), lista de leads e dúvidas do chat
- Integração com WhatsApp pela Evolution API: QR code de pareamento, status da conexão e aviso de novo lead
- `docker-compose` para subir a Evolution API com Postgres e Redis
- Cabeçalhos de segurança (CSP, X-Frame-Options, Permissions-Policy) e script `security-check`

## Como funciona
```mermaid
flowchart LR
  V[Visitante] --> L[Landing estática]
  L --> C[/api/john/chat/]
  C --> G[Gemini]
  L --> F[/api/leads/create/]
  F --> S[(Supabase)]
  F --> W[Evolution API]
  W --> N[Aviso no WhatsApp]
  A[/admin/] --> S
```

## Tecnologias
| Camada | Ferramentas |
|---|---|
| Front-end | HTML, CSS e JavaScript puros, i18n próprio |
| Backend | Funções serverless Node.js 20 na Vercel |
| Dados | Supabase (Postgres), esquema em `scripts/supabase-schema.sql` |
| IA | Google Gemini API |
| WhatsApp | Evolution API (Docker, Postgres, Redis) |

## Como rodar
```bash
npm install
cp .env.example .env     # preencha as variáveis
npm run dev              # vercel dev em http://localhost:3000
```

Só o site estático: `npm start` (serve a pasta em `localhost:3000`, sem as rotas `/api`). Para testar a chave do Gemini: `npm run test:gemini`. O guia completo do chat está em [`docs/GEMINI-JOHN-AI.md`](docs/GEMINI-JOHN-AI.md). Nunca versione o `.env`.

## Estrutura
```
index.html, admin.html, blog.html   páginas
assets/                             i18n, chat John AI, painel, imagens
api/                                auth, leads, inquiries, john, wa
api/_lib/                           Gemini, limites de uso, Supabase, Evolution
infra/evolution/                    docker-compose da Evolution API
scripts/                            esquema SQL, testes e verificações
docs/                               guia do chat e prompt do produto
```

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
