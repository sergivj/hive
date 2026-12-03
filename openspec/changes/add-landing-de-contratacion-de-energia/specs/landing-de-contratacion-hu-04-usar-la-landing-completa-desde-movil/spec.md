# HU-4 Usar la landing completa desde móvil de 320 px

## Purpose

Como Visita particular que accede desde móvil, quiero recorrer la propuesta, el precio y las preguntas en una sola columna y pulsar la llamada a la acción sin zoom ni scroll horizontal, para pueda contratar desde mi teléfono.

Origen HIVE: HU-4 Usar la landing completa desde móvil de 320 px · caso de uso CU-4 Consultar la landing desde móvil en pantalla pequeña y contratar · prioridad importante · pantallas: landing, condiciones-y-privacidad, contratar.

**Reglas de negocio:**

- RN-1: El diseño es adaptable desde 320 px de ancho.
- RN-2: El diseño parte del ancho pequeño.

**Datos:**

- Ancho de pantalla · número · obligatorio · píxeles · ejemplo: 320
- Texto de la llamada a la acción · texto · obligatorio · verbo más complemento · ejemplo: Contratar ahora

**No funcionales:**

- Anchos: 320 px como mínimo, sin scroll horizontal.
- Accesibilidad WCAG 2.2 AA, incluido el reflujo.
- Tiempo de carga en móvil: pendiente de umbral; no se fija.

**Fuera del alcance de la historia:**

- Aplicación móvil nativa.
- Optimización de imágenes por dispositivo.
- Medición real de carga en redes móviles.

Pendiente al exportar: Métrica de tiempo de carga en móvil sin umbral., PA-8: guía de marca.

## ADDED Requirements

### Requirement: HU-4.1 La primera pantalla cabe a 320 px

Cuando la página termina de cargar, el sistema SHALL garantizar que veo el titular y el botón «Contratar ahora y no hay scroll horizontal.
Se ve en el prototipo: Sí.

#### Scenario: HU-4.1 La primera pantalla cabe a 320 px (Responsive)

- **GIVEN** que abro la landing en 320 px de ancho
- **WHEN** la página termina de cargar
- **THEN** veo el titular y el botón «Contratar ahora
- **AND** no hay scroll horizontal

### Requirement: HU-4.2 Recorro las secciones en una sola columna

Cuando hago scroll de arriba abajo, el sistema SHALL garantizar que beneficios, oferta, preguntas frecuentes y cierre aparecen en una sola columna y ningún texto queda cortado y no hay scroll horizontal.
Se ve en el prototipo: Sí.

#### Scenario: HU-4.2 Recorro las secciones en una sola columna (Responsive)

- **GIVEN** que estoy en la landing a 320 px
- **WHEN** hago scroll de arriba abajo
- **THEN** beneficios, oferta, preguntas frecuentes y cierre aparecen en una sola columna
- **AND** ningún texto queda cortado y no hay scroll horizontal

### Requirement: HU-4.3 Pulso la llamada a la acción sin zoom

Cuando pulso «Contratar ahora» con el dedo, el sistema SHALL garantizar que el botón tiene al menos 24 x 24 px de área de pulsación (WCAG 2.2 AA) y se abre la pantalla de contratación sin zoom.
Se ve en el prototipo: Sí.

#### Scenario: HU-4.3 Pulso la llamada a la acción sin zoom (Camino feliz)

- **GIVEN** que estoy a 320 px en cualquier sección de la landing
- **WHEN** pulso «Contratar ahora» con el dedo
- **THEN** el botón tiene al menos 24 x 24 px de área de pulsación (WCAG 2.2 AA)
- **AND** se abre la pantalla de contratación sin zoom

### Requirement: HU-4.4 Los estados de error caben a 320 px

Cuando veo el mensaje, el sistema SHALL garantizar que el texto «No hemos podido cargar el precio de la oferta» y los botones se muestran completos sin scroll horizontal.
Se ve en el prototipo: Sí.

#### Scenario: HU-4.4 Los estados de error caben a 320 px (Error)

- **GIVEN** que el bloque de oferta está en «Error» a 320 px
- **WHEN** veo el mensaje
- **THEN** el texto «No hemos podido cargar el precio de la oferta» y los botones se muestran completos sin scroll horizontal

### Requirement: HU-4.5 Amplío el texto al 200 %

Cuando recorro la landing, el sistema SHALL garantizar que el contenido sigue legible y los botones no se solapan con el texto.
Se ve en el prototipo: Sí.

#### Scenario: HU-4.5 Amplío el texto al 200 % (Accesibilidad)

- **GIVEN** que he ampliado el texto al 200 % en 320 px
- **WHEN** recorro la landing
- **THEN** el contenido sigue legible y los botones no se solapan con el texto

### Requirement: HU-4.6 Tiempo de carga en móvil

Cuando se mide la carga en móvil, el sistema SHALL garantizar que no hay umbral que verificar hasta que se defina.
Se ve en el prototipo: No.

#### Scenario: HU-4.6 Tiempo de carga en móvil (Límite)

- **GIVEN** que el umbral en segundos está pendiente
- **WHEN** se mide la carga en móvil
- **THEN** no hay umbral que verificar hasta que se defina
