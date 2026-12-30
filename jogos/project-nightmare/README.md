# PROJECT NIGHTMARE v2.5 · Gamepad · Menu com capa · DLC A Ala Selada — TITANCORE GAMES

Jogo de terror 3D em primeira pessoa, jogável direto no navegador.
Um único `index.html` autossuficiente (Three.js via CDN; texturas do mundo,
modelo da criatura e sons são procedurais; a capa oficial do menu vai
embutida no próprio arquivo).

Você acorda num carro quebrado no Vale do Silêncio: floresta chuvosa com
neblina, a casa antiga dos Vilela (lustre de velas, madeira rangendo), o
Hospital Santa Noite abandonado e a Instalação 9, um túnel industrial
subterrâneo cheio de canos e lâmpadas penduradas. E algo que escuta.

A **v2.5** adiciona **suporte completo a gamepad** (Xbox, PlayStation e
genéricos Bluetooth/USB, mapping padrão da Gamepad API): analógicos de
verdade, menus 100% navegáveis no controle e vibração. A **v2.4.1** corrige
o monstro andando **de costas** (print do Kael na DLC)
e o visual prateado da Zeladora. A **v2.4** coloca a **capa oficial** como fundo do menu principal (arte com
o sedã escuro, a casa dos Vilela com o lustre aceso, o Hospital Santa Noite,
a criatura na neblina e a lanterna em primeiro plano), com os botões num
painel translúcido na parte inferior — sem duplicar o título que já vem
desenhado na arte. A **v2.3** trouxe a primeira DLC, **A Ala Selada**: um capítulo separado e
jogável no subsolo do Hospital Santa Noite (detalhes abaixo), sem tocar no
save da campanha principal. A **v2.2** foi o polimento visual da edição
gráfica, a partir de prints reais
do celular testando a v2.1 (HUD mobile e floresta escura já aprovados):
mesma campanha, IA, áudio, história, save e controles da v1. A **v2** foi o salto gráfico: mesma campanha, IA, áudio, história, save e
controles da v1 — com um salto visual grande e um novo preset **CINEMÁTICO**
para quem tem máquina forte. Quem joga no Android continua com o **BRUTAL**
leve de verdade. **Save compatível com a v1** (mesma chave de
`localStorage`).

## Changelog v2.5 (suporte completo a gamepad 🎮)

- **Analógicos de verdade.** Esquerdo move com intensidade proporcional —
  inclinar pouco anda devagar e faz **menos ruído de verdade na IA**
  (o ruído agora escala com a velocidade real; vale também para o
  teclado/toque). Direito olha com o mesmo clamp de pitch do mouse.
  Zona morta **radial** com reescala (padrão 0,14, configurável até 0,35):
  analógico parado ou com drift leve não move nem gira a câmera.
  Curva de resposta suave nos dois analógicos, sensibilidade do direito
  e opção de inverter o eixo Y nas Configurações.
- **Menus 100% no controle.** Menu principal (com capa), tela/intro da
  DLC, Como Jogar, Configurações, pausa, inventário, documento, morte e
  finais navegáveis com D-pad ou analógico esquerdo (repeat controlado:
  atraso inicial + repetição), foco visual claro, **A** confirma,
  **B** volta, analógico direito rola painéis/documentos, LB/RB ajustam
  a opção focada nas Configurações e alternam a seleção no inventário.
  Nas Configurações, esquerda/direita troca preset, sliders e checkboxes.
  Nenhum botão fica inalcançável; com save existente, o foco inicial do
  menu principal cai em **Continuar**.
- **Inventário selecionável** (gamepad, mouse e toque): itens e documentos
  lidos viram seleção de verdade — A/clique na lanterna alterna a luz,
  num documento relê, nos demais mostra para que serve.
- **Detecção e UX.** Aviso discreto ao conectar/desconectar
  ("Controle conectado: <nome>"), status do controle nas Configurações e
  em Como Jogar, prompt de interação pelo último dispositivo usado
  (**A** no gamepad, **USAR** no toque, **E** no teclado) e controles
  touch somem enquanto o gamepad é o último input (voltam ao tocar na
  tela). Desconectar no meio do jogo **pausa e zera o input** — o
  personagem nunca anda sozinho. Jogando no gamepad, o jogo não pede
  Pointer Lock.
- **Vibração dual-rumble** (quando o controle/navegador suporta): dano,
  jumpscare/ataque, início de perseguição, evento forte (vulto/gaveta) e
  confirmação leve nos finais. Ligável/desligável nas Configurações;
  sem suporte, falha em silêncio.
- Settings novos (`padSens`, `padDeadzone`, `padInvertY`, `padVibration`)
  com defaults sensatos e normalização — **settings e saves antigos
  carregam sem quebrar**. Campanha, DLC, saves, presets, capa, HUD
  mobile, teclado/mouse e toque preservados.

### Mapeamento do gamepad (padrão Xbox / PlayStation)

| Botão | No jogo | Nos menus |
|---|---|---|
| Analógico esquerdo | Mover (proporcional; devagar = silencioso) | Navegar |
| Analógico direito | Olhar | Rolar painel/documento |
| A / Cruz | Interagir / pegar / abrir porta | Confirmar |
| B / Círculo | Agachar liga/desliga | Voltar / fechar / retomar |
| X / Quadrado | Lanterna | — (na pausa: volta e alterna a lanterna) |
| Y / Triângulo | Inventário | Fecha inventário; na pausa abre inventário |
| LB / L1 | Mostrar objetivo | Ajustar opção (−) / seleção anterior / rolar ↑ |
| RB / R1 | Reler último documento | Ajustar opção (+) / próxima seleção / rolar ↓ |
| LT / L2 (segurar) | Agachar | — |
| RT / R2 (segurar) | Correr | — |
| L3 (segurar) | Correr (alternativo) | — |
| R3 | Centralizar a câmera (pitch) | — |
| Start / Options | Pausa | Retomar / confirmar |
| Select / Share | Mostrar objetivo | — |
| D-pad ↑ ↓ ← → | Objetivo / inventário / lanterna / interagir | Navegar (←/→ ajusta nas Configurações) |

> **Para acordar o controle:** a maioria dos navegadores só expõe o
> gamepad depois que você **aperta um botão** dele com a página aberta.
> Em alguns WebViews de celular e no Safari/iOS o suporte à Gamepad API
> (e à vibração) é limitado ou inexistente — nesses casos o jogo segue
> normal no toque/teclado. Controles com mapping não-padrão podem ter
> botões trocados.

## Changelog v2.4.1 (monstro de costas — correção do print)

- **Orientação corrigida na causa.** O modelo da criatura foi montado com a
  frente em **+Z local** (olhos, mandíbula, avental, chaves e dedos dos pés
  em z>0; espinhos das costas em z<0), mas o movimento e o cone de visão
  usavam a convenção da câmera do jogador, `(-sin, -cos)` — exatamente o
  oposto. Resultado: ela se deslocava de costas, com o avental e as chaves
  virados para trás. Agora movimento, `wantYaw` e visão usam todos a
  convenção do modelo: frente no mundo = `(sin(yaw), cos(yaw))`, com
  `rotation.order='YXZ'` para a inclinação de perseguição pender para a
  frente real. Vale para a **Zeladora e para a criatura da campanha**
  (mesmo código/modelo); a IA não mudou — a Zeladora continua cega e
  caçando pelo som, e o cone de visão da campanha continua apontando para
  onde ela anda, agora também para onde ela *olha*.
- **Fim do manequim prateado.** Pele/uniforme escuros e foscos
  (`0x0b0d10`, roughness `.94`, metalness `0`, envMapIntensity `.05`),
  rim light bem mais fraco, avental sujo escuro (`0x37352c`) sobre um
  uniforme escuro novo no torso, olhos da Zeladora apagados/vermelhos
  também no material (não só no halo).
- **Altura no subsolo.** A Zeladora agora tem 82% da escala na DLC: o topo
  da touca fica a ~3,04 m, abaixo da base das vigas do corredor (3,17 m) —
  a cabeça não some mais atrás da viga. Na floresta, a criatura mantém os
  ~3,66 m.
- Saves, capa no menu, presets, HUD mobile e as duas campanhas intactos.

## Changelog v2.4 (capa oficial no menu)

- **Capa como fundo do menu principal**, embutida em base64 no `index.html`
  (continua rodando com o arquivo único): original de 2048×1152 / 668 KB
  otimizada para 1600×900 em WebP qualidade 76 (**113.688 bytes**; o
  `index.html` foi de 201.416 para 358.150 bytes com a arte embutida). O ZIP também traz a capa
  otimizada como arquivo separado (`capa.webp`) para guardar/usar.
- Como a arte já traz **PROJECT NIGHTMARE** e **TITANCORE GAMES** desenhados,
  o título HTML duplicado some quando a capa carrega; ficam só a frase, o
  selo de versão e os botões num painel escuro translúcido com blur leve na
  parte inferior (DLC em destaque). Se a imagem falhar, volta o menu escuro
  com título da v2.3.
- **Paisagem de celular** (altura baixa): painel compacto em 3 colunas, título
  da capa livre no topo, nada cortado. **Retrato**: capa inteira no topo, sem
  cortar o título, botões no escuro abaixo. Zoom lento e discreto na arte
  (desligado em retrato e com `prefers-reduced-motion`).
- Telas secundárias (DLC, como jogar, configurações, pausa, inventário,
  morte e finais) usam a capa bem escurecida atrás dos painéis; documento
  mantém o fundo próprio. Favicon novo, recortado da janela acesa da casa.
- Campanha, DLC, saves (principal e DLC), presets e HUD mobile intactos —
  nenhuma lógica de jogo foi alterada, só menu/CSS e o selo de versão.

## DLC: A Ala Selada (v2.3)

Capítulo novo e separado, acessível pelo menu principal em
**DLC · A Ala Selada** — não exige terminar a campanha (mas tem referências
leves a ela) e usa **save próprio** (`projectNightmareDLC1`, com
continuar/excluir só da DLC). O salvamento da campanha principal não é
alterado em nenhum momento.

**Premissa:** Hospital Santa Noite, 1974, noite em que a Ala C foi selada.
Você é **Lúcia Prado**, enfermeira do turno da noite, presa no subsolo:
necrotério, sala de caldeiras, corredor inundado, arquivo/capela e o
elevador de carga que não sobe. E a **Zeladora** faz a ronda: ela é cega,
a lanterna não a afasta — ela caça **só pelo som**. Correr e chapinhar na
água atraem de longe; agachar é silencioso; e ela sente o zumbido da
lanterna acesa de perto (desligar a luz e ficar quieto é a defesa).

**Cadeia de objetivos (6 etapas):** fusível da caldeira no necrotério →
instalar na caldeira 2 → drenar o corredor inundado com a roda da válvula
→ chave do arquivo (a água guardava) → prontuário do Paciente 9 no
arquivo/capela → religar o elevador de carga e **escolher**: fugir pelo
elevador deixando a ala aberta (**A Subida**) ou selar a Ala C por dentro
(**O Selo**). São 2 finais próprios, 4 documentos novos que expandem o
mistério dos Vilela/núcleo/Paciente 9 sem contradizer a campanha, eventos
próprios (gaveta do necrotério abrindo, sino da capela, goteiras, chaves
tilintando, luzes falhando) e sons novos (goteira, sino, chaves, drenagem,
elevador, ronco da caldeira). Presets BRUTAL→CINEMÁTICO, HUD mobile,
morte/respawn com checkpoint, pausa/configurações e inventário funcionam
na DLC; no celular o prompt continua mostrando **USAR**.

O ZIP inclui `dlc/manifest.json` e `dlc/ala-selada/content.json` no estilo
Eldoria (registro/manifesto da expansão). O jogo roda só com o
`index.html`: a DLC está embutida e jogável nele.

## Changelog v2.2 (polimento visual a partir de prints da v2.1)

- **Carro refeito** (era "caixa de papelão bege/rosa" sob a lanterna):
  pintura vinho/preto desgastada com textura de sujeira/ferrugem
  (`0x351a16` + mapa, metalness `.28`, env `.3`) que não clareia para rosa;
  forma de sedã velho com primitivas compostas — capô e porta-malas
  inclinados, para-brisa e vidro traseiro escuros inclinados, vidros
  laterais, teto, grade, faróis apagados com aro e lente (um quebrado),
  lanternas traseiras, para-choques cromados escuros, retrovisores,
  maçanetas, friso lateral e rodas pretas com pneu, calota escura,
  parafusos e caixa de roda. Colisão, interação e final pelo carro
  inalterados.
- **Mão e lanterna**: pele escura e fosca (`0x45301f`, roughness `.96`; a
  v2.1 virava massa bege pálida), dedos enrolados no corpo com pontas,
  polegar, manga escura ancorando no canto da tela; lanterna com anéis de
  empunhadura, anel da lente e botão. A origem da luz da lanterna foi para
  **à frente da mão** e a luz de preenchimento caiu (`.16 → .07`, mais
  longe), então a mão não estoura mais.
- **Chuva sem quadradinhos**: todas as partículas (chuva, poeira do feixe,
  poeira ambiente, estrelas) usam sprite circular com alpha radial suave;
  a chuva virou risco com fade nos dois eixos, menor (`.4 → .27`) e mais
  apagada (opacidade `.22`). Halo do poste/lâmpadas menor e mais fraco.
- **Grama quase preta** (`0x060f08`, instâncias mais escuras e menores) —
  sem pontinhos verde-vivos pontilhando o chão. Árvores com inclinação leve
  e largura variada por instância, copas um pouco mais escuras.
- **Prompt de interação no celular** mostra **USAR** (não a tecla `[E]`,
  que continua no desktop) e fica acima das barras/joystick, quebrando
  linha em vez de atravessar a tela por cima do HUD.
- **Equilíbrio de luz**: lanterna com cone mais aberto (`.46 → .52`),
  penumbra maior (`.55 → .85`), intensidade menor (`2.5 → 1.9`) e decaimento
  um pouco maior — hotspot suave, sem poça branca estourada no chão;
  estrada/terra mais ásperas e roughness "molhada" menos espelhada;
  hemisfério/lua levemente mais fortes (`.36`/`.37`) só para ler silhuetas
  próximas, sem clarear a floresta; feixe volumétrico e sharpen do pós um
  pouco mais discretos.

## Changelog v2.1 (correções a partir de prints reais no Android)

- **Carro "câmera térmica" corrigido**: a causa era o envMap procedural
  (brilho quente forte de um lado, lua azul saturada do outro) combinado
  com pintura `metalness .8 / envMapIntensity 1.15`. Faces do cubemap
  escurecidas e dessaturadas; pintura virou escura e molhada
  (`0x2a1714`, metalness `.22`, env `.4`). Auditoria em todos os materiais:
  nenhum `envMapIntensity` acima de `.55` (vidro, metal, poças, criatura,
  lanterna), e o envMap automático agora só entra em metal de verdade
  (`metalness > .45`, intensidade `.3`).
- **Lanterna na mão**: material próprio fosco e escuro (antes herdava o
  metal com envMap forte e virava tubo azul/laranja), menor (escala `.88`),
  reposicionada/inclinada, lente e luz de preenchimento sem estouro.
- **Floresta escura de novo**: copas quase pretas e **sem envMap** (o
  reflexo azulado clareava tudo para verde-água), cada árvore é pinheiro
  OU copa irregular (não os dois sobrepostos), cor varia por instância;
  grama pequena e escura (era cone de até 1,6 m); luz de hemisfério
  `.55 → .3` e lua `.5 → .32` (inclusive a base que o loop de relâmpago
  resetava todo frame), névoa quase preta e um pouco mais densa nos
  presets altos, bancos de névoa escuros, exposição e saturação do
  pós-processamento reduzidas, bloom só para brilho forte.
- **Chuva/respingos discretos**: riscos finos acinzentados
  (opacidade `.55 → .3`), respingos menores e translúcidos
  (`.34 → .16`), poeira e estrelas mais fracas.
- **Poças integradas**: alphaMap radial (borda suave, sem cara de
  adesivo), menores, reflexo sutil (env `1.7 → .55`).
- **HUD mobile em paisagem**: objetivo compacto no topo sem ficar atrás
  do joystick, barras ao lado do joystick, botões dimensionados em
  `vmin` com `safe-area` — nada cortado no topo. Gameplay, IA, áudio,
  história, presets e save (mesma chave) inalterados.

## Changelog v2 (gráficos)

- **Novo preset CINEMÁTICO** (acima do ALTO): resolução interna até ~115% do
  nativo (teto 2x de pixel ratio), sombras 2048 PCFSoft na lanterna e na lua,
  chuva/floresta/grama máximas (9.000 gotas, 460 árvores + 1.380 galhos,
  5.200 tufos de grama), pós-processamento no talo. Pesado de propósito, com
  aviso nas configurações e nunca como padrão. Resolução dinâmica continua
  valendo em todos os presets, com piso por preset.
- **Pós-processamento próprio** (render target + shader em tela cheia, sem
  CDN extra; se falhar, renderiza direto sem travar): color grading
  cinematográfico (curva S, dessaturação fria, sombras azuladas, altas luzes
  quentes), vinheta, film grain animado, aberração cromática nas bordas
  (sobe com sanidade baixa/dano), sharpen leve, bloom *fake* por taps de
  brilho + halos aditivos em lâmpadas/lustre/olhos da criatura, gotas de
  chuva na "lente" ao ar livre, motion blur *fake* ao girar rápido e
  profundidade de campo *fake* em documento/inventário. BRUTAL/BAIXO sem
  pós, MÉDIO leve, ALTO completo, CINEMÁTICO máximo.
- **Texturas/materiais**: texturas procedurais principais em **1024px**
  (512px se o preset salvo for BRUTAL/BAIXO; ao trocar para ALTO/CINEMÁTICO
  nesse caso, as de 1024 entram ao recarregar), **normal maps** por Sobel a
  partir do heightmap de cada canvas, **roughness maps** com manchas
  molhadas, anisotropia máxima, **envMap procedural** (cubemap de céu
  noturno com lua e pinheiros) em metal/vidro/pintura/molhados. Exteriores
  molhados: mais escuros e com brilho especular.
- **Iluminação volumétrica *fake***: cone aditivo com shader de fade no
  feixe da lanterna (poeira brilhando dentro), cones nas lâmpadas e no
  lustre acompanhando o flicker, bancos de névoa baixa derivando na
  floresta, relâmpago com flash e decaimento na cena inteira, lua com halo,
  estrelas fracas nos presets altos e **blob shadows** sob móveis/carro/
  criatura quando as sombras reais estão desligadas.
- **Detalhe de mundo**: galhos ramificados instanciados e copa irregular
  deslocada por ruído, pedras deslocadas por ruído com flat shading, poças
  maiores com reflexo *fake* (envMap + normal animada), respingos de chuva
  no chão (anéis instanciados), decals de sujeira/rachadura/ferrugem
  escorrendo/sangue seco, teias de aranha, vidro trincado, cabos pendurados
  balançando. Criatura com rim light *fake* por fresnel e olhos com halo
  pulsante.
- **Câmera/feel**: respiração da câmera mais presente com fôlego/sanidade
  baixos; motion blur e DOF *fake* sutis, sem enjoar.

## Como jogar

- **Abrir direto:** dê dois cliques em `index.html` (funciona via `file://`,
  mas precisa de internet na primeira vez para baixar o Three.js do CDN).
- **Ou servidor local:** `python3 -m http.server` na pasta e abra
  `http://localhost:8000`.
- Recomendado: fones de ouvido (o áudio é espacial) e ambiente escuro.
  Contém sustos e luzes piscantes.

## Controles

| Tecla | Ação |
|---|---|
| W A S D + mouse | Mover / olhar (Pointer Lock) |
| Shift | Correr (gasta fôlego e faz barulho) |
| C ou Ctrl | Agachar (lento e silencioso) |
| F | Lanterna (gasta bateria; luz direta afasta a criatura) |
| E | Interagir: pegar itens, portas, documentos, gerador |
| Tab ou I | Inventário |
| Esc | Pausa |

No celular: joystick virtual à esquerda, arraste para olhar, botões
USAR / CORRER / LUZ na tela.

**Gamepad 🎮** (Xbox, PlayStation, genérico Bluetooth/USB): analógico
esquerdo move com intensidade proporcional (devagar = silencioso),
direito olha, **A** interagir, **B** voltar/agachar, **X** lanterna,
**Y** inventário, **LT** agachar, **RT/L3** correr, **LB** objetivo,
**RB** reler documento, **Start** pausa, **Select** objetivo, **D-pad**
navega menus e atalhos. Menus inteiros navegáveis no controle, com
vibração opcional — mapeamento completo na seção da v2.5 acima.
Sensibilidade, zona morta, inverter Y e vibração ficam nas
Configurações.

## A missão (sem spoilers)

1. Pegue a lanterna e leia o bilhete no carro.
2. Na casa dos Vilela (oeste): ache a chave do hospital e um fusível.
3. No Hospital Santa Noite (leste): mais dois fusíveis — e um galão de
   gasolina que talvez você queira pegar.
4. Na Instalação 9 (norte): instale os 3 fusíveis e ligue o gerador.
5. Escolha o final: **fugir pelo carro** ou **queimar o núcleo** na
   lareira da casa. São dois finais diferentes, com telas próprias.

Há 5 documentos escondidos contando a história do Vale em fragmentos.
Na DLC **A Ala Selada** (menu principal), são mais 4 documentos e uma
cadeia própria de 6 objetivos com 2 finais — ver a seção da DLC acima.

## Sistemas implementados (de verdade)

- **Mundo único explorável** com colisões: floresta densa, estrada de terra,
  carro quebrado, casa com interior mobiliado, hospital com enfermarias e
  corredor, túnel industrial com canos/válvulas/painéis/gerador. Portas que
  abrem e fecham com animação e som; porta do hospital trancada exige a chave.
- **IA da criatura com percepção real** — ela *não* sabe onde você está:
  visão por distância + cone + linha de visada, audição pelo seu ruído
  (correr > andar > agachado), memória da última posição conhecida, busca em
  pontos ao redor, espreita, perseguição e recuo quando a lanterna aponta
  direto nela. A cada fusível coletado ela fica um pouco mais rápida e
  agressiva. Modelo procedural alto e escuro, olhos brilhantes, animação
  procedural de andar/arrastar, passos e rosnados posicionais.
- **Terror psicológico:** eventos aleatórios (luzes falhando, sussurros
  posicionais, cadeira que muda de lugar, porta que bate sozinha, passos
  distantes, silêncio súbito da chuva, vulto que some quando você olha),
  sanidade que cai no escuro e perto da criatura e deforma a tela.
- **Jogabilidade:** lanterna com bateria e pilhas coletáveis, vida, fôlego,
  inventário funcional, documentos legíveis, objetivos em cadeia com HUD,
  morte com respawn no checkpoint, salvamento automático em `localStorage`
  (continuar/excluir no menu), menus completos (título, novo jogo, continuar,
  como jogar, configurações, pausa) e controles touch.
- **Áudio 100% procedural (WebAudio, zero arquivos):** chuva, vento, trovões
  com atraso após o relâmpago, passos por superfície (grama/terra/madeira/
  azulejo/concreto), respiração, coração conforme o perigo, rangidos, portas,
  clique da lanterna, gerador, sussurros e criatura com som espacial 3D
  (PannerNode HRTF) e drone de tensão que sobe com a proximidade dela.
- **Visual (v2):** ver changelog acima — pós-processamento próprio,
  texturas 1024 com normal/roughness maps, envMap procedural, volumetria
  *fake*, ACES tone mapping, sombras dinâmicas, névoa exponencial e baixa,
  chuva/respingos, relâmpagos com decaimento, vegetação instanciada
  balançando no vento via shader.
- **Otimização (presets estilo Eldoria):** BRUTAL / Baixo / Médio / Alto /
  CINEMÁTICO — escala de resolução, resolução dinâmica pelo FPS (piso por
  preset), InstancedMesh para árvores/galhos/grama/pedras/respingos,
  materiais e geometrias compartilhados, poucas luzes dinâmicas (a maioria
  das lâmpadas é só emissiva + halo/cone fake), sombras ligáveis/
  desligáveis, contagens por preset e névoa escondendo a distância. BRUTAL
  continua leve de verdade: sem pós, sem volumetria, sem sombras reais.

## Limitações reais (honestidade)

- É um jogo de **navegador** (HTML/Three.js), não um AAA nativo: **não há**
  ray tracing, texturas 4K/8K, iluminação global real nem reflexos reais.
  Volumetria, bloom, reflexo das poças, motion blur e DOF são **fakes**
  assumidos (cones aditivos, halos, envMap, shader de tela).
- O CINEMÁTICO pode esquentar e drenar a bateria de celulares; é escolha
  manual, nunca o padrão.
- A criatura é um modelo procedural de primitivas, não um personagem
  esculpido; a animação é procedural (sem esqueletos/mocap).
- A física é simplificada: colisões AABB 2D, sem corpos rígidos nem objetos
  destrutíveis/empurráveis de verdade.
- Ela atravessa portas (de propósito: não usa maçanetas) e pode ficar
  temporariamente presa em cantos — nesse caso ela desiste do destino e
  volta a patrulhar/buscar.
- O mapa é um vale fechado (~190×190 m), não um mundo aberto gigante.
- Precisa de internet para o CDN do Three.js. Sem rede, a tela fica preta.
- Em `file://`, o `localStorage` funciona na maioria dos navegadores, mas
  alguns tratam cada arquivo como origem isolada — se o "Continuar" sumir,
  use um servidor local.

## Testes realizados (v2.4.1 · monstro de costas)

- `node --check` no JS extraído: OK. IDs do DOM: nenhuma referência
  `$()` faltando.
- Headless em Node com **Three.js r128 real** (renderer/DOM/canvas/áudio
  em stubs, `Math.random` semeado), desktop **e** touch: **105
  verificações, todas passando** (3 execuções seguidas).
- **Teste específico de orientação:** criatura da campanha e Zeladora
  dirigidas em 6 direções cada (cardeais + diagonais, começando viradas
  2,6 rad para o lado errado) mais perseguição — medindo por frame, com o
  vetor frente real do objeto 3D (coluna +Z da `matrixWorld`), o produto
  escalar frente·deslocamento deu **1.000 em todas as 28 medições**
  (média dos últimos 20 frames de aproximação). Cone de visão conferido:
  enxerga o jogador à frente, não enxerga atrás.
- Auditoria de materiais: pele roughness `.94`/metalness `0`/
  envMapIntensity `.05`, nenhum material com envMap acima de `.55`,
  escala da Zeladora `.82` (topo ~3,04 m < vigas a 3,17 m).
- Regressão completa: menu com capa (`cover-ok`), 5 presets, campanha
  até os 2 finais, ataque/morte/respawn, DLC até os 2 finais e **save
  principal sentinela byte a byte intacto**.
- Sem Chromium/Playwright neste ambiente: falta o print de confirmação
  no celular, vendo a Zeladora **de frente** no corredor da DLC.

## Testes realizados (v2.4 · menu com capa)

- `node --check` no JS extraído: OK. IDs do DOM: 75 ids no HTML, 62
  referências `$()`, 0 faltando. Os 2 data URIs WebP (capa embutida de
  113.688 bytes e favicon de 402 bytes) decodificam e têm assinatura
  `RIFF/WEBP` válida.
- Headless em Node com stubs de DOM/Three.js/canvas/áudio, desktop **e**
  touch: **39 verificações, todas passando** (1 estática de capa/CSS
  responsivo + 19 por modo) — menu abre com a capa carregada (`cover-ok`,
  título duplicado oculto), botões novo jogo/continuar/DLC/como
  jogar/configurações funcionando, 5 presets, campanha completa até o
  gerador e os 2 finais, criatura atacando, morte/respawn, DLC completa
  do menu aos 2 finais, Zeladora cega caçando pelo som, prompt `E` no
  desktop e `USAR` no touch, auditoria de `envMapIntensity` ≤ `.55` e
  **save principal sentinela byte a byte intacto** ao entrar, terminar e
  excluir o save da DLC.
- Sem Chromium/Playwright neste ambiente: o **visual do menu com a capa
  não foi validado em navegador real** — falta o print no celular, em
  paisagem e, se possível, em retrato, para conferir enquadramento do
  título e legibilidade dos botões sobre a arte.

## Testes realizados (v2.3 · DLC A Ala Selada)

- `node --check` no JS extraído: OK. IDs do DOM: nenhum faltando
  (75 ids no HTML, 61 referências `$()`, 0 faltando). JSONs da DLC
  (`dlc/manifest.json`, `dlc/ala-selada/content.json`) parseados: válidos.
- Headless em Node com **Three.js r128 real** (renderer/DOM/canvas/áudio
  em stubs), desktop **e** touch: **97/97 verificações em cada modo** —
  regressão da campanha completa (5 presets, lanterna → chave/fusíveis →
  hospital destrancado → gasolina → gerador → os 2 finais), DLC completa
  do menu aos 2 finais (entrada pela tela da DLC/intro, arquivo trancado
  sem chave, documento, fusível, caldeira, drenagem bloqueada sem a roda,
  água fazendo barulho e atrasando, chave revelada ao drenar, arquivo
  destrancado, prontuário, inventário, elevador religado sem encerrar,
  Zeladora cega ouvindo correr e sentindo a lanterna, ataque, eventos,
  morte/respawn na DLC, pausa/salvar e sair, continuar a DLC, excluir o
  save da DLC) e **isolamento de save provado**: o save principal
  (sentinela) permaneceu byte a byte igual ao entrar, sair, terminar e
  excluir a DLC. Prompt `E` no desktop e `USAR` no touch também na DLC;
  sem chuva e com névoa de subsolo em todos os presets dentro da DLC.
- Sem Chromium/Playwright neste ambiente: o visual da DLC (ambientes,
  água, luz de emergência, Zeladora com avental/chaves) **não foi
  validado em navegador real** — a lógica está testada; falta o print no
  celular, principalmente no necrotério e no corredor inundado.

## Testes realizados (v2.2)

- `node --check` no JS extraído: OK. IDs do DOM: nenhum faltando.
- Headless em Node com **Three.js r128 real** (renderer/DOM/canvas em
  stubs), rodado em modo desktop **e** touch: **55/55 verificações em cada
  modo** — auditoria dos valores novos (penumbra/ângulo/decaimento da
  lanterna, origem da luz à frente da mão, textura suave em chuva/poeira/
  feixe/estrelas, cor da grama, pintura do carro com textura, pele escura,
  nenhum `envMapIntensity` acima de `.55`), os 5 presets com contagens,
  campanha completa (lanterna → chave/fusível → destrancar hospital →
  fusíveis/gasolina → gerador → estágio 4), prompt mostrando `E` no
  desktop e `USAR` no touch, movimento/stamina, criatura perseguindo e
  atacando, morte/respawn, save na mesma chave da v1, 90 frames de
  ambiente/pós/render e os **dois finais**.
- Sem Chromium/Playwright neste ambiente: a correção visual é por
  causa-raiz nos valores do código, **não** por screenshot. Falta a
  confirmação no celular — principalmente carro escuro sob a lanterna,
  mão/lanterna no canto, chuva sem quadradinhos e prompt USAR.

## Testes realizados (v2)

- Checagem de sintaxe do JavaScript extraído (`node --check`): OK.
  Conferência de IDs do DOM: nenhum faltando.
- Teste de lógica headless em Node com stubs de DOM/Three.js (**42
  verificações, todas passando**): inicialização (texturas 1024, envMap,
  pós-processamento, cones/névoa/blob shadows), os **5 presets** incluindo
  CINEMÁTICO (contagens de árvores/galhos/grama/chuva, sombras 2048,
  respingos, BRUTAL sem render target e CINEMÁTICO renderizando via pós),
  campanha completa (lanterna → chave → fusíveis → destrancar hospital →
  gasolina → gerador), movimento/correr/stamina, cone da lanterna visível,
  ataque da criatura (HP 100 → 64), morte/respawn, save/load na **mesma
  chave da v1**, DOF fake no inventário e os **dois finais**.
- **Não** foi possível rodar um navegador headless neste ambiente (sem
  Chromium/Playwright instalado), então a renderização WebGL em si, os
  shaders de pós-processamento e o áudio **não foram validados visualmente
  aqui** — a lógica está testada; vale abrir e conferir, principalmente o
  CINEMÁTICO e o feixe da lanterna.

## Testes realizados (v2.5 · gamepad)

- `node --check` no JS extraído: OK. IDs do DOM: 82 ids, 68 referências
  `$()`, nenhuma faltando.
- Headless em Node com **Three.js r128 real** (renderer/DOM/canvas/áudio
  em stubs, `Math.random` semeado) e **gamepad simulado**
  (`navigator.getGamepads` mockado com axes/buttons mutáveis e eventos de
  conexão): **167 verificações, todas passando, 3 execuções seguidas** —
  suítes gamepad, sem vibração/sem API, regressão desktop, regressão
  touch, touch+gamepad e extras.
- **Gamepad coberto de verdade:** conectar/desconectar com aviso e status,
  navegação completa dos menus só no controle (Configurações trocando
  preset/sensibilidade/zona morta/inverter Y, Como Jogar rolando com o
  analógico direito, entrar na DLC e voltar, Novo Jogo), foco inicial em
  Continuar com save, repeat controlado ao segurar o D-pad, zona morta
  sem drift (movimento e câmera parados), analógico proporcional
  (velocidade e ruído menores inclinando pouco), yaw/pitch com clamp,
  inverter Y nos dois sentidos, zona morta configurável maior, cada
  botão com ação real (A pega lanterna/abre e fecha documento sem
  repetir ao segurar, X/D-pad← lanterna, LT/B agachar, RT/L3 correr
  gastando fôlego, LB/Select/D-pad↑ objetivo, RB relê documento,
  Y inventário com LB/RB alternando seleção e A usando o item,
  Start pausa/retoma, R3 centraliza), prompt **A/USAR/E** pelo último
  dispositivo, touchUI sumindo com gamepad e voltando ao tocar,
  vibração dual-rumble chamada no dano/jumpscare e ausente sem erro
  quando desligada ou sem `vibrationActuator`, desconectar no meio do
  jogo pausando e zerando o input, morte/final navegáveis no controle.
- **Regressão:** 5 presets, campanha até os 2 finais, DLC até os 2
  finais, **save principal sentinela byte a byte intacto** durante a DLC,
  morte/respawn, orientação frente·deslocamento > 0,9 nas 6 direções,
  auditoria de envMapIntensity ≤ 0,55 (materiais com envMap), save e
  settings escritos no formato antigo carregando com defaults novos.
- **Limitação honesta:** não há Chromium nem controle físico neste
  ambiente — o gamepad foi testado **simulado** contra a Gamepad API
  padrão, não com hardware real. Falta o teste do Kael com o controle
  dele no celular/PC (conectar, apertar um botão para acordar, jogar e
  navegar os menus) para confirmar mapping, vibração e sensação dos
  analógicos no aparelho/navegador dele.

---
PROJECT NIGHTMARE v2.5 · Gamepad · Menu com capa · DLC A Ala Selada © TITANCORE GAMES — durma bem. Se conseguir.
