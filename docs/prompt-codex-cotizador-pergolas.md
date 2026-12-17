# Prompt para Codex — SaaS "Cotizador de Pérgolas Metálicas"

> Copia todo lo que está debajo de la línea en Codex. Los valores marcados con `⚙️` son
> **parámetros por defecto editables** (no constantes en el código). Los marcados con `❓`
> están pendientes de confirmar con el negocio.

---

## 0. Rol y objetivo

Actúa como un equipo senior (arquitecto de software full-stack + ingeniero estructural en
acero ligero + diseñador de producto). Construye un **SaaS multi-tenant** para **instaladores
de pérgolas metálicas en México** que:

1. Desde el **teléfono del instalador, durante el levantamiento**, recibe fotos del área,
   un croquis a mano alzada (dibujado en pantalla o fotografiado), notas y medidas.
2. Genera un modelo paramétrico de la pérgola, lo **pre-dimensiona estructuralmente** con
   perfiles comerciales mexicanos y calcula la **lista completa de materiales (BOM)**,
   consumibles y mano de obra.
3. Optimiza los **cortes** de las piezas sobre las longitudes comerciales (6.10 m, etc.).
4. Cotiza con los **precios vigentes del proveedor**, guarda historial de precios y genera:
   - **Para el cliente final:** PDF de cotización con renders 3D, conceptos y total.
   - **Para el instalador:** BOM, plano acotado, render, lista/diagrama de cortes, hoja de
     instrucciones para el taller y la obra.

**Mercado inicial:** instaladores de **Mazatlán, Sinaloa** (zona costera, de huracanes y con
ambiente salino). El sistema debe ser configurable para otras ciudades.

Idioma de la interfaz y documentos: **español (México)**. Moneda: **MXN**, con IVA 16 % ⚙️
desglosado. Unidades: sistema métrico (mostrar pulgadas en nombres de perfiles, p. ej.
`PTR 4"x4" cal. 14`).

Trabaja **por fases** (sección 11). Al terminar cada fase: corre pruebas, actualiza el README
y detente con un resumen de lo hecho y lo pendiente.

---

## 1. Stack técnico (sugerido; justifica si cambias algo)

- **Frontend/Backend:** Next.js (App Router) + TypeScript estricto + Tailwind + shadcn/ui.
- **Base de datos:** PostgreSQL (Supabase) con **Row Level Security** por `tenant_id`.
  ORM: Drizzle o Prisma. Migraciones versionadas.
- **Auth:** Supabase Auth (email + Google). Roles: `owner`, `vendedor`, `taller`.
- **Almacenamiento:** Supabase Storage (fotos, croquis, PDFs de proveedores, PDFs generados).
- **3D:** three.js con `@react-three/fiber` + `@react-three/drei`. Exportar PNG de vistas
  (isométrica, frontal, lateral, desde abajo) y opcionalmente glTF.
- **Plano 2D:** SVG generado desde el mismo modelo paramétrico (planta, alzado frontal,
  alzado lateral, detalles de conexión) → exportable a PDF y DXF (`dxf-writer`).
- **PDF:** plantillas HTML/React renderizadas con Playwright (Chromium headless) → PDF.
- **Motor de cálculo:** paquete puro TypeScript `packages/engine` **sin dependencias de UI**,
  100 % determinista y con pruebas unitarias (Vitest). Todo cálculo debe ser trazable.
- **IA (opcional, detrás de interfaz):** modelo de visión/LLM para (a) leer cotas de un
  croquis fotografiado y (b) estructurar listas de precios en PDF. **Siempre** con pantalla de
  revisión humana antes de guardar. Nunca dependas de la IA para el cálculo estructural.
- **Monorepo:** pnpm workspaces → `apps/web`, `packages/engine`, `packages/pdf`,
  `packages/catalog` (catálogo de perfiles), `packages/db`.

---

## 2. Tipología de pérgola soportada (MVP)

**Pérgola adosada a fachada** (la más común), con opción a **pérgola libre (4+ postes)**.

```
   FACHADA (muro existente)
   ════════════════════════════════════  ← Viga de fachada (ledger) PTR anclada con placas L
     ║        ║        ║        ║        ← Vigas secundarias / largueros (PTR) a cada S1
     ║        ║        ║        ║           con pendiente hacia el frente
   ──╫────────╫────────╫────────╫──      ← Travesaños / correas (ZR o Monten) a cada S2,
     ║        ║        ║        ║           perpendiculares a los largueros
   ══╩════════╩════════╩════════╩══      ← Viga frontal (PTR 6"x2")
   ▐█▌                          ▐█▌      ← Postes (PTR 4"x4") con placa base y anclas
```

Capas de cubierta (de arriba hacia abajo):
1. **Lámina R-101 Pintro** (cal. 26 ⚙️) con traslape lateral de 1 cresta, sellador en
   traslapes y pijas autotaladrantes con arandela de neopreno.
2. **Travesaños/correas** (ZR300 3"x1½" ⚙️ o Monten) que reciben la lámina.
3. **Largueros/vigas secundarias** de PTR.
4. **Lambrín PVC exterior imitación madera** por la cara inferior (plafón), fijado con pijas a
   la estructura (directo a correas o a bastidor de canal/omega ⚙️).
5. Opcional: canalón/bajante pluvial, tapajuntas (flashing) contra la fachada, remates.

**Rango típico de diseño (Mazatlán):** largo hasta **9–10 m**, vuelo 3–4.5 m, altura
**~3.0 m**. Como las barras comerciales miden **6.10 m**, cualquier pieza mayor requiere
**empalme**: el motor debe ubicar el empalme sobre un apoyo o cerca del punto de inflexión
(≈ L/4–L/5 del apoyo ⚙️), con soldadura de penetración y placa/camisa de refuerzo ⚙️, y
contarlo en cortes, soldadura y mano de obra.

