# Cora · aplicación web en C# (Blazor WebAssembly)

Toda la app está escrita en **C#**: las pantallas (`.razor`), la lógica, las reglas de la IA y el guardado de datos. Se ejecuta en el navegador del ordenador o del móvil.

Incluye los **tres retos de «La persona»** que se explican en la memoria:

1. **Informar siempre al usuario de lo que ocurre.** Cada acción importante responde por la vista, el oído y la vibración (un sonido que sube si todo va bien, uno que baja si hay un error). Ningún estado se muestra solo con color: siempre lleva icono, texto o barra (pensado para personas con daltonismo). Mientras la IA trabaja, se ven mensajes de lo que está haciendo y huecos grises. Código: `wwwroot/js/cora.js` (`aviso`, sonidos y vibraciones), `Servicios/Estado.cs` (mensajes de espera), `Shared/TarjetaPrenda.razor` y `Pages/FichaPrenda.razor` (estado de la lavadora).
2. **Una aplicación adaptada a cada persona.** Modo fácil con un solo interruptor (también en el registro) y los mismos ajustes por separado, agrupados en Ver, Tocar y Entender: tamaño de letra, colores claro/oscuro/como el móvil, alto contraste, botones más grandes, mensajes más largos, palabras más sencillas y menos cosas en pantalla. Idiomas: español, inglés y francés. Código: `Shared/PanelFacil.razor`, `Pages/Configuracion.razor`, `wwwroot/js/idiomas.js` y `wwwroot/css/cora.css`.
3. **Reducir el esfuerzo mental del usuario.** Inicio con una sola pregunta o el outfit de hoy, estilos elegidos con fotos, armario agrupado en cuatro recuadros de colores, ayuda «¿Cómo funciona?» en el cesto, errores que explican cómo solucionarlo y confirmación antes de borrar. Código: `Pages/Inicio.razor`, `Shared/ElegirLooks.razor`, `Pages/Armario.razor`, `Pages/Cesto.razor`, `Servicios/ServicioTiempo.cs` (`ValidarAsync`), `Shared/BorrarOutfit.razor` y `Pages/FichaPrenda.razor`.

---

## A) Probarla en vuestro ordenador

1. Instalad el **SDK de .NET 10**: https://dotnet.microsoft.com/download (botón «.NET 10.0 · SDK»).
2. Abrid una terminal **dentro de esta carpeta** (la que tiene `Cora.Web.csproj`) y escribid:
   ```
   dotnet run
   ```
3. La primera vez tarda un poco, porque descarga lo necesario. Cuando ponga `Now listening on: http://localhost:5245`, abrid esa dirección en el navegador.

Si usáis **Visual Studio 2022/2026**, abrid `Cora.Web.csproj` y pulsad **F5**.

## B) Publicarla en internet con GitHub + Vercel (recomendado)

Así tenéis un enlace https para abrirla en el iPhone; la cámara en directo solo funciona con https. Además, se actualiza sola cada vez que subís un cambio a GitHub.

**1. Subir el código a GitHub**
1. Entrad en https://github.com (cread una cuenta si no tenéis).
2. Arriba a la derecha, **+ › New repository**. Nombre: `cora`. Dejadlo en **Public** y pulsad **Create repository**.
3. En la página del repositorio vacío, pulsad el enlace **«uploading an existing file»**.
4. Arrastrad **todo el contenido de esta carpeta**: los archivos y las carpetas `Layout`, `Modelos`, `Pages`, `Properties`, `Servicios`, `Shared` y `wwwroot`. No subáis las carpetas `bin` ni `obj` si os aparecen.
5. Abajo, pulsad **Commit changes**.

**2. Conectar con Vercel**
1. Entrad en https://vercel.com y pulsad **Sign Up › Continue with GitHub**. El plan gratuito «Hobby» es suficiente.
2. Pulsad **Add New… › Project** y, junto a vuestro repositorio `cora`, **Import**.
3. No hace falta tocar nada: el archivo `vercel.json` ya le dice a Vercel cómo compilar (descarga .NET, compila y publica). Pulsad **Deploy**.
4. La primera vez tarda unos 3–5 minutos. Al terminar sale un enlace del tipo `https://cora-xxxx.vercel.app`.

**3. Abrirla en el iPhone**
- Abrid el enlace en **Safari**.
- Para tenerla como una app: botón **Compartir › Añadir a pantalla de inicio**. Aparecerá el icono de Cora.

**4. Hacer cambios**
Editad un archivo en GitHub (icono del lápiz) o subid la versión nueva, y pulsad **Commit changes**. Vercel la vuelve a publicar sola en un par de minutos.

## Novedades para jugar con la app

| Qué | Dónde | Qué hacer |
|---|---|---|
| **Registro con looks** | Al crear la cuenta | En vez de muchos botones, 6 looks con fotos reales del armario (Casual, Minimalista, Elegante, Cómodo, Deportivo, De noche). Lo que eliges le dice a Cora qué tipo de ropa te gusta. |
| **¿Qué planes tienes hoy?** | Inicio | Si hoy no hay planes, Cora no se inventa un outfit: pregunta. Escríbelo o díselo con el micro y lo prepara ahí mismo. |
| **Uno o varios días** | Calendario › un día | Sin botones de planes: lo cuentas escribiendo o hablando. «Varios días»: toca el primer día y el último (hasta 14), por ejemplo para un viaje. |
| **Cuadrados del armario** | Armario | Cesto, lavadora (con anillo de progreso), probador y números, cada uno con su color. |
| **Agita el móvil** | Probador | Agitar el móvil es como pulsar «Sorpréndeme». |
| **Desliza tu outfit** | Inicio | Arrastra la tarjeta del outfit de hoy: a la **derecha** es «Me lo pongo» (confeti, sonido y vibración) y a la **izquierda** es «Otra opción». Los botones hacen lo mismo, para quien prefiera tocar. |
| **¿Te acuerdas de esta?** | Inicio | Cora te enseña una prenda que no usas desde hace 2 semanas (o nunca). «Llévala mañana» prepara el outfit de mañana alrededor de ella. |
| **Probador** | Armario › Probador (o Inicio) | Desliza cada fila (capa, arriba, abajo, calzado). Cora pone nota al look al momento y explica qué cambiaría (estilo, tiempo de hoy, colores, si ya lo llevaste). «Sorpréndeme» busca la mejor combinación. |
| **Tu armario en números** | Armario › En números (o Perfil) | Lo que más usas, lo olvidado, los colores de tu armario y cuánta ropa usas de verdad. |
| **Dicta tus planes** | Calendario › un día › micrófono | Toca el micrófono y di tus planes («clase y luego cena con amigas»). Debajo sale lo que Cora ha entendido. En iPhone funciona en Safari. |

## Cómo probar cada reto

| Reto | Dónde | Qué hacer |
|---|---|---|
| 1 · Informar de lo que ocurre | Toda la app | Guardad una prenda, pulsad «Me lo pongo» o sacad una prenda del cesto: suena, vibra (en Android) y sale un aviso. En Armario › Lavadora, cada prenda lleva etiqueta, barra y tiempo que falta. En Calendario, tocad un día y pedid el outfit: mirad los mensajes y los huecos grises mientras espera. |
| 2 · Adaptada a cada persona | Perfil › Configuración (o la primera pantalla del registro) | Activad el modo fácil y ved cómo cambia todo. Probad cada ajuste por separado (Ver, Tocar, Entender), el modo oscuro, el alto contraste y el idioma (English, Français). |
| 3 · Menos esfuerzo mental | Inicio, Armario, Cesto, Registro | En el registro, escribid una ciudad que no existe (por ejemplo «asdfg») o una edad de 150 para ver los mensajes de error. Abrid «¿Cómo funciona?» en el cesto. Intentad borrar una prenda o un outfit: siempre pregunta antes. |

