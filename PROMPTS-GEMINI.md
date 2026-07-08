# Prompts maestros — Examen Productos y Servicios (Movimiento PV)

**Flujo:** genera cada imagen en Gemini o ChatGPT → descárgala → guárdala en
`img/` con el **nombre exacto** → avísame y reviso la integración final.

El HTML ya apunta a estos dos archivos; solo hay que sobrescribir los PNG
temporales que dicen "PENDIENTE".

Ambas fotos se muestran como **franja panorámica recortada al centro** dentro
del slide: por eso el prompt exige sujetos centrados verticalmente y aire
arriba/abajo — el recorte se come esas zonas sin perder lo importante.

---

## 1. `encuesta-sede.png` — Slide 04 · "Cómo lo investigamos" (v2 · referencia Duoc real)

Copia y pega tal cual:

```
Actúa como fotógrafo documental editorial especializado en educación superior.

Genera una fotografía horizontal 16:9, hiperrealista, estilo reportaje candid
(nada posado, nadie mira a cámara).

ESCENA: pasillo amplio de un instituto profesional moderno en Santiago de
Chile, hora de la tarde. Arquitectura característica: muros revestidos en
madera clara, cielo con listones de madera, ventanales grandes con luz
natural. Una estudiante de unos 20-22 años, estilo casual chileno (polerón,
jeans, zapatillas) y credencial estudiantil con lanyard al cuello, sostiene
una tablet y aplica una encuesta a un estudiante de unos 25 años que lleva
mochila y viene llegando del trabajo. Ella señala la pantalla; él responde
con gesto natural. Al fondo, 2-3 estudiantes caminando desenfocados y
señalética institucional amarilla fuera de foco.

COMPOSICIÓN: los dos sujetos en el tercio central de la imagen, centrados
verticalmente, con aire libre arriba y abajo (la imagen se usará recortada en
franja panorámica). Plano medio, ligero ángulo lateral.

CÁMARA Y LUZ: lente 35mm, f/2.8, profundidad de campo corta con fondo
suavemente desenfocado. Luz natural lateral, tonos cálidos por la madera.

PALETA: maderas claras cálidas, acentos amarillos sutiles (señalética,
lanyard) y toques verdes discretos en la ropa (armoniza con una presentación
en verde bosque y crema).

PROHIBIDO: texto legible, logos, marcas, miradas a cámara, aspecto de banco
de imágenes, manos o rostros deformes, marca de agua.
```

---

## 2. `tip-en-sala.png` — Slide 11 · "Lo probamos con estudiantes" (v2 · referencia Duoc real)

Copia y pega tal cual:

```
Actúa como fotógrafo documental editorial especializado en educación superior.

Genera una fotografía horizontal 16:9, hiperrealista, estilo reportaje candid
(nada posado, nadie mira a cámara).

ESCENA: sala de clases de un instituto profesional en Santiago de Chile,
jornada vespertina (noche afuera, sala iluminada con luz interior cálida).
Arquitectura característica: cielo con listones de madera y muros con paneles
de madera clara. Cinco o seis estudiantes adultos jóvenes y diversos (23-30
años: algunos con ropa de oficina recién llegados del trabajo, otros con
polerón o hoodie casual, alguno con credencial estudiantil con lanyard al
cuello) sentados en sus puestos hacen al mismo tiempo un estiramiento simple
de cuello y hombros sin levantarse, con sonrisas leves y naturales. Al fondo,
una pantalla de proyector encendida con una silueta simple de ejercicio (sin
texto legible) y un docente observando de pie, relajado.

COMPOSICIÓN: vista desde el costado trasero de la sala, plano general corto.
Los estudiantes ocupan la banda central de la imagen, centrados verticalmente,
con aire arriba y abajo (la imagen se usará recortada en franja panorámica).

CÁMARA Y LUZ: lente 35mm, f/2.8, luz interior cálida de sala mezclada con el
brillo frío del proyector, leve viñeteo natural, tono cinematográfico.

PALETA: maderas cálidas dominantes, acentos amarillos sutiles (lanyards,
señalética) y toques verdes discretos (armoniza con una presentación en verde
bosque, lima y crema).

PROHIBIDO: texto legible, logos, marcas, miradas a cámara, poses exageradas de
gimnasio, aspecto de banco de imágenes, manos o rostros deformes, marca de
agua.
```

