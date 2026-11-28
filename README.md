# DROPKILL online

Servidor Node.js do DROPKILL: contas com nome único, matchmaking híbrido (jogadores reais + bots = **30 por partida**) e relay da partida.

## Como rodar na sua máquina

```bash
npm install        # instala "ws" e "pg"
node server.js     # PORT=8080 e MM_WAIT=10 (segundos de espera da fila) são configuráveis
```

Abra **http://localhost:8080** no navegador (o servidor entrega o próprio jogo). Na mesma rede, outros jogadores abrem `http://IP-DA-SUA-MAQUINA:8080`. Sem `DATABASE_URL` as contas ficam em `accounts.json` (só para uso local).

## Render + PostgreSQL (dados permanentes)

O disco do Render é apagado a cada reinício/deploy, por isso as contas ficam num **PostgreSQL**:

1. Suba esta pasta para um repositório Git e, no Render, use **New → Blueprint** (arquivo `render.yaml`). Ele cria o serviço web (1 instância) e o banco, e já liga `DATABASE_URL`. Se preferir criar à mão: crie um PostgreSQL, um Web Service (build `npm install`, start `node server.js`, health check `/health`) e coloque a *Internal Database URL* em `DATABASE_URL`.
2. Defina `OWNER_KEY` (a chave para criar a conta `dropKILLOFC`). Se não definir, o servidor gera uma, guarda no banco e mostra nos logs.
3. **Migrar as contas do `accounts.json` antigo** (contas, IDs, tokens de login, amigos e pedidos no correio), de um destes jeitos:
   - Coloque o `accounts.json` ao lado do `server.js` no deploy: na primeira subida o servidor importa tudo e renomeia o arquivo para `accounts.json.migrado`; ou
   - Na sua máquina: `DATABASE_URL="<External Database URL>" node migrate.js caminho/accounts.json`.
   A importação nunca apaga nem sobrescreve contas que já existem no banco, então pode ser repetida sem risco. O contador de IDs só aumenta.
4. Pronto: o servidor cria as tabelas sozinho (`accounts` e `meta`). Cada mudança (conta nova, amizade, pedido, aceite) é gravada no banco em até ~0,2 s; ao receber `SIGTERM` (reinício/deploy do Render) ele grava o que faltar antes de encerrar. Se o banco ficar fora do ar por instantes, as gravações são repetidas automaticamente.

Observações:
- O jogo não usa senha: cada conta entra com um **token** guardado no navegador (ele é preservado na migração, então ninguém precisa recriar a conta).
- Use **uma instância só** (as partidas ficam na memória). Durante um deploy, a instância nova espera a antiga terminar de gravar (trava no banco) antes de abrir para jogadores.
- O jogo servido em `https://` conecta sozinho por `wss://`.

## O que o servidor faz

