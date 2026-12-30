# PROJECT TITAN v1.0 — TITANCORE GAMES

Jogo 3D de mundo aberto em terceira pessoa, tema faroeste, feito para rodar no
navegador (celular Android e PC). Um único `index.html` + Three.js r128 via CDN;
todo o resto (modelos, texturas, sons) é procedural, gerado por código.

## Como executar

1. Extraia o ZIP.
2. Abra `index.html` no navegador (precisa de internet na primeira vez para
   baixar o Three.js do CDN). Se o navegador bloquear arquivo local, sirva a
   pasta com qualquer servidor estático, ex.: `python3 -m http.server` e abra
   `http://localhost:8000`.
3. No celular, use em **paisagem** (deitado). O preset padrão no celular é
   MÉDIO; se travar, baixe para BAIXO ou BRUTAL nas Configurações.

## O que funciona de verdade (v1)

- **Menu** Novo Jogo / Continuar (save em `localStorage`) / Configurações
  (preset gráfico, volume, sensibilidade) / Como Jogar; pausa, HUD,
  inventário com fabricação, mapa 2D com objetivo, tela de morte/respawn.
- **Mundo ~600×600 m procedural**: relevo por função de altura, montanhas nas
  bordas, floresta instanciada (até 900 árvores), rochas, grama instanciada,
  lago + rio com água animada, estradas de terra, vila "Titan Creek" com 10
  construções (saloon, loja e xerife com interior explorável e porta de
  2,25 m; telhado some ao entrar para a câmera enxergar), caverna com túnel e
  baú de tesouro, acampamento de bandidos.
- **Ciclo dia/noite completo** (~12 min), sol/lua/estrelas, lâmpadas acendem à
  noite; **clima dinâmico** (limpo/nublado/chuva com partículas/neblina);
  partículas ambientais (pólen de dia, vagalumes à noite).
- **Personagem procedural** (chapéu, olhos e ponta das botas na frente — +Z,
  auditado numericamente): andar, correr, pular, agachar, mirar/atirar, soco,
  câmera orbitável com zoom, colisão com terreno/prédios/árvores, gravidade.
- **Controles**: WASD/setas, Shift, Espaço, C/Ctrl, E, F/clique, R, I, M, Esc,
  F3 (overlay de debug com preset/fps/posição). Celular: joystick, arrastar
  para câmera, botões ATIRAR/PULAR/USAR/CORRER/AGACHAR/MOCHILA/MAPA/II.
- **IA** (steering + desvio de colisores; **não é navmesh**): 8 NPCs com rotina
  na vila que fogem de tiro; xerife persegue e multa quem está "procurado";
  cavalos pastando/fugindo; veados que pastam e fogem (agachado chega mais
  perto); lobos que caçam à noite e mordem; pássaros voando de dia; bandidos
  que patrulham, **investigam o ruído do tiro**, perseguem e atiram de volta.
- **Missões**: cadeia principal em 6 etapas (xerife → coletar madeira/pedra →
  caçar veado → voltar → defender a vila → tesouro na caverna) + 2 secundárias
  (entrega da loja; recompensa por 3 lobos, repetível). Marcador dourado no
  mundo e no mapa.
- **Jogabilidade**: inventário real (madeira, pedra, carne crua/assada, pele,
  erva, munição, bandagem, dinheiro, encomenda); coleta em árvores/rochas/
  ervas/corpos; fabricação (bandagem, munição, fogueira colocável); assar
  carne na fogueira; sobrevivência (vida/fome/sede/energia, beber no lago,
  comer no saloon, dormir na cama/fogueira); revólver com tambor de 6,
  recarga e munição; **cavalo montável** (Trovão no curral; selvagens podem
  fugir e depois ficam mansos) com galope e stamina; salvamento automático e
  manual (posição, inventário, missões, hora, clima, baú).
- **Física simples**: gravidade, colisões círculo×AABB/círculo, barris que
  tombam/rolam ao empurrar ou atirar (impulso), traçantes de projétil.
- **Áudio 100% procedural (WebAudio)**: vento, chuva, pássaros de dia, grilos à
  noite, passos, galope, tiro, recarga, uivo de lobo, relincho, música ambiente
  gerada por acordes que muda em combate; pan/volume por distância para sons
  do mundo (espacial simples).
