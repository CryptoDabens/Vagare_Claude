# Prompt para Codex — SaaS "Cotizador de Pérgolas Metálicas"

> Copia todo lo que está debajo de la línea en Codex. Los valores marcados con `⚙️` son
> **parámetros por defecto editables** (no constantes en el código). Los marcados con `❓`
> están pendientes de confirmar con el negocio.

---

## 0. Rol y objetivo

Actúa como un equipo senior (arquitecto de software full-stack + ingeniero estructural en
acero ligero + diseñador de producto). Construye un **SaaS multi-tenant** para **instaladores
de pérgolas metálicas en México** que:

1. Recibe un croquis a mano alzada con cotas + fotos del área.
2. Genera un modelo paramétrico de la pérgola, lo **pre-dimensiona estructuralmente** con
   perfiles comerciales mexicanos y calcula la **lista completa de materiales (BOM)**,
   consumibles y mano de obra.
3. Optimiza los **cortes** de las piezas sobre las longitudes comerciales (6.10 m, etc.).
4. Cotiza con los **precios vigentes del proveedor**, guarda historial de precios y genera:
   - **Para el cliente final:** PDF de cotización con renders 3D, conceptos y total.
   - **Para el instalador:** BOM, plano acotado, render, lista/diagrama de cortes, hoja de
     instrucciones para el taller y la obra.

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
2. **Travesaños/correas** (ZR 3"x1½" ⚙️ o Monten) que reciben la lámina.
3. **Largueros/vigas secundarias** de PTR.
4. **Lambrín PVC exterior imitación madera** por la cara inferior (plafón), fijado con pijas a
   la estructura (directo a correas o a bastidor de canal/omega ⚙️).
5. Opcional: canalón/bajante pluvial, tapajuntas (flashing) contra la fachada, remates.

Entradas geométricas mínimas: largo a lo largo de la fachada (L), vuelo/proyección (P),
altura en fachada (H1), altura libre al frente (H2) o pendiente %, número y posición de postes,
y para cada apoyo en fachada: **tipo de sustrato** (concreto, block hueco, block relleno,
tabique, estructura metálica existente, madera) y obstáculos (ventanas, bajantes, etc.).

---

## 3. Módulo de captura del proyecto

1. **Alta de proyecto/cliente:** nombre, dirección, ciudad/estado (para viento), contacto.
2. **Carga de croquis** (foto/escaneo/PDF) y **fotos del área** (varias).
3. **Digitalización del croquis** — dos caminos:
   - *Manual guiado (obligatorio):* formulario + editor 2D en planta donde el usuario dibuja
     el rectángulo/polígono, marca la fachada, coloca postes y escribe las cotas.
   - *Asistido por IA (opcional):* extrae cotas del croquis y propone la geometría; el usuario
     confirma o corrige cada cota. Marca visualmente lo inferido vs. lo confirmado.
4. **Validaciones:** cotas incoherentes, claros mayores a los máximos del catálogo,
   pendiente menor al mínimo de la lámina, alturas libres < 2.20 m ⚙️, etc.
5. Vista 3D en vivo que se actualiza al cambiar cualquier parámetro.

---

## 4. Motor estructural (pre-dimensionamiento) — `packages/engine`

> **Aviso obligatorio en UI y PDFs:** "Pre-dimensionamiento orientativo. No sustituye el
> cálculo y la firma de un ingeniero estructural / DRO cuando la normativa local lo exija."

### 4.1 Normativa de referencia
- Cargas y combinaciones: **NTC-2023 Criterios y Acciones** (CDMX) como base ⚙️.
- Viento: **Manual de Diseño de Obras Civiles CFE — Diseño por Viento (2020)**; velocidad
  regional por ciudad/estado (tabla editable precargada), categoría de terreno, factor de
  topografía. Considerar **succión (levantamiento)** en cubiertas aisladas/adosadas.
- Acero: **AISC 360 (LRFD)** / NTC Estructuras de Acero. PTR **ASTM A500 Gr. B**
  (Fy = 3,235 kg/cm² ≈ 46 ksi ⚙️ para rectangular; 3,515 kg/cm² si el proveedor certifica
  50 ksi); placas y ángulos **ASTM A36** (Fy = 2,530 kg/cm²); perfiles ZR/Monten
  **ASTM A653 / A1011** (Fy según catálogo del fabricante ⚙️).

