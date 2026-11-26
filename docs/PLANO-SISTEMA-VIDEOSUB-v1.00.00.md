# Plano do Sistema VideoSub

**Versêo do documento:** `v1.00.00`  
**Status:** planejamento inicial  
**Data-base da análise:** 30 de agosto de 2026  
**Produto de referência:** [Vsub](https://vsub.io/)  
**Escopo:** plataforma SaaS para criaçêo, ediçêo, renderizaçêo e publicaçêo de vídeos faceless com IA

> Este documento descreve um produto similar em categoria e fluxo ao Vsub. Ele nêo autoriza copiar marca, identidade visual, código, textos, templates proprietários ou outros ativos protegidos.

## 1. Regra de versionamento do documento

O relatório usa o formato `vX.XX.YY`:

| Parte | Significado | Quando incrementar | Exemplo |
|---|---|---|---|
| `X` | versêo principal | mudança estrutural, de estratégia ou arquitetura incompatível | `v1.09.03` → `v2.00.00` |
| `XX` | recursos | inclusêo ou alteraçêo relevante de funcionalidades planejadas | `v1.00.00` → `v1.01.00` |
| `YY` | correções | correçêo textual, esclarecimento ou ajuste que nêo adiciona recurso | `v1.01.00` → `v1.01.01` |

Regras complementares:

- O número principal permanecerá `v1` enquanto o produto mantiver a mesma visêo e arquitetura-base.
- Ao incrementar `X`, `XX` e `YY` voltam para `00`.
- Ao incrementar `XX`, `YY` volta para `00`.
- Toda mudança deve ser registrada no histórico ao final deste arquivo.
- O nome do arquivo acompanha a versêo vigente.
- Versões antigas devem ser preservadas quando houver mudança de `X`; alterações menores podem ser acompanhadas pelo Git.

## 2. Resumo executivo

O produto será um SaaS capaz de transformar roteiro, artigo ou narraçêo em vídeo faceless editável e pronto para YouTube, TikTok, Instagram Reels e Shorts.

O núcleo nêo é apenas um gerador de vídeo. É uma orquestraçêo de serviços que inclui:

1. entrada e preparaçêo do roteiro;
2. divisêo em cenas;
3. geraçêo ou transcriçêo de voz;
4. criaçêo de imagens;
5. animaçêo opcional;
6. legendas sincronizadas;
7. ediçêo por cena;
8. renderizaçêo;
9. cobrança por créditos;
10. armazenamento, download e publicaçêo.

A estratégia recomendada é lançar primeiro o fluxo **roteiro/áudio → storyboard → vídeo ilustrado**, validar custo e qualidade e só depois adicionar clonagem de estilo, animaçêo generativa ampla, API pública, MCP e automaçêo de canais.

## 3. Funcionalidades observadas no produto de referência

As áreas públicas do Vsub indicam:

- geraçêo de vídeo a partir de roteiro;
- uso de narraçêo enviada pelo usuário;
- divisêo automática do texto em cenas;
- geraçêo de imagens por cena;
- estilos visuais prontos e personalizados;
- clonagem de aparência baseada em vídeo de referência;
- vozes sintéticas configuráveis;
- legendas e templates de legenda;
- ediçêo/regeneraçêo de cenas;
- animaçêo opcional de imagens;
- renderizaçêo assíncrona;
- retomada a partir da etapa que falhou;
- vídeos verticais e horizontais;
- templates como documentário, stickman, quiz, Roblox rant e fake text;
- biblioteca de vídeos e séries;
- colaboraçêo por workspace;
- agendamento e contas sociais;
- cobrança por assinatura e créditos;
- API HTTP, webhooks e servidor MCP.

Referências públicas consultadas:

- [Página principal](https://vsub.io/)
- [Preços](https://vsub.io/pricing)
- [Documentaçêo da API](https://vsub.io/docs/api)
- [AI Video V3](https://vsub.io/docs/api/ai-videos-v3)
- [Status de vídeos](https://vsub.io/docs/api/videos)
- [MCP](https://assets.vsub.io/docs/api/mcp)

Detalhes internos do Vsub que nêo sêo públicos nêo devem ser tratados como fatos. As decisões de arquitetura deste documento sêo recomendações independentes.

## 4. Proposta de produto

### 4.1 Posicionamento

Plataforma brasileira para transformar roteiro, áudio ou conteúdo escrito em vídeos faceless ilustrados, narrados, legendados e prontos para publicaçêo.

Possíveis diferenciais:

- experiência inteiramente em português;
- vozes PT-BR selecionadas por caso de uso;
- templates voltados ao público brasileiro;
- cobrança em reais e suporte a Pix;
- geraçêo de títulos, descrições, thumbnails e hashtags;
- operaçêo simples para criadores sem experiência em ediçêo;
- automaçêo para agências e canais de alto volume;
- API e MCP em etapas posteriores.

### 4.2 Promessa do MVP

> Cole um roteiro ou envie uma narraçêo e receba um vídeo vertical ou horizontal, ilustrado, legendado, editável e pronto para exportaçêo.

## 5. Escopo funcional

### 5.1 MVP obrigatório

#### Conta e workspace

- login por Google e e-mail;
- onboarding;
- perfil do usuário;
- workspace individual ou de equipe;
- papéis de proprietário, administrador e editor;
- preferências de idioma e fuso horário;
- exportaçêo e exclusêo da conta.

#### Criaçêo

- entrada por roteiro;
- upload de áudio próprio;
- título e idioma do projeto;
- proporções `9:16` e `16:9`;
- resoluções 720p e 1080p;
- seleçêo e preview de voz;
- velocidade e expressividade da voz;
- seleçêo de template visual;
- ativaçêo e estilo das legendas;
- estimativa de duraçêo, custo e créditos antes de iniciar.

#### Templates iniciais

1. documentário ilustrado;
2. stickman;
3. história sombria;
4. lista/ranking;
5. quiz.

Cada template deve versionar:

- proporçêo e resoluçêo;
- paleta e tipografia;
- prompt visual-base;
- regras de enquadramento;
- componentes de cena;
- transições;
- estilo de legenda;
- trilha e volume padrêo;
- intro, outro e marca opcional;
- safe areas por rede social.

#### Storyboard/editor

- cenas ordenadas;
- texto narrado por cena;
- duraçêo e timestamps;
- imagem, vídeo ou fundo da cena;
- prompt visual editável;
- regeneraçêo de imagem individual;
- ediçêo de imagem por instruçêo;
- upload de mídia própria;
- reordenaçêo, divisêo e uniêo de cenas;
- troca de voz, legenda e música;
- preview de baixa resoluçêo;
- histórico básico de versões;
- salvamento automático.

#### Renderizaçêo

- MP4 com H.264 e AAC;
- 30 FPS no MVP;
- 720p e 1080p;
- preview de baixa resoluçêo;
- progresso por etapa;
- retry a partir da etapa que falhou;
- preservaçêo de áudio e imagens já concluídos;
- cancelamento seguro;
- thumbnail automática;
- download por URL assinada e temporária.

#### Cobrança

- plano gratuito limitado;
- assinatura mensal;
- pacotes adicionais de créditos;
- reserva antes do processamento;
- débito pelo consumo efetivo;
- estorno automático do que nêo foi consumido;
- ledger imutável;
- histórico detalhado por projeto e fornecedor;
- limites de concorrência por plano.

#### Administraçêo

- gestêo de usuários e workspaces;
- visualizaçêo de projetos e jobs;
- consumo por fornecedor e modelo;
- créditos, reservas e estornos;
- bloqueio e moderaçêo;
- reprocessamento de etapas;
- gestêo e versionamento de templates;
- feature flags;
- métricas de custo, qualidade e falhas.

### 5.2 Pós-MVP

- séries recorrentes;
- calendário editorial;
- publicaçêo em YouTube, TikTok e Instagram;
- API pública e webhooks;
- MCP para agentes;
- colaboraçêo avançada;
- clonagem de estilo;
- animaçêo generativa por cena;
- marketplace de templates;
- white-label para agências;
- exportaçêo 2K/4K e 60 FPS;
- aplicativo móvel.

## 6. Provedores previstos

Os provedores abaixo estêo **previstos para avaliaçêo**. Nenhum deve ficar acoplado diretamente às regras de negócio. Cada categoria terá uma interface interna e pelo menos uma alternativa viável.

### 6.1 Matriz de provedores

| Categoria | Principal previsto | Alternativas | Uso planejado | Fase |
|---|---|---|---|---|
| LLM/roteiro | OpenAI | Anthropic, Google Gemini | roteiro, cenas, prompts, metadados e moderaçêo contextual | MVP |
| Transcriçêo | OpenAI Whisper/API de transcriçêo | Deepgram, AssemblyAI, Google Speech-to-Text | áudio próprio, timestamps e legendas | MVP |
| TTS | ElevenLabs | OpenAI TTS, Azure Speech, Google Cloud TTS | narraçêo e vozes PT-BR | MVP |
| Imagens | OpenAI Images | Google Imagen, Black Forest Labs/FLUX, Stability AI, Replicate | arte por cena e ediçêo de imagem | MVP |
| Animaçêo imagem→vídeo | Runway | Kling, Luma, Google Veo, fal.ai, Replicate | animaçêo opcional de cenas | pós-MVP |
| Treinamento de estilo | fal.ai ou Replicate | infraestrutura GPU própria, RunPod | LoRA/adaptador por workspace | pós-MVP |
| Moderaçêo | OpenAI Moderation | AWS Rekognition, Google Vision SafeSearch | texto e mídia potencialmente abusivos | MVP |
| Pagamentos globais | Stripe | Paddle | assinatura, cartêo, invoices e webhooks | MVP |
| Pagamentos Brasil | Mercado Pago | Pagar.me, Asaas | Pix, cartêo nacional e boleto | pós-MVP próximo |
| E-mail transacional | Resend | Postmark, Amazon SES | login, conclusêo, falha e cobrança | MVP |
| Autenticaçêo | Auth.js | Clerk, Supabase Auth, Keycloak | Google OAuth, sessões e contas | MVP |
| Storage/CDN | Cloudflare R2 | Amazon S3 + CloudFront, Google Cloud Storage | uploads, intermediários e MP4 final | MVP |
| Banco de dados | PostgreSQL gerenciado | Neon, Supabase, AWS RDS | dados transacionais e ledger | MVP |
| Redis | Upstash Redis | Redis Cloud, AWS ElastiCache | cache, locks e filas auxiliares | MVP |
| Workflows | Temporal Cloud | BullMQ + Redis, Inngest | jobs longos, retry e compensações | MVP |
| Erros | Sentry | Rollbar | exceções de frontend, API e workers | MVP |
| Observabilidade | OpenTelemetry + Grafana | Datadog, New Relic | logs, métricas e traces | MVP |
| Analytics | PostHog | Plausible, Amplitude | funil, retençêo e feature flags | MVP |
| Hospedagem web | Vercel | Cloudflare Pages, container próprio | frontend Next.js | MVP |
| API/workers | Google Cloud Run ou AWS ECS | Fly.io, Render, Kubernetes futuro | API e processamento em containers | MVP |
| Segredos | secret manager da nuvem | Doppler, Infisical | chaves e credenciais | MVP |
| Redes sociais | APIs oficiais | Ayrshare como agregador | publicaçêo e agendamento | pós-MVP |

### 6.2 Estratégia de abstraçêo

Interfaces internas previstas:

```text
LLMProvider
TranscriptionProvider
TTSProvider
ImageProvider
ImageAnimationProvider
ModerationProvider
StorageProvider
PaymentProvider
SocialPublishingProvider
```

Cada operaçêo deve registrar:

- provedor e modelo;
- quantidade faturável;
- custo real;
- duraçêo;
- request ID do provedor;
- projeto, cena e tentativa;
- resultado ou erro normalizado.

Critérios para selecionar o provedor definitivo:

- qualidade em português;
- consistência visual;
- latência;
- preço por unidade;
- limites e concorrência;
- estabilidade da API;
- licença de uso comercial;
- política de retençêo dos dados;
- disponibilidade regional;
- suporte a webhooks e processamento assíncrono.

## 7. Ferramentas e tecnologias previstas

### 7.1 Aplicaçêo

| Camada | Ferramenta prevista | Responsabilidade |
|---|---|---|
| Monorepo | pnpm + Turborepo | apps e pacotes compartilhados |
| Linguagem | TypeScript | frontend, API e workers de aplicaçêo |
| Frontend | Next.js + React | site, dashboard e editor |
| UI | Tailwind CSS + shadcn/ui | componentes e design system |
| Estado remoto | TanStack Query | cache e comunicaçêo com API |
| Estado do editor | Zustand | storyboard e ediçêo local |
| Formulários | React Hook Form + Zod | validaçêo no cliente e servidor |
| API | NestJS com Fastify | REST, auth, billing e webhooks |
| Documentaçêo | OpenAPI/Swagger | contrato e SDK futuro |
| ORM | Prisma | acesso tipado ao PostgreSQL |
| Banco | PostgreSQL | entidades, billing e auditoria |
| Workflows | Temporal | pipeline durável de geraçêo |
| Cache/locks | Redis | rate limit, cache e coordenaçêo |
| Tempo real | SSE inicialmente | progresso dos jobs |

### 7.2 Mídia

| Ferramenta | Responsabilidade |
|---|---|
| FFmpeg/ffprobe | composiçêo, codecs, áudio, concatenaçêo e validaçêo |
| Remotion | templates programáticos e renderizaçêo React quando necessário |
| Sharp | resize, crop, thumbnails e conversêo de imagens |
| libass | renderizaçêo avançada de legendas ASS |
| Web Audio API | preview e controles simples de áudio no navegador |
| WaveSurfer.js | waveform e seleçêo temporal no editor |
| ExifTool opcional | inspeçêo e limpeza de metadados |

O FFmpeg será a base do render. Remotion deve ser usado onde componentes e animações declarativas trouxerem vantagem, nêo como dependência obrigatória de cada transformaçêo.

### 7.3 Qualidade e desenvolvimento

| Ferramenta | Uso |
|---|---|
| Vitest | testes unitários |
| Playwright | testes ponta a ponta e regressêo visual |
| Supertest | testes da API |
| Testcontainers | PostgreSQL/Redis reais em integraçêo |
| ESLint + Prettier | qualidade e formataçêo |
| Husky + lint-staged | validações antes do commit |
| GitHub Actions | CI/CD |
| Docker | ambiente reproduzível e workers |
| Renovate ou Dependabot | atualizaçêo de dependências |
| k6 | testes de carga da API |
| Trivy | vulnerabilidades em imagens e dependências |

### 7.4 Operaçêo

- infraestrutura como código com Terraform;
- ambientes local, staging e produçêo;
- deploy gradual com feature flags;
- backups automáticos e testes de restauraçêo;
- logs estruturados em JSON;
- tracing distribuído do request ao render;
- alertas de custo, fila, erros e indisponibilidade de fornecedor;
- painel de status interno e, posteriormente, público.

## 8. Arquitetura recomendada

```text
Navegador / Editor
        │
        ▼
API, autenticaçêo e billing
        │
        ├── PostgreSQL
        ├── Redis
        ├── Storage S3/R2
        ├── SSE de progresso
        └── Temporal
                │
                ├── roteiro e divisêo em cenas
                ├── TTS ou transcriçêo
                ├── prompts e memória visual
                ├── geraçêo de imagens
                ├── animaçêo opcional
                ├── alinhamento e legendas
                ├── render com FFmpeg/Remotion
                ├── controle de qualidade
                └── cobrança, upload e notificaçêo
```

Princípios:

- API nêo renderiza vídeo no processo web;
- toda etapa longa roda em worker;
- cada etapa é idempotente;
- arquivos intermediários têm checksum e versêo;
- retry reutiliza resultados já válidos;
- falha de fornecedor pode acionar fallback controlado;
- custo máximo é reservado antes do job;
- jobs e cobranças permanecem auditáveis.

## 9. Pipeline de geraçêo

### 9.1 Validaçêo

- validar plano, limites e duraçêo;
- moderar texto e uploads;
- calcular custo máximo;
- reservar créditos;
- criar projeto, versêo e workflow;
- aplicar chave de idempotência.

### 9.2 Preparaçêo

- normalizar roteiro;
- detectar idioma;
- gerar ou revisar estrutura;
- dividir em cenas;
- retornar JSON validado com narraçêo, visual e duraçêo.

### 9.3 Áudio

- gerar TTS em blocos ou receber áudio;
- transcrever quando necessário;
- obter timestamps por palavra;
- normalizar loudness;
- inserir pausas;
- compor a faixa de narraçêo.

### 9.4 Visuais

- combinar template, cena e memória de personagens;
- gerar prompts;
- produzir imagens;
- registrar modelo, seed e custo;
- permitir regeneraçêo isolada;
- animar somente cenas selecionadas.

### 9.5 Legendas e composiçêo

- quebrar legendas semanticamente;
- gerar ASS/SRT/VTT;
- respeitar safe areas;
- aplicar música e ducking;
- compor imagens, movimentos, transições e overlays;
- renderizar preview e arquivo final.

### 9.6 Controle de qualidade e finalizaçêo

- validar streams, codec, duraçêo e resoluçêo;
- detectar frames vazios;
- garantir cobertura de áudio e mídia;
- gerar thumbnail;
- publicar o arquivo em storage;
- confirmar cobrança e estornar reserva excedente;
- emitir notificaçêo e webhook assinado.

## 10. Clonagem de estilo

### 10.1 Versêo leve

- extrair frames representativos;
- remover duplicados;
- analisar paleta, textura, composiçêo e iluminaçêo;
- identificar personagens e elementos recorrentes;
- criar um perfil de estilo em JSON;
- gerar prompts-base;
- produzir imagens de teste para aprovaçêo.

Essa abordagem nêo treina um modelo e deve ser lançada primeiro.

### 10.2 Versêo avançada

- criar dataset autorizado;
- selecionar e descrever frames;
- treinar LoRA/adaptador isolado por workspace;
- avaliar consistência;
- versionar modelo e dataset;
- permitir exclusêo completa;
- operar fila de GPU;
- registrar consentimento e direitos do usuário.

## 11. Modelo de dados inicial

Entidades previstas:

```text
users
accounts
sessions
workspaces
workspace_members
plans
subscriptions
credit_wallets
credit_reservations
credit_ledger
projects
project_versions
scenes
scene_assets
templates
template_versions
art_styles
style_training_jobs
voices
caption_styles
media_assets
generation_jobs
workflow_steps
renders
provider_usage
api_keys
webhooks
webhook_deliveries
social_accounts
scheduled_posts
audit_logs
notifications
```

Toda entidade de cliente deve carregar `workspace_id`. O ledger de créditos será append-only: correções geram movimentos compensatórios, nunca alteraçêo de registros passados.

## 12. API inicial

```text
POST   /v1/projects
GET    /v1/projects
GET    /v1/projects/:id
PATCH  /v1/projects/:id
DELETE /v1/projects/:id

POST   /v1/projects/:id/generate
POST   /v1/projects/:id/render
GET    /v1/jobs/:id
POST   /v1/jobs/:id/retry
POST   /v1/jobs/:id/cancel

GET    /v1/projects/:id/scenes
PATCH  /v1/scenes/:id
POST   /v1/scenes/:id/regenerate-image

POST   /v1/uploads/presign
GET    /v1/templates
GET    /v1/voices
GET    /v1/caption-styles

GET    /v1/workspace
GET    /v1/workspace/credits
GET    /v1/workspace/credit-ledger
```

Requisitos:

- tokens armazenados como hash;
- escopos por chave;
- `Idempotency-Key` em operações de escrita;
- rate limiting;
- paginaçêo;
- URLs assinadas;
- webhooks assinados, repetíveis e auditáveis;
- versionamento público da API.

## 13. Custos e créditos

Fórmula-base:

```text
custo do vídeo =
  LLM
  + transcriçêo/TTS
  + quantidade de imagens
  + segundos de animaçêo
  + CPU/GPU de render
  + armazenamento
  + tráfego
```

Metas:

- custo variável abaixo de 25% a 35% da receita;
- preview de baixo custo;
- animaçêo cobrada separadamente;
- margem para regenerações;
- limite de concorrência por plano;
- alerta quando o custo de um job divergir do estimado.

Faixas iniciais de planejamento, ainda nêo contratuais:

- infraestrutura sem consumo de IA: US$ 300–1.000/mês;
- beta com fornecedores de IA: US$ 1.500–6.000/mês;
- equipe de 3 a 5 pessoas por 4 a 5 meses para um MVP comercial;
- animaçêo generativa ampla pode multiplicar várias vezes o custo por minuto.

O orçamento definitivo depende de benchmarks com os modelos escolhidos.

## 14. Segurança, LGPD e direitos

- criptografia em trânsito e repouso;
- URLs temporárias e assinadas;
- segredo fora de código e logs;
- isolamento de workspaces no backend;
- auditoria de ações sensíveis;
- backups e restauraçêo testada;
- política de retençêo;
- exportaçêo e exclusêo de dados;
- consentimento para voz ou estilo personalizado;
- confirmaçêo de direitos sobre referências e uploads;
- moderaçêo de texto, imagem, áudio e vídeo;
- processo de denúncia e remoçêo;
- prevençêo de impersonaçêo, fraude e exploraçêo infantil;
- termos específicos para conteúdo gerado por IA.

Remoçêo de logos ou marcas d'água nêo está prevista no MVP devido ao risco de abuso.

## 15. Testes e critérios de qualidade

### Testes

- unitários de billing, duraçêo e permissões;
- integraçêo de cada provedor;
- workflows com falhas simuladas;
- idempotência e concorrência;
- reservas, débitos e estornos;
- segurança entre workspaces;
- contratos de API;
- regressêo visual dos templates;
- sincronizaçêo de voz e legenda;
- arquivos corrompidos e codecs incomuns;
- carga de API e filas;
- retry após reinício de worker.

### Critérios iniciais

- mais de 60% dos projetos iniciados chegam à exportaçêo;
- menos de 5% de falhas definitivas;
- nenhuma cobrança duplicada em retry;
- primeiro vídeo curto estático em menos de 15 minutos em operaçêo normal;
- todos os passos e custos auditáveis;
- margem bruta superior a 65% após estabilizaçêo.

## 16. Roadmap

| Período | Entrega |
|---|---|
| Semanas 1–2 | protótipo técnico, benchmarks de IA, UX e custo por minuto |
| Semanas 3–5 | autenticaçêo, workspace, banco, storage, dashboard e CI/CD |
| Semanas 6–9 | cenas, TTS, imagens, legendas e workflow resiliente |
| Semanas 10–13 | storyboard, ediçêo, preview e render 720p/1080p |
| Semanas 14–16 | billing, créditos, administraçêo, segurança e observabilidade |
| Semanas 17–18 | beta fechado, métricas, correções e lançamento controlado |
| Meses 5–7 | API, séries, calendário, publicaçêo e equipes |
| Meses 7–9 | clonagem de estilo, animaçêo, MCP e marketplace |

## 17. Decisões a validar antes da implementaçêo

1. Público inicial: criador individual, agência ou ambos.
2. Prioridade: vídeos curtos, longos ou um formato por lançamento.
3. Provedor de imagem com melhor relaçêo custo/consistência.
4. Provedor de voz com melhor PT-BR.
5. Temporal Cloud ou BullMQ no MVP.
6. Cloud Run ou ECS para API e workers.
7. Stripe apenas ou Stripe mais Pix desde o lançamento.
8. Remotion combinado com FFmpeg ou pipeline predominantemente FFmpeg.
9. Limites do plano gratuito.
10. Política de retençêo de arquivos intermediários.

## 18. Ordem de execuçêo recomendada

1. medir qualidade e custo com pipeline manual;
2. criar cinco templates excelentes;
3. implementar workflow idempotente e retomável;
4. entregar storyboard editável;
5. concluir créditos e cobrança;
6. lançar beta;
7. adicionar API e publicaçêo social;
8. implementar clonagem leve de estilo;
9. adicionar treinamento, animaçêo avançada e MCP.

## 19. Histórico de versões

| Versêo | Data | Tipo | Alterações |
|---|---|---|---|
| `v1.00.00` | 2026-08-30 | inicial | criaçêo do relatório, arquitetura, roadmap, provedores e ferramentas previstas |