---

## 🧍 Monitos 2D — 5 ilustraciones (slides 01, 03, 06, 07)

**Regla de oro:** los 5 prompts llevan el MISMO bloque de estilo y personaje
(copiado textual) para que salga el mismo monito en todas. Genera las 5 en la
misma conversación de Gemini/ChatGPT y, a partir de la segunda, agrega al
final: *"mismo personaje y mismo estilo exacto de la imagen anterior"*.

### 3. `monito-portada.png` — Slide 01 · Portada

```
Actúa como ilustrador senior de sistemas visuales de marca.

ESTILO: ilustración digital plana (flat design) moderna, vectorial, formas
geométricas simples y redondeadas, sin contornos duros, sombras mínimas de un
solo tono, textura de grano sutil. Paleta limitada: verde bosque #0B3D2E,
verde lima #C7F23E, crema #F6F3EA, terracota #DB8A5E y amarillo #FFC72C solo
para el lanyard.

PERSONAJE (mantener idéntico): joven estudiante chileno de unos 25 años, tez
trigueña, pelo oscuro corto, sonrisa leve; chaqueta deportiva verde bosque
con una franja vertical verde lima, polera crema debajo, jeans azul oscuro,
zapatillas blancas; credencial estudiantil con lanyard amarillo al cuello;
mochila terracota.

POSE: cuerpo completo, caminando relajado hacia adelante con la mochila al
hombro, actitud tranquila y con energía.

FORMATO: vertical 3:4, fondo transparente (PNG). Si no puedes generar fondo
transparente, usa fondo blanco liso. Sin texto, sin logos, sin marca de agua.
```

### 4. `monito-banca.png` — Slide 03 · Contexto (llega cansado del trabajo)

```
Actúa como ilustrador senior de sistemas visuales de marca.

ESTILO: ilustración digital plana (flat design) moderna, vectorial, formas
geométricas simples y redondeadas, sin contornos duros, sombras mínimas de un
solo tono, textura de grano sutil. Paleta limitada: verde bosque #0B3D2E,
verde lima #C7F23E, crema #F6F3EA, terracota #DB8A5E y amarillo #FFC72C solo
para el lanyard.

PERSONAJE (mantener idéntico): joven estudiante chileno de unos 25 años, tez
trigueña, pelo oscuro corto; chaqueta deportiva verde bosque con una franja
vertical verde lima, polera crema debajo, jeans azul oscuro, zapatillas
blancas; credencial estudiantil con lanyard amarillo al cuello.

POSE: sentado en una banca simple de madera, hombros caídos, expresión de
cansancio, la mochila terracota apoyada a su lado en la banca. Transmite
"recién salí del trabajo y estoy agotado, con poco tiempo antes de clases".

FORMATO: vertical 3:4, fondo transparente (PNG). Si no puedes generar fondo
transparente, usa fondo blanco liso. Sin texto, sin logos, sin marca de agua.
```

### 5. `monito-antes.png` — Slide 06 · Journey As-Is (izquierda, apagado)

```
Actúa como ilustrador senior de sistemas visuales de marca.

ESTILO: ilustración digital plana (flat design) moderna, vectorial, formas
geométricas simples y redondeadas, sin contornos duros, sombras mínimas de un
solo tono, textura de grano sutil.

PERSONAJE (mantener idéntico): joven estudiante chileno de unos 25 años, tez
trigueña, pelo oscuro corto; chaqueta deportiva con franja vertical, polera
debajo, jeans, zapatillas; credencial con lanyard al cuello; mochila.

VERSIÓN APAGADA: TODA la ilustración en escala de grises desaturada (sin
ningún color), como si al personaje se le hubiera ido la energía.

POSE: cuerpo completo, de pie, postura encorvada, brazos caídos, expresión
desanimada, mirada baja.

FORMATO: vertical 2:3, fondo transparente (PNG). Si no puedes generar fondo
transparente, usa fondo blanco liso. Sin texto, sin logos, sin marca de agua.
```