### Retos de El ordenador y la interacción

| Reto | Dónde | Qué hacer |
|---|---|---|
| 1 · Introducir datos sin teclear (cámara, voz y GPS) | Añadir › Escanear la etiqueta · Inicio · Registro o Configuración | Escanead el QR de una etiqueta (o «Simular una lectura»). Tocad el micrófono y decid vuestros planes. Debajo del outfit del día, pulsad **«Escúchalo»** y Cora lo lee en voz alta. Junto a la ciudad, pulsad **«Usar mi ubicación»** y aceptad el permiso: la ciudad se rellena sola. |
| 2 · Usar el móvil con las manos (gestos, acelerómetro, pulgar) | Inicio · Armario › Probador | Deslizad la tarjeta del outfit a la derecha («Me lo pongo») o a la izquierda («Otra opción»). En el Probador, deslizad cada fila y agitad el móvil para que Cora os sorprenda (en iPhone, tocad antes «Sorpréndeme» para dar permiso). |
| 3 · Un asistente que entiende y avisa | Calendario › un día · Armario › Lavadora | Escribid un plan con vuestras palabras («boda de mi prima») y mirad «Cora entiende». Pedid el outfit y leed por qué lo propone. Poned una prenda a lavar: cuando esté seca llega una notificación. |

Los retos de la entrega anterior (escanear la etiqueta QR, el planificador con IA y la espera) siguen en la app: Añadir › Escanear la etiqueta y Calendario › tocar un día.

Para oír los sonidos en el iPhone, quitad el modo silencio.

## Qué hay en cada carpeta

```
Pages/        Pantallas: Inicio, Armario, Probador, Estadisticas, CategoriaPagina, FichaPrenda, Anadir, NuevaFoto,
              NuevaQr (escanear la etiqueta), NuevaManual, Calendario, Planificar (planificador con IA),
              Explorar, PerfilPagina, Guardados, Configuracion, Registro
Shared/       Piezas reutilizables iguales a Figma: Chip, Cabecera, TarjetaPrenda, FilaOutfit…
Layout/       Marco de la app y barra de navegación inferior
Servicios/    MotorIA (reglas de la IA), Estilista (opinión del probador), Estado (datos, espera, avisos, uso de las prendas),
              ServicioIA (Gemini), ServicioTiempo (Open-Meteo), Fechas
Modelos/      Clases (Prenda, Outfit, Perfil…) y datos de ejemplo
wwwroot/      index.html, estilos (css/cora.css), JavaScript (cámara, sonido, vibración) y fotos
vercel.json + vercel-build.sh   Configuración para publicar en Vercel
```

## Lo que hace de verdad y lo que está simulado

- **De verdad:** lectura de QR con la cámara (en directo con https; con foto si no), sonidos, vibración en Android, fotos de prendas, tiempo real de la ciudad del perfil, guardado de todo en el navegador, lavadora (las prendas vuelven a estar disponibles solas a los 2 días) y reglas del planificador.
- **Simulado:** el registro no crea una cuenta en un servidor (cada navegador guarda sus datos); Explorar muestra publicaciones de ejemplo. La IA de verdad (Google Gemini) planifica la semana y reconoce la prenda de una foto, pero solo en la web publicada en Vercel con la clave configurada; en el ordenador (dotnet run) se usan las reglas de `MotorIA`. La nota del probador sale de reglas sencillas (`Estilista`), para que responda al momento mientras deslizas.

## Si algo falla

- **Error al compilar:** copiad el mensaje en rojo (con el nombre del archivo y la línea) y mandádmelo.
- **Vercel falla al desplegar:** en Vercel › vuestro proyecto › Deployments › el que falla › **Build Logs**. Copiad las últimas líneas.
- **Empezar de cero con los datos de ejemplo:** Perfil › Configuración › «Restablecer datos de ejemplo».
