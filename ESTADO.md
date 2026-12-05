# Warhammer 40k Carnage — modo offline: estado del proyecto

Última actualización: 2026-11-27

## Qué funciona
- APK v300006 (arm64, IL2CPP) parcheada: URLs del servidor y del CDN → `http://127.0.0.1:18080`.
- Servidor offline en Java embebido en la APK (`OfflineProvider`), con los 16 AssetBundles en `assets/carnage_bundles`.
- Arranque → login → carga → menú → tutorial (1-1) → mapa de campaña → misión 1-001, probado jugando.
- Stamina: coste por nodo (2/3/4) al iniciar misión, regeneración +1/120 s, recarga por 3 de oro (`/replenishStamina`).
- Inventario (`/carnupdateinventory`): mover/equipar, vender, mejorar (plata/oro), subir nivel máximo (blood ore/oro),
  comprar en la armería, ampliar inventario. Precios = réplica de ItemLogic, verificados idénticos al cliente
  (`server/test/PriceCheck.java` vs `RulesHost prices`).
- Tienda (armería) por personaje desde `lootForStore`, renovada tras cada partida.
- **Modo offline (decisión del usuario):** stamina ilimitada (opción `unlimitedStamina`, por defecto activa) y
  packs de oro gratis en la pestaña *Gold* (servidos como `com.itemtx.goldstandardN`; precio mostrado 0).
- Cachés de suministros (oro) y de blood ore: compra con `/buyReward` (y `/iap/vcVerify`), contenido precalculado
  por personaje/nivel (Loot del archetype con su lootGrade); apertura en el inventario (`SupplyCacheToOpen`).
- Fin de partida: XP por bajas con subida de nivel, plata recogida, recompensas de misión (primera vez / repetición), estrellas y progreso de nivel, recompensas por estrellas (oro, equipo, desbloqueos), clasificación local, Códice, reaparecer (gratis).

## Resultados de la prueba (misión 1-001)
- XP +156,2 → nivel 2. Primera victoria: `smCompanionRanged1` al inventario + 3 plata (113). Recompensa 4★: +4 oro.
- **Pendiente de verificar:** el HUD mostraba 0 de oro con la ventana "Star Reward / COLLECT REWARD" abierta;
  comprobar que al pulsar *Collect Reward* aparece el oro y si el botón llama a una ruta no implementada.
- Los "levelPickups" de esa misión fueron de tipo `Performance` (no `Currency`): revisar qué representan.

## Pendiente
- (hecho) *Collect Reward* es sólo cliente; el oro aparece al pulsarlo.
- **Probar en el juego**: stamina, comprar/vender/mejorar/equipar, ampliar inventario.
- (hecho) Cachés: al abrirla el cliente se queda con TODAS las piezas (un `buy` FreeSoft por pieza); el servidor
  las reclama una a una desde `supplyCacheItems`. Equipar requiere etiquetas `itemDefTags` (una por tipo de
  ranura, en `Players.staticItemTx`); sin ellas el cliente lanza ArgumentNullException en `GetTags`.
- (comprobado) Mejora con oro = `goldUpgradePriceGraph(rareza) × goldPriceGraph(nivel) × 0,01` (bolter Uncommon
  nv1–3 → 1 oro; rareza 3 → 2 oro), igual en cliente y servidor.
- (hecho, por probar) Aumentos: `server_db` exporta `augmentorSlots` por pieza (77, variantes *Augment*) y
  `upgradeData` por aumento (polvo: `(int)(value*valueGraph(nivel))`). El servidor normaliza metadatos
  (`wargearMeta.augmentors` = un hueco por ranura; `augmentorMeta.attachedTo`), implementa attach/unattach,
  mejora de aumentos y recompensas AUGMENTOR/RESOURCE. Aumentos en la ranura `<char>_Resource` con secuencia propia.
  Kit de prueba: `grant_aug_kit.py` (scratchpad; copia previa en work/state_backup_pre_augkit.json).
- (hecho) Parche nativo arm64 `InfoPanel.DisplayCommonInfo` (0x79D468): altura fija 150 del bloque de aumentos
  (bug original: AddListeners recapturaba la altura ya reducida a 2 y los botones quedaban aplastados).
  Falta el mismo parche en armeabi-v7a (necesita volcado IL2CPP de esa librería).