- **Contas:** o nome é único (não diferencia maiúsculas, acentos, espaços, `_` e `-`: "João", "joao" e "J o_ão" são o mesmo nome) e cada conta recebe um **ID automático** (100001, 100002, …). Salvo no PostgreSQL (ou em `accounts.json` no modo local). O navegador guarda um token para entrar de novo sem senha.
- **Matchmaking:** ao clicar em INICIAR PARTIDA o jogador entra na fila. A partida começa quando juntar 30 humanos **ou** quando a janela de espera (`MM_WAIT`, padrão 10 s após o primeiro jogador) acabar. As vagas restantes viram bots. Com 1, 2, 5 ou 29 humanos a partida sempre tem 30 participantes. Casual e Ranqueada têm filas separadas.
- **Partida:** todos os clientes usam a mesma semente (mapa de loot, avião, zona e bots idênticos). O primeiro humano é o "host" dos bots; se ele sair, outro jogador assume os bots. Cada jogador controla o próprio personagem; tiros, dano, mortes, loot e caixas são sincronizados pelo servidor.
- **Amigos e correio:** o botão BUSCAR procura contas pelo nome (ou parte dele) ou pelo ID. Dá para enviar pedido de amizade; o pedido chega na **caixa de correio** do outro jogador (botão CORREIO), onde ele aceita ou recusa. Amigos aparecem na lista AMIGOS, com status online/lobby/em partida.
- **SOLO / DUO / SQUAD:** o líder do grupo escolhe o modo (1, 2 ou 4 jogadores por equipe). Pelo menu AMIGOS ele convida um amigo online; o convite também cai no correio do convidado. Só o líder inicia a fila. Grupos incompletos podem ser unidos a outros grupos pequenos da fila; as vagas que sobrarem em cada equipe e as demais equipes são **bots**. A partida continua com 30 participantes (em SQUAD, 7 equipes de 4 + 1 equipe de 2 bots).
- **Derrubado e levantar (DUO/SQUAD):** ao receber dano letal de um inimigo, o jogador não morre: fica **derrubado**, engatinha devagar e perde vida aos poucos. Um amigo (humano e vivo) que chegar perto vê o botão **Levantar** (tecla E / toque); após ~3,5 s o amigo volta com **34 de vida**. Se sangrar até zero, ou se não houver mais nenhum amigo humano de pé, morre. Bots não são derrubados. Fogo amigo é desligado e bots não atacam a própria equipe.
- **HUD de equipe:** em DUO/SQUAD aparecem, abaixo do minimapa, os nomes e a vida de todos da equipe (incluindo a sua), com marcação DERRUBADO/ELIMINADO. Ao morrer você espectra um companheiro; a partida termina quando sua equipe é eliminada ou é a última de pé.
- **Conta oficial dropKILLOFC:** o nome `dropKILLOFC` é reservado. Para criá-la, o campo "Chave do dono" aparece na tela de conta; a chave é gerada na primeira execução do servidor, mostrada no console e salva em `owner.key` (ou defina a variável `OWNER_KEY`). Essa conta ganha o selo de **V de diamante** (nome, busca, amigos, HUD e feed), um **efeito especial** (pilar de luz, anéis e diamantes) a cada abate, e todos os jogadores da partida recebem o aviso **"O dono do jogo está nesta partida"**. Guarde a chave: quem a tiver pode criar essa conta.
- Sem servidor, dá para jogar offline (botão "Jogar offline" na tela de conta): 1 jogador + 29 bots.

## Limitações conhecidas

- O Escudo Prisma só aparece para quem o usa (ainda não é sincronizado).
- A cura (kit médico) e o estado de armadura dos outros jogadores aparecem de forma simplificada.
- Em DUO/SQUAD, só humanos levantam amigos: se o único companheiro vivo for um bot, o jogador morre direto em vez de ficar derrubado.
- O servidor só repassa mensagens: não impede trapaças de clientes modificados.

## Novidades da v7

- **Personalizar HUD (Configurações → PERSONALIZAR HUD):** editor com prévia em tempo real. Arraste cada elemento (minimapa, vivos/abates, zona, feed, avisos, vida, equipamentos, armas, mira, altitude e, no celular, joystick e todos os botões de toque), ajuste **tamanho** e **opacidade**, oculte o que não precisa e escolha **estilo e cor da mira**. Há prévia "NO SOLO" e "NO AR". Setas do teclado ajustam a posição (Shift = passo maior). **SALVAR HUD** grava no `localStorage` (`dropkill.v1` → `settings.hud`); ao sair com alterações pendentes o jogo pergunta se deseja salvar. Posições usam `vw/vh`, então funcionam em telas diferentes.
- **Animações:** transições de telas/painéis/botões, contadores e munição com "pop", tremor e pulso na vida baixa, feed/avisos/marcador de acerto/números de dano redesenhados, linhas de velocidade na queda livre, câmera com FOV dinâmico, inclinação nas curvas e impacto no pouso, personagem inclinando na queda livre e balançando sob o paraquedas, abertura elástica do paraquedas (com solavanco de câmera), poeira no pouso e reação ao tomar dano.
- **Configurações → Animações (COMPLETAS / REDUZIDAS):** a opção reduzida desliga os efeitos extras de câmera/personagem e as animações decorativas de interface.

## Novidades da v8 — medidor de conexão (ping)

- Durante uma **partida online** aparece no HUD (abaixo da zona) um indicador de ping com barras de sinal que **muda de cor**:
  verde (< 60 ms) · lima (< 120) · amarelo (< 200) · laranja (< 350) · vermelho (< 999) · vermelho piscando (**999+**).
- Se o ping ficar em **999+ por 15 segundos seguidos** (ou a conexão com o servidor cair), o jogo avisa a partir de 3 s
  ("Saindo da partida em N s") e, ao zerar, **sai automaticamente da partida** e mostra um aviso no menu.
  Se o ping voltar abaixo de 999, a contagem é zerada.
- A saída usa o mesmo caminho do botão SAIR (`abandon()`): em partida ranqueada conta como abandono.
- O ping é medido com as mensagens `ping`/`pong` que o servidor já suporta (nenhuma alteração no `server.js`).
- Partidas offline não mostram ping. O indicador pode ser movido/escondido em Configurações → Personalizar HUD (item "Ping"),
  mas a saída automática continua ativa mesmo com ele escondido.

## Novidades da v9 — Backjump, bots mais inteligentes e granadas

- **Backjump:** com o analógico/teclas apontando para um lado e o corpo/câmera virados para outro (ângulo ≥ ~63°), o **pulo** vira um salto impulsionado naquela direção **sem girar o tronco** (a orientação original é mantida, com pernas recolhidas e inclinação do corpo). Recarga de 0,9 s; não funciona agachado/caído. O estado vai no snapshot de rede (bits extras), então outros jogadores veem o salto.
- **Granadas (G no PC · botão GRANADA no celular):** segure para preparar (mostra a trajetória e o ponto de impacto, com carga de força), solte para lançar; no celular arraste o dedo para mirar. Física com gravidade, quiques em paredes/chão, rolagem em ladeiras e pavio de 3,2 s. Explosão com raio de 8,5 m: **dano mortal (100%) em até ~4 m**, caindo com a distância (~70 a 6 m, ~27 a 8 m), reduzido por cobertura e (60%) em quem lançou. Granadas são itens de loot (capacidade 2–5 conforme a mochila); o jogador começa com 1. Chip "GRAN n" no HUD e item "Granada" no editor de HUD. Na rede, o dono do lançamento transmite `gr`/`gx` e aplica o dano (via `dm`); os outros clientes só simulam o visual. **Observação:** a tecla G não aciona mais o Prisma (use Q ou 3).
- **Bots – combate:** ao tomar dano o bot percebe só a **direção** do impacto (com erro conforme a dificuldade), vira na hora, interrompe a atividade (loot etc.), investiga a posição estimada, e recua/usa cobertura com pouca vida (< 36). Não conhecem mais a posição/altura/vida de inimigos que não enxergam; sons também chegam com ruído. Bots usam granadas (até 2, difícil > médio > fácil): contra alvos parados ou escondidos atrás de cobertura, a 9–34 m, só se a trajetória for segura (sem aliados/ele mesmo no raio) e fogem de granadas ativas.
- **Bots – navegação:** durante o paraquedas desviam de telhados/prédios; ao pousar em telhado ou dentro de prédio procuram uma saída pela malha de navegação (escadas/rampas/portas) ou, sem rota, descem pela borda como um jogador; um *watchdog* detecta bot sem progresso por ~4 s, invalida a rota, bloqueia o destino problemático e tenta outro caminho. Sem teleporte e sem atravessar paredes.

- **Partidas de 30 participantes:** jogadores reais + bots (offline: 1 + 29). Distribuição de dificuldade dos bots escalada (até 9 fáceis · 14 médios · 7 difíceis), mais nomes de bots, mais loot nos pontos de itens, e a pontuação ranqueada por colocação foi **normalizada** (a escala continua equivalente à de 20 jogadores, então os pontos de ranking não ficam mais fáceis nem mais difíceis). O servidor usa `MATCH_SIZE = 30` (em SQUAD: 7 equipes de 4 + 1 de 2 bots).