### 6. `monito-despues.png` — Slide 06 · Journey To-Be (derecha, activado)

```
Actúa como ilustrador senior de sistemas visuales de marca.

ESTILO: ilustración digital plana (flat design) moderna, vectorial, formas
geométricas simples y redondeadas, sin contornos duros, sombras mínimas de un
solo tono, textura de grano sutil. Paleta limitada: verde bosque #0B3D2E,
verde lima #C7F23E, crema #F6F3EA, terracota #DB8A5E y amarillo #FFC72C solo
para el lanyard.

PERSONAJE (mantener idéntico): joven estudiante chileno de unos 25 años, tez
trigueña, pelo oscuro corto; chaqueta deportiva verde bosque con una franja
vertical verde lima, polera crema debajo, jeans azul oscuro, zapatillas
blancas; credencial estudiantil con lanyard amarillo al cuello.

POSE: cuerpo completo, de pie con los dos brazos en alto celebrando, sonrisa
grande, rodeado de pequeñas líneas de energía color verde lima. Transmite
activación, ánimo y logro.

FORMATO: vertical 2:3, fondo transparente (PNG). Si no puedes generar fondo
transparente, usa fondo blanco liso. Sin texto, sin logos, sin marca de agua.
```

### 7. `monito-arquetipo.png` — Slide 07 · Arquetipo "Vespertino Multitarea"

```
Actúa como ilustrador senior de sistemas visuales de marca.

ESTILO: ilustración digital plana (flat design) moderna, vectorial, formas
geométricas simples y redondeadas, sin contornos duros, sombras mínimas de un
solo tono, textura de grano sutil. Paleta limitada: verde bosque #0B3D2E,
verde lima #C7F23E, crema #F6F3EA, terracota #DB8A5E y amarillo #FFC72C solo
para el lanyard.

PERSONAJE (mantener idéntico): joven estudiante chileno de unos 25 años, tez
trigueña, pelo oscuro corto; chaqueta deportiva verde bosque con una franja
vertical verde lima, polera crema debajo; credencial estudiantil con lanyard
amarillo al cuello.

POSE: retrato de busto (cabeza y hombros), mirando al frente con sonrisa leve
y expresión decidida, levemente girado en tres cuartos.

FORMATO: cuadrado 1:1, fondo transparente (PNG). Si no puedes generar fondo
transparente, usa fondo blanco liso. Sin texto, sin logos, sin marca de agua.
```

---

## ⛔ No tocar

- **Slide 08 · Lienzo Propuesta de Valor:** artefacto académico real de la EA3.
- **Slide 10 · "Actividad física integrada al recorrido":** los 3 prototipos
  actuales quedan tal cual (confirmado por Alejandro, 2026-07-08).

## Checklist — ✅ COMPLETO (2026-07-08)

- [x] `img/encuesta-sede.png` — integrada en slide 04 con encuadre ajustado
- [x] `img/tip-en-sala.png` — integrada en slide 11
- [x] `img/monito-portada.png` — fondo recortado, integrado en slide 01
- [x] `img/monito-banca.png` — fondo recortado, integrado en slide 03
- [x] `img/monito-antes.png` — fondo recortado, integrado en slide 06
- [x] `img/monito-despues.png` — fondo recortado, integrado en slide 06
- [x] `img/monito-arquetipo.png` — fondo recortado, integrado en slide 07

Las 7 imágenes Gemini están integradas y verificadas en navegador. Los SVG
originales de los monitos fueron reemplazados por las ilustraciones.