4. Botín al vender (`lootOnDestruction`: plata + polvo, semilla = id de la pieza, RHIRandom JKISS): el servidor
   sólo da sellPrice; el cliente muestra además el botín → portar Loot.Execute para que coincida y haya polvo.
- (hecho) Imágenes de la tienda: recuperadas del atlas NGUI "StoreScreenAtlas" de la APK (`tools/ngui_atlas.py`),
  servidas por el CMS offline (`/cms/imagelib/getimageurls` + `/cmsimg/<nombre>`, archivos `server/bundles/cms_*`).
- (hecho) Misiones temporizadas: server_db.timedQuests (QuestDescription dailyQuestDefault.Generate por personaje/nivel,
  8 variantes; questDescs para el progreso; nodeTags). TimedQuests.java: activeQuests en /playersstart,
  /carnRefreshTimedQuest (nueva cada 8 h), /carnRerollTimedQuest (6 de oro), questResults en /carnmatchreport
  (KILL/DAMAGE por reportByCreatureAndDamageType, MISSION por etiqueta del nodo; recompensa i al completar i+1).
  RulesHost sustituye StatusWithTagPresent (sin eventos activos fuera de partida).
- (hecho) Recompensas diarias: server_db.dailyRewards (7 días + re-sorteo, variantes por personaje/nivel con el motor
  real); DailyRewards.java: semana en Character.dailyRewardItems, /claimDailyReward (cada 72000 s, racha 0..6),
  /rerollDailyReward (1 DailyReroll o 3 de oro). applyRewards acepta SUPPLYCACHE (id = id de la caché).
- Recompensas AUGMENTOR/RESOURCE: Reward.id = id de RewardDescription -> server_db.rewardRefs[id].reference.
  Con cliente PC (x-client-type Steam, OfflineServer.isPcClient) se omiten: la versión 2016 no los tiene.
6. Desbloqueo/cambio de personaje (`/unlockcharacter`, `/switchcharacter`) y kit inicial correcto de la Hermana de Batalla.
7. Packs de oro con dinero real (catálogo `iap`): decidir qué hacer offline.
8. Regenerar la APK autónoma con todo lo anterior (`tools/build_apk.sh`).
9. Más adelante: portar niveles desde las IPA de iOS (Unity 2017.4.12f1 + AssetRipper).

## Cómo trabajar
- `tools/dev_cycle.sh [seg] [--reset]`: recompila el servidor, lo arranca en el PC y relanza el juego en MuMu
  usando el servidor del PC (`adb reverse`; `debug.carnage.pcserver=1`). Peticiones completas en `server/data/requests/`.
- `tools/build_apk.sh --install`: APK autónoma en `build/out/Carnage-Offline-v300006.apk`
  (para volver al servidor embebido: `adb shell setprop debug.carnage.pcserver 0`).
- Base de datos del servidor: `tools/bin_rules/RulesHost.exe ..\work\rules ..\work\rules_builtin gen ..\server\server_db.json`
  (otros comandos: `stats`, `list`, `inspect`, `byid`, `loot`).
- Tipos/DTO del juego: `tools/bin/CarnageTool.exe schema|skeleton|validate <Tipo>`; mapa de rutas en `work/routes.json`.
- Estado del jugador de pruebas: `server/data/carnage_offline_state.json`.


## Versión PC (Carnage Champions, Steam build 1170958) — en curso
- Unity 5.3.4f1 Mono; 140 escenas integradas (work/pc_scenes.txt), 123 de las 132 que usa la campaña.
- Copia de trabajo: build/pc (los archivos limpios no se tocan). Ciclo: `tools/pc_cycle.sh [seg] [--reset]`
  (servidor con datos en server/data_pc, log del juego en build/pc/pc_output_log.txt; capturas: tools/capture_window.ps1).