- **AWM — disparo extremo com áudio 3D:** o tiro agora é sintetizado em camadas (estalo seco, corpo, trovão grave, "soco" de sub-grave com saturação suave) mais a amostra gravada por cima quando disponível, então funciona até offline. **De perto** é explosivo, com reflexões curtas de prédios e, no próprio tiro, um zumbido no ouvido e abafamento breve do som. **Com a distância**: o estrondo chega depois (velocidade do som, até ~1,6 s a 600 m), o volume cai suavemente, o agudo some (filtro por distância, mais abafado quando o tiro vem de trás), e entram **ecos de terreno** mais longos e graves, um "trovão" distante que sobe devagar e uma **reverberação por convolução** cada vez mais presente — o som se espalha e some em ~5 s. Audível até 700 m (antes 190 m) com panorâmica estéreo. Os bots também ouvem o AWM de mais longe (420 m, sempre com direção imprecisa).

- **Mira em 1ª pessoa (ADS):** ao mirar (botão direito no PC · botão MIRAR no celular) com rifle, SMG, pistola ou escopeta, a câmera entra na cabeça do personagem com leve zoom e a **arma aparece na tela com a sua mira**: mira holográfica (ponto vermelho dentro de uma janela) em rifles/SMGs e mira de ferro (alça + massa de mira) em pistolas/escopetas, com coice, respiração/balanço ao andar e a arma abaixando ao recarregar ou trocar. A mira padrão some enquanto isso. Armas com luneta (AWM) continuam com a mira de luneta. **Mais precisão ao mirar:** o espalhamento cai de 45% para 28% do normal, o acúmulo de dispersão (bloom) cai pela metade e o coice da câmera diminui (o benefício vale para o jogador; os bots seguem com as regras anteriores). A arma 3D é desenhada num segundo passe leve só enquanto você mira.

## Novidades da v10 — Níveis 1–100, Lendário, Modo Zumbi, cinemática e músicas
- **Arma renomeada:** a antiga LONGSHOT agora se chama **AWM** em todo o jogo (HUD, loot, abates, README).
- **Níveis 1 → 100 (XP no servidor):** a conta ganha XP ao fim de cada partida. A curva é crescente (cada nível custa mais que o anterior) e soma **exatamente 6.000.000 XP** até o nível 100. O XP é **calculado pelo servidor** a partir do que o cliente reporta, com limites de plausibilidade (tempo ≤ duração real da partida, abates/dano máximos, 1 relatório por partida) e um **teto de 4.000 XP por hora** (balde com recarga): 6.000.000 ÷ 4.000 = 1.500 h ⇒ **no mínimo ~62 dias jogando sem parar**. Partidas offline não rendem XP. O progresso fica na conta (campos `xp`/`legend`/`xb` no banco, junto com o resto — funciona em arquivo e em PostgreSQL). Cartão de nível com barra de XP no lobby, chip no título, linhas na tela de estatísticas e linha de XP ganho na tela de resultados.
- **Lendário (nível 100):** título permanente **LENDÁRIO**, **insígnia dourada** no lobby/perfil, **skin exclusiva** (id 88, dourada e preta, com capa que balança ao vento — não aparece na loja nem é sorteada), **entrada especial** (explosão de luz dourada ao saltar do avião e ao pousar, trilha dourada na queda) e **anúncio global**: o servidor avisa todos os jogadores online ("⚜ NOME ALCANÇOU O NÍVEL 100").
- **Cinemática do avião (só para Lendários):** o personagem aparece em pé sobre o teto da aeronave, em pose imponente, com a capa balançando; a câmera se aproxima lentamente por trás e a neblina se abre para mostrar BLACKRIDGE lá embaixo, com barras de cinema e o título "LENDÁRIO". É 100% local: não envia nada à rede, não altera a simulação e o salto continua liberado a qualquer momento.
- **Músicas (procedurais, sem arquivos):** **lobby** = instrumental militar atmosférico em loop (cordas graves, violoncelo, tímpano, caixa de marcha discreta, corne distante); **avião** = trilha épica que **cresce ao longo do voo** (ostinato de cordas, metais, tímpanos/taiko, caixa em marcha, pratos); ao **pousar** entra um **fade-out gradual de ~7 s** até o silêncio; transições com cross-fade, sem cortes. Segue o volume/mudo das configurações.
- **Modo Zumbi — FÁBRICA:** novo modo independente (botão **ZUMBI** no lobby), cooperativo de **até 4 jogadores** (fila própria no servidor, sem bots), jogado só no **Pátio da Fábrica** de BLACKRIDGE; o resto do mapa fica isolado por **gás tóxico**. Todos começam com **pistola** e **muita munição** (capacidade ×6 e kits ×2). **5 hordas**, cada uma mais difícil, com intervalo de 18 s (cura +35 HP, +1 kit, jogadores caídos voltam): 1 **Os Infectados** (comuns, lentos, pouca vida) · 2 **Os Corredores** (rápidos, tentam cercar) · 3 **Os Brutamontes** (grandes, resistentes, dano alto) · 4 **Os Mutantes** (rastejantes, saltadores e infectados explosivos) · 5 **O Apocalipse** (mistura de tudo + chefe **ZUMBI ALFA** com apresentação assustadora, rugido próprio, barra de vida, investida, pancada em área e convocação de zumbis). **Caixas de munição** espalhadas (reabastecem; recarregam depois de 38 s), **Air Drops** periódicos (armas, munição, kits) e **alguns zumbis dropam kits médicos** (e munição) ao morrer. IA: perseguem, usam pathfinding quando sem visada, desviam de obstáculos, atacam em corpo a corpo e reagem a quem os atinge. Otimizado para celular (menos zumbis simultâneos, corpos somem rápido, posições de zumbis num canal compacto a 10 Hz). Multiplayer: o host controla os zumbis, os demais veem e atacam normalmente; se o host sai, outro assume. **XP** por abates, por horda concluída e **recompensa especial por sobreviver às 5 hordas** (+1.500 pts de XP no relógio do servidor, sujeito ao teto horário).
- **Correções:** tela de resultados mostrava "DE 20" (agora 30); tela de título mostrava "20 por partida" (agora 30).
- **Servidor:** novas mensagens `result`, `zresult`, `prof`, `xp`, `announce`; fila `zombie:coop`; roster com `lvl`/`lg`.

## v11 — correções

- **Loot dentro de construções**: cada item agora é reposicionado para um ponto livre (fora de paredes/móveis, sobre o piso correto, nunca sob bancadas/degraus ou abaixo do terreno) e renderizado levemente acima do chão. Determinístico, igual em todos os clientes.
- **Prisma no multiplayer**: o lançamento, o escudo e o dano no escudo agora são replicados (mensagens `pr` e `pd`); todos veem o Prisma dos outros (e dos bots do host) e o HP do escudo fica sincronizado.
- **Modo espectador**: ao assistir alguém, a câmera espelha o olhar (yaw/pitch) do jogador assistido, em terceira pessoa. A ordem de escolha prioriza time/amigos, depois humanos, depois bots (zumbis por último). Botão PEGAR/E troca de jogador e mostra "ASSISTINDO · nome".
- **Loot "embaixo" (causa real)**: a placa visual do piso dos prédios ficava 0,35 m acima do piso de colisão, enterrando os itens (e os pés dos jogadores) nos andares térreos. A placa agora fica abaixo do piso, e o loot/jogadores ficam visíveis sobre ele.

## v12 — novo lobby

- **Cenário**: o lobby (e a tela inicial) agora usam o próprio mapa BLACKRIDGE como fundo, com câmera cinematográfica de movimento suave (órbita lenta, respiração, entrada em zoom), luz baixa e neblina compatíveis com o mapa. Se algo falhar na cena, o lobby cai automaticamente para o cenário antigo.
- **Interface**: barra superior com Perfil (emblema, patente, nível → abre estatísticas), AMIGOS, MENSAGENS (com contador), AJUSTES e VOLTAR; seletor de modo (CASUAL / RANQUEADA / ZUMBI) à esquerda; SOLO / DUO / SQUAD e **JOGAR** na barra inferior. Botões de 44 px+ para toque; layout compacto para celular em paisagem.
- **Grupo**: cada integrante aparece em 3D no palco com animação de espera, nome, patente, emblema e nível (LENDÁRIO em dourado). SQUAD usa 4 posições proporcionais, DUO destaca os dois; vagas vazias mostram "+ CONVIDAR AMIGO". O líder remove integrantes com o ✕ e qualquer um sai com SAIR DO GRUPO. Entrada/saída/expulsão usam as mesmas mensagens de grupo de antes (`party_*`), sem mudar o matchmaking.
- **Emblemas de patente**: arte original em SVG (fundo transparente) para as 8 divisões × níveis I–III (Alfa Sobrevivente tem arte própria), gerados em `DKRank` dentro do jogo e também exportados em `emblemas/*.svg`.
- **Servidor** (mudança mínima e aditiva): a patente ranqueada continua calculada no aparelho; o cliente agora informa os pontos (`{t:"rank",pts}`) e o servidor os guarda no campo extra da conta (`rk`) e os repassa junto com o nome/nível (`pub()`), para que os amigos vejam a patente real de cada um. Não há mudança de estrutura no banco (PostgreSQL via `store.js`; este projeto não usa Supabase).

## v13 — mini lobby e Hall da Fama
Depois que a fila forma a partida (só **CASUAL** e **RANQUEADA**), todos os participantes entram numa sala de espera 3D inspirada na base de BLACKRIDGE: praça, QG, alojamentos, hangar, torres, helicóptero, jipe, containers (dá para escalar pelos caixotes). Todos andam, correm, agacham e pulam; cada jogador vê os outros em tempo real. **Ninguém toma dano** (não existe combate lá). Quando a contagem regressiva acaba, todos vão para a partida normalmente (carregamento + barreira `ready`/`go` do servidor, como antes).
- **Humanos:** o movimento sai a ~10 Hz pelo relay `m` que já existia (`{k:"ml"}`); parado, 1 envio/s. Quem sai da sala some para os outros e, na partida, aparece como desconectado.
- **Bots:** não geram tráfego; a caminhada é calculada igual em todos os clientes a partir da `seed` da partida. A sala sempre mostra os 30 participantes (humanos + bots).
- **HALL DA FAMA:** palco ao norte da sala com o pódio (1º ouro ao centro, 2º prata e 3º bronze nas laterais). O servidor calcula o Top 3 das **contas humanas reais** (maior nível/XP; desempate pela conta mais antiga) na hora em que a partida é criada e envia no campo `hof` da mensagem `match`; por isso o pódio acompanha os níveis atuais. Bots nunca entram. Cada posição mostra o personagem 3D, nickname, nível e colocação (se você estiver no pódio aparece "VOCÊ"). Menos de 3 contas → pedestal "VAGO".
- **ZUMBI** não usa mini lobby nem Hall da Fama: vai direto para o início da partida.
- **Duração:** variável de ambiente `PRE_SECS` (padrão 20 s; `0` desliga o mini lobby). O relógio de "pronto" do servidor só começa a contar depois dele.
- **Celular:** a sala é um único mesh mesclado, luz/neblina reduzidas, LOD de personagens por distância e no máximo 10 personagens completos; plaquinhas HTML só para os mais próximos.
- Nenhuma tabela/estrutura do banco foi alterada; o servidor só lê as contas existentes.