### 4.2 Cargas por defecto ⚙️ (todas editables por tenant y por proyecto)
| Carga | Valor por defecto |
|---|---|
| Lámina R-101 cal. 26 | 4.5 kg/m² |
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
- **Lámina R-101 Pintro:** cal. 24, 26, 28 — ancho total y efectivo ⚙️ (≈ 1.00 m efectivo),
  largos comerciales o a medida.
- **Lambrín PVC exterior:** ancho y largo por pieza ⚙️ ❓ (p. ej. 16–20 cm × 2.90/5.80 m).

Para cada perfil: dimensiones, espesor, peso kg/m, área, Ix, Iy, Sx, Sy, rx, ry, perímetro
exterior (para pintura), **longitud comercial** (6.10 m ⚙️, 12.20 m opcional) y Fy.
Las propiedades geométricas se calculan con fórmulas de sección de pared delgada y se
validan contra tablas del fabricante (dejar campo para sobreescribir con valores oficiales).

---

## 5. Cálculo de consumibles y accesorios (todas las tasas son ⚙️ por tenant)

| Concepto | Regla de cálculo por defecto |
|---|---|
| **Electrodo E6013 1/8"** | kg = longitud total de soldadura (m) × kg depositado/m según tamaño de filete (3/16" ≈ 0.11 kg/m) ÷ eficiencia de depósito (0.60) × (1 + desperdicio 10 %). Convertir a piezas (≈ 30 varillas/kg) y a cajas/kg de venta. |
| **Primario anticorrosivo negro** | Área = Σ (perímetro del perfil × longitud) + placas (2 caras) → litros = área × manos (2) ÷ rendimiento (9 m²/L) × 1.15 desperdicio. Redondear a presentaciones (1 L, 4 L, 19 L). Incluir thinner (≈ 15–20 % del volumen). |
| **Esmalte de acabado** (opcional) | Igual que primario, color seleccionable. |
| **Sellador entre láminas** | Metros = nº de traslapes laterales × largo de lámina + traslapes de cabecera + tapajuntas contra fachada. Cartuchos de 300 ml rinden ≈ 6 m lineales (cordón 6 mm) ⚙️; alternativa cinta butílica por rollo. |
| **Pijas para lámina** | Autotaladrante #12/#14 × 1" (o 1½" en ZR) con arandela de neopreno. Por cada correa: 1 pija cada 2 valles ⚙️ (≈ 5 por lámina por correa) + costura de traslape a cada 50 cm ⚙️. +5 % desperdicio. |
| **Pijas para lambrín PVC** | Pija punta broca #8 × ½"–¾" cada 40 cm ⚙️ en cada apoyo del panel; nº de apoyos = según separación de correas/bastidor. |
| **Lambrín PVC** | Área de plafón ÷ (ancho útil × largo) con optimización de cortes (sección 6); + perfiles de remate/esquinero perimetrales (m lineales ÷ largo por pieza). |
| **Anclas** | Por placa base y placa L según cálculo (expansión tipo cuña o anclaje químico + varilla roscada, tuercas, rondanas). Cartuchos de epóxico según nº de barrenos y volumen por barreno. |
| **Discos de corte / desbaste, brocas** | Tasa por nº de cortes y nº de barrenos ⚙️. |
| **Concreto para dados** (si aplica) | m³ por dado ⚙️. |
| **Canalón y bajante** (opcional) | m lineales + piezas especiales. |

---

## 6. Optimización y listas de corte

- Problema de **corte unidimensional (cutting stock)** por perfil: piezas requeridas
  (con tolerancia de corte/kerf 3 mm ⚙️ y cortes a inglete si aplica) sobre barras de
  longitud comercial.
- Algoritmo: First-Fit Decreasing como base + mejora (búsqueda local o ILP con
  `glpk.js`/`highs-js` cuando el nº de piezas lo permita). Reportar % de aprovechamiento y
  **sobrantes reutilizables** (≥ 50 cm ⚙️), opción de registrar inventario de retazos del
  tenant y usarlos primero.
- Para lámina R-101: calcular nº de hojas por ancho efectivo y largo (a medida o comercial),
  respetando traslape de cabecera ⚙️ 20 cm si se empalma.
- Para lambrín PVC: corte 1D por pieza, considerando sentido de colocación elegido.
- **Salida para taller:** por cada barra: diagrama a escala con la secuencia de cortes, cota
  de cada pieza, ángulo de corte, **etiqueta de pieza** (p. ej. `LG-03` = larguero 3) que
  coincide con el plano y el modelo 3D, y checklist de marcado.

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
1. Subir PDF (o Excel/CSV) del proveedor.
2. Extraer texto/tablas (pdf.js / pdfplumber en un worker). Si es escaneado → OCR.
3. Estructurar con LLM a `{clave, descripcion, unidad, precio}`.
4. **Pantalla de conciliación:** emparejar cada renglón con un `material` existente
   (sugerencias por similitud; recordar emparejamientos previos del proveedor), mostrar
   variación % vs. precio anterior y resaltar variaciones > 15 % ⚙️.
5. Publicar → crea registros en `price_history`.
- Edición manual de precios en tabla tipo hoja de cálculo, también con historial.

### 7.3 Consultas
- Precio de un material en una fecha dada; gráfica de evolución por material/proveedor.
- Comparativo entre proveedores (más barato vigente).
- "Re-cotizar" un proyecto antiguo con precios actuales y mostrar la diferencia.
- Selección de proveedor por línea en la cotización (default: más barato vigente ⚙️).

---

## 8. Mano de obra, indirectos y utilidad

Configurable por tenant (y sobreescribible por proyecto):
- Modo A: **por cuadrilla-día** (oficial soldador, ayudante, pintor) × rendimientos
  (m² de pérgola por día ⚙️, kg de acero por día ⚙️, m² de lambrín por día ⚙️,
  m² de lámina por día ⚙️).
- Modo B: **destajo** por concepto (precio por m², por pieza, por poste).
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
4. Listas y diagramas de corte por barra.
5. Instrucciones de armado paso a paso (secuencia de obra) y checklist de calidad.
6. Memoria de cálculo simplificada.

---

## 11. Plan por fases

1. **Fase 1 – Fundaciones:** monorepo, auth, multi-tenant con RLS, catálogo de perfiles,
   CRUD de materiales/proveedores, captura manual de precios con historial.
2. **Fase 2 – Motor:** `packages/engine` con geometría paramétrica, cargas, revisión de
   elementos, consumibles y BOM. **Pruebas unitarias** con 3 casos de referencia calculados
   a mano (ver 12).
3. **Fase 3 – Captura y 3D:** formulario/editor 2D, visor 3D en vivo, carga de croquis y fotos.
4. **Fase 4 – Cortes y cotización:** cutting stock, mano de obra, utilidad, snapshot de
   cotización.
5. **Fase 5 – Documentos:** PDFs cliente/instalador, planos SVG/PDF/DXF.
6. **Fase 6 – IA y extras:** importación de PDFs de proveedores con conciliación, lectura de
   croquis con IA, composición sobre foto, enlace de aceptación del cliente.
7. **Fase 7 – SaaS:** planes/suscripción (Stripe o Mercado Pago), onboarding, límites por plan.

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
- Accesible (WCAG AA), responsivo (uso en tablet en obra), PDFs en tamaño carta.
- README con instrucciones de instalación, variables de entorno y `seed` con datos demo.

---

## 13. Datos iniciales (seed)

Carga esta lista de materiales típica (completa/ajusta con la lista del cliente ❓):

- PTR 6"x2" cal. 14 (viga frontal / viga de fachada)
- PTR 4"x4" cal. 14 (postes)
- PTR 4"x2" cal. 14 (largueros)
- ZR 3"x1½" cal. 14 (travesaños/correas)
- Placa A36 3/8" para placas base (25×25 cm)
- Ángulo / placa L A36 ¼" para apoyos en fachada
- Ancla de expansión ½"×4" y anclaje químico + varilla roscada ½"
- Lámina R-101 Pintro cal. 26 (color a elegir)
- Lambrín PVC exterior imitación madera + remates
- Electrodo E6013 1/8"
- Primario anticorrosivo negro, esmalte, thinner
- Sellador de poliuretano / cinta butílica
- Pija autotaladrante con neopreno #12×1" y pija punta broca #8×¾"
- Discos de corte 14" y 4½"

Si falta información para algún cálculo, **no inventes**: deja el parámetro configurable,
usa el valor por defecto indicado aquí, márcalo como "supuesto" en la memoria de cálculo y
lista las dudas al final de tu respuesta.