- Parches (tools/PcPatcher, Mono.Cecil, `bin_pc/PcPatcher.exe <dll limpia> <salida>`): GetServerUrl -> 127.0.0.1:18080;
  SteamWrapper sin Steam (identidad local fija); SteamUser/SteamFriends/SteamUserStats sin código nativo; todas las URL
  de roadhouseinteractive.com -> /cdn/pc/ local. OJO: carnage1cdn.roadhouseinteractive.com hoy sirve una web de apuestas.
- globalgamemanagers: usePlayerLog activado (copia original en .orig).
- Servidor: /cdn/.../pc_Versions_*.json -> índice vacío (todo integrado). Llega a /healthcheck, /login, /playersstart.
- (hecho) Reglas: la versión PC no trae reglas (venían en RulesDataBundle del CDN). tools/PcRules (bin_pcrules/PcRules.exe
  <entrada> <salida>) ejecuta el XMLReader de la DLL de PC en .NET y repara el XML de RAMPAGE en bucle hasta que carga
  limpio: 510 iconos <icon path="X"/> -> <icon>X</icon> (en 2016 eran texto), 297 elementos quitados (180
  lootOnDestruction, 82 augmentorSlot, aumentos/recursos, 8 eventData, 6 condition de noticias), 17 definiciones de
  recompensas de polvo/aumentos y 7 referencias. Registro en work/rules_pc/cambios.log. Entrada: work/rules_pc_in
  (rules + rules_builtin con prefijo data^). bin_pcrules: DLLs de PC con la BCL reapuntada a .NET 4 y sin firmas
  (PcRules/retarget_bcl.ps1). Instalación: `python -I tools/pc_install_rules.py work/rules_pc work/empty <LocalLow>`.
- PC probado: misiones 1-1, 1-002, 2-1 (IndustrialCity_Level02, la que en Android no existe), 1-003, 1-004 y
  3-Upper completas; recompensa diaria día 1 reclamada.
  Pendiente PC: packs de oro (Unibill/Steam no inicializa; ver IAPManager), seguir campaña.
- PC: el oro no se veía en la barra de monedas. Los widgets originales (PremiumCurrencyValue/Icon) se apagan
  (SetStateFromPlatform, etc.) y, aun activos, no llegan a dibujarse. Solución: PcPatcher inyecta
  PlayerBarModule.LateUpdate -> OfflineUi.KeepPremium (tools/PcPatcher/OfflineUi.cs, compilado a
  CarnageOfflineHelpers.dll con csc v3.5 contra el Mono del juego), que clona valor/icono del blood ore como oro y
  coloca plata/oro/blood ore de derecha a izquierda cada fotograma. Verificado en campaña e inventario.
  Diagnóstico opcional del parcheador: --debug-premium. Reconstruir todo: tools/pc_build.sh.
- PC: no hay código de aumentos en la versión 2016 (ni clases ni UI): las piezas "Augmentable" son armas normales.
- Hito 2026-11-28: build/pc llega al menú principal y se juega: tutorial 1-1 con recompensas, campaña, compra,
  equipar y mejorar en la tienda/inventario contra el servidor local (datos server/data_pc).
- tools/pc_rules_extras.py: añade <color> de capítulo a los personajes (ChapterColor lo exige; RAMPAGE ya no lo
  define) y quita el prefijo "iconS_" de los iconos de <wargear> (el cliente de 2016 lo antepone por código).
  Orden: PcRules -> pc_rules_extras -> pc_install_rules. Cobertura de iconos: tools/pc_icon_coverage.py
  (140 de 178 armas con sprite en los atlas GearIcons*_Atlas de PC). También quita los restos de aumentos que
  el lector acepta pero el cliente no resuelve (botines augmentorDefault/testAugment, firstTimeMissionAugmentor y
  sus usos): con ellos la pantalla de fin de misión dejaba el botón NEXT sin respuesta ("bad reward boringArmorAugmentor").
- Antes: la versión PC no traía reglas (venían en RulesDataBundle del CDN). Se instalan las de RAMPAGE en
  %USERPROFILE%/AppData/LocalLow/Roadhouse/Carnage/Data (tools/pc_install_rules.py), pero son de 2019 y el lector de
  2016 aborta al primer elemento desconocido (Data/news.xml: NewsDesc sin "condition").