## v14 — otimização (sem mudar o visual) + modo FPS ALTO
Só o cliente (`DROPKILL_conta_perfil.html`) mudou; servidor, contas e banco continuam iguais ao v13.
- **Loot agrupado:** modelos, anéis e feixes de luz dos itens do chão passaram a ser desenhados em lote (`InstancedMesh`, um por tipo/raridade) em vez de 3 malhas por item. Visual idêntico; na cidade, com ~320 itens por perto, o jogo foi de **359 para 146 chamadas de desenho por quadro** (base militar: 163 → 112). Os grupos de loot escondidos também saíram da atualização de matrizes a cada quadro.
- **Sombra do sol a cada 2 quadros** quando o jogo já está fluido (≥ 38 FPS). O mapa de sombra e a matriz da luz são atualizados juntos, então nada "escorrega"; abaixo de 38 FPS volta a atualizar todo quadro.
- **FPS ALTO (Configurações → "FPS ALTO (modo fluido)", ligado por padrão):** liga a sombra alternada e faz a resolução dinâmica reagir mais cedo (abaixo de ~40 FPS em vez de 28), com recuperação mais lenta para não ficar oscilando. Desligado, o comportamento é o do v13. A escolha fica salva.
- O medidor "Mostrar FPS" não mudou.

## v15 — HUD reorganizado + locomoção do mini lobby igual à partida

Alterações apenas em `DROPKILL_conta_perfil.html` (e este README). Servidor, banco e contas **não** mudaram.

**HUD (CSS, sem mexer em lógica):**
- Controles de toque em grade única ao redor do botão FOGO (anel 1: FOGO/MIRAR/PULAR/AGACHAR; anel 2: PEGAR/RECARR./TROCAR; anel 3: PRISMA/KIT/GRANADA/SOCO), com espaçamento fixo e sem sobreposição.
- Unidade `--tu` (1vmin limitada entre 3,2 e 5 px): tamanhos proporcionais em qualquer celular e limitados em tablets; alvos de toque mínimos de 33–40 px em telas pequenas.
- Áreas seguras (notch) respeitadas em todos os cantos.
- Barra de vida/equipamentos/armas ficam entre o joystick e os botões (largura se adapta); chips de equipamento quebram linha se faltar espaço.
- Topo: pílulas com altura padrão; placar, zona, ping, avisos e kill-feed empilhados sem se cobrir (feed abaixo dos botões M/mochila/pausa).
- Lista "perto de você" movida para o lado esquerdo, acima do joystick (antes cobria o botão GRANADA).
- PC: ajuda de teclas no canto inferior esquerdo (antes cobria as armas).
- Personalização de HUD (v7) continua funcionando: deslocamentos/escala são relativos às novas posições padrão.

**Movimento:** o mini lobby agora usa a mesma locomoção da partida (andar 3,7 · correr 6 · agachado 2 m/s, aceleração suave igual, pulo 6,4 e gravidade 18, mesma animação de aterrissagem).

### v15b — novo avião: Lockheed C-130 Hercules (GLB)
- O modelo `lockheed_c-130_hercules.glb` (Dave Love / Sketchfab, **CC-BY 4.0** — mantenha o crédito) foi embutido no HTML (geometria + texturas JPEG 512 px, ~1,4 MB em base64), sem depender de arquivos externos nem do GLTFLoader.
- Orientação/escala ajustadas ao jogo (nariz para -Z, ~1,1×). Texturas agrupadas: 10 chamadas de desenho para o avião inteiro.
- **Hélices:** estavam fundidas à malha `Object_4` (lâminas) e às malhas `Object_9/10/11` (cubos). Foram separadas em 4 grupos (x ≈ ±5 e ±10, eixo Z) e giram no jogo como antes (`userData.props`, 34 rad/s).
- Se o modelo falhar ao carregar, o avião procedural antigo é usado automaticamente.

## v17 — HUD estilo Battle Royale, personagem GLB e novas movimentações

Alterações apenas em `DROPKILL_conta_perfil.html` (e este README). `server.js`, `store.js`, banco e contas **não** mudaram (o servidor só repassa os novos estados dentro do pacote existente). Backup da versão anterior: `DropKILL_Queda_Paraquedas_v16.zip`.

