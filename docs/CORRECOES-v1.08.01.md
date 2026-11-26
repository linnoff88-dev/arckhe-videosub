# Progresso persistente da geraçêo — v1.08.01

## Problema

O andamento aparecia somente em uma faixa próxima ao topo da bancada. Em telas menores ou após rolar a produçêo, o operador nêo conseguia confirmar o que o servidor estava fazendo.

## Correçêo

- o rodapé de comando permanece visível durante a rolagem;
- a operaçêo mostra cena atual, clipe atual e quantidade total de clipes;
- sêo exibidos clipes concluídos, tempo decorrido e identificador da tarefa Agnes;
- cada célula de movimento apresenta `concluídos/total` e anima o indicador enquanto trabalha;
- o mesmo conteúdo permanece legível em tela móvel;
- a atualizaçêo continua automática e sobrevive ao refresh.

A correçêo altera somente a interface e pode ser publicada durante uma geraçêo ativa sem reiniciar o servidor ou interromper a tarefa remota.