**Configuración estructural típica del mercado local** (sale de 4 cotizaciones reales de
instaladores para una pérgola de ≈ 9.20 × 3.7–4.1 m; úsala como **preset "Estándar Mazatlán"**):
| Elemento | Perfil observado |
|---|---|
| Marco perimetral / viga frontal | PTR 6"x2" cal. 14 (claros cortos) o **PTR 6"x4" cal. 11** (claros largos, 9 m con pocos postes) |
| Largueros / travesaños | **ZR300 / R300 3"x1½" cal. 18 galvanizado**; alternativa PR400 4"x1½" cal. 18 o PTR 4"x1½" cal. 14 |
| Postes | PTR 4"x4" cal. 14 |
| Apoyos en fachada/postes | Placas en escuadra (L) de ¼" con anclaje epóxico |
| Cubierta | Lámina R-101 cal. 26 galvanizada o Pintro blanca (a veces pintada en obra) |
| Plafón | Panel PVC liso tipo madera **o** lambrín PVC para interior tipo madera (opciones con precio distinto) |
| Acabado | Fondo anticorrosivo (p. ej. Noxid) + esmalte negro o café chocolate |
| Extras frecuentes | Canaleta plástica o de lámina con bajante, preparación eléctrica, luminarias, abanicos |

> Advertencia: los perfiles cal. 18 del mercado se usan "por costumbre". El motor **no** debe
> aceptarlos por precedente: debe revisarlos con las cargas de viento de la sección 4 y
> proponer otro perfil o menor separación cuando no cumplan.

Entradas geométricas mínimas: largo a lo largo de la fachada (L), vuelo/proyección (P),
altura en fachada (H1), altura libre al frente (H2) o pendiente %, número y posición de postes,
y para cada apoyo en fachada: **tipo de sustrato** (concreto, block hueco, block relleno,
tabique, estructura metálica existente, madera) y obstáculos (ventanas, bajantes, etc.).

---

## 3. Cotización en campo desde el teléfono (requisito principal)

**El caso de uso número uno:** el instalador está en casa del cliente haciendo el
levantamiento y, **desde su teléfono y en ese momento**, captura todo y entrega una
cotización. Diseña **mobile-first**: cada pantalla debe funcionar con una mano, con
botones grandes (≥ 48 px), a pleno sol (alto contraste) y con mala señal. El escritorio
queda para administración: precios, catálogos, configuración y reportes.

### 3.1 Requisitos técnicos móviles
- **PWA instalable** (ícono en la pantalla de inicio, pantalla completa) con Serwist o
  similar. No hace falta app nativa en el MVP.
- **Funciona sin conexión** durante el levantamiento: borradores, fotos y cálculo se
  guardan en el teléfono (IndexedDB con Dexie) y se **sincronizan solos** al recuperar
  señal. El motor de cálculo (`packages/engine`) corre **en el teléfono** con el catálogo
  y los precios cacheados, que se actualizan en cada sincronización. Mostrar la fecha de
  los precios usados y avisar si tienen más de N días ⚙️.
- Cámara nativa con `<input type="file" accept="image/*" capture="environment">`.
  Comprime las fotos en el teléfono (p. ej. lado mayor 2,000 px, JPEG 80 %) antes de
  subirlas, para no gastar datos.
- Guardado automático en cada paso; nunca perder lo capturado si se cierra la app o entra
  una llamada.

### 3.2 Flujo de levantamiento (asistente paso a paso, con barra de progreso)
1. **Cliente:** nombre, teléfono (con botón para abrir WhatsApp), dirección o ubicación
   GPS con un toque. La ciudad define el viento de diseño.
2. **Fotos del área:** varias fotos seguidas sin salir de la cámara. Cada foto puede
   llevar una etiqueta rápida (fachada, piso, obstáculos, acometida eléctrica) y una nota.
3. **Croquis a mano alzada**, con dos opciones que se pueden combinar:
   - **Dibujar en la pantalla con el dedo:** lienzo con trazo libre, rectas, texto para
     cotas, borrador, deshacer y zoom. Se guarda como imagen y como vectores.
   - **Foto del croquis en papel:** recorte y enderezado automático de la hoja (detección
     de bordes), con mejora de contraste.
4. **Notas:** texto libre y **dictado por voz** (voz a texto del teclado o Web Speech API).
5. **Medidas:** formulario numérico grande con teclado numérico (`inputmode="decimal"`).
   Pide largo, vuelo, altura en la fachada, altura al frente o pendiente, tipo de muro
   (block o ladrillo) y si es adosada o libre. Al lado se dibuja un **esquema en planta
   que se actualiza en vivo** con las cotas. La lectura de cotas con IA desde el croquis es
   opcional y siempre la confirma el usuario.
6. **Opciones que elige el instalador** (las únicas elecciones manuales; ver 3.3).
7. **Resultado:** el sistema calcula y muestra el total, el precio por m², los conceptos y
   un render 3D ligero que se puede girar con el dedo.
8. **Revisión final antes de generar la cotización (pantalla obligatoria):** lista
   editable de los conceptos con precio unitario, cantidad e importe. Aquí el instalador
   puede **editar el precio de luminarias y de instalación de ventilador** (y cualquier
   otro concepto de servicio), la utilidad %, el descuento y la mano de obra (por día o por
   destajo), con recálculo instantáneo. El cambio aplica solo a esa cotización; los valores
   por defecto se cambian en la configuración.
9. **Entregar:** generar el PDF y **compartirlo por WhatsApp**, correo o un enlace público
   con la Web Share API. También se puede guardar como borrador y terminarlo después en la
   oficina.

Meta de usabilidad: un levantamiento típico (fotos, croquis y medidas) se cotiza en
**menos de 10 minutos** desde el teléfono.

### 3.3 Qué calcula el sistema y qué elige el instalador
| El sistema **calcula y sugiere** (automático, editable si hace falta) | El instalador **elige manualmente** |
|---|---|
| Perfiles y medidas: PTR, tubos, ZR, vigas, largueros, travesaños, postes, con su separación | **Lámina:** tipo (R-101), acabado (galvanizada, Pintro y color) y calibre |
| Cantidad de barras de 6.10 m, lista de cortes y empalmes | **Acabado inferior del techo:** ninguno, panel PVC liso, lambrín interior o exterior, deck (familia y modelo/tono del catálogo) |
| Placas base, placas L, anclas y epóxico según el muro | **Cantidad de luminarias** (y tipo, si hay varios en el catálogo) |
| Pijas de lámina, pijas o grapas del plafón, sellador | **Cantidad de preparaciones para ventilador** |
| Soldadura (kg) | Opcionales: canalón y bajante, color de la estructura |
| Pintura: primario, esmalte y thinner, en litros y presentaciones | |
| Lámina y plafón: piezas, largos y desperdicio | |
| Mano de obra sugerida (según el modo por día o por destajo capturado) | |

