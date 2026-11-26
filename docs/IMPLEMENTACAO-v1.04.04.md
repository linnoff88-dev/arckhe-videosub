# Implementaçêo v1.04.04 — direçêo por prompt, trilhas e clipes adaptativos

## Entrega

A versêo `v1.04.04` acrescenta quatro recursos ao produto local sem remover a ediçêo direta existente:

1. ediçêo por prompt da cena selecionada ou do roteiro completo, usando Codex OAuth;
2. linha de voz e linha de música separadas, com volume independente;
3. planejamento automático de um ou mais clipes a partir da duraçêo real da narraçêo;
4. painel de provedores com estado, modelos, recursos e estratégia de vídeo.

## Fluxo editorial

Depois de criar o roteiro, o operador pode escrever uma instruçêo e escolher o escopo `Cena selecionada` ou `Projeto inteiro`. Uma ediçêo de narraçêo invalida voz, clipes, legendas e render relacionados. Uma ediçêo visual invalida imagem, clipes e render. A ediçêo manual da cena continua disponível no monitor lateral.

## Sincronizaçêo e estratégia de clipes

A duraçêo medida pelo `ffprobe` no arquivo produzido pelo ElevenLabs é a fonte de verdade da cena. O adaptador do provedor recebe essa duraçêo e cria o plano de clipes.

- `agnes-video-2.5-flash`: contrato por segundos, clipes inteiros de 4 a 12 segundos, 720P e proporções permitidas pela API;
- `agnes-video-v2.0`: contrato por quadros, com cálculo no padrêo `8n+1` e até 441 quadros;
- estratégia `provider`: divide a narraçêo em até `AGNES_MAX_CLIPS_PER_SCENE` clipes;
- estratégia `single`: solicita um único clipe e o renderizador ajusta localmente a cobertura visual.

Cada clipe persiste modelo, provedor, prompt, posiçêo, duraçêo planejada, duraçêo real, arquivo, estado e erro. Projetos antigos que possuam somente `video_path` continuam válidos.

## Áudio

A voz e a música aparecem como pistas distintas. A música é enviada pelo navegador como arquivo de áudio e armazenada somente no projeto local. Durante o render:

- a voz mantém a duraçêo do vídeo;
- a música é repetida se for menor que o projeto;
- há entrada e saída suaves;
- a música sofre reduçêo automática enquanto existe voz;
- `voiceVolume` e `musicVolume` permanecem nas configurações do projeto.

## Banco e API

A migraçêo é aditiva: `projects` recebe `music_path` e `music_duration`; `scene_clips` guarda os clipes. Novas rotas:

- `POST /api/projects/:id/edit-prompt`;
- `POST /api/projects/:id/music`;
- `DELETE /api/projects/:id/music`.
- `POST /api/clips/:clipId/animate` para repetir somente um segmento.

`GET /api/health` expõe capacidades sem retornar credenciais.

## Validaçêo

- typecheck de servidor e web;
- build de produçêo;
- 9 testes automatizados;
- render vertical H.264/AAC com legenda, voz e música;
- ediçêo por prompt em modo de teste;
- planejamento de três clipes para uma narraçêo de 26 segundos;
- inspeçêo visual desktop e mobile;
- detector Impeccable sem achados mecânicos.