- **Presets reais** (mudam resolução, sombras, contagens, névoa e o tipo de
  material Lambert↔Standard):

  | Preset | Resolução | Sombras | Árvores | Grama | Partículas | Névoa | Material |
  |---|---|---|---|---|---|---|---|
  | BRUTAL | ×0,55 | desligadas | 220 | 0 | 120 | 150 m | Lambert |
  | BAIXO | ×0,75 | 512 | 380 | 700 | 300 | 210 m | Lambert |
  | MÉDIO | ×1,0 | 1024 | 560 | 1.800 | 600 | 280 m | Standard |
  | ALTO | ×1,35 | 2048 | 760 | 3.400 | 1.100 | 360 m | Standard |
  | CINEMÁTICO | ×1,8 | 2048 | 900 | 5.500 | 1.800 | 460 m | Standard |

## Limitações honestas (o teto do navegador)

- **Não é** Red Dead Redemption 2 nem "AAA": é um jogo de navegador feito de
  geometria procedural. Sem modelos/texturas de estúdio.
- **Sem ray tracing, sem iluminação global real, sem texturas 8K.** Texturas
  procedurais em canvas de **256×256 px** (madeira, terra, grama, pedra,
  telhado, lona). Iluminação = hemisférica + sol com sombras dinâmicas +
  luzes pontuais (lâmpadas/fogueiras). Materiais Standard (PBR aproximado) só
  nos presets MÉDIO+; `metalness` só em metal de verdade (arma, fivela,
  estrela do xerife, anéis do barril, fecho do baú) e `envMapIntensity ≤ 0,55`.
- **Água é fake**: material transparente animado com brilho especular; não
  reflete o cenário de verdade. Neblina é fog linear, não volumétrica real.
- **Sem carroça** nesta v1 — o veículo é o cavalo. Sem natação (o lago é raso
  nas margens; beber é na beira). Sem navmesh: a IA usa steering + desvio.
- Animações são procedurais (seno nos membros), não captura de movimento.
- Precisa de internet para o CDN do Three.js. Save fica no navegador
  (`localStorage`), não na nuvem.

## Relatório de testes (o que foi realmente testado)

Suíte headless em Node (`test_headless.js`, incluída no ZIP) com **Three.js
r128 real** e stubs de DOM/WebGL — prova **lógica**, não visual:

- **66/66 verificações passaram**, estáveis em 5 execuções seguidas.
- Cobertura: init e contagens de atores; os 5 presets com contagens reais de
  árvores/grama/rochas; movimento W, orientação numérica do modelo em 4
  direções (dot = 1,00), pulo (+0,82 m e pouso), agachar, joystick touch,
  colisão AABB contra parede; coleta de madeira, craft de bandagem/munição/
  fogueira, assar e comer carne, beber no lago; **cadeia de missões completa
  0→6** pelos sistemas reais (falar, coletar, atirar no veado, saquear,
  defender a vila de 4 bandidos, abrir o baú +$250); secundárias de entrega
  (+$20) e recompensa de lobos (+$45); NPC foge de tiro, bandido investiga
  ruído, lobo persegue à noite, xerife persegue e multa; montar/galopear
  (Δz = 15,3 m, stamina drena)/desmontar; recarga, soco sem munição, barril
  empurrado por tiro; virada de dia, chuva, fome drenando vida, morte e
  respawn; save/load round-trip exato; auditoria estática
  (`envMapIntensity ≤ 0,55`, metalness só em metal, porta 2,25 m > personagem
  1,8 m, grama máx. 0,72 m, todos os 49 ids de DOM usados existem).
- `node --check` no script extraído: OK.
- Para rodar: baixe o `three.min.js` r128 e execute
  `node test_headless.js caminho/three.min.js`.

**Não testado headless (só a tela real confirma):** render WebGL de verdade,
aparência dos modelos/materiais, HUD no celular em paisagem sem sobreposição,
áudio audível, desempenho/FPS no aparelho. Isso depende do print/teste no
celular — se algo estiver torto (modelo de costas, HUD cortado, material
brilhante demais), manda o print que a correção é na causa.

## Arquivos

- `index.html` — o jogo inteiro (código-fonte completo).
- `README.md` — este arquivo.
- `test_headless.js` — suíte de testes de lógica descrita acima.