- PC Fireteams: al pulsarlos con la cuenta "sin vincular" el cliente apilaba CreateAccountScreen (invisible offline) y
  bloqueaba el menú (se sale con Escape). El servidor manda email local en el usuario para clientes PC
  (IsLinkedWithWrapper). Fireteams.java: 2 huecos (fireteams.slots), misiones killGretchin/Boyz/Nob/Squig en nodos ya
  completados, objetivo fijo por misión (150/100/15/40) y mínimo = objetivo/5; inicio en /carnmatchstart (meta
  fireteamId), aportación en /carnmatchreport, recompensas (server_db.fireteams *RewardsByLevel) en /fireteamGetAll,
  /fireteamLeave renueva el hueco. applyRewards acepta STAMINA (no-op). Probado en juego: Fireteam completado (41/40),
  recompensas de mínimo y de objetivo entregadas. En PC se añade la caché bloodOreGeneralCache al completar
  (premium). pc_rules_extras quita los bonus de evento fireteamBonusBloodOreEvent (NRE en FireteamDescription).
- PC: en partida aparecen NullReferenceException en IsLedgeInFront (regla de movimiento); pendiente de revisar.
- Clasificación local: cada entrada lleva reportInfo {meta.characterName} (ResultsLeaderboardEntry lo lee; con null
  lanzaba NullReferenceException en la pantalla de resultados). PC probado además: Boss-1, 5-Side y desafío 2 de 1-1/1-001.
- PC: desbloqueo de personajes por estrellas (Characters.java): 45★ con un personaje entrega el siguiente de la
  cadena ultraMarine → bloodAngel → sisterOfBattle → darkAngel → salamander → spaceWolf (marca propia
  premiumCharacterUnlock por personaje; si ya lo tiene, masterSupplyCache). /unlockcharacter (compra con oro,
  premiumprice) y /switchcharacter. Verificado: bloodAngel desbloqueado con los datos reales (54★ ultraMarine).
- PC: tienda de oro. La versión premium no tenía botón de tienda en la barra; el contador de oro clonado
  (OfflineGoldValue/Icon) lleva colisionador + OfflineGoldStoreButton (OnClick → GameLogicFunctions.
  SwitchToPurchaseScreen). Los packs goldstandardN se sirven como com.itemtx.* (gratis, /buyReward) igual que en
  Android. Pendiente de probar por el usuario.
- PC: contador de oro lee CarnageClient.GetCurrencyCount(Hard) (la animación de la etiqueta original oculta no
  avanzaba). Pagar con oro sin plata/blood ore: el CannotAffordPopup de PC sólo tenía Cerrar; pc_rules_extras.py
  cambia cannotAfford a OutOfCredsPopup (botón OK = pagar con oro; se rotula "STORE" y no muestra el precio).
  Verificado: powerMaulHalloween nv3->4 por 2 oro.
- PC: kits iniciales de la versión PC (Characters.PC_KITS, loot defaultX de spawns): el Blood Angel trae
  spaceMarineJumpPack1 y la Hermana sistersJumpPack1. Sus campañas (p. ej. 2-BA-1, IndustrialCity_Level02_BA)
  tienen pozos que sólo se cruzan con Jump Pack. ensurePcJumpPacks entrega una vez el Jump Pack a personajes ya
  desbloqueados sin él (marca pcJumpPackGranted). Entregado al Blood Angel del usuario.
- Kits iniciales: server_db.startingKit es un kit genérico (el de la Hermana con nombres de plantilla:
  accessory/companion/armorUpper...). En PC se usan los loot defaultX de las reglas (Characters.PC_KITS):
  BA chainsword+Jump Pack+compañero defensivo; DA stormShield+plasmaGunScore+ragePack+compañero curación;
  SW powerAxe+grenadePack+compañero melee épico; SAL cuchillo+flamerOfExtendedBurning4+sealOfDOTCrit+compañero
  ranged; SOB whipSisters+boltGunHand+piezas starter+sistersJumpPack1+compañero curación. Todas las escenas de
  campaña por personaje (_BA/_DA/_SW/_SAL/_SOB) existen en el build PC.