- La parte automática se muestra **resumida** en el teléfono (p. ej. "Estructura:
  14 barras PTR / ZR · 2 kg soldadura · 8 L pintura") con un botón "ver detalle". El
  instalador puede corregir cualquier cantidad sugerida; el cambio queda marcado como
  manual en el historial de la cotización.
- **Luminarias y ventiladores** son conceptos de servicio del catálogo con precio
  unitario por defecto ⚙️ (configurable por instalador):
  | Concepto | Precio por defecto (**sin IVA**) | Unidad |
  |---|---|---|
  | Luminaria instalada | **$300** | pieza |
  | Instalación de ventilador (preparación y colocación) | **$700** | pieza |
  El ventilador en sí no está incluido: si el instalador lo suministra, es otro concepto
  opcional con su propio precio (referencia del mercado: ≈ $3,500 por abanico instalado).
  Ambos precios se pueden **editar en la revisión final** (paso 8) antes de generar la
  cotización. Se dibujan en el render 3D y en el plano.
- Si una elección manual no es compatible con la estructura (p. ej. un deck pesado),
  el sistema recalcula y avisa.

### 3.4 Validaciones
Cotas incoherentes, claros mayores a los máximos del catálogo, pendiente menor al mínimo
de la lámina, alturas libres < 2.20 m ⚙️, perfiles que no cumplen por viento, etc. Los
avisos se muestran como tarjetas cortas con la acción sugerida ("agregar un poste",
"usar PTR 6"x4" c11").

---

## 4. Motor estructural (pre-dimensionamiento) — `packages/engine`

> **Aviso obligatorio en UI y PDFs:** "Pre-dimensionamiento orientativo. No sustituye el
> cálculo y la firma de un ingeniero estructural / DRO cuando la normativa local lo exija."

### 4.1 Normativa de referencia
- Cargas y combinaciones: **NTC-2023 Criterios y Acciones** (CDMX) como base ⚙️.
- Viento: **Manual de Diseño de Obras Civiles CFE — Diseño por Viento (2020)**; velocidad
  regional por ciudad/estado (tabla editable precargada), categoría de terreno, factor de
  topografía. Considerar **succión (levantamiento)** en cubiertas aisladas/adosadas.
  **Mazatlán es zona de huracanes:** precarga su velocidad regional desde la tabla CFE
  (periodo de retorno ⚙️ 50 años, dato a verificar por el ingeniero). En esta zona el diseño
  casi siempre lo gobierna el **levantamiento**: anclas, placas L, pijas de lámina y
  conexiones larguero–viga.
- **Corrosión marina (ambiente C4–C5):** por defecto recomendar perfiles galvanizados donde
  existan, primario anticorrosivo de alto desempeño (epóxico o alquidálico anticorrosivo ⚙️)
  + 2 manos de esmalte, tornillería y pijas galvanizadas o de inoxidable, y sello en los
  extremos abiertos de los PTR. Mostrar el plan de mantenimiento en el PDF del cliente.
- Acero: **AISC 360 (LRFD)** / NTC Estructuras de Acero. PTR **ASTM A500 Gr. B**
  (Fy = 3,235 kg/cm² ≈ 46 ksi ⚙️ para rectangular; 3,515 kg/cm² si el proveedor certifica
  50 ksi); placas y ángulos **ASTM A36** (Fy = 2,530 kg/cm²); perfiles ZR/Monten
  **ASTM A653 / A1011** (Fy según catálogo del fabricante ⚙️).

### 4.2 Cargas por defecto ⚙️ (todas editables por tenant y por proyecto)
| Carga | Valor por defecto |
|---|---|
| Lámina R-101 cal. 26 | 4.66 kg/m² (ficha técnica del fabricante) |
| Lambrín PVC + fijación | 4.0 kg/m² |
| Instalaciones (luminarias, ventiladores) | 5 kg/m² |
| Peso propio de perfiles | calculado del catálogo |
| Carga viva cubierta (pendiente ≤ 5 %) | 100 kg/m² (máx.), 70 kg/m² (accidental), 40 (media) — NTC |
| Carga puntual de mantenimiento | 100 kg en centro de claro de correas |
| Viento | según CFE, presión y succión |
| Granizo / acumulación de agua | parámetro opcional |

Combinaciones LRFD mínimas: `1.3CM + 1.5CV`, `1.1(CM + CVa + W)`,
**`0.9CM − W (levantamiento)`**. Revisar el estado límite de servicio con cargas sin factorizar.

### 4.3 Secuencia de cálculo (cada paso genera un registro trazable)
1. **Lámina:** con la tabla de claros admisibles del fabricante (R-101 por calibre y carga)
   determina la separación máxima de correas `S2_max`. Default R-101 cal. 26 ≈ 1.20 m ⚙️.
   Pendiente mínima ⚙️ 5 % (advertir si es menor).
2. **Correas / travesaños (ZR o Monten):** viga simplemente apoyada o continua sobre los
   largueros (claro = separación de largueros `S1`). Revisión de flexión, cortante y flecha
   (L/180 ⚙️ cubiertas, L/240 con plafón ⚙️). Selecciona el perfil más ligero del catálogo
   que cumpla; si no hay, reduce `S1`.
3. **Distribución de travesaños:** `n = ceil(P_inclinada / S2_max) + 1`, distribución
   equidistante, primera y última a ≤ 5 cm ⚙️ del borde. Reportar cotas eje a eje.
4. **Largueros (PTR):** claro = proyección inclinada P; cargas de las correas como puntuales o
   distribuidas equivalentes. Flexión, cortante, flecha (L/240 ⚙️) y **levantamiento**.
   Optimiza `S1` (separación de largueros) para minimizar costo total
   (largueros + correas), probando en rango 0.80–1.50 m ⚙️ y alineando con posiciones de
   postes y huecos de la fachada.
5. **Viga frontal (PTR 6"x2" cal. 14 ⚙️):** viga continua o simple entre postes con las
   reacciones de los largueros. Si no cumple → proponer agregar poste o subir perfil.
6. **Viga de fachada (ledger):** apoyada en las placas L; claro = separación entre anclajes.
7. **Postes (PTR 4"x4" cal. 14 ⚙️):** compresión con pandeo (K = 2.0 ⚙️ si es poste en
   voladizo sin arriostrar; 1.0 si está arriostrado), flexo-compresión por viento lateral,
   esbeltez KL/r ≤ 200.
8. **Placas base:** dimensiones (p. ej. 25×25 cm ⚙️), espesor por flexión de la placa
   (método AISC Design Guide 1 simplificado), número y diámetro de anclas para tensión
   por levantamiento + cortante; tipo de anclaje según sustrato (expansión vs. químico).
9. **Placas L / ángulos de fachada:** por cada apoyo de larguero o viga de fachada:
   ángulo o placa doblada (p. ej. L 4"x4"x¼" ⚙️, largo 15 cm), cálculo de reacción vertical
   y de levantamiento, número/diámetro de anclas, **separación mínima a bordes** y
   **capacidad reducida en block hueco** (recomendar anclaje químico con camisa o dado de
   concreto). Si el sustrato no da capacidad → advertencia y alternativa (poste adicional
   junto al muro).
   **Sustratos del MVP (los que se usan en Mazatlán): block (hueco o relleno) y ladrillo
   (tabique rojo).** Para cada uno: tipo de ancla recomendada (anclaje químico con camisa
   de malla en block hueco; químico o expansión en ladrillo macizo), capacidades por
   defecto ⚙️ (tensión y cortante por ancla, con factor de seguridad conservador porque no
   se conoce la calidad del muro), distancia a bordes y juntas, y la regla "anclar a
   castillo o cadena de concreto cuando exista". Si la capacidad no alcanza, la
   alternativa por defecto es poner postes propios junto al muro (pérgola autoportante).
10. **Puntos de apoyo:** el motor propone posiciones de anclaje en fachada y de postes
    respetando: claros máximos, obstáculos marcados en el croquis, distancia a esquinas y
    a vanos (≥ 15 cm ⚙️), y simetría estética. El usuario puede arrastrarlos en el editor y
    el cálculo se re-ejecuta.
11. **Conexiones soldadas:** filete por defecto 3/16" ⚙️ perimetral en uniones PTR–PTR,
    longitud de soldadura total por tipo de unión → alimenta el cálculo de electrodos.

Cada elemento reporta: perfil elegido, demanda, capacidad, **relación demanda/capacidad
(D/C)**, flecha calculada vs. permitida y estado (OK / Advertencia / No cumple). Mostrar en
una tabla "Memoria de cálculo simplificada" exportable a PDF.

### 4.4 Catálogo de perfiles (`packages/catalog`)
Precarga, como datos editables (no hardcode), al menos:
- **PTR cuadrado:** 2"x2", 2½"x2½", 3"x3", 4"x4" en cal. 14, 11, 3/16".
- **PTR rectangular:** 3"x1½", 4"x2", 6"x2", 6"x3", 8"x4" en cal. 14, 11, 3/16".
- **ZR / Monten:** 3"x1½", 4"x2", 5"x2", 6"x2" en cal. 14 y 12.
- **Ángulos y solera:** L 2"–4" × ¼"; placa 3/8", ½".
- **Lámina R-101** (datos de la ficha técnica del fabricante): ancho total **107 cm**,
  ancho efectivo **100.8 cm**, peralte 25 mm (1"), traslape lateral de 1 cresta, canal
  antisifón. Peso por calibre (kg/m²): cal. 22 = 7.71 · 24 = 5.89 · **26 = 4.66** ·
  28 = 3.95 · 30 = 3.31 · 32 = 2.75 (±7 %). Largos comerciales: 10' (3.05 m), 12' (3.66),
  14' (4.27), 16' (4.88), 18' (5.49), **20' (6.10 m)**; a medida hasta **12.20 m**.
  Acabados: galvanizada, zintro-alum, **Pintro** (blanco estándar y otros colores).
  Accesorios: caballete, canalón, bajante, flashing (cal. 22–28, largo 3.05 m).
  El optimizador debe elegir el largo comercial (o a medida) que dé menos desperdicio y
  menos traslapes de cabecera.
- **Lambrín / panel PVC y deck:** catálogo con **familias** de producto. Cada familia tiene
  varios **modelos/acabados** (tonos de madera) con la misma geometría y precio; el usuario
  elige familia y modelo, y el render 3D usa la textura del acabado. Campos por familia:
  uso (interior/exterior), largo, ancho de ficha, **ancho útil/visible** (el que cubre área;
  el de ficha incluye la parte oculta de la unión), espesor, m²/pieza, sistema de fijación
  (grapa, pija) y esquineros/remates compatibles. Si el ancho útil no está capturado, usar
  el ancho de ficha y marcarlo como **estimación** en la memoria de cálculo.
  **Regla por defecto:** en pérgolas exteriores (sol, lluvia y salitre de Mazatlán)
  recomendar **lambrín exterior o deck**. Si el usuario elige lambrín de interior, mostrar
  advertencia de durabilidad a la intemperie (UV y humedad) y dejarlo pasar.

Para cada perfil: dimensiones, espesor, peso kg/m, área, Ix, Iy, Sx, Sy, rx, ry, perímetro
exterior (para pintura), **longitud comercial** (6.10 m ⚙️, 12.20 m opcional) y Fy.
Las propiedades geométricas se calculan con fórmulas de sección de pared delgada y se
validan contra tablas del fabricante (dejar campo para sobreescribir con valores oficiales).

---

## 5. Cálculo de consumibles y accesorios (todas las tasas son ⚙️ por tenant)

| Concepto | Regla de cálculo por defecto |
|---|---|
| **Electrodo E6011 3/32"** (el que compra el mercado local; E6013 como alternativa) | kg = longitud total de soldadura (m) × kg depositado/m según tamaño de filete (1/8" ≈ 0.06 kg/m ⚙️ para lámina delgada cal. 14–18) ÷ eficiencia de depósito (0.55) × (1 + desperdicio 10 %). Se vende **por kg**. Referencia de calibración: una pérgola de ≈ 9 × 4 m consumió **2 kg**; validar la fórmula contra ese dato. |
| **Primario anticorrosivo negro** | Área = Σ (perímetro del perfil × longitud) + placas (2 caras) → litros = área × manos (2) ÷ rendimiento (9 m²/L) × 1.15 desperdicio. Redondear a presentaciones (1 L, 4 L, 19 L). Incluir thinner (≈ 15–20 % del volumen). |
| **Esmalte de acabado** (opcional) | Igual que primario, color seleccionable. |
| **Sellador entre láminas** | Metros = nº de traslapes laterales × largo de lámina + traslapes de cabecera + tapajuntas contra fachada. Cartuchos de 300 ml rinden ≈ 6 m lineales (cordón 6 mm) ⚙️; alternativa cinta butílica por rollo. |
| **Pijas para lámina** | Autotaladrante #12/#14 × 1" (o 1½" en ZR) con arandela de neopreno. Por cada correa: 1 pija cada 2 valles ⚙️ (≈ 5 por lámina por correa) + costura de traslape a cada 50 cm ⚙️. +5 % desperdicio. |
| **Fijación del lambrín** | Según la familia: **grapas** (lambrín interior y deck: 1 grapa por pieza en cada apoyo ⚙️) + pija punta broca #8 × ½"–¾" por grapa, o pija directa cada 40 cm ⚙️. Nº de apoyos = según separación de correas/bastidor (máx. 40–60 cm ⚙️ para que el plafón no se pandee). |
| **Lambrín / deck** | Área de plafón ÷ (ancho útil × largo de pieza) con optimización de cortes (sección 6) + merma ⚙️ 5–10 %; + esquineros/remates perimetrales (m lineales ÷ largo por pieza). |
| **Silicón / adhesivo** | Para remates y esquineros: cartuchos según m lineales ⚙️. |
| **Anclas** | Por placa base y placa L según cálculo (expansión tipo cuña o anclaje químico + varilla roscada, tuercas, rondanas). Cartuchos de epóxico según nº de barrenos y volumen por barreno. |
| **Discos de corte / desbaste, brocas** | Tasa por nº de cortes y nº de barrenos ⚙️. |
| **Concreto para dados** (si aplica) | m³ por dado ⚙️. |
| **Canalón y bajante** (opcional) | m lineales + piezas especiales. |

---

## 6. Optimización de material, instrucciones y diagramas de corte

Objetivo: **comprar el mínimo de barras y láminas y desperdiciar lo menos posible.** La app
genera, para el material calculado, las instrucciones y los diagramas de corte que usan
el taller y la obra.

### 6.1 Optimización
- Problema de **corte unidimensional (cutting stock)** por cada perfil y calibre: piezas
  requeridas sobre barras comerciales de **6.10 m** (u otras longitudes del catálogo),
  descontando el ancho del disco (kerf 3 mm ⚙️), la escuadra de las puntas de fábrica
  (1 cm ⚙️) y cortes a inglete si aplica.
- **Objetivo, en este orden:** (1) mínimo número de barras a comprar, (2) mínimo
  desperdicio, (3) sobrantes lo más largos posible para que sirvan en otro trabajo,
  (4) menos cortes.
- Algoritmo: First-Fit Decreasing como solución inicial y mejora con búsqueda local;
  cuando el tamaño lo permita, programación lineal entera (`highs-js`) con límite de
  tiempo (p. ej. 2 s en el teléfono). Debe correr **sin conexión en el teléfono**.
- **Empalmes inteligentes:** las piezas de más de 6.10 m (p. ej. vigas de 9 m) se dividen
  en tramos que caigan sobre apoyos o en zonas permitidas (sección 2), eligiendo los
  tramos que mejor aprovechen las barras.
- **Retazos:** inventario de sobrantes del instalador (perfil, calibre, largo). El
  optimizador usa primero los retazos que alcancen y, al terminar, propone guardar los
  sobrantes ≥ 50 cm ⚙️ en el inventario.
- **Lámina R-101:** número de hojas por ancho efectivo (100.8 cm), elección entre largos
  comerciales (10'–20') o a medida, traslape de cabecera ⚙️ 20 cm si se empalma, y el
  corte longitudinal de la última hoja si sobra ancho.
- **Lambrín / deck:** corte por pieza según el sentido de colocación, con juntas
  escalonadas que caigan sobre apoyos, y comparación de los dos sentidos posibles para
  elegir el que desperdicia menos.
- Mostrar en el resumen: barras compradas, **% de aprovechamiento** por material, kg y
  costo del desperdicio, y el ahorro frente a un cálculo simple (m lineales ÷ 6.10).

### 6.2 Diagramas de corte
- Por cada barra o lámina: dibujo a escala con la secuencia de cortes, cota de cada pieza
  y del sobrante, ángulo de corte y **etiqueta de pieza** (p. ej. `LG-03` = larguero 3)
  que coincide con el plano, el modelo 3D y la lista de materiales.
- Colores por tipo de pieza; el sobrante reutilizable se distingue del desperdicio.
- Agrupar las barras con el mismo patrón ("Patrón A × 4 barras") para que el taller corte
  en serie.

### 6.3 Instrucciones de corte y armado
- Lista ordenada para el taller: qué perfil tomar, cuántas barras, en qué orden cortar,
  dónde marcar (medidas acumuladas desde la punta de la barra) y cómo etiquetar cada pieza.
- Secuencia de armado: qué piezas se sueldan entre sí, en qué orden y con qué
  preparación (empalmes, placas, perforaciones para anclas), con referencias al plano.
- **Vista en el teléfono para el trabajador:** una barra por pantalla, letra grande y una
  casilla para marcar cada corte hecho. El avance se guarda y lo puede ver el
  instalador. También en PDF imprimible (carta) para el taller.
- Las instrucciones se generan automáticamente para cualquier cotización y quedan
  ligadas a la versión aceptada por el cliente.

---

## 7. Precios, proveedores e historial (base de datos)

### 7.1 Esquema mínimo (PostgreSQL, todas las tablas con `tenant_id` + RLS)
- `tenants`, `users`, `roles`
- `suppliers` (proveedores de material del instalador)
- `materials` (SKU interno, categoría, unidad, perfil de catálogo vinculado, presentación de
  venta, longitud comercial)
- `supplier_products` (mapeo material ↔ clave/descripcion del proveedor)
- `price_lists` (proveedor, fecha de vigencia, archivo origen, estado: borrador/publicada)
- `price_list_items` (material, precio unitario, unidad, moneda, IVA incluido sí/no)
- `price_history` (material, proveedor, precio, `valid_from`, `valid_to`) — **nunca borrar**;
  versionado tipo SCD-2.
- `labor_params` (ver sección 8), `margin_params`
- `customers`, `projects`, `project_files` (croquis, fotos)
- `designs` (JSON del modelo paramétrico versionado)
- `calc_runs` (entradas, salidas y versión del motor → reproducibilidad)
- `quotes` y `quote_lines` (con **snapshot de precios** usados; una cotización emitida no
  cambia aunque cambien los precios)
- `offcuts_inventory` (retazos)
- `audit_log`

### 7.2 Importación de listas de precios
Tipos de documento a soportar desde el día 1: **cotización/presupuesto del proveedor**,
**factura CFDI 4.0** (PDF y, mejor aún, **XML**: es estructurado y no necesita IA) y lista
de precios. La fecha del documento es la fecha de vigencia del precio.

**Formato real observado (proveedor de acero de Mazatlán), útil para el parser y los
fixtures de prueba:**
```
Cant. | Uni. | Descripción                                           | P. Unit.  | Importe
5     | PZA  | Ptr 2 x 6" C14 (B35)                                  | 1,010.28  | 5,051.40
11    | PZA  | ZR300 Tubular 3 x 1 1/2 C18 Galv Verde (13.70)        |   497.86  | 5,476.46
1     | PZA  | Ptr 4" C14 (AZ36)*                                    | 1,039.14  | 1,039.14
2     | KGS  | Soldadura 6011 3/32                                   |    84.78  |   169.56
1     | PZA  | Lam R101 PINTRO 20Pies 6.1Mts C26 (28.98)             | 1,161.47  | 1,161.47
```
- Los precios vienen **sin IVA** y el IVA (16 %) se desglosa al final.
- El número entre paréntesis es el **peso en kg por pieza** (a veces con un prefijo de letras
  que es código interno: `B35` = 35 kg, `AZ36` = 36 kg). Guárdalo: sirve para validar el
  catálogo (kg/m = peso ÷ 6.1) y para comparar **precio por kg** entre proveedores.
- Hay claves internas del proveedor (`N17`, `Z43`, `LRM`…) y claves SAT en la factura:
  guárdalas en `supplier_products` para que el emparejamiento sea automático la próxima vez.
- Normaliza las descripciones: `Ptr 2 x 6" C14` = `PTR 6"x2" cal. 14`; `Ptr 4"` = `PTR 4"x4"`;
  `ZR300`/`R300`/`PR300` = tubular galvanizado 3"x1½".

**Regla general de IVA:** cada lista de precios lleva la bandera `iva_incluido`
(sí / no / desconocido). El sistema siempre guarda y calcula con el **precio sin IVA** y
aplica el IVA una sola vez, al final de la cotización. Ejemplo: el proveedor de acero da
precios sin IVA y el de lambrín, con IVA.

Flujo:
1. Subir PDF, XML CFDI, Excel o CSV del proveedor.
2. Extraer texto/tablas (pdf.js / pdfplumber en un worker). Si es escaneado → OCR.
3. Estructurar con LLM a `{clave, descripcion, unidad, precio}`.
4. **Pantalla de conciliación:** emparejar cada renglón con un `material` existente
   (sugerencias por similitud; recordar emparejamientos previos del proveedor), mostrar
   variación % vs. precio anterior y resaltar variaciones > 15 % ⚙️.
5. Publicar → crea registros en `price_history`.
- Edición manual de precios en tabla tipo hoja de cálculo, también con historial.

### 7.3 Historial inicial (seed real)
Carga estos precios (MXN, **sin IVA**, proveedor de acero de Mazatlán) como historial de
ejemplo. La variación de ~20 % en 4 meses demuestra por qué el sistema debe guardar el
historial y alertar cambios:

| Material | Peso/pza | 15–17 ago 2026 | 14 dic 2026 | Variación |
|---|---|---|---|---|
| PTR 6"x2" cal. 14 × 6.10 m | 35 kg | $829.15 | $1,010.28 | +21.8 % |
| ZR300 tubular 3"x1½" cal. 18 galv. × 6.10 m | 13.70 kg | $420.66 | $497.86 | +18.4 % |
| PTR 4"x4" cal. 14 × 6.10 m | 36 kg | $852.84 | $1,039.14 | +21.8 % |
| Soldadura 6011 3/32" (kg) | — | $85.95 | $84.78 | −1.4 % |
| PTR 6"x4" cal. 11 × 6.10 m | 72 kg | $1,767.78 | — | — |
| PR300 tubular 3"x1½" cal. 18 (rojo) | 13.7 kg | $411.21 | — | — |
| PR400 tubular 4"x1½" cal. 18 (rojo) | 16.9 kg | $516.47 | — | — |
| PTR 4"x1½" cal. 14 | 24.6 kg | $588.86 | — | — |
| Lámina R-101 galv. cal. 26 — 10' / 12' / 14' / 16' / 18' / 20' | 13.5–27 kg | $424.96 / 509.95 / 594.95 / 679.94 / 764.93 / 849.92 | — | — |
| Lámina R-101 **Pintro blanca** cal. 26 — 20' (6.10 m) | 28.98 kg | — | $1,161.47 | — |

### 7.4 Precios de referencia del mercado (benchmark)
Para validar que el total del cotizador sea razonable, carga como dato de referencia
(anónimo, sin nombres de instaladores) estas 4 cotizaciones de enero de 2026 para
pérgolas de ≈ 9.20 × 3.7–4.1 m en Mazatlán (precios **sin IVA**, incluyen material, mano de
obra, pintura e instalación):

| Ref. | Estructura | Cubierta / plafón | Extras | Precio |
|---|---|---|---|---|
| A | PTR 4"x1½" c14 + PTR 3"x1½" c18 | Lámina galv. | — | $53,800 |
| B | PTR 4"x4" + relleno 3"x1½", postes 4"x4" | R-101 galv. + panel PVC madera | Prep. eléctrica, canaleta | $75,000 |
| C | Marco PTR 6"x2", largueros 4"x1½" c18 zintro, postes 4" c14, placas + epóxico | Lámina galv. c26 + panel PVC madera / lambrín | 6 lámparas | $77,500 / $89,500 (con lambrín) |
| D | PTR 6"x4" c11 + 6"x2" c14, R300 3"x1½" c18 galv., postes 4"x4" c14, escuadras ¼" | Lámina c26 blanca pintada + panel PVC liso / lambrín PVC interior | Canaleta con bajante, eléctrica, 2 abanicos | $105,600–109,900 / $113,100–118,600 |

Rango de mercado: **≈ $1,450 – $3,200 MXN/m² sin IVA**. Muestra al instalador dónde cae su
cotización dentro de este rango.
Condiciones comerciales habituales que la plantilla de cotización debe permitir: anticipo
**50 % o 70 %**, resto contra entrega; entrega en 15–30 días hábiles; precios + IVA si
requiere factura; exclusiones de garantía (huracanes, vientos fuertes, falta de
mantenimiento, mal uso). Precios de extras como referencia: abanico ≈ $3,500 c/u.

### 7.4b Catálogo y precios de lambrín/deck (seed real)
Proveedor de lambrín (distribuidor de Chihuahua), precios en MXN por pieza **con IVA
incluido** (confirmado por el instalador): importa con `iva_incluido = true` y guarda el
precio sin IVA calculado (÷ 1.16) para que todos los proveedores se comparen y se
cotizen sobre la misma base. Los precios no incluyen merma, instalación ni envío. La hoja Excel del
proveedor es un buen **fixture para el importador de Excel**.

| Familia | Uso | Modelos / acabados | $/pieza (con IVA) | Largo | Ancho ficha | Espesor | m²/pieza | ≈ $/m² |
|---|---|---|---|---|---|---|---|---|
| Lambrín exterior 4 secciones | Ext. | KJ-114, KJ-115, KJ-116, KJ-117 (-4SEC-EXT) | 550 | 2.90 m | 21.9 cm | 2.6 cm | 0.635 | 866 |
| Lambrín exterior 4 secciones | Ext. | Mocha, Incienso, Ipe, Chestnut, Obsidiana | 670 | 3.00 m | 22 cm | 2.5 cm | 0.66 | 1,015 |
| Deck Wall Cladding | Ext. | Incienso, Obsidiana, Ipe, Teka, Antique, Mahogany, Chestnut, Mocha | 395 | 2.44 m | 17.4 cm (**15.2 visible**) | 2.1 cm | 0.371 | 1,065 |
| Deck sólido | Ext. | Mahogany, Chestnut, Antique | 579 | 2.44 m | 14 cm | 2.2 cm | 0.342 | 1,695 |
| Lambrín interior 3 secciones | Int. | KJ-013/014/016/018/021/025-3SEC | 275 | 2.90 m | 19.5 cm | 1.5 cm | 0.566 | 486 |
| Lambrín interior 4 secciones | Int. | KJ-001, 013, 014, 016, 018, 020, 021, 022, 040, 047, 100, 103, P54, P55 (15.5 cm) · KJ-019, 023, 025, 043, 105, 113 (16 cm) | 149 | 2.90 m | 15.5–16 cm | 1.7–2.4 cm | 0.45–0.46 | 321–331 |
| Lambrín interior 4 secciones FN | Int. | KJ-GOLD, P37, P54, P55 (-4SEC-FN) | 169 | 2.90 m | 16.4 cm | 2.2 cm | 0.476 | 355 |
| Lambrín interior marmoleado | Int. | KJ-MARM-001 a 005 | 159 | 2.90 m | 15.5 cm | 1.7 cm | 0.450 | 354 |
| Lambrín interior 6 secciones | Int. | KJ-007, 008, 011, 012 (17 cm) · KJ-013, 014, 016, 018, 021, 025 (17.3 cm) | 189 | 2.90 m | 17–17.3 cm | 1.8 cm | 0.49–0.50 | 377–383 |
| Lambrín interior liso | Int. | LA02 a LA06 | 429 | 2.90 m | 30 cm | 3 cm | 0.87 | 493 |
| Lambrín interior Ola | Int. | KJ-013, 014, 016, 021, 022, 025 (20 cm) · KJ-030, 102, 106 (20.4 cm) | 199 | 2.90 m | 20–20.4 cm | 1.2 cm | 0.58–0.59 | 336–343 |

Accesorios:
| Accesorio | Modelos | $/pieza | Largo | Ancho |
|---|---|---|---|---|
| Esquinero lambrín exterior | ESQ-10 a ESQ-13-EXT | 245 | 2.90 m | 5 cm |
| Esquinero Wall Cladding | Ipe, Mahogany, Obsidiana, Teka, Incienso | 295 | 3.00 m | 5 cm |
| Esquinero lambrín interior | ESQ-01 a 09, 16, 18, 19, 20, 22; KJ-013, 014, 040, 047 | 125 | 2.90 m | 2.5 cm |
| Grapa para lambrín interior | — | 5 | — | — |
| Grapa de sujeción para deck | — | 2 | — | — |
| Pistola de silicón (herramienta) | — | 170 | — | — |

Nota: el esquinero ESQ-02 del Wall Cladding aparece como "próximamente" en el catálogo;
modela la disponibilidad de producto (activo / próximamente / descontinuado).

### 7.5 Consultas
- Precio de un material en una fecha dada; gráfica de evolución por material/proveedor.
- Comparativo entre proveedores (más barato vigente).
- "Re-cotizar" un proyecto antiguo con precios actuales y mostrar la diferencia.
- Selección de proveedor por línea en la cotización (default: más barato vigente ⚙️).

---

## 8. Mano de obra, indirectos y utilidad

La mano de obra es un **campo de captura** con un selector **"Por día" / "Por destajo"**.
El instalador define sus valores por defecto en la configuración del tenant y puede
cambiar de modo y de valores en cada proyecto. El sistema no impone tarifas: sólo calcula
con lo que se captura.

- **Por día:** el usuario captura la cuadrilla (puestos y nº de personas: soldador,
  ayudante, pintor, instalador) con su **pago diario**, y los **días** por etapa
  (fabricación en taller, pintura, montaje, cubierta, plafón). El sistema sugiere los días
  a partir de rendimientos ⚙️ (m² por día, kg de acero por día, m² de lambrín por día,
  m² de lámina por día) que el usuario puede corregir. Costo = Σ (personas × pago diario
  × días).
- **Por destajo:** el usuario captura el precio por concepto con su unidad (p. ej. $/m² de
  estructura, $/m² de lámina, $/m² de plafón, $/poste, $/m de canalón, $/m² de pintura)
  o un monto global. El sistema toma las cantidades del BOM y multiplica.
- Ambos modos guardan qué valores se usaron en el snapshot de la cotización.
- Con el tiempo, mostrar al instalador el costo real de MO por m² de sus proyectos
  anteriores como referencia.
- Extras: traslado/flete, renta de andamio/escalera, viáticos, días de grúa, permisos.
- Indirectos de operación (%), **utilidad (%)**, comisión de venta (%), imprevistos (%).
- Fórmula transparente:
  `Costo directo (materiales + consumibles + MO + extras) → + indirectos → + utilidad → subtotal → + IVA → total`.
- El vendedor puede ver el desglose; el cliente sólo ve conceptos agrupados.

---

## 9. Visualización 3D y renders

- Modelo paramétrico único (fuente de verdad) → 3D, planos, BOM y cortes salen de él.
- Materiales: acero negro mate, lámina R-101 con perfil trapezoidal real (color seleccionable),
  lambrín con textura de madera (varios tonos), fachada genérica con textura configurable.
- Vistas predefinidas para PDF + cámara libre en la app; vista "desde abajo" para mostrar el
  lambrín.
- **Composición sobre foto (fase posterior):** colocar el render sobre una foto del cliente
  definiendo 4 puntos de referencia/perspectiva (homografía) y ajustar sombras; opcional
  mejora fotorrealista con un modelo de imagen.
- Etiquetas de piezas visibles en un modo "taller".

---

## 10. Documentos generados

**Para el cliente (PDF con marca del instalador: logo, colores, datos fiscales):**
portada con render principal, descripción del proyecto, 2–4 renders, conceptos
(estructura, cubierta, plafón de lambrín, pintura, instalación), precio por concepto,
subtotal, IVA, total, condiciones (anticipo %, tiempo de entrega, vigencia de la cotización
⚙️ 15 días, garantía), espacio de firma de aceptación. Enlace público para ver/aceptar.

**Para el instalador:**
1. BOM completo (material, especificación, cantidad, unidad, proveedor, precio, importe).
2. Orden de compra por proveedor (PDF/Excel).
3. Plano: planta, alzados, detalle de placa base, detalle de placa L en fachada, cortes, con
   cotas y etiquetas de piezas.
4. Diagramas e instrucciones de corte por barra y lámina (sección 6), optimizados para comprar el mínimo de material, con versión para el teléfono del trabajador.
5. Instrucciones de armado paso a paso (secuencia de obra) y checklist de calidad.
6. Memoria de cálculo simplificada.

---

## 11. Plan por fases

1. **Fase 1 – Fundaciones:** monorepo, auth, multi-tenant con RLS, catálogo de perfiles,
   CRUD de materiales/proveedores, captura manual de precios con historial.
2. **Fase 2 – Motor:** `packages/engine` con geometría paramétrica, cargas, revisión de
   elementos, consumibles y BOM. **Pruebas unitarias** con 3 casos de referencia calculados
   a mano (ver 12).
3. **Fase 3 – App de campo (móvil):** PWA instalable y sin conexión, asistente de levantamiento (fotos, croquis con el dedo o foto, notas por voz, medidas), elecciones manuales y visor 3D ligero. **Probar en un teléfono Android de gama media** además del simulador.
4. **Fase 4 – Cortes y cotización:** cutting stock, mano de obra, utilidad, snapshot de
   cotización.
5. **Fase 5 – Documentos:** PDFs cliente/instalador, planos SVG/PDF/DXF.
6. **Fase 6 – IA y extras:** importación de PDFs de proveedores con conciliación, lectura de
   croquis con IA, composición sobre foto, enlace de aceptación del cliente.
7. **Fase 7 – SaaS:** planes/suscripción cobrados con **Mercado Pago** (suscripciones / preapproval, webhooks de pago), onboarding, límites por plan.

---

## 12. Calidad y criterios de aceptación

- Casos de prueba de referencia (fixtures): pérgola adosada 4.0×3.0 m con 2 postes;
  6.0×4.0 m con 3 postes; libre 5.0×5.0 m con 4 postes. El motor debe reproducir los
  resultados de una hoja de cálculo de referencia con tolerancia ±2 %.
- Pruebas de propiedad: al aumentar el claro nunca disminuye el perfil requerido; la suma de
  piezas de la lista de cortes = piezas del BOM.
- Ningún número mágico en el código: todo parámetro vive en BD/config con valor por defecto
  documentado.
- Cada cotización es reproducible (versión del motor + entradas + snapshot de precios).
- Accesible (WCAG AA), **mobile-first** (teléfono en obra como pantalla principal), PDFs en tamaño carta.
- Pruebas end-to-end con Playwright en viewport de teléfono, incluyendo el modo sin conexión y la sincronización.
- README con instrucciones de instalación, variables de entorno y `seed` con datos demo.

---

## 13. Datos iniciales (seed)

Carga esta lista de materiales típica, todos en barras de **6.10 m** salvo que se indique
otra cosa (precios en la sección 7.3):

- PTR 6"x2" cal. 14 (marco, viga frontal, viga de fachada)
- PTR 6"x4" cal. 11 (viga frontal para claros largos)
- PTR 4"x4" cal. 14 (postes)
- PTR 4"x1½" cal. 14 (largueros alternativos)
- ZR300 / PR300 tubular 3"x1½" cal. 18 galvanizado (travesaños/largueros)
- PR400 tubular 4"x1½" cal. 18 (largueros)
- Placa A36 3/8" para placas base (25×25 cm)
- Ángulo / placa L A36 ¼" para apoyos en fachada
- Ancla de expansión ½"×4" y anclaje químico + varilla roscada ½"
- Lámina R-101 cal. 26 galvanizada y Pintro blanca, largos 10' a 20'
- Lambrín, deck, esquineros y accesorios: catálogo del proveedor de lambrín (sección 7.4b)
- Canalón y bajante (opcionales, a petición del cliente): plástico o lámina
- Electrodo E6011 3/32" (por kg)
- Primario anticorrosivo negro, esmalte, thinner
- Sellador de poliuretano / cinta butílica
- Pija autotaladrante con neopreno #12×1" y pija punta broca #8×¾"
- Discos de corte 14" y 4½"

Si falta información para algún cálculo, **no inventes**: deja el parámetro configurable,
usa el valor por defecto indicado aquí, márcalo como "supuesto" en la memoria de cálculo y
lista las dudas al final de tu respuesta.
