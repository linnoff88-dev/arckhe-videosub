# Correções de visibilidade do prompt — v1.04.05

A ediçêo por prompt funcionava no servidor, mas o andamento e o resultado nêo permaneciam visíveis na interface. Quando o Codex alterava apenas a direçêo visual e mantinha título/narraçêo, o operador podia concluir incorretamente que nada aconteceu.

## Correções

- cronômetro e mensagem explícita enquanto o Codex processa;
- comprovante persistente após a conclusêo;
- registro de escopo, cena, campos alterados, duraçêo e artefatos invalidados;
- indicaçêo direta das próximas mídias que precisam ser regeneradas;
- migraçêo aditiva com `projects.last_prompt_edit`;
- backfill do comprovante da ediçêo realizada em 1º de setembro de 2026 na cena “Uma inteligência para quase tudo”.

## Validaçêo

- typecheck, 9 testes e build aprovados;
- comprovante confirmado na API e na interface;
- servidor local e rede respondendo como `v1.04.05`.
