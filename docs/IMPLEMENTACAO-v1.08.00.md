# Storyboard semântico e revisêo por clipe — v1.08.00

## Objetivo

Cada clipe de uma mesma cena passa a representar exclusivamente o trecho de locuçêo que ocupa seu tempo. A continuidade entre os planos é estética; assunto, açêo, ambiente e enquadramento precisam variar para evitar a repetiçêo de uma mesma imagem durante toda a narraçêo.

## Novo fluxo

O pipeline ganhou a etapa **Storyboard**, posicionada entre Imagem e Movimento:

1. a duraçêo real da voz define quantos clipes o perfil Agnes comporta;
2. a locuçêo é dividida em trechos temporais completos;
3. o Codex cria uma intençêo visual em português e um prompt visual em inglês para cada trecho;
4. Agnes Imagem gera um quadro específico para cada plano;
5. a execuçêo para para o operador revisar todos os quadros;
6. somente após aprovaçêo, Agnes Video anima os quadros existentes.

Gerar ou refazer um quadro nêo envia uma tarefa de vídeo. Refazer apenas **Movimento em diante** preserva o storyboard aprovado.

## Regras editoriais

- o quadro deve explicar o conteúdo falado, nêo apenas preencher tempo;
- assunto principal, açêo, ambiente e câmera nêo se repetem dentro da cena;
- paleta, iluminaçêo e materiais mantêm continuidade visual;
- cérebro brilhante, robô genérico, cristal, esfera flutuante e abstrações decorativas sêo proibidos quando nêo forem exigidos pela locuçêo;
- imagens nêo contêm texto, interface, marca ou logotipo;
- composiçêo vertical exige sujeitos em pé, gravidade correta, horizonte nivelado e área central segura.

O planejador determinístico usado em modo simulado aplica padrões de câmera distintos. No modo real, o Codex produz o storyboard estruturado com as mesmas restrições.
O servidor valida a unicidade dos quatro eixos antes de gerar imagens, solicita uma segunda versêo automaticamente quando encontra repetiçêo e interrompe a etapa sem enviar animações se a repetiçêo persistir.

## Interface e render

- cada plano mostra miniatura, trecho falado, duraçêo e intençêo visual;
- qualquer quadro pode ser visto no monitor antes de existir vídeo;
- quadro e animaçêo possuem ações separadas por clipe;
- os formatos aparecem com destino explícito: horizontal 16:9, vertical 9:16 e quadrado 1:1;
- as legendas finais usam DejaVu Sans Bold, tamanho legível, fundo semitransparente e margens seguras maiores, especialmente em 9:16.

## Persistência e compatibilidade

A tabela `scene_clips` recebe o campo `visual_intent` por migraçêo automática. Projetos antigos continuam abrindo; clipes antigos recebem uma descriçêo de compatibilidade até o storyboard ser recriado.

## Provedores usados

- **Codex OAuth:** decomposiçêo semântica e prompts distintos;
- **Agnes Imagem:** quadros revisáveis por trecho;
- **Agnes Video 2.5 Flash:** animaçêo somente após aprovaçêo;
- **ElevenLabs:** duraçêo real da narraçêo que governa a divisêo;
- **FFmpeg:** montagem, mixagem e tipografia das legendas.