- PC: botones turbo (OfflineTurbo en CarnageOfflineHelpers.dll, inyectado tras UpdateKeyState en
  GameplayInputHandler.UpdateUnityInput): mantener "-" (KeyCode.Slash, a la derecha de ".") = ataque cuerpo a
  cuerpo turbo; mantener M (a la izquierda de ",") = disparo turbo; mando: clic stick derecho / izquierdo.
  Alterna pulsado/soltado cada 3 fotogramas (~10 por segundo).
- Turbo configurable: build/pc/turbo.ini (teclas KeyCode de Unity, botones ControllerButtons, velocidad en
  fotogramas); se crea con valores por defecto si falta. Guía para jugadores: build/pc/"LEEME - Controles y Turbo.txt".
- Controles configurables: build/pc/controles.ini (OfflineControls en CarnageOfflineHelpers.dll). Al detectar un
  GameplayInputHandler nuevo (cada misión) sustituye m_keyBindings/m_axisBindings por acción (_teclado / _mando,
  varias separadas por comas, LT/RT como ejes). Guía en build/pc/"LEEME - Controles y Turbo.txt".
  Verificado en misión (Merchant's Gate): con controles.ini por defecto se mueve con D; con saltar_teclado = K,
  Espacio deja de saltar y K salta. tools/hold_key.ps1 mantiene una tecla (keybd_event) para pruebas.

### Pausa bloqueada en misiones de jefe (2026-11-30)
- Síntoma: en un jefe (Boss-2, megaDredd) el botón de pausa no abría el menú → imposible Salir/Reiniciar.
- Causa: `GameplayScreenContext.PauseGame` sale si `EndOfLevelMarker.delayAnimation` (estático) es true. Solo lo
  reinicia el `Start()` de un EndOfLevelMarker; los niveles de jefe no tienen, así que tras acabar una misión normal
  queda en true. Probable bug original.
- Arreglo (helper, `OfflinePauseFix` en OfflineUi.cs): se pone a false al empezar cada misión (handler nuevo) y si
  queda en true más de 8 s sin terminar el nivel. Log: "[offline] pausa: ...".
- Pendiente: el jefe se "atascó" (no avanzaba); causa sin investigar, esperar más datos del usuario.
- Jefe atascado: añadido `OfflineBossWatch` (helper). Localiza al jefe por MegaBossHealthBar.TargetCombatData;
  cada 3 s escribe "[offline] jefe: pos=... jugador=... dist=... vida=...% quieto=...s"; si el jefe vivo lleva
  6 s quieto a >25 u del jugador, lo recoloca a 12 u del jugador ("[offline] jefe atascado ..., recolocado en ...").
  PROBADO (Boss-2): se atasca siempre en x≈1612 (y −13.9), obstáculo del escenario, no fin de ruta; tras recolocarlo
  siguió persiguiendo hasta x≈1716 y la misión se completó.

### Personaje blanco al pasar a pantalla completa (2026-11-30)
- Causa: el atlas de equipo del personaje es un RenderTexture (CombineMeshesAndTextures.PackTexturesRenderTexture);
  en D3D9 el cambio de modo reinicia el dispositivo y borra su contenido. CheckAndFixBrokenTextureOnCombinedAtlas solo
  regenera si !IsCreated(), que sigue en true.
- Arreglo: parche `BakeCharacterAtlas` (PcPatcher) + `OfflineAtlas.Bake` (helper): el RenderTexture se copia a un
  Texture2D (ReadPixels) y se libera. Instalado; falta que el usuario lo pruebe en pantalla completa.
- Backup del Assembly anterior: scratchpad/Assembly-CSharp.prev.dll.

### Combi-flamer + turbo: disparar y golpear a la vez (2026-11-30)
- No es error nuestro: combiFlamerAttack dispara primero una ráfaga de bólter de 0,4 s mediante estados (no ocupa al
  personaje) y solo después entra en el modo lanzallamas. El turbo suelta antes de 0,4 s y repite la ráfaga, que no
  bloquea el cuerpo a cuerpo. Con otras armas el disparo pone la postura de tiro. Se dejó como está.

### Tesoro de enemigos élite (2026-11-30)
- En misiones de estrellas plata/oro aparecen élites (rareza 2-5). Al morir, el cliente muestra el tesoro y lo manda en
  CarnEndOfMatchReport.rarityKills (name, rarity, level); el códex dice que se añade a las recompensas de la misión.
  El servidor lo ignoraba.
- Arreglo (servidor): Progression.eliteTreasure: por cada élite, una pieza de la tienda del personaje (storeByLevel,
  lootOnDeath = defaultElite = generalStore) de su rareza (o la más cercana), al nivel de tienda. Solo si se completa
  la misión. Log: "élites abatidos: [...] -> tesoro [...]". Probado con datos reales (rarezas 2-5 OK).

### Caída bajo el suelo y reapariciones ilimitadas (2026-12-04)
- 15-1: el jugador se coló bajo el suelo y caía sin fin (no hay nada debajo). `OfflineFallRescue` (helper): guarda la
  posición en suelo (CharacterController.isGrounded) cada 0,25 s; si lleva >2,5 s en el aire y está >40 u por debajo
  del último suelo, lo devuelve a un punto de suelo de ≥1,5 s antes. Log: "[offline] caida bajo el suelo ...".
  1ª prueba: recolocó pero el jugador volvió a atravesar el suelo (velocidad = gravedad * MovementGravity.m_fallTimer
  acumulada). Ahora además pone m_fallTimer=0 en todos los comportamientos, quita la animación Falling y llama a
  PlatformCollider.ResetPlatforms (como Hazard.RepositionDamagedTarget). Instalado; pendiente de probar.
- Reapariciones ilimitadas: pc_rules_extras.py cambia el Respawns -1 del evento "respawn" (data^character.txt) a 0;
  el contador (2 marines / 1 hermana) no baja nunca. Reglas reinstaladas.
- Ranuras de Fireteam y Códex: ver sección 2026-12-05 (Fireteam + Códice).

## Multiplicador de XP (2026-12-05)
- Pedido: la curva de XP es muy empinada (nivel 23 -> 28 pide ~1,2 M XP; ~4-5 k por misión).
- Servidor: `server/data_pc/ajustes_offline.json` -> `"multiplicadorXP": 5` (por defecto 5; se crea solo si falta).
  Se relee en cada fin de partida: cambiarlo no requiere reiniciar. Se aplica a la XP por bajas y a recompensas EXPERIENCE.
- Log: "XP base N xM" seguido de la línea "XP +…" ya multiplicada.
- La pantalla de resultados del juego puede mostrar la XP base (la calcula el cliente); el nivel real lo pone el servidor.
- Otras opciones propuestas y no hechas: bajar nivel de enemigos en rules, ajuste de daño del jugador (parche), subir de nivel a mano.

## Fireteam: ranuras por estrellas + Códice (2026-12-05)
- Fireteam: el cliente desbloquea huecos con las recompensas de estrellas fireteamSlotUnlocked1..4 (100/200/450/690★)
  sobre los 2 base (numberOfTotalSlots), pero el servidor enviaba siempre 2 FireteamMissionDTO: los huecos extra
  salían como "Join" sin misión. Fireteams.refresh ahora crea 2 + recompensas fireteamSlot* reclamadas por el personaje
  activo (Ultramarine con 620★: 5 huecos).
- Códice: el cliente sólo muestra entradas que el servidor manda como Unlocked/Read (Player.Codex en /playersstart).
  Las 36 entradas con <tag>unlocked</tag> (cabeceras de cada categoría: gameplayMissions, rangedWeaponsMain_codex,
  ultraMarineMain_codex, squigMain_codex…) nunca llegaban, así que las categorías salían vacías (excepción
  "Transform child out of bounds" en CategoryButtonGamepad.setOnDown) y escondían lo ya desbloqueado (armas, lore).
  server/bundles/codex_pc.json (generado de data^codex.txt: default=36, all=214); Players.codexFor las añade al enviar.
- ajustes_offline.json: "codexCompleto": true manda las 214 entradas. Tope de multiplicadorXP subido a 1.000.000
  (antes 1000: el 10000 del usuario se ignoraba y quedaba x5 sin aviso).
- Requiere reiniciar el juego (el Códice se carga en /playersstart).
