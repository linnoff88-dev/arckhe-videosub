# Clipes orientados pela locuçêo — v1.06.05

## Problema corrigido

O planejamento anterior criava prompts ligeiramente diferentes, mas enviava a mesma imagem inicial da cena para todos os clipes. Como a Agnes Video trabalha em modo keyframe, o resultado tendia a repetir a mesma composiçêo.

## Nova estratégia

Ao refazer o movimento de uma cena, o VideoSub agora:

1. calcula quantos clipes a duraçêo real da voz exige;
2. divide a narraçêo em trechos contíguos e preserva a ordem da fala;
3. cria um prompt visual específico para cada trecho;
4. gera uma imagem Agnes exclusiva para cada clipe;
5. anima cada imagem com Agnes Video 2.5 Flash;
6. monta os clipes na ordem e mantém a voz contínua na prévia da cena.

O manifesto no inspetor mostra o trecho da locuçêo associado a cada clipe e informa se ele já possui um quadro próprio. Assim, o operador consegue validar a relaçêo entre fala e visual antes da montagem final.

## Compatibilidade

Clipes gerados em versões anteriores continuam preservados. Eles aparecem como **sem quadro próprio**. Para aplicar a nova estratégia, use **Refazer movimento** na cena; isso recria o conjunto de clipes com imagens específicas.

## Validaçêo

- segmentaçêo da narraçêo coberta por teste automatizado;
- prompts distintos verificados para todos os clipes planejados;
- migraçêo automática e nêo destrutiva das colunas de clipe;
- TypeScript, testes e build de produçêo validados.