**HUD (referência BR mobile):**
- Minimapa no canto superior esquerdo (moldura arredondada) com vivos/abates ao lado (ícones) e o feed de abates logo abaixo.
- **Bússola** no topo (rola com a direção da câmera, graus + N/NE/E…); zona, ping e avisos abaixo/ao lado dela.
- Direita: painel de armas (silhueta, nome, munição grande/reserva), equipamentos (colete, capacete, mochila, kit, prisma, granada) com ícones.
- Embaixo: barra de vida larga com ícone; joystick à esquerda; botões com ícones SVG à direita (fogo grande, pulo, agachar, **deitar**, mirar, recarregar, trocar, pegar, soco); itens rápidos (kit/granada/prisma) em coluna à esquerda.
- Testado em 568×320 … 1024×600, PC (1280×720 e 1920×1080) e com áreas seguras (notch): sem sobreposição nem elementos fora da tela. Personalização de HUD (v7) continua e ganhou "Deitar" e "Bússola".

**Personagem:** o modelo GLB enviado (sem rig) recebeu esqueleto próprio (quadril, tronco, pescoço, ombros/cotovelos, quadris/joelhos), pesos de pele e skinning no renderizador do jogo; mantém o visual original (cores de vértice) e tem versão de baixa resolução para longe. Se falhar, o personagem antigo é usado.
- Limitações: as variações de colete/capacete/mochila por nível ficam escondidas (o modelo já vem com equipamento); a malha original tem algumas superfícies abertas.
- Soquetes de arma por categoria (posição/rotação/escala) com empunhadura por IK dos braços.

**Movimentação:** joystick analógico 360°, andar/correr progressivos, **sprint** (inclina o corpo), **deitar** (botão DEITAR ou tecla **Z**; mais lento, câmera e hitbox baixas), agachar, pulo/aterrissagem, mover + mirar + atirar ao mesmo tempo. Deitado/sprint são sincronizados no multiplayer (bits 512 e 1024 do campo de flags).

**Avião e música:** avião a 420 m (era 260) — queda livre ~6,5 s mais longa. Trilha do voo/queda reescrita com clima de guerra: motores, caixa marcial, taiko, metais sombrios, explosões distantes, tiros antiaéreos e bomba caindo; intensifica ao saltar.

### v18 — ajustes (tremor e alças do paraquedas)
- **Corrida/queda sem tremer:** cadência do passo ~40% menor, amplitude da passada reduzida e bob vertical do quadril suavizado (passo vertical por frame caiu ~60%); na queda livre o balanço de pernas e braços ficou lento e sutil.
- **Paraquedas com alças:** as linhas de suspensão agora convergem em dois pontos e **duas alças** (faixas) ligam esses pontos aos ombros do personagem; as **mãos seguram as alças** (IK) e há um pequeno arnês no peito. Vale para o jogador, bots e outros jogadores (a pose é a mesma para todos).
- Mudança apenas em `DROPKILL_conta_perfil.html` (+ este README). Servidor e banco intactos.

### v19 — menos tremor ao se mover (desempenho + animação)
- **Malha animada intermediária** do personagem (≈9 mil triângulos, mesmos ossos/animações) no lugar da completa (≈48 mil) para os demais personagens: qualidade **baixa** = todos (inclusive o jogador); **média** = completa só até ~7 m; **alta** = até ~14 m (com histerese, sem "piscar"). Com 14 bots por perto o desenho caiu de ~850 mil para ~250 mil triângulos (baixa) — o FPS baixo era a causa mais provável do "picote" na corrida.
- Corrida ainda mais calma (cadência ~1,5 ciclos/s), velocidade usada na animação filtrada, direção das pernas com histerese + filtro (strafe puro não alterna mais entre frente/costas), queda livre gira o corpo suavemente, jogadores remotos usam velocidade suavizada.
- Só `DROPKILL_conta_perfil.html` (+ README). Servidor/banco intactos.
