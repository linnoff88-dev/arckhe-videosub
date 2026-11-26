ï»¿# VideoSub local

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

MVP local que transforma conteêÂºdo escrito em um vêÂ­deo MP4, mantendo cada etapa visêÂ­vel para revisêÂ£o: roteiro, voz, imagens, movimento opcional, legendas e render.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## Requisitos

- Node.js 22 ou superior;
- pnpm 10;
- FFmpeg e FFprobe no `PATH` (o FFmpeg precisa incluir o filtro `subtitles` para gravar legendas no vêÂ­deo);
- para o modo real: Codex CLI instalado e autenticado (`codex login`), alêÂ©m das chaves Agnes e ElevenLabs.

## Executar

```bash
cp .env.example apps/server/.env
pnpm install
pnpm dev
```

Abra `http://localhost:5173`. A configuraêÂ§êÂ£o padrêÂ£o usa Codex OAuth, ElevenLabs e Agnes reais. Preencha `apps/server/.env` antes de gerar voz ou imagens. Para testes explêÂ­citos, cada adaptador pode ser trocado individualmente para `mock`.

Com `HOST=0.0.0.0`, a aplicaêÂ§êÂ£o compilada tambêÂ©m fica disponêÂ­vel na rede local em `http://IP-DA-MAQUINA:3333`. NêÂ£o encaminhe essa porta para a internet: esta versêÂ£o nêÂ£o possui login de usuêÂ¡rio.

O arquivo deve ficar em `apps/server/.env`, pois os scripts filtrados do pnpm executam o servidor a partir desse diretêÂ³rio. O OAuth do Codex nêÂ£o êÂ© salvo no `.env`; o servidor reutiliza a sessêÂ£o local criada por `codex login`.

## Comandos

```bash
pnpm dev        # web + API em modo desenvolvimento
pnpm test       # testes da interface e API
pnpm typecheck  # validaêÂ§êÂ£o TypeScript
pnpm build      # aplicaêÂ§êÂ£o de produêÂ§êÂ£o
pnpm start      # serve API, mêÂ­dia e web compilada
```

### OperaêÂ§êÂ£o em segundo plano

```bash
./start.sh      # inicia e grava PID/log em .runtime/
./stop.sh       # encerra somente o processo registrado
./atualiza.sh   # atualiza, valida, compila e reinicia
```

O `atualiza.sh` cancela a atualizaêÂ§êÂ£o quando encontra alteraêÂ§êÂµes locais no Git, evitando sobrescrevêÂª-las.

`pnpm start` nêÂ£o compila a aplicaêÂ§êÂ£o. Para executar a versêÂ£o de produêÂ§êÂ£o, rode primeiro `pnpm build`, depois `pnpm start`, e abra `http://localhost:3333` (ou a porta definida por `PORT`).

## ConfiguraêÂ§êÂ£o

As variêÂ¡veis disponêÂ­veis estêÂ£o documentadas em [`.env.example`](./.env.example). As essenciais sêÂ£o:

- `CODEX_PROVIDER=codex`: usa o Codex OAuth real;
- `VOICE_PROVIDER=elevenlabs`: usa voz real da ElevenLabs;
- `IMAGE_PROVIDER=agnes` e `VIDEO_PROVIDER=agnes`: usam mêÂ­dia real da Agnes;
- qualquer provedor pode receber `mock` somente em testes controlados;
- `PORT` e `WEB_ORIGIN`: porta da API e origem permitida pelo CORS no desenvolvimento;
- `DATA_DIR`: banco SQLite e mêÂ­dias, resolvidos a partir da raiz do repositêÂ³rio;
- `CODEX_PATH` e `CODEX_MODEL`: executêÂ¡vel e modelo opcionais do Codex;
- `AGNES_*` e `ELEVENLABS_*`: credenciais e modelos dos provedores reais.

O perfil recomendado de vêÂ­deo êÂ© `agnes-video-2.5-flash`. Ele trabalha com clipes de 4ê¢â¬â12 segundos; o VideoSub usa a duraêÂ§êÂ£o real da voz para decidir automaticamente quantos clipes gerar por cena. A interface tambêÂ©m aceita mêÂºsica local, volumes separados e ediêÂ§êÂ£o do roteiro por prompt.

Os projetos ficam em `data/videosub.db` e as mêÂ­dias em `data/projects/<id>/`. O diretêÂ³rio inteiro êÂ© ignorado pelo Git.

Consulte [a documentaêÂ§êÂ£o do projeto](./docs/README.md), [os provedores previstos](./docs/PROVEDORES-E-FERRAMENTAS-v1.01.00.md) e [o sistema visual](./DESIGN.md).

---

Projeto  - ARCKHÉe