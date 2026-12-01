# arka-atividades

Atividades educativas de código aberto usadas pelo **Arka** (plataforma infantil curada pelos pais), traduzidas para o
português do Brasil e adaptadas para rodar dentro do Arka, cada uma na sua pasta, servidas em `/atividades/<id>/`.

Este repositório reúne **obras de terceiros**. Cada pasta mantém o `LICENSE` e o `NOTICE` originais.
O catálogo (`catalogo.json`) diz de onde veio cada atividade, a licença e quem traduziu.

## Atividades (v1.0.0)
| id | Origem | Licença | Tradução pt-BR |
|---|---|---|---|
| abecedario | Sugarizer/Abecedarium.activity | Apache-2.0 | Sugarizer |
| caligrafia | Sugarizer/Calligra.activity | Apache-2.0 | Sugarizer |
| abaco | Sugarizer/Abacus.activity | Apache-2.0 | Arka |
| tangram | Sugarizer/Tangram.activity | Apache-2.0 | sem pt (inglês) |
| relogio | Sugarizer/Clock.activity | Apache-2.0 | Sugarizer |
| fracoes | Sugarizer/FractionBounce.activity | Apache-2.0 | Arka |
| engrenagens | Sugarizer/Gears.activity | Apache-2.0 | sem pt (inglês) |
| labirinto | Sugarizer/MazeWeb.activity | Apache-2.0 | Sugarizer |
| implode | Sugarizer/Implode.activity | Apache-2.0 | Arka |
| vira-vira | Sugarizer/Flip.activity | Apache-2.0 | Arka |
| reflexo | Sugarizer/Reflection.activity | Apache-2.0 | Arka |
| corpo-humano | Sugarizer/HumanBody.activity | Apache-2.0 | Arka |
| cadeia-alimentar | Sugarizer/FoodChain.activity | Apache-2.0 | Sugarizer |
| planetas | Sugarizer/Planets.activity | Apache-2.0 | Arka |
| constelacoes | Sugarizer/Constellation.activity | Apache-2.0 | Sugarizer |
| lua | Sugarizer/Moon.activity | Apache-2.0 | Sugarizer |
| pintura | Sugarizer/Paint.activity | Apache-2.0 | Sugarizer |
| musica-tamtam | Sugarizer/TamTamMicro.activity | Apache-2.0 | Sugarizer |
| quadrinhos | Sugarizer/Fototoon.activity | Apache-2.0 | Sugarizer |
| memoria | Sugarizer/Memorize.activity | Apache-2.0 | Arka |

## Origem e créditos
- **Sugarizer** — https://github.com/llaske/sugarizer — © Lionel Laské e colaboradores, licença Apache 2.0
  (texto em `LICENSE-APACHE-2.0`). Imagens e sons do Abecedário: Art4Apps (CC BY-SA 4.0); letras: Vicki Wenderlich;
  instrumentos: TamTam Mini. Demais créditos de cada atividade nos arquivos `CREDITS*`/`credits*` e `NOTICE` da pasta.

## O que o Arka mudou (Apache 2.0, seção 4b)
- `locales/pt.json` novos (tradução Arka) em: memoria, planetas, abaco, reflexo, implode, vira-vira, fracoes, corpo-humano;
  `cadeia-alimentar/locales/pt.json` é cópia do `pt_BR.json` original.
- `corpo-humano/js/network.js`: os modelos 3D são sempre carregados localmente (sem acesso a servidores externos).
- `abecedario`: removidos áudios e bases em espanhol e francês (o Arka usa português + inglês).
- Removidos arquivos de desenvolvimento (testes, `setup.py`, `package-lock.json`).

## Como o Arka usa
O pacote da release é extraído em `/opt/arka/atividades` (montado como `/atividades` no contêiner, só leitura).
A API lê `catalogo.json` na partida e mostra cada atividade no seu Mundo.
