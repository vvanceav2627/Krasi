<!doctype html>
<html lang="es" class="dark">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Guía Secreta de Leonida — Edición Navidad GTA 6</title>

    <!-- Tipografías modernas -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Outfit:wght@500;700;800;900&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
      tailwind.config = {
        darkMode: "class",
        theme: {
          extend: {
            fontFamily: {
              display: ['"Outfit"', "sans-serif"],
              sans: ['"Plus Jakarta Sans"', "sans-serif"],
            },
            boxShadow: {
              "neon-cyan": "0 0 18px rgba(0, 240, 255, 0.35)",
              "neon-pink": "0 0 18px rgba(255, 46, 151, 0.35)",
              "neon-gold": "0 0 16px rgba(255, 209, 102, 0.35)",
            },
          },
        },
      };
    </script>

    <!-- React 18 + Babel -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <style>
      body {
        font-family: "Plus Jakarta Sans", sans-serif;
        background-color: #070412;
        background-image:
          radial-gradient(circle at 12% 8%, rgba(0, 240, 255, 0.13) 0%, transparent 38%),
          radial-gradient(circle at 88% 12%, rgba(255, 46, 151, 0.15) 0%, transparent 40%),
          radial-gradient(circle at 50% 85%, rgba(157, 78, 221, 0.12) 0%, transparent 45%);
        background-attachment: fixed;
        overflow-x: hidden;
      }

      h1, h2, h3, .font-display {
        font-family: "Outfit", sans-serif;
      }

      @keyframes snowfall {
        0% {
          transform: translateY(-10vh) translateX(0px) rotate(0deg);
          opacity: 0;
        }
        10% {
          opacity: 0.55;
        }
        90% {
          opacity: 0.45;
        }
        100% {
          transform: translateY(108vh) translateX(28px) rotate(360deg);
          opacity: 0;
        }
      }

      @keyframes neonPulse {
        0%, 100% {
          filter: drop-shadow(0 0 6px rgba(0, 240, 255, 0.45));
        }
        50% {
          filter: drop-shadow(0 0 14px rgba(255, 46, 151, 0.65));
        }
      }

      @keyframes shimmerBar {
        0% { background-position: 0% 50%; }
        50% { background-position: 100% 50%; }
        100% { background-position: 0% 50%; }
      }

      .animate-snow {
        animation-name: snowfall;
        animation-timing-function: linear;
        animation-iteration-count: infinite;
      }

      .animate-neon-pulse {
        animation: neonPulse 3.2s ease-in-out infinite;
      }

      .animate-shimmer-bar {
        background-size: 200% 200%;
        animation: shimmerBar 3.5s ease infinite;
      }

      ::-webkit-scrollbar { width: 8px; }
      ::-webkit-scrollbar-track { background: #070412; }
      ::-webkit-scrollbar-thumb {
        background: linear-gradient(180deg, #00f0ff, #ff2e97);
        border-radius: 9999px;
      }
    </style>
  </head>
  <body class="bg-[#070412] text-slate-100 antialiased selection:bg-[#ff2e97] selection:text-white">
    <div id="root"></div>

    <script type="text/babel">
      const { useState, useEffect, useMemo, useRef } = React;

      // =========================================================
      // 🎄 PERSONALIZA AQUÍ LOS NOMBRES PARA TU REGALO
      // =========================================================
      const DEFAULT_FRIEND_NAME = "[NOMBRE DE TU AMIGO]";
      const DEFAULT_SENDER_NAME = "[TU NOMBRE]";

      const STORAGE_KEYS = {
        completed: "gta6_leonida_completed_v1",
        images: "gta6_leonida_custom_images_v1",
        names: "gta6_leonida_gift_names_v1",
      };

      const CATEGORIES = [
        "Todos",
        "Misiones ocultas",
        "Paranormal y Misterios",
        "Cultura Pop",
        "Encuentros locos",
        "Sin resolver",
      ];

      const CATEGORY_STYLES = {
        "Misiones ocultas": {
          badge: "bg-[#ff2e97]/15 text-[#ff70b8] border-[#ff2e97]/45",
        },
        "Paranormal y Misterios": {
          badge: "bg-purple-500/15 text-purple-300 border-purple-400/45",
        },
        "Cultura Pop": {
          badge: "bg-[#00f0ff]/15 text-[#6cf6ff] border-[#00f0ff]/45",
        },
        "Encuentros locos": {
          badge: "bg-amber-400/15 text-amber-300 border-amber-400/45",
        },
        "Sin resolver": {
          badge: "bg-rose-500/15 text-rose-300 border-rose-400/45",
        },
      };

      // =========================================================
      // DATOS EXACTOS DE LOS 19 EASTER EGGS
      // =========================================================
      const EASTER_EGGS = [
        {
          id: 1,
          title: "Cool Dog y la Isla de los Perros",
          category: "Encuentros locos",
          location: "Aguas abiertas (ej. Gambit Bay, al oeste de Key Lento, o Leonida Bay)",
          difficulty: "Media",
          curiosity: "Muy alta",
          shortClue: "Si te quedas tirado en medio del mar, alguien muy peludo vendrá al rescate.",
          howToFind:
            "Aléjate en barco lejos de la costa y de otros barcos, salta al agua y espera a escuchar ladridos (usa el modo Focus si hace falta). Aparecerá Cool Dog, un pastor alemán con gafas y chaleco salvavidas naranja en moto de agua. Sube y no te bajes hasta el final para llegar a Dog Island.",
          reward:
            "Unos $1.200 que desentierra, unas gafas de sol (wraparound shades) en un cofre y un pequeño extra de Focus al acariciar a los perros.",
          posterTheme: {
            zone: "GAMBIT BAY • MAR ABIERTO",
            icon: "dog",
            gradient: "from-[#0077b6] via-[#00b4d8] to-[#ff2e97]",
            sunColor: "#ffd166",
          },
        },
        {
          id: 2,
          title: "La Casa de Navidad (Guiño festivo)",
          category: "Encuentros locos",
          location: "Costa norte de Key Lento, cerca de la torre Badger R&D",
          difficulty: "Fácil",
          curiosity: "Especial Navidad",
          shortClue: "El espíritu navideño vive en Leonida todo el año (disponible desde el Capítulo 1).",
          howToFind:
            'Busca una casa sobre pilotes pintada a rayas rojas y blancas, repleta de luces, con Papá Noel y sus renos en el tejado, un caniche festivo en el jardín trasero y una lancha frente a la puerta que pone "Happy Holidays!". Escanéala con la app WAiNK.',
          reward: "Coleccionable de curiosidad en WAiNK (¡perfecto para empezar esta lista!).",
          posterTheme: {
            zone: "KEY LENTO • COSTA NORTE",
            icon: "christmas",
            gradient: "from-[#d90429] via-[#7209b7] to-[#00f0ff]",
            sunColor: "#ffd166",
          },
        },
        {
          id: 3,
          title: "Portal a Vice City (2002)",
          category: "Misiones ocultas",
          location: "Torre Badger R&D (Key Lento) -> 12 subestaciones LPL -> Central Turtle Head (este de Hamlet)",
          difficulty: "Muy alta",
          curiosity: "Épica",
          shortClue: "Un puzle eléctrico por todo el mapa que abre una grieta hacia el clásico Vice City de 2002.",
          howToFind:
            'Enciende el interruptor y pulsa el botón en la torre Badger R&D. Luego visita las 12 subestaciones LPL en orden sin usar viaje rápido, morir, ni cambiar de personaje (las letras pintadas forman "LIFE IS PASSING ME BY"). Tras recibir el SMS "U-235 REACTOR2 19-06", ve al Reactor 2 de Turtle Head entre las 19:00 y las 06:00 como Jason y entra al portal del Malibu Club, donde te espera Kent Paul.',
          reward: "Camisa hawaiana azul de Tommy Vercetti y su moto clásica.",
          posterTheme: {
            zone: "TURTLE HEAD • PORTAL 2002",
            icon: "portal",
            gradient: "from-[#ff2e97] via-[#7209b7] to-[#00f0ff]",
            sunColor: "#ff9e00",
          },
        },
        {
          id: 4,
          title: "Abducción OVNI y misión alienígena",
          category: "Misiones ocultas",
          location: "Carretera secundaria de Kelly County (noroeste del Starlet Motel / este de Port Gellhorn)",
          difficulty: "Alta",
          curiosity: "Legendaria",
          shortClue: "Un coche abandonado en plena noche y una mujer suspendida en la luz.",
          howToFind:
            "Desde el Capítulo 2, ve solo de noche (muy fiable a partir de las 2:00 AM). Sigue el rastro de ropa hasta ver el OVNI e intenta acercarte a su coche para ser abducido. Duerme varias noches seguidas con el mismo personaje para ver el sueño en la nave nodriza, memorizar tu código único y rescatar a un pequeño alienígena en la base secreta al sur de Hamlet.",
          reward: 'Mejora permanente de Salud, Aguante y Focus + trofeo oculto "The Truth Is Out There".',
          posterTheme: {
            zone: "KELLY COUNTY • 02:00 AM",
            icon: "ufo",
            gradient: "from-[#06d6a0] via-[#118ab2] to-[#240046]",
            sunColor: "#00f0ff",
          },
        },
        {
          id: 5,
          title: "La caza del Skunk Ape (Bigfoot de Leonida)",
          category: "Misiones ocultas",
          location: "Folletos en Skeeter's Bar (Hamlet) o Rusty Anchor (North Key Lento) / Pelican Valley",
          difficulty: "Media-Alta",
          curiosity: "Muy alta",
          shortClue: "El mito del Bigfoot pantanoso tiene su propia cadena de caza nocturna.",
          howToFind:
            'Busca los folletos "Have You Seen Skunk Ape???" para iniciar el encargo de Kirk. Rastrea huellas y efigies en árboles en Pelican Valley y acaba persiguiendo a la criatura en helicóptero de noche con un rifle tranquilizante.',
          reward: "Rifle francotirador tranquilizante Mister Mangrove Laird 350 y hasta $10.000 según tu elección final.",
          posterTheme: {
            zone: "PELICAN VALLEY • PANTANO",
            icon: "bigfoot",
            gradient: "from-[#2d6a4f] via-[#4a154b] to-[#10002b]",
            sunColor: "#ffd166",
          },
        },
        {
          id: 6,
          title: "La cacería de Hyde Island (Manhunt y Saw)",
          category: "Paranormal y Misterios",
          location: "Hyde Island (isla remota en la costa noreste, solo en barco o moto de agua)",
          difficulty: "Alta",
          curiosity: "Oscura",
          shortClue: "Si llegas solo a esta isla, entrarás en un juego mortal con collar explosivo.",
          howToFind:
            "Desde el Capítulo 2, llega solo a la isla. Tras caer en una trampa frente a una TV antigua, saldrás de un contenedor con una cuenta atrás. Recoge armas en los puestos iluminados, abate primero al perro y luego al cazador con visión nocturna, y recupera tu equipo en el embarcadero (no intentes nadar para huir).",
          reward: "Rifle francotirador Island Poacher FF-50 y entre $20.000 y $30.000.",
          posterTheme: {
            zone: "HYDE ISLAND • ZONA RESTRINGIDA",
            icon: "skull",
            gradient: "from-[#9b2226] via-[#590d22] to-[#0a0414]",
            sunColor: "#ff2e97",
          },
        },
        {
          id: 7,
          title: "Viaje al Infierno (Defeat Satan)",
          category: "Misiones ocultas",
          location: "Casa con garaje iluminado de rojo al norte de Port Gellhorn",
          difficulty: "Muy alta",
          curiosity: "Sobrenatural",
          shortClue: "Una puerta nocturna que literalmente te manda al inframundo.",
          howToFind:
            "A partir del Capítulo 2, visita esa casa solo entre medianoche y las 4:00 AM. Tendrás que sobrevivir a oleadas de demonios y enfrentarte al mismísimo Satanás.",
          reward: "Escopeta Hellspawn Comshot 12, mejora permanente de Salud y tatuaje especial.",
          posterTheme: {
            zone: "PORT GELLHORN • 00:00 - 04:00",
            icon: "flame",
            gradient: "from-[#d00000] via-[#ff2e97] to-[#1a051d]",
            sunColor: "#ffba08",
          },
        },
        {
          id: 8,
          title: "The Final Flush (Conspiración No Flushers)",
          category: "Misiones ocultas",
          location: "Baño público de Corsair Key (norte de Key Lento) -> Frank's Waffles -> Gloriana Key",
          difficulty: "Media",
          curiosity: "Muy absurda",
          shortClue: "Alguien cree que el gobierno clona personas usando el agua de los retretes.",
          howToFind:
            'Escanea el cartel QR "Stop! Don\'t Flush" con la app WAiNK. Sigue la pista hasta el Dr. Merle en Frank\'s Waffles e infíltrate en la planta de tratamiento de aguas en Gloriana Key; pon las luces en verde para lanzarlo por el tubo y salta detrás.',
          reward: "Mejora permanente de Aguante máximo (Stamina).",
          posterTheme: {
            zone: "CORSAIR KEY • GLORIANA",
            icon: "flush",
            gradient: "from-[#00f0ff] via-[#3a0ca3] to-[#ff2e97]",
            sunColor: "#80ffdb",
          },
        },
        {
          id: 9,
          title: "El Huevo de Pascua literal",
          category: "Encuentros locos",
          location: "Torre de radio más alta al norte de Hamlet (sur de Vice-Dale County)",
          difficulty: "Media (paciencia)",
          curiosity: "Meta-guiño",
          shortClue: "Un huevo de Pascua de verdad esperando en las nubes.",
          howToFind:
            "Ármate de paciencia porque la escalada dura unos 7 minutos. Arriba del todo hay un nido con huevos pintados de colores: coge uno y lánzalo con toda la barra de fuerza hacia abajo.",
          reward: "Cinemática secreta del huevo estrellándose en el parabrisas de un coche (sin dinero ni objetos, solo risas).",
          posterTheme: {
            zone: "VICE-DALE • TORRE DE RADIO",
            icon: "egg",
            gradient: "from-[#ff2e97] via-[#f72585] to-[#4361ee]",
            sunColor: "#ffd166",
          },
        },
        {
          id: 10,
          title: "Faro embrujado y Barco Fantasma",
          category: "Paranormal y Misterios",
          location: "Faro de St. Lucia en Little Hardin Island",
          difficulty: "Media",
          curiosity: "Atmosférica",
          shortClue: "Una isla aislada donde los fareros siguen atrapados tras la oscuridad.",
          howToFind:
            "Investiga las pistas del faro entre las 22:00 y las 4:00 AM. Alrededor de la 1:30 AM, ve en barco con equipo de buceo a la punta este de la isla y sumérgete hasta los restos hundidos para encontrar el arma; vuelve al faro para ver el barco fantasma en el horizonte.",
          reward: "Arma cuerpo a cuerpo única Cursed Knife (Cuchillo Maldito).",
          posterTheme: {
            zone: "LITTLE HARDIN • 01:30 AM",
            icon: "lighthouse",
            gradient: "from-[#4cc9f0] via-[#480ca8] to-[#070412]",
            sunColor: "#a5f3fc",
          },
        },
        {
          id: 11,
          title: "Los búnkeres del presidente Russo",
          category: "Misiones ocultas",
          location: "Monumento Friends of Freedom (Downtown Vice City) -> Sharktooth Island -> Búnker IAA",
          difficulty: "Alta",
          curiosity: "Conspiración",
          shortClue: "Una conspiración de la Guerra Fría con silla de control mental.",
          howToFind:
            "Habla con José Bermúdez en el monumento Friends of Freedom y escucha la grabación de su apartamento para iniciar una cadena de 4 pasos que te llevará por varios búnkeres secretos del IAA.",
          reward: "Pistola Russo's 1922, rifle Cold War 556, minitanque Haunter's Ridgeway y mejora permanente de Focus.",
          posterTheme: {
            zone: "DOWNTOWN VICE • BÚNKER IAA",
            icon: "bunker",
            gradient: "from-[#f77f00] via-[#d62828] to-[#1d1135]",
            sunColor: "#fcbf49",
          },
        },
        {
          id: 12,
          title: "El cangrejo gigante mutante (Karkinos)",
          category: "Paranormal y Misterios",
          location: "Puesto de investigación en Pelican Valley / Gullet Marsh",
          difficulty: "Media",
          curiosity: "Terror / Sci-Fi",
          shortClue: "Un laboratorio pantanoso donde los experimentos se salieron de control.",
          howToFind:
            'Entra en la cabaña destruida y usa el ordenador con la contraseña "CLEAVES" (tallada en la madera). Al cerrar sesión te llevarás un susto con un cangrejo gigante. Abre la caja fuerte con el código 00072 y sigue el rastro de sangre hasta el cobertizo (código 0212).',
          reward: "Subfusil Crabshack VF5 y botín en efectivo.",
          posterTheme: {
            zone: "GULLET MARSH • LAB KARKINOS",
            icon: "crab",
            gradient: "from-[#e63946] via-[#9d4edd] to-[#00f0ff]",
            sunColor: "#ff758f",
          },
        },
        {
          id: 13,
          title: "Mushroom Trip (Viaje psicodélico)",
          category: "Misiones ocultas",
          location: "Contenedor naranja junto a Lake Tallaloko (Millport)",
          difficulty: "Media",
          curiosity: "Psicodélica",
          shortClue: "Un contenedor abandonado que esconde un recorrido de obstáculos nada sobrio.",
          howToFind:
            "Disponible desde el Capítulo 2, entra en el contenedor naranja para vivir un delirante circuito psicodélico.",
          reward: "Aumento permanente de Aguante y tatuaje exclusivo.",
          posterTheme: {
            zone: "MILLPORT • LAKE TALLALOKO",
            icon: "mushroom",
            gradient: "from-[#ff2e97] via-[#00f0ff] to-[#9b5de5]",
            sunColor: "#fee440",
          },
        },
        {
          id: 14,
          title: "El apartamento y kit de Dexter Morgan",
          category: "Cultura Pop",
          location: "Trinity Apartments en Washington Island (Vice City)",
          difficulty: "Fácil",
          curiosity: "Clásico TV",
          shortClue: "El pasajero oscuro dejó sus herramientas bien guardadas en la ciudad.",
          howToFind:
            "Aunque no puedas entrar al piso de Dexter, sube al tejado del edificio para encontrar un kit inconfundible: cuchillo, jeringuilla, cuerda y cinta. También hay una sala del crimen oculta relacionada en la zona.",
          reward: "Guiño espectacular a la serie Dexter.",
          posterTheme: {
            zone: "WASHINGTON ISLAND • TRINITY",
            icon: "dexter",
            gradient: "from-[#c9184a] via-[#590d22] to-[#00f0ff]",
            sunColor: "#ff4d6d",
          },
        },
        {
          id: 15,
          title: "El bloque secreto de Super Mario",
          category: "Cultura Pop",
          location: "Ruinas en Lennox County",
          difficulty: "Fácil",
          curiosity: "Retro 8-bit",
          shortClue: "Salta y dale con la cabeza como en los viejos tiempos de 8 bits.",
          howToFind:
            "Busca un bloque translúcido flotando sobre unas ruinas, sube a la estructura y salta para golpearlo desde abajo. Escucharás un sonido retro y caerán dos regalos.",
          reward: 'Gorra roja con la "J" para Jason y gorra verde con la "L" para Lucia.',
          posterTheme: {
            zone: "LENNOX COUNTY • RUINAS",
            icon: "mario",
            gradient: "from-[#ef233c] via-[#ffd166] to-[#06d6a0]",
            sunColor: "#ffd166",
          },
        },
        {
          id: 16,
          title: "Las Tortugas Ninja (TMNT)",
          category: "Cultura Pop",
          location: "Planta de tratamiento de agua al norte de Millport",
          difficulty: "Fácil",
          curiosity: "Nostalgia",
          shortClue: "Solo salen de noche y les encanta la pizza.",
          howToFind:
            "Ve tras el anochecer y usa los prismáticos desde cierta distancia: verás cuatro tortugas y una rata junto a varias cajas de pizza (si te acercas demasiado, la rata echará a correr).",
          reward: "Referencia mítica a Teenage Mutant Ninja Turtles.",
          posterTheme: {
            zone: "MILLPORT NORTE • NOCHE",
            icon: "tmnt",
            gradient: "from-[#38b000] via-[#7209b7] to-[#00f0ff]",
            sunColor: "#ff9e00",
          },
        },
        {
          id: 17,
          title: "El coche de Paul Walker (Fast & Furious)",
          category: "Cultura Pop",
          location: "Garaje cerrado en Vespucci Island (al oeste de Vice Beach)",
          difficulty: "Fácil",
          curiosity: "Homenaje cine",
          shortClue: "Un icono verde/tunning escondido tras una puerta cerrada.",
          howToFind:
            "Localiza el garaje cerrado en Vespucci Island y accede a él para llevarte el deportivo inspirado en el Mitsubishi Eclipse de Fast & Furious.",
          reward: "Deportivo gratis para conducir y guardar.",
          posterTheme: {
            zone: "VESPUCCI ISLAND • GARAJE",
            icon: "car",
            gradient: "from-[#00f5d4] via-[#00bbf9] to-[#ff2e97]",
            sunColor: "#00f0ff",
          },
        },
        {
          id: 18,
          title: "La pizza de Breaking Bad",
          category: "Cultura Pop",
          location: "Tejado de una casa corriente en Ambrosia (Kelly County)",
          difficulty: "Fácil",
          curiosity: "Meme legendario",
          shortClue: "Alguien perdió los nervios con la cena al estilo Walter White.",
          howToFind:
            "Explora las viviendas residenciales de Ambrosia mirando hacia arriba hasta localizar una pizza entera descansando intacta sobre un tejado.",
          reward: "Guiño clásico de cultura pop.",
          posterTheme: {
            zone: "AMBROSIA • KELLY COUNTY",
            icon: "pizza",
            gradient: "from-[#ffb703] via-[#fb8500] to-[#3a0ca3]",
            sunColor: "#ffd166",
          },
        },
        {
          id: 19,
          title: "El Monumento de los Cuatro Caballos (Misterio abierto)",
          category: "Sin resolver",
          location: "Manifest Canyon (Kelly County, al oeste de SR-73)",
          difficulty: "Enigmática",
          curiosity: "Misterio activo",
          shortClue: "Vibraciones en código Morse y un misterio que la comunidad aún intenta descifrar.",
          howToFind:
            "Acércate a la columna con el globo dorado y cuatro caballos (uno con un cono de tráfico en la cabeza) y nota las vibraciones. Los símbolos y correos secretos llevan al código 7304, que abre una puerta en la cabaña Evergreen (orilla oeste de Lake Tallaloko), pero el sentido completo del monumento sigue sin resolverse.",
          reward: "Tallaloko Knife y joyas por más de $60.000 en la cabaña Evergreen.",
          posterTheme: {
            zone: "MANIFEST CANYON • SR-73",
            icon: "horses",
            gradient: "from-[#ff006e] via-[#8338ec] to-[#3a86ff]",
            sunColor: "#ffd166",
          },
        },
      ];

      // =========================================================
      // ICONOS VECTORIALES INTEGRADOS (CERO DEPENDENCIAS EXTERNAS)
      // =========================================================
      const SvgIcon = ({ children, className = "w-4 h-4", ...props }) => (
        <svg
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          strokeWidth="2"
          strokeLinecap="round"
          strokeLinejoin="round"
          className={className}
          {...props}
        >
          {children}
        </svg>
      );

      const Icons = {
        Search: (p) => (
          <SvgIcon {...p}>
            <circle cx="11" cy="11" r="8" />
            <path d="m21 21-4.3-4.3" />
          </SvgIcon>
        ),
        Gift: (p) => (
          <SvgIcon {...p}>
            <rect x="3" y="8" width="18" height="4" rx="1" />
            <path d="M12 8v13" />
            <path d="M19 12v7a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2v-7" />
            <path d="M7.5 8a2.5 2.5 0 0 1 0-5A4.8 8 0 0 1 12 8a4.8 8 0 0 1 4.5-5 2.5 2.5 0 0 1 0 5" />
          </SvgIcon>
        ),
        Snowflake: (p) => (
          <SvgIcon {...p}>
            <path d="M2 12h20M12 2v20M20 16l-4-4 4-4M4 8l4 4-4 4M16 4l-4 4-4-4M8 20l4-4 4 4" />
          </SvgIcon>
        ),
        Filter: (p) => (
          <SvgIcon {...p}>
            <polygon points="22 3 2 3 10 12.46 10 19 14 21 14 12.46 22 3" />
          </SvgIcon>
        ),
        CheckCircle: (p) => (
          <SvgIcon {...p}>
            <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14" />
            <path d="m9 11 3 3L22 4" />
          </SvgIcon>
        ),
        Check: (p) => (
          <SvgIcon {...p}>
            <path d="M20 6 9 17l-5-5" />
          </SvgIcon>
        ),
        MapPin: (p) => (
          <SvgIcon {...p}>
            <path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z" />
            <circle cx="12" cy="10" r="3" />
          </SvgIcon>
        ),
        Eye: (p) => (
          <SvgIcon {...p}>
            <path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z" />
            <circle cx="12" cy="12" r="3" />
          </SvgIcon>
        ),
        EyeOff: (p) => (
          <SvgIcon {...p}>
            <path d="M9.88 9.88a3 3 0 1 0 4.24 4.24" />
            <path d="M10.73 5.08A10.43 10.43 0 0 1 12 5c7 0 10 7 10 7a13.16 13.16 0 0 1-1.67 2.68" />
            <path d="M6.61 6.61A13.526 13.526 0 0 0 2 12s3 7 10 7a9.74 9.74 0 0 0 5.39-1.61" />
            <line x1="2" x2="22" y1="2" y2="22" />
          </SvgIcon>
        ),
        Sparkles: (p) => (
          <SvgIcon {...p}>
            <path d="m12 3-1.9 5.8a2 2 0 0 1-1.3 1.3L3 12l5.8 1.9a2 2 0 0 1 1.3 1.3L12 21l1.9-5.8a2 2 0 0 1 1.3-1.3L21 12l-5.8-1.9a2 2 0 0 1-1.3-1.3Z" />
          </SvgIcon>
        ),
        Trophy: (p) => (
          <SvgIcon {...p}>
            <path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6" />
            <path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18" />
            <path d="M4 22h16" />
            <path d="M10 14.66V17c0 .55-.47.98-.97 1.21C7.85 18.75 7 20.24 7 22" />
            <path d="M14 14.66V17c0 .55.47.98.97 1.21C16.15 18.75 17 20.24 17 22" />
            <path d="M18 2H6v7a6 6 0 0 0 12 0V2Z" />
          </SvgIcon>
        ),
        Compass: (p) => (
          <SvgIcon {...p}>
            <circle cx="12" cy="12" r="10" />
            <polygon points="16.24 7.76 14.12 14.12 7.76 16.24 9.88 9.88 16.24 7.76" />
          </SvgIcon>
        ),
        ChevronDown: (p) => (
          <SvgIcon {...p}><path d="m6 9 6 6 6-6" /></SvgIcon>
        ),
        ChevronUp: (p) => (
          <SvgIcon {...p}><path d="m18 15-6-6-6 6" /></SvgIcon>
        ),
        ImagePlus: (p) => (
          <SvgIcon {...p}>
            <path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h7" />
            <line x1="16" x2="22" y1="5" y2="5" />
            <line x1="19" x2="19" y1="2" y2="8" />
            <circle cx="9" cy="9" r="2" />
            <path d="m21 15-3.086-3.086a2 2 0 0 0-2.828 0L6 21" />
          </SvgIcon>
        ),
        RotateCw: (p) => (
          <SvgIcon {...p}>
            <path d="M21 12a9 9 0 1 1-9-9c2.52 0 4.93 1 6.74 2.74L21 8" />
            <path d="M21 3v5h-5" />
          </SvgIcon>
        ),
        RotateCcw: (p) => (
          <SvgIcon {...p}>
            <path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8" />
            <path d="M3 3v5h5" />
          </SvgIcon>
        ),
        X: (p) => (
          <SvgIcon {...p}>
            <path d="M18 6 6 18" />
            <path d="m6 6 12 12" />
          </SvgIcon>
        ),
        Upload: (p) => (
          <SvgIcon {...p}>
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
            <polyline points="17 8 12 3 7 8" />
            <line x1="12" x2="12" y1="3" y2="15" />
          </SvgIcon>
        ),
        Link: (p) => (
          <SvgIcon {...p}>
            <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71" />
            <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71" />
          </SvgIcon>
        ),
        AlertTriangle: (p) => (
          <SvgIcon {...p}>
            <path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z" />
            <line x1="12" x2="12" y1="9" y2="13" />
            <line x1="12" x2="12.01" y1="17" y2="17" />
          </SvgIcon>
        ),
        Trash: (p) => (
          <SvgIcon {...p}>
            <path d="M3 6h18" />
            <path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6" />
            <path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2" />
          </SvgIcon>
        ),
        Heart: (p) => (
          <SvgIcon {...p}>
            <path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z" />
          </SvgIcon>
        ),
        Edit: (p) => (
          <SvgIcon {...p}>
            <path d="M12 20h9" />
            <path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L7 19l-4 1 1-4Z" />
          </SvgIcon>
        ),
        Party: (p) => (
          <SvgIcon {...p}>
            <path d="M5.8 11.3 2 22l10.7-3.79" />
            <path d="M4 3h.01" />
            <path d="M22 8h.01" />
            <path d="M15 2h.01" />
            <path d="M22 20h.01" />
            <path d="m22 2-2.24.75a2.9 2.9 0 0 0-1.96 3.12v0c.1.86-.57 1.63-1.45 1.63h-.38c-.86 0-1.6.6-1.76 1.44L14 10" />
            <path d="m22 13-.82-.33c-.86-.34-1.82.2-1.98 1.11v0c-.11.7-.72 1.22-1.43 1.22H17" />
            <path d="m11 2 .33.82c.34.86-.2 1.82-1.11 1.98v0C9.52 4.9 9 5.52 9 6.23V7" />
            <path d="M11 13c1.93 1.93 2.83 4.17 2 5-.83.83-3.07-.07-5-2-1.93-1.93-2.83-4.17-2-5 .83-.83 3.07.07 5 2Z" />
          </SvgIcon>
        ),
      };

      // =========================================================
      // COMPONENTES
      // =========================================================
      function Snowfall({ enabled }) {
        const flakes = useMemo(
          () =>
            Array.from({ length: 24 }, (_, idx) => ({
              id: idx,
              left: `${(idx * 4.3 + (idx % 3) * 2.1) % 100}%`,
              size: 3 + (idx % 4) * 1.5,
              duration: 11 + (idx % 7) * 2.4,
              delay: -(idx * 1.3),
              opacity: 0.16 + (idx % 4) * 0.08,
            })),
          []
        );

        if (!enabled) return null;

        return (
          <div aria-hidden="true" className="pointer-events-none fixed inset-0 z-10 overflow-hidden">
            {flakes.map((f) => (
              <span
                key={f.id}
                className="animate-snow absolute top-0 rounded-full bg-white shadow-[0_0_6px_rgba(255,255,255,0.65)]"
                style={{
                  left: f.left,
                  width: `${f.size}px`,
                  height: `${f.size}px`,
                  opacity: f.opacity,
                  animationDuration: `${f.duration}s`,
                  animationDelay: `${f.delay}s`,
                }}
              />
            ))}
          </div>
        );
      }

      function NeonConfetti({ active }) {
        const canvasRef = useRef(null);

        useEffect(() => {
          if (!active) return;
          const canvas = canvasRef.current;
          if (!canvas) return;
          const ctx = canvas.getContext("2d");

          let animId;
          const colors = ["#00f0ff", "#ff2e97", "#ffd166", "#9d4edd", "#ffffff"];

          const resize = () => {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
          };
          resize();
          window.addEventListener("resize", resize);

          const particles = Array.from({ length: 140 }, () => ({
            x: Math.random() * canvas.width,
            y: Math.random() * -canvas.height,
            w: 6 + Math.random() * 7,
            h: 4 + Math.random() * 6,
            vx: (Math.random() - 0.5) * 3.2,
            vy: 2.2 + Math.random() * 4.2,
            rot: Math.random() * Math.PI * 2,
            vRot: (Math.random() - 0.5) * 0.16,
            color: colors[Math.floor(Math.random() * colors.length)],
            alpha: 0.85 + Math.random() * 0.15,
          }));

          const render = () => {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach((p) => {
              p.x += p.vx;
              p.y += p.vy;
              p.rot += p.vRot;
              if (p.y > canvas.height + 20) {
                p.y = -20;
                p.x = Math.random() * canvas.width;
              }
              ctx.save();
              ctx.translate(p.x, p.y);
              ctx.rotate(p.rot);
              ctx.globalAlpha = p.alpha;
              ctx.fillStyle = p.color;
              ctx.shadowColor = p.color;
              ctx.shadowBlur = 8;
              ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
              ctx.restore();
            });
            animId = requestAnimationFrame(render);
          };

          render();
          return () => {
            cancelAnimationFrame(animId);
            window.removeEventListener("resize", resize);
          };
        }, [active]);

        if (!active) return null;
        return <canvas ref={canvasRef} aria-hidden="true" className="pointer-events-none fixed inset-0 z-50" />;
      }

      function ThemeArtwork({ icon, sunColor }) {
        const commonProps = {
          className: "w-14 h-14 sm:w-16 sm:h-16 drop-shadow-[0_0_14px_rgba(0,240,255,0.65)]",
          viewBox: "0 0 64 64",
          fill: "none",
          stroke: "currentColor",
          strokeWidth: "2.2",
          strokeLinecap: "round",
          strokeLinejoin: "round",
        };

        switch (icon) {
          case "dog":
            return (
              <svg {...commonProps}>
                <path d="M18 24l-5-10 10 4h18l10-4-5 10v16c0 8-7 14-14 14s-14-6-14-14V24z" fill="rgba(0,0,0,0.35)" />
                <rect x="20" y="27" width="10" height="6" rx="2" fill="#00f0ff" stroke="#fff" />
                <rect x="34" y="27" width="10" height="6" rx="2" fill="#00f0ff" stroke="#fff" />
                <path d="M30 29h4M29 39h6l-3 4-3-4z" fill="#ff2e97" />
              </svg>
            );
          case "christmas":
            return (
              <svg {...commonProps}>
                <path d="M12 32L32 14l20 18v20H12V32z" fill="rgba(217,4,41,0.45)" />
                <path d="M8 33L32 12l24 21" stroke="#ffd166" strokeWidth="3" />
                <rect x="26" y="38" width="12" height="14" rx="1" fill="#ffd166" />
                <circle cx="32" cy="8" r="3" fill="#fff" />
                <path d="M22 25h20" stroke="#00f0ff" strokeDasharray="3 3" />
              </svg>
            );
          case "portal":
            return (
              <svg {...commonProps}>
                <ellipse cx="32" cy="32" rx="18" ry="22" stroke="#00f0ff" strokeDasharray="5 3" fill="rgba(255,46,151,0.2)" />
                <ellipse cx="32" cy="32" rx="11" ry="15" stroke="#ff2e97" />
                <path d="M33 19l-6 13h7l-3 13 9-15h-7l3-11z" fill="#ffd166" stroke="#fff" strokeWidth="1.5" />
              </svg>
            );
          case "ufo":
            return (
              <svg {...commonProps}>
                <path d="M22 25c0-6 4.5-10 10-10s10 4 10 10" fill="rgba(0,240,255,0.25)" />
                <ellipse cx="32" cy="28" rx="22" ry="7" fill="rgba(16,185,129,0.35)" stroke="#00f0ff" />
                <path d="M23 35l-7 19h32l-7-19" fill="rgba(0,240,255,0.18)" strokeDasharray="4 3" />
                <circle cx="22" cy="28" r="1.5" fill="#ffd166" />
                <circle cx="32" cy="29" r="1.5" fill="#ffd166" />
                <circle cx="42" cy="28" r="1.5" fill="#ffd166" />
              </svg>
            );
          case "bigfoot":
            return (
              <svg {...commonProps}>
                <ellipse cx="32" cy="36" rx="11" ry="15" fill="rgba(0,0,0,0.45)" stroke="#ffd166" />
                <circle cx="22" cy="18" r="3" fill="#00f0ff" />
                <circle cx="29" cy="14" r="3" fill="#00f0ff" />
                <circle cx="36" cy="14" r="3" fill="#00f0ff" />
                <circle cx="43" cy="18" r="3" fill="#00f0ff" />
              </svg>
            );
          case "skull":
            return (
              <svg {...commonProps}>
                <path d="M18 28c0-9 6-15 14-15s14 6 14 15c0 5-2.5 9-6 11v8H24v-8c-3.5-2-6-6-6-11z" fill="rgba(0,0,0,0.45)" />
                <circle cx="26" cy="28" r="3.5" fill="#ff2e97" />
                <circle cx="38" cy="28" r="3.5" fill="#ff2e97" />
                <path d="M29 41v6M35 41v6" />
              </svg>
            );
          case "flame":
            return (
              <svg {...commonProps}>
                <path d="M32 10c4 9-3 14 3 21 3-3 5-7 5-11 6 5 9 12 9 19 0 9-7 16-17 16S15 48 15 39c0-9 6-18 17-29z" fill="rgba(255,46,151,0.38)" stroke="#ffba08" />
                <path d="M32 32c-4 4-6 8-6 12a6 6 0 0012 0c0-4-2-8-6-12z" fill="#ffd166" stroke="none" />
              </svg>
            );
          case "flush":
            return (
              <svg {...commonProps}>
                <circle cx="32" cy="32" r="19" fill="rgba(0,240,255,0.16)" stroke="#00f0ff" />
                <path d="M22 25c4-5 14-5 17 1 3 5 0 12-6 14-5 2-10-1-10-6 0-4 4-6 8-5" stroke="#ff2e97" strokeWidth="2.8" />
                <circle cx="31" cy="32" r="2.5" fill="#ffd166" />
              </svg>
            );
          case "egg":
            return (
              <svg {...commonProps}>
                <path d="M32 11c-9 0-16 14-16 25 0 10 7 17 16 17s16-7 16-17c0-11-7-25-16-25z" fill="rgba(255,46,151,0.3)" stroke="#ffd166" />
                <path d="M18 32l7-5 7 5 7-5 7 5" stroke="#00f0ff" />
                <path d="M19 42h26" stroke="#ff2e97" strokeDasharray="3 3" />
              </svg>
            );
          case "lighthouse":
            return (
              <svg {...commonProps}>
                <path d="M26 52l3-28h6l3 28H26z" fill="rgba(255,255,255,0.18)" />
                <rect x="27" y="16" width="10" height="8" fill="#00f0ff" />
                <path d="M27 19L8 12v14l19-5M37 19l19-7v14l-19-5" fill="rgba(0,240,255,0.22)" stroke="none" />
                <path d="M12 52h40" stroke="#00f0ff" />
              </svg>
            );
          case "bunker":
            return (
              <svg {...commonProps}>
                <path d="M12 46c0-13 9-24 20-24s20 11 20 24H12z" fill="rgba(0,0,0,0.45)" stroke="#fcbf49" />
                <rect x="24" y="34" width="16" height="12" fill="rgba(255,46,151,0.35)" />
                <path d="M32 34v12M18 14l14 5 14-5" stroke="#00f0ff" />
              </svg>
            );
          case "crab":
            return (
              <svg {...commonProps}>
                <ellipse cx="32" cy="36" rx="14" ry="10" fill="rgba(230,57,70,0.45)" stroke="#ff758f" />
                <path d="M18 28c-6-5-7-12-2-15 3 4 4 7 4 10M46 28c6-5 7-12 2-15-3 4-4 7-4 10" stroke="#00f0ff" />
                <path d="M18 38l-8 6M19 42l-7 9M46 38l8 6M45 42l7 9" />
                <circle cx="27" cy="33" r="2" fill="#ffd166" />
                <circle cx="37" cy="33" r="2" fill="#ffd166" />
              </svg>
            );
          case "mushroom":
            return (
              <svg {...commonProps}>
                <path d="M14 33c0-11 8-19 18-19s18 8 18 19H14z" fill="rgba(255,46,151,0.45)" stroke="#00f0ff" />
                <path d="M27 33v18h10V33" fill="rgba(255,255,255,0.22)" />
                <circle cx="24" cy="24" r="3" fill="#fee440" />
                <circle cx="36" cy="21" r="2.5" fill="#00f0ff" />
                <circle cx="40" cy="28" r="2" fill="#fee440" />
              </svg>
            );
          case "dexter":
            return (
              <svg {...commonProps}>
                <path d="M18 46L44 16l4 4-18 26H18z" fill="rgba(201,24,74,0.45)" stroke="#fff" />
                <path d="M16 48l6-6" stroke="#ff2e97" strokeWidth="3.5" />
                <path d="M40 32l8 8M44 28l6 6" stroke="#00f0ff" />
              </svg>
            );
          case "mario":
            return (
              <svg {...commonProps}>
                <rect x="16" y="16" width="32" height="32" rx="4" fill="rgba(255,209,102,0.35)" stroke="#ffd166" strokeWidth="2.8" />
                <path d="M27 25c0-3 2.5-5 5.5-5s5 2 5 4.8c0 2.7-2.2 3.8-4.2 5-.8.5-1.3 1.2-1.3 2.2v1.5" stroke="#fff" strokeWidth="3" />
                <circle cx="32" cy="40" r="2" fill="#fff" />
              </svg>
            );
          case "tmnt":
            return (
              <svg {...commonProps}>
                <circle cx="32" cy="32" r="18" fill="rgba(56,176,0,0.4)" stroke="#80ed99" />
                <path d="M15 28h34v7H15z" fill="#ff2e97" stroke="none" />
                <circle cx="25" cy="31.5" r="2.5" fill="#fff" />
                <circle cx="39" cy="31.5" r="2.5" fill="#fff" />
                <path d="M24 41c4 3 12 3 16 0" stroke="#ffd166" />
              </svg>
            );
          case "car":
            return (
              <svg {...commonProps}>
                <path d="M12 38l5-10h24l8 6 5 4v7H12v-7z" fill="rgba(0,245,212,0.32)" stroke="#00f0ff" />
                <circle cx="21" cy="45" r="4.5" fill="#110a24" stroke="#ff2e97" />
                <circle cx="44" cy="45" r="4.5" fill="#110a24" stroke="#ff2e97" />
                <path d="M18 32h20" stroke="#ffd166" />
              </svg>
            );
          case "pizza":
            return (
              <svg {...commonProps}>
                <path d="M32 12L52 48H12L32 12z" fill="rgba(255,183,3,0.38)" stroke="#ffd166" />
                <circle cx="32" cy="30" r="3" fill="#ff2e97" />
                <circle cx="25" cy="40" r="2.8" fill="#ff2e97" />
                <circle cx="39" cy="41" r="2.8" fill="#ff2e97" />
                <path d="M14 48h36" stroke="#fb8500" strokeWidth="3.5" />
              </svg>
            );
          default:
            return (
              <svg {...commonProps}>
                <circle cx="32" cy="22" r="9" fill="rgba(255,209,102,0.3)" stroke={sunColor || "#ffd166"} />
                <path d="M22 31h20l3 21H19l3-21z" fill="rgba(131,56,236,0.35)" stroke="#00f0ff" />
                <path d="M27 38h10M25 44h14" stroke="#ff2e97" />
                <circle cx="15" cy="22" r="2" fill="#00f0ff" />
                <circle cx="49" cy="22" r="2" fill="#ff2e97" />
              </svg>
            );
        }
      }

      function PosterCover({ egg, customImage, onOpenImageModal, completed }) {
        const [imgError, setImgError] = useState(false);
        const { posterTheme } = egg;
        const showCustom = customImage && !imgError;

        return (
          <div className="relative aspect-video w-full overflow-hidden rounded-t-2xl bg-[#0b061d]">
            {showCustom ? (
              <img
                src={customImage}
                alt={egg.title}
                onError={() => setImgError(true)}
                className={`h-full w-full object-cover transition-transform duration-500 group-hover:scale-105 ${
                  completed ? "grayscale-[35%] brightness-75" : ""
                }`}
              />
            ) : (
              <div
                className={`relative flex h-full w-full flex-col items-center justify-center bg-gradient-to-br ${posterTheme.gradient} p-4 transition-transform duration-500 group-hover:scale-[1.02]`}
              >
                <div
                  className="pointer-events-none absolute top-4 h-24 w-24 rounded-full opacity-35 blur-[1px]"
                  style={{ background: `linear-gradient(180deg, ${posterTheme.sunColor} 0%, #ff2e97 100%)` }}
                />
                <div
                  className="pointer-events-none absolute inset-x-0 bottom-0 h-1/2 opacity-25"
                  style={{
                    backgroundImage:
                      "linear-gradient(to right, rgba(0,240,255,0.45) 1px, transparent 1px), linear-gradient(to bottom, rgba(255,46,151,0.45) 1px, transparent 1px)",
                    backgroundSize: "24px 16px",
                    transform: "perspective(180px) rotateX(48deg)",
                    transformOrigin: "bottom",
                  }}
                />
                <svg
                  aria-hidden="true"
                  viewBox="0 0 120 80"
                  className="pointer-events-none absolute bottom-0 left-0 h-20 w-28 text-[#070412]/55"
                  fill="currentColor"
                >
                  <path d="M18 80c2-18 6-34 11-47-6 2-13 5-19 10 4-8 11-13 18-16-8-3-16-3-23 0 7-6 17-7 26-4-4-8-10-13-18-16 10-1 19 4 24 13 6-7 15-10 24-9-9 4-16 9-20 17 8 1 16 5 21 12-8-4-15-5-22-4-4 14-7 29-8 44H18z" />
                </svg>

                <div className="relative z-10 flex flex-col items-center text-white">
                  <ThemeArtwork icon={posterTheme.icon} sunColor={posterTheme.sunColor} />
                </div>

                <div className="absolute bottom-2.5 left-3 right-3 z-10 flex items-center justify-between gap-2">
                  <span className="truncate rounded-md border border-white/20 bg-[#070412]/70 px-2.5 py-0.5 text-[10px] font-bold tracking-[0.16em] text-[#00f0ff] backdrop-blur-sm">
                    {posterTheme.zone}
                  </span>
                  <span className="rounded-md bg-black/55 px-2 py-0.5 font-display text-xs font-extrabold text-[#ffd166]">
                    #{String(egg.id).padStart(2, "0")}
                  </span>
                </div>
              </div>
            )}

            <div className="pointer-events-none absolute inset-0 bg-gradient-to-t from-[#110a24] via-transparent to-black/25" />

            {showCustom && (
              <span className="absolute bottom-2.5 left-3 z-10 rounded-md border border-white/15 bg-black/70 px-2 py-0.5 font-display text-xs font-extrabold text-[#ffd166] backdrop-blur-sm">
                #{String(egg.id).padStart(2, "0")}
              </span>
            )}

            {completed && (
              <div className="pointer-events-none absolute inset-0 z-20 flex items-center justify-center bg-[#070412]/35">
                <div className="-rotate-12 rounded-xl border-2 border-[#00f0ff] bg-[#070412]/85 px-4 py-1.5 font-display text-sm font-black tracking-[0.22em] text-[#00f0ff] shadow-[0_0_20px_rgba(0,240,255,0.65)] backdrop-blur-sm">
                  COMPLETADO
                </div>
              </div>
            )}

            <button
              type="button"
              onClick={() => {
                setImgError(false);
                onOpenImageModal(egg);
              }}
              title="Cambiar imagen de portada"
              className="absolute right-2.5 top-2.5 z-30 flex items-center gap-1.5 rounded-lg border border-white/20 bg-[#070412]/75 px-2.5 py-1.5 text-[11px] font-semibold text-slate-200 backdrop-blur-md transition hover:border-[#00f0ff] hover:text-[#00f0ff]"
            >
              {showCustom ? <Icons.RotateCw className="h-3.5 w-3.5" /> : <Icons.ImagePlus className="h-3.5 w-3.5" />}
              <span>Cambiar imagen</span>
            </button>
          </div>
        );
      }

      const HEAVY_FILE_WARNING_BYTES = 1.2 * 1024 * 1024;

      function compressImageToDataUrl(file, maxWidth = 960, quality = 0.78) {
        return new Promise((resolve, reject) => {
          const reader = new FileReader();
          reader.onerror = () => reject(new Error("No se pudo leer el archivo."));
          reader.onload = () => {
            const img = new Image();
            img.onerror = () => reject(new Error("El archivo no es una imagen válida."));
            img.onload = () => {
              const scale = img.width > maxWidth ? maxWidth / img.width : 1;
              const canvas = document.createElement("canvas");
              canvas.width = Math.round(img.width * scale);
              canvas.height = Math.round(img.height * scale);
              const ctx = canvas.getContext("2d");
              ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
              resolve(canvas.toDataURL("image/jpeg", quality));
            };
            img.src = reader.result;
          };
          reader.readAsDataURL(file);
        });
      }

      function ImageModal({ egg, currentImage, onSave, onRemove, onClose }) {
        const [urlInput, setUrlInput] = useState(
          currentImage && !currentImage.startsWith("data:") ? currentImage : ""
        );
        const [warning, setWarning] = useState("");
        const [error, setError] = useState("");
        const [loading, setLoading] = useState(false);

        if (!egg) return null;

        const handleFileChange = async (e) => {
          const file = e.target.files?.[0];
          if (!file) return;
          setError("");
          setWarning("");

          if (!file.type.startsWith("image/")) {
            setError("Por favor, selecciona un archivo de imagen (JPG, PNG, WebP...).");
            return;
          }

          if (file.size > HEAVY_FILE_WARNING_BYTES) {
            const mb = (file.size / (1024 * 1024)).toFixed(1);
            setWarning(
              `Aviso: esta imagen pesa ${mb} MB (muy pesada para localStorage). Se optimizará automáticamente para que no se pierda al recargar.`
            );
          }

          try {
            setLoading(true);
            const compressedDataUrl = await compressImageToDataUrl(file);
            const ok = onSave(egg.id, compressedDataUrl);
            if (!ok) {
              setError("El almacenamiento del navegador está lleno. Usa una imagen más ligera o una URL externa.");
            } else {
              onClose();
            }
          } catch (err) {
            setError(err.message || "Error al procesar la imagen.");
          } finally {
            setLoading(false);
          }
        };

        const handleUrlSubmit = (e) => {
          e.preventDefault();
          setError("");
          const trimmed = urlInput.trim();
          if (!trimmed || !/^https?:\/\//i.test(trimmed)) {
            setError("Introduce una URL válida que empiece por http:// o https://");
            return;
          }
          const ok = onSave(egg.id, trimmed);
          if (!ok) {
            setError("No se pudo guardar en localStorage.");
          } else {
            onClose();
          }
        };

        return (
          <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/75 p-4 backdrop-blur-sm">
            <div className="relative w-full max-w-md rounded-2xl border border-[#00f0ff]/35 bg-[#120a27] p-6 shadow-neon-cyan">
              <button
                type="button"
                onClick={onClose}
                className="absolute right-4 top-4 rounded-lg p-1.5 text-slate-400 transition hover:bg-white/10 hover:text-white"
              >
                <Icons.X className="h-5 w-5" />
              </button>

              <h3 className="pr-8 font-display text-lg font-bold text-white">Cambiar imagen de portada</h3>
              <p className="mt-1 text-xs text-slate-400">
                Secreto #{egg.id}: <span className="text-[#00f0ff]">{egg.title}</span>
              </p>

              {warning && (
                <div className="mt-4 flex items-start gap-2 rounded-xl border border-amber-400/40 bg-amber-400/10 p-3 text-xs text-amber-200">
                  <Icons.AlertTriangle className="mt-0.5 h-4 w-4 shrink-0 text-amber-300" />
                  <span>{warning}</span>
                </div>
              )}

              {error && (
                <div className="mt-4 rounded-xl border border-rose-500/40 bg-rose-500/10 p-3 text-xs text-rose-200">
                  {error}
                </div>
              )}

              <div className="mt-5">
                <label className="block text-xs font-semibold uppercase tracking-wider text-slate-300">
                  Subir desde tu dispositivo
                </label>
                <label className="mt-2 flex cursor-pointer flex-col items-center justify-center rounded-xl border border-dashed border-[#00f0ff]/40 bg-[#070412]/60 px-4 py-5 text-center transition hover:border-[#ff2e97] hover:bg-[#070412]">
                  <Icons.Upload className="mb-2 h-6 w-6 text-[#00f0ff]" />
                  <span className="text-sm font-medium text-white">
                    {loading ? "Optimizando imagen..." : "Elegir foto o captura"}
                  </span>
                  <span className="mt-1 text-[11px] text-slate-400">
                    Recomendado {"<"} 1.2 MB (se guarda automáticamente en tu navegador)
                  </span>
                  <input type="file" accept="image/*" disabled={loading} onChange={handleFileChange} className="hidden" />
                </label>
              </div>

              <form onSubmit={handleUrlSubmit} className="mt-5">
                <label className="block text-xs font-semibold uppercase tracking-wider text-slate-300">
                  O pegar URL externa
                </label>
                <div className="mt-2 flex gap-2">
                  <div className="relative flex-1">
                    <Icons.Link className="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" />
                    <input
                      type="url"
                      value={urlInput}
                      onChange={(e) => setUrlInput(e.target.value)}
                      placeholder="https://ejemplo.com/captura.jpg"
                      className="w-full rounded-xl border border-white/15 bg-[#070412] py-2.5 pl-9 pr-3 text-sm text-white placeholder-slate-500 focus:border-[#00f0ff] focus:outline-none"
                    />
                  </div>
                  <button
                    type="submit"
                    className="rounded-xl bg-gradient-to-r from-[#00f0ff] to-[#ff2e97] px-4 py-2 text-sm font-bold text-slate-950 transition hover:opacity-90"
                  >
                    Guardar
                  </button>
                </div>
              </form>

              {currentImage && (
                <button
                  type="button"
                  onClick={() => {
                    onRemove(egg.id);
                    onClose();
                  }}
                  className="mt-5 flex w-full items-center justify-center gap-2 rounded-xl border border-white/10 bg-white/5 py-2.5 text-xs font-semibold text-slate-300 transition hover:border-rose-400/40 hover:text-rose-300"
                >
                  <Icons.Trash className="h-4 w-4" />
                  Restaurar póster Vice City por defecto
                </button>
              )}
            </div>
          </div>
        );
      }

      function DedicationModal({ open, onClose, friendName, senderName, onUpdateNames }) {
        const [editing, setEditing] = useState(false);
        const [tempFriend, setTempFriend] = useState(friendName);
        const [tempSender, setTempSender] = useState(senderName);

        if (!open) return null;

        const handleSaveNames = (e) => {
          e.preventDefault();
          onUpdateNames(
            tempFriend.trim() || "[NOMBRE DE TU AMIGO]",
            tempSender.trim() || "[TU NOMBRE]"
          );
          setEditing(false);
        };

        return (
          <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/75 p-4 backdrop-blur-sm">
            <div className="relative w-full max-w-lg overflow-hidden rounded-3xl border border-[#ffd166]/45 bg-gradient-to-br from-[#190c33] via-[#110824] to-[#080414] p-6 sm:p-8 shadow-neon-gold">
              <div className="pointer-events-none absolute -right-12 -top-12 h-36 w-36 rounded-full bg-[#ff2e97]/20 blur-2xl" />
              <div className="pointer-events-none absolute -bottom-12 -left-12 h-36 w-36 rounded-full bg-[#00f0ff]/20 blur-2xl" />

              <button
                type="button"
                onClick={onClose}
                className="absolute right-4 top-4 rounded-lg p-1.5 text-slate-400 transition hover:bg-white/10 hover:text-white"
              >
                <Icons.X className="h-5 w-5" />
              </button>

              <div className="flex items-center gap-3">
                <div className="flex h-11 w-11 items-center justify-center rounded-2xl border border-[#ffd166]/40 bg-[#ffd166]/15 text-[#ffd166]">
                  <Icons.Gift className="h-6 w-6" />
                </div>
                <div>
                  <span className="text-[11px] font-bold uppercase tracking-[0.2em] text-[#00f0ff]">
                    Regalo Especial de Navidad
                  </span>
                  <h3 className="font-display text-2xl font-extrabold text-white">Para {friendName}</h3>
                </div>
              </div>

              <div className="mt-5 space-y-3 rounded-2xl border border-white/10 bg-black/30 p-5 text-sm leading-relaxed text-slate-200">
                <p>
                  ¡Feliz Navidad, <strong className="text-[#ffd166]">{friendName}</strong>!
                </p>
                <p>
                  He preparado esta guía secreta interactiva para que exprimas cada rincón de{" "}
                  <strong className="text-[#00f0ff]">Leonida y Vice City</strong> sin comerte spoilers
                  antes de tiempo. Tienes 19 misterios, misiones ocultas, guiños épicos y locuras
                  esperándote.
                </p>
                <p>
                  Empieza por la <em>Casa de Navidad</em> en Key Lento y ve marcando cada hallazgo hasta
                  convertirte en una auténtica <strong className="text-[#ff2e97]">Leyenda de Leonida</strong>.
                </p>
                <div className="flex items-center justify-between border-t border-white/10 pt-3">
                  <span className="flex items-center gap-1.5 text-xs text-slate-400">
                    Hecho con <Icons.Heart className="h-3.5 w-3.5 fill-[#ff2e97] text-[#ff2e97]" /> en Vice City
                  </span>
                  <span className="font-display text-base font-bold text-[#ffd166]">— {senderName}</span>
                </div>
              </div>

              {!editing ? (
                <div className="mt-4 flex items-center justify-between">
                  <button
                    type="button"
                    onClick={() => {
                      setTempFriend(friendName);
                      setTempSender(senderName);
                      setEditing(true);
                    }}
                    className="flex items-center gap-1.5 text-xs text-slate-400 transition hover:text-[#00f0ff]"
                  >
                    <Icons.Edit className="h-3.5 w-3.5" />
                    Personalizar nombres
                  </button>
                  <button
                    type="button"
                    onClick={onClose}
                    className="rounded-xl bg-gradient-to-r from-[#00f0ff] to-[#ff2e97] px-5 py-2 text-sm font-bold text-slate-950 transition hover:opacity-90"
                  >
                    ¡A explorar Leonida!
                  </button>
                </div>
              ) : (
                <form onSubmit={handleSaveNames} className="mt-4 space-y-3 rounded-xl border border-white/10 bg-white/5 p-3.5">
                  <div className="grid grid-cols-1 gap-2 sm:grid-cols-2">
                    <input
                      type="text"
                      value={tempFriend}
                      onChange={(e) => setTempFriend(e.target.value)}
                      placeholder="Nombre de tu amigo"
                      className="rounded-lg border border-white/15 bg-[#070412] px-3 py-2 text-xs text-white focus:border-[#00f0ff] focus:outline-none"
                    />
                    <input
                      type="text"
                      value={tempSender}
                      onChange={(e) => setTempSender(e.target.value)}
                      placeholder="Tu nombre"
                      className="rounded-lg border border-white/15 bg-[#070412] px-3 py-2 text-xs text-white focus:border-[#ff2e97] focus:outline-none"
                    />
                  </div>
                  <div className="flex justify-end gap-2">
                    <button
                      type="button"
                      onClick={() => setEditing(false)}
                      className="rounded-lg px-3 py-1.5 text-xs text-slate-400 hover:text-white"
                    >
                      Cancelar
                    </button>
                    <button
                      type="submit"
                      className="flex items-center gap-1 rounded-lg bg-[#00f0ff] px-3 py-1.5 text-xs font-bold text-slate-950"
                    >
                      <Icons.Check className="h-3.5 w-3.5" />
                      Aplicar
                    </button>
                  </div>
                </form>
              )}
            </div>
          </div>
        );
      }

      function EggCard({ egg, completed, customImage, onToggleComplete, onOpenImageModal }) {
        const [spoilerOpen, setSpoilerOpen] = useState(false);
        const style = CATEGORY_STYLES[egg.category] || CATEGORY_STYLES["Misiones ocultas"];

        return (
          <article
            className={`group relative flex flex-col overflow-hidden rounded-2xl border transition-all duration-300 ${
              completed
                ? "border-[#00f0ff]/35 bg-[#0d081d]/75 opacity-80"
                : "border-white/10 bg-[#110a24]/90 hover:-translate-y-1 hover:border-[#00f0ff]/45 hover:shadow-neon-cyan"
            } backdrop-blur-md`}
          >
            <PosterCover
              egg={egg}
              customImage={customImage}
              onOpenImageModal={onOpenImageModal}
              completed={completed}
            />

            <div className="flex flex-1 flex-col p-5">
              <div className="flex flex-wrap items-center justify-between gap-2">
                <span className={`inline-flex items-center rounded-full border px-2.5 py-0.5 text-[11px] font-bold tracking-wide ${style.badge}`}>
                  {egg.category}
                </span>

                <div className="flex items-center gap-1.5 text-[11px] text-slate-300">
                  <span className="rounded-md border border-white/10 bg-white/5 px-2 py-0.5">
                    Dif: <strong className="text-white">{egg.difficulty}</strong>
                  </span>
                  <span className="hidden sm:inline-flex items-center gap-1 rounded-md border border-[#ffd166]/25 bg-[#ffd166]/10 px-2 py-0.5 text-[#ffd166]">
                    <Icons.Sparkles className="h-3 w-3" />
                    {egg.curiosity}
                  </span>
                </div>
              </div>

              <h2
                className={`mt-3 font-display text-xl font-extrabold leading-snug transition-colors ${
                  completed ? "text-slate-400 line-through decoration-[#00f0ff] decoration-2" : "text-white"
                }`}
              >
                {egg.title}
              </h2>

              <div className="mt-2.5 flex items-start gap-2 text-xs text-slate-300">
                <Icons.MapPin className="mt-0.5 h-4 w-4 shrink-0 text-[#ff2e97]" />
                <span className="leading-relaxed">{egg.location}</span>
              </div>

              <p className="mt-3 rounded-xl border border-white/10 bg-[#070412]/65 p-3 text-xs italic leading-relaxed text-slate-300">
                “{egg.shortClue}”
              </p>

              <div className="mt-4">
                <button
                  type="button"
                  onClick={() => setSpoilerOpen((prev) => !prev)}
                  className={`flex w-full items-center justify-between rounded-xl border px-3.5 py-2.5 text-xs font-bold transition ${
                    spoilerOpen
                      ? "border-[#ff2e97]/50 bg-[#ff2e97]/15 text-[#ff8ac4]"
                      : "border-[#00f0ff]/35 bg-[#00f0ff]/10 text-[#6cf6ff] hover:bg-[#00f0ff]/20"
                  }`}
                >
                  <span className="flex items-center gap-2">
                    {spoilerOpen ? <Icons.EyeOff className="h-4 w-4" /> : <Icons.Eye className="h-4 w-4" />}
                    {spoilerOpen ? "Ocultar cómo encontrarlo" : "Ver cómo encontrarlo y recompensa"}
                  </span>
                  {spoilerOpen ? <Icons.ChevronUp className="h-4 w-4" /> : <Icons.ChevronDown className="h-4 w-4" />}
                </button>

                {spoilerOpen && (
                  <div className="mt-3 space-y-3 rounded-xl border border-white/10 bg-[#080416]/90 p-3.5 text-xs leading-relaxed text-slate-200">
                    <div>
                      <div className="mb-1 flex items-center gap-1.5 font-bold uppercase tracking-wider text-[#00f0ff]">
                        <Icons.Compass className="h-3.5 w-3.5" />
                        Cómo encontrarlo
                      </div>
                      <p className="text-slate-200">{egg.howToFind}</p>
                    </div>
                    <div className="border-t border-white/10 pt-2.5">
                      <div className="mb-1 flex items-center gap-1.5 font-bold uppercase tracking-wider text-[#ffd166]">
                        <Icons.Trophy className="h-3.5 w-3.5" />
                        Recompensa
                      </div>
                      <p className="text-amber-100">{egg.reward}</p>
                    </div>
                  </div>
                )}
              </div>

              <div className="mt-auto pt-4">
                <button
                  type="button"
                  onClick={() => onToggleComplete(egg.id)}
                  className={`flex w-full items-center justify-center gap-2 rounded-xl border py-2.5 text-sm font-bold transition ${
                    completed
                      ? "border-[#00f0ff] bg-[#00f0ff]/20 text-[#00f0ff] shadow-neon-cyan"
                      : "border-white/15 bg-white/5 text-white hover:border-[#ff2e97] hover:bg-[#ff2e97]/15 hover:text-[#ff7dc0]"
                  }`}
                >
                  <span
                    className={`flex h-5 w-5 items-center justify-center rounded-md border transition ${
                      completed ? "border-[#00f0ff] bg-[#00f0ff] text-slate-950" : "border-white/30 bg-transparent"
                    }`}
                  >
                    {completed && <Icons.Check className="h-3.5 w-3.5 stroke-[3]" />}
                  </span>
                  <span>{completed ? "Encontrado (Completado)" : "Marcar como encontrado"}</span>
                </button>
              </div>
            </div>
          </article>
        );
      }

      function getMotivationalRank(completedCount, total) {
        if (completedCount === 0) return "Turista en Vice City";
        const pct = (completedCount / total) * 100;
        if (pct < 30) return "Turista en Vice City — Primeras pistas";
        if (pct < 55) return "Explorador de Key Lento";
        if (pct < 85) return "Cazador de mitos";
        if (pct < 100) return "Agente secreto de Leonida";
        return "¡Leyenda de Leonida! (100%)";
      }

      function StickyProgressFooter({ completedCount, totalCount, onResetProgress, onOpenCelebration }) {
        const [confirmReset, setConfirmReset] = useState(false);
        const percentage = Math.round((completedCount / totalCount) * 100);
        const rankMessage = getMotivationalRank(completedCount, totalCount);
        const isComplete = completedCount === totalCount;

        return (
          <footer className="fixed bottom-0 left-0 right-0 z-40 border-t border-white/15 bg-[#090418]/90 backdrop-blur-xl shadow-[0_-10px_35px_rgba(0,0,0,0.65)]">
            <div className="mx-auto max-w-7xl px-4 py-3 sm:px-6">
              <div className="flex flex-col gap-2.5 sm:flex-row sm:items-center sm:justify-between">
                <div className="flex items-center justify-between gap-3 sm:justify-start">
                  <div className="flex items-center gap-2.5">
                    <div
                      className={`flex h-9 w-9 items-center justify-center rounded-xl border ${
                        isComplete
                          ? "border-[#ffd166] bg-[#ffd166]/20 text-[#ffd166] shadow-neon-gold"
                          : "border-[#00f0ff]/40 bg-[#00f0ff]/10 text-[#00f0ff]"
                      }`}
                    >
                      {isComplete ? <Icons.Party className="h-5 w-5" /> : <Icons.Trophy className="h-4 w-4" />}
                    </div>
                    <div>
                      <div className="flex items-baseline gap-2">
                        <span className="font-display text-base font-black text-white sm:text-lg">
                          {completedCount} / {totalCount} completados
                        </span>
                        <span className="rounded-md bg-white/10 px-2 py-0.5 text-xs font-extrabold text-[#00f0ff]">
                          {percentage}%
                        </span>
                      </div>
                      <p className="text-xs font-semibold text-[#ffd166]">{rankMessage}</p>
                    </div>
                  </div>

                  {isComplete && (
                    <button
                      type="button"
                      onClick={onOpenCelebration}
                      className="rounded-lg bg-gradient-to-r from-[#ffd166] to-[#ff2e97] px-3 py-1.5 text-xs font-black text-slate-950 shadow-neon-gold transition hover:opacity-90 sm:hidden"
                    >
                      ¡Ver premio!
                    </button>
                  )}
                </div>

                <div className="flex flex-1 items-center gap-3 sm:max-w-md md:max-w-lg">
                  <div className="relative h-3.5 flex-1 overflow-hidden rounded-full border border-white/15 bg-[#150b30]">
                    <div
                      className="animate-shimmer-bar h-full rounded-full bg-gradient-to-r from-[#00f0ff] via-[#ff2e97] to-[#ffd166] transition-all duration-500 ease-out shadow-[0_0_14px_rgba(0,240,255,0.65)]"
                      style={{ width: `${percentage}%` }}
                    />
                  </div>

                  {isComplete && (
                    <button
                      type="button"
                      onClick={onOpenCelebration}
                      className="hidden shrink-0 items-center gap-1 rounded-lg bg-gradient-to-r from-[#ffd166] to-[#ff2e97] px-3 py-1.5 text-xs font-black text-slate-950 shadow-neon-gold transition hover:opacity-90 sm:inline-flex"
                    >
                      <Icons.Party className="h-3.5 w-3.5" />
                      Navidad 100%
                    </button>
                  )}

                  {!confirmReset ? (
                    <button
                      type="button"
                      onClick={() => setConfirmReset(true)}
                      title="Reiniciar progreso"
                      className="flex shrink-0 items-center gap-1 rounded-lg border border-white/10 bg-white/5 px-2.5 py-1.5 text-[11px] font-medium text-slate-400 transition hover:border-rose-400/40 hover:text-rose-300"
                    >
                      <Icons.RotateCcw className="h-3.5 w-3.5" />
                      <span className="hidden md:inline">Reiniciar progreso</span>
                    </button>
                  ) : (
                    <div className="flex shrink-0 items-center gap-1.5 rounded-lg border border-rose-500/40 bg-rose-950/70 px-2 py-1 text-[11px]">
                      <span className="text-rose-200">¿Seguro?</span>
                      <button
                        type="button"
                        onClick={() => {
                          onResetProgress();
                          setConfirmReset(false);
                        }}
                        className="rounded bg-rose-500 px-2 py-0.5 font-bold text-white hover:bg-rose-600"
                      >
                        Sí
                      </button>
                      <button
                        type="button"
                        onClick={() => setConfirmReset(false)}
                        className="rounded bg-white/10 px-2 py-0.5 text-slate-200 hover:bg-white/20"
                      >
                        No
                      </button>
                    </div>
                  )}
                </div>
              </div>
            </div>
          </footer>
        );
      }

      // =========================================================
      // APP PRINCIPAL
      // =========================================================
      function normalizeText(str) {
        return str.toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "");
      }

      function safeLoadJSON(key, fallback) {
        try {
          const raw = localStorage.getItem(key);
          return raw ? JSON.parse(raw) : fallback;
        } catch {
          return fallback;
        }
      }

      function App() {
        const [completedIds, setCompletedIds] = useState(() => safeLoadJSON(STORAGE_KEYS.completed, []));
        const [customImages, setCustomImages] = useState(() => safeLoadJSON(STORAGE_KEYS.images, {}));
        const [names, setNames] = useState(() =>
          safeLoadJSON(STORAGE_KEYS.names, { friend: DEFAULT_FRIEND_NAME, sender: DEFAULT_SENDER_NAME })
        );

        const [searchQuery, setSearchQuery] = useState("");
        const [selectedCategory, setSelectedCategory] = useState("Todos");
        const [onlyPending, setOnlyPending] = useState(false);
        const [snowEnabled, setSnowEnabled] = useState(true);

        const [editingImageEgg, setEditingImageEgg] = useState(null);
        const [dedicationOpen, setDedicationOpen] = useState(false);
        const [celebrationModalOpen, setCelebrationModalOpen] = useState(false);

        useEffect(() => {
          try {
            localStorage.setItem(STORAGE_KEYS.completed, JSON.stringify(completedIds));
          } catch {}
        }, [completedIds]);

        useEffect(() => {
          try {
            localStorage.setItem(STORAGE_KEYS.names, JSON.stringify(names));
          } catch {}
        }, [names]);

        const handleToggleComplete = (id) => {
          setCompletedIds((prev) => {
            const exists = prev.includes(id);
            const next = exists ? prev.filter((item) => item !== id) : [...prev, id];
            if (!exists && next.length === EASTER_EGGS.length) {
              setCelebrationModalOpen(true);
            }
            return next;
          });
        };

        const handleSaveCustomImage = (id, imageUrlOrData) => {
          const next = { ...customImages, [id]: imageUrlOrData };
          try {
            localStorage.setItem(STORAGE_KEYS.images, JSON.stringify(next));
            setCustomImages(next);
            return true;
          } catch {
            return false;
          }
        };

        const handleRemoveCustomImage = (id) => {
          const next = { ...customImages };
          delete next[id];
          try {
            localStorage.setItem(STORAGE_KEYS.images, JSON.stringify(next));
          } catch {}
          setCustomImages(next);
        };

        const handleResetProgress = () => {
          setCompletedIds([]);
          setCelebrationModalOpen(false);
        };

        const categoryCounts = useMemo(() => {
          const counts = { Todos: EASTER_EGGS.length };
          EASTER_EGGS.forEach((egg) => {
            counts[egg.category] = (counts[egg.category] || 0) + 1;
          });
          return counts;
        }, []);

        const filteredEggs = useMemo(() => {
          const q = normalizeText(searchQuery.trim());
          return EASTER_EGGS.filter((egg) => {
            if (selectedCategory !== "Todos" && egg.category !== selectedCategory) return false;
            if (onlyPending && completedIds.includes(egg.id)) return false;
            if (!q) return true;
            const haystack = normalizeText(
              `${egg.title} ${egg.location} ${egg.category} ${egg.shortClue} ${egg.howToFind} ${egg.reward}`
            );
            return haystack.includes(q);
          });
        }, [searchQuery, selectedCategory, onlyPending, completedIds]);

        const isAllCompleted = completedIds.length === EASTER_EGGS.length;

        return (
          <div className="relative min-h-screen pb-32 text-slate-100">
            <Snowfall enabled={snowEnabled} />
            <NeonConfetti active={isAllCompleted && celebrationModalOpen} />

            {/* Cabecera */}
            <header className="relative z-20 border-b border-white/10 bg-[#0b051c]/80 backdrop-blur-md">
              <div className="mx-auto max-w-7xl px-4 py-6 sm:px-6 sm:py-8">
                <div className="flex flex-col gap-5 lg:flex-row lg:items-center lg:justify-between">
                  <div className="flex items-start gap-4">
                    <div className="relative mt-1 flex h-14 w-14 shrink-0 items-center justify-center rounded-2xl border border-[#00f0ff]/45 bg-gradient-to-br from-[#ff2e97]/25 via-[#180c36] to-[#00f0ff]/25 shadow-neon-cyan">
                      <svg
                        aria-hidden="true"
                        viewBox="0 0 40 32"
                        className="absolute -right-2.5 -top-3.5 h-8 w-9 rotate-12 drop-shadow-[0_2px_6px_rgba(255,46,151,0.5)]"
                      >
                        <path d="M5 24C8 10 18 3 31 5c-4 5-3 12-1 19H5z" fill="#e11d48" />
                        <rect x="3" y="21" width="29" height="6" rx="3" fill="#ffffff" />
                        <circle cx="33" cy="7" r="4" fill="#ffffff" />
                      </svg>
                      <span className="animate-neon-pulse font-display text-2xl font-black tracking-tighter bg-gradient-to-r from-[#00f0ff] to-[#ff2e97] bg-clip-text text-transparent">
                        VI
                      </span>
                    </div>

                    <div>
                      <div className="flex flex-wrap items-center gap-2">
                        <span className="rounded-full border border-[#ffd166]/40 bg-[#ffd166]/10 px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-[0.2em] text-[#ffd166]">
                          Edición Especial Navidad • GTA VI
                        </span>
                        <span className="rounded-full border border-[#00f0ff]/30 bg-[#00f0ff]/10 px-2.5 py-0.5 text-[10px] font-bold uppercase tracking-[0.15em] text-[#00f0ff]">
                          19 Secretos
                        </span>
                      </div>

                      <h1 className="mt-2 font-display text-2xl font-black tracking-tight text-white sm:text-4xl">
                        Feliz Navidad,{" "}
                        <span className="bg-gradient-to-r from-[#00f0ff] via-[#ff2e97] to-[#ffd166] bg-clip-text text-transparent">
                          {names.friend}
                        </span>{" "}
                        <span className="block sm:inline text-slate-200 font-bold text-xl sm:text-3xl">
                          — Tu Guía Secreta de Leonida
                        </span>
                      </h1>

                      <p className="mt-1.5 max-w-2xl text-xs text-slate-300 sm:text-sm">
                        Checklist interactiva de Easter Eggs, misiones ocultas y misterios sin spoilers.
                        Tu progreso se guarda automáticamente en este dispositivo.
                      </p>
                    </div>
                  </div>

                  <div className="flex flex-wrap items-center gap-2.5">
                    <button
                      type="button"
                      onClick={() => setDedicationOpen(true)}
                      className="flex items-center gap-2 rounded-xl border border-[#ffd166]/50 bg-gradient-to-r from-[#ffd166]/20 to-[#ff2e97]/20 px-4 py-2.5 text-sm font-bold text-[#ffd166] shadow-neon-gold transition hover:scale-[1.02] hover:border-[#ffd166]"
                    >
                      <Icons.Gift className="h-4 w-4" />
                      <span>Leer dedicatoria de {names.sender}</span>
                    </button>

                    <button
                      type="button"
                      onClick={() => setSnowEnabled((s) => !s)}
                      className={`flex items-center gap-1.5 rounded-xl border px-3 py-2.5 text-xs font-semibold transition ${
                        snowEnabled
                          ? "border-[#00f0ff]/40 bg-[#00f0ff]/10 text-[#00f0ff]"
                          : "border-white/10 bg-white/5 text-slate-400"
                      }`}
                    >
                      <Icons.Snowflake className="h-4 w-4" />
                      <span className="hidden sm:inline">{snowEnabled ? "Nieve ON" : "Nieve OFF"}</span>
                    </button>
                  </div>
                </div>
              </div>
            </header>

            {/* Contenido principal */}
            <main className="relative z-20 mx-auto max-w-7xl px-4 pt-6 sm:px-6 sm:pt-8">
              {/* Buscador y Filtros */}
              <section className="rounded-2xl border border-white/10 bg-[#110a24]/80 p-4 backdrop-blur-md sm:p-5">
                <div className="flex flex-col gap-4 md:flex-row md:items-center md:justify-between">
                  <div className="relative flex-1">
                    <Icons.Search className="absolute left-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-[#00f0ff]" />
                    <input
                      type="text"
                      value={searchQuery}
                      onChange={(e) => setSearchQuery(e.target.value)}
                      placeholder="Buscar por nombre, zona (Key Lento, Millport...) o referencia (Dexter, OVNI)..."
                      className="w-full rounded-xl border border-white/15 bg-[#070412]/80 py-2.5 pl-10 pr-9 text-sm text-white placeholder-slate-400 transition focus:border-[#00f0ff] focus:outline-none"
                    />
                    {searchQuery && (
                      <button
                        type="button"
                        onClick={() => setSearchQuery("")}
                        className="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white"
                      >
                        <Icons.X className="h-4 w-4" />
                      </button>
                    )}
                  </div>

                  <button
                    type="button"
                    onClick={() => setOnlyPending((p) => !p)}
                    className={`flex shrink-0 items-center justify-center gap-2 rounded-xl border px-4 py-2.5 text-xs font-bold transition ${
                      onlyPending
                        ? "border-[#ff2e97] bg-[#ff2e97]/20 text-[#ff8ac4] shadow-neon-pink"
                        : "border-white/15 bg-[#070412]/60 text-slate-300 hover:border-white/30"
                    }`}
                  >
                    <Icons.CheckCircle className="h-4 w-4" />
                    <span>Mostrar solo pendientes</span>
                    <span className="rounded-md bg-white/10 px-1.5 py-0.5 text-[10px]">
                      {EASTER_EGGS.length - completedIds.length}
                    </span>
                  </button>
                </div>

                <div className="mt-4 flex items-center gap-2 overflow-x-auto pb-1">
                  <Icons.Filter className="mr-1 h-4 w-4 shrink-0 text-slate-400" />
                  {CATEGORIES.map((category) => {
                    const active = selectedCategory === category;
                    return (
                      <button
                        key={category}
                        type="button"
                        onClick={() => setSelectedCategory(category)}
                        className={`shrink-0 rounded-full border px-3.5 py-1.5 text-xs font-bold transition ${
                          active
                            ? "border-[#00f0ff] bg-gradient-to-r from-[#00f0ff]/25 to-[#ff2e97]/25 text-white shadow-neon-cyan"
                            : "border-white/10 bg-white/5 text-slate-300 hover:border-white/25 hover:text-white"
                        }`}
                      >
                        {category}{" "}
                        <span className="ml-1 text-[10px] opacity-75">({categoryCounts[category] || 0})</span>
                      </button>
                    );
                  })}
                </div>
              </section>

              <div className="mt-5 flex items-center justify-between text-xs text-slate-400">
                <span>
                  Mostrando <strong className="text-white">{filteredEggs.length}</strong> de {EASTER_EGGS.length} secretos
                </span>
                {(selectedCategory !== "Todos" || onlyPending || searchQuery) && (
                  <button
                    type="button"
                    onClick={() => {
                      setSelectedCategory("Todos");
                      setOnlyPending(false);
                      setSearchQuery("");
                    }}
                    className="font-semibold text-[#00f0ff] hover:underline"
                  >
                    Limpiar filtros
                  </button>
                )}
              </div>

              {filteredEggs.length > 0 ? (
                <section className="mt-4 grid grid-cols-1 gap-6 md:grid-cols-2 xl:grid-cols-3">
                  {filteredEggs.map((egg) => (
                    <EggCard
                      key={egg.id}
                      egg={egg}
                      completed={completedIds.includes(egg.id)}
                      customImage={customImages[egg.id]}
                      onToggleComplete={handleToggleComplete}
                      onOpenImageModal={setEditingImageEgg}
                    />
                  ))}
                </section>
              ) : (
                <div className="mt-10 flex flex-col items-center justify-center rounded-2xl border border-dashed border-white/15 bg-[#110a24]/50 p-10 text-center">
                  <Icons.Sparkles className="mb-3 h-10 w-10 text-[#ff2e97]" />
                  <h3 className="font-display text-lg font-bold text-white">No hay secretos con estos filtros</h3>
                  <p className="mt-1 text-xs text-slate-400">
                    {onlyPending && completedIds.length === EASTER_EGGS.length
                      ? "¡Ya has encontrado los 19 secretos de Leonida!"
                      : "Prueba a cambiar la búsqueda o la categoría seleccionada."}
                  </p>
                  <button
                    type="button"
                    onClick={() => {
                      setSelectedCategory("Todos");
                      setOnlyPending(false);
                      setSearchQuery("");
                    }}
                    className="mt-4 rounded-xl bg-[#00f0ff] px-4 py-2 text-xs font-bold text-slate-950"
                  >
                    Ver todos los secretos
                  </button>
                </div>
              )}

              <section className="mt-10 rounded-2xl border border-white/10 bg-gradient-to-r from-[#120929] via-[#1b0c35] to-[#101836] p-6 text-center">
                <p className="font-display text-base font-bold text-white sm:text-lg">
                  {isAllCompleted
                    ? `¡Enhorabuena, ${names.friend}! Has completado el 100% de la Guía Secreta de Leonida.`
                    : `Llevas ${completedIds.length} de ${EASTER_EGGS.length} secretos descubiertos en Leonida.`}
                </p>
                <p className="mt-1 text-xs text-slate-400">
                  Regalo navideño preparado por {names.sender} • Todo se guarda en tu navegador
                </p>
              </section>
            </main>

            <StickyProgressFooter
              completedCount={completedIds.length}
              totalCount={EASTER_EGGS.length}
              onResetProgress={handleResetProgress}
              onOpenCelebration={() => setCelebrationModalOpen(true)}
            />

            <ImageModal
              egg={editingImageEgg}
              currentImage={editingImageEgg ? customImages[editingImageEgg.id] : null}
              onSave={handleSaveCustomImage}
              onRemove={handleRemoveCustomImage}
              onClose={() => setEditingImageEgg(null)}
            />

            <DedicationModal
              open={dedicationOpen}
              onClose={() => setDedicationOpen(false)}
              friendName={names.friend}
              senderName={names.sender}
              onUpdateNames={(friend, sender) => setNames({ friend, sender })}
            />

            {isAllCompleted && celebrationModalOpen && (
              <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/75 p-4 backdrop-blur-sm">
                <div className="relative w-full max-w-md rounded-3xl border border-[#ffd166]/60 bg-gradient-to-b from-[#1d0e3a] to-[#0a0518] p-7 text-center shadow-neon-gold">
                  <button
                    type="button"
                    onClick={() => setCelebrationModalOpen(false)}
                    className="absolute right-4 top-4 rounded-lg p-1.5 text-slate-400 hover:bg-white/10 hover:text-white"
                  >
                    <Icons.X className="h-5 w-5" />
                  </button>

                  <div className="mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-2xl border border-[#ffd166] bg-[#ffd166]/15 text-[#ffd166] shadow-neon-gold">
                    <Icons.Party className="h-9 w-9" />
                  </div>

                  <span className="text-xs font-extrabold uppercase tracking-[0.22em] text-[#00f0ff]">
                    19 / 19 Secretos Completados
                  </span>
                  <h2 className="mt-2 font-display text-3xl font-black text-white">¡Leyenda de Leonida!</h2>
                  <p className="mt-3 text-sm leading-relaxed text-slate-200">
                    ¡Feliz Navidad, <strong className="text-[#ffd166]">{names.friend}</strong>! Has resuelto desde
                    la Casa de Navidad hasta el misterio de los Cuatro Caballos. Vice City ya no tiene secretos para ti.
                  </p>
                  <p className="mt-2 text-xs font-semibold text-[#ff2e97]">Con cariño navideño, {names.sender}</p>

                  <button
                    type="button"
                    onClick={() => setCelebrationModalOpen(false)}
                    className="mt-6 w-full rounded-xl bg-gradient-to-r from-[#00f0ff] via-[#ff2e97] to-[#ffd166] py-3 text-sm font-black text-slate-950 transition hover:opacity-90"
                  >
                    Seguir viendo la guía
                  </button>
                </div>
              </div>
            )}
          </div>
        );
      }

      ReactDOM.createRoot(document.getElementById("root")).render(<App />);
    </script>
  </body>
</html>
