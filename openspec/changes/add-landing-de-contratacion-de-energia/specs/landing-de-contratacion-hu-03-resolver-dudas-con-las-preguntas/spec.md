# HU-3 Resolver dudas con las preguntas frecuentes

## Purpose

Como Visita particular con dudas que le frenan la decisión, quiero encontrar la respuesta a mi duda sin salir de la página y volver a la llamada a la acción, para pueda decidirme a contratar.

Origen HIVE: HU-3 Resolver dudas con las preguntas frecuentes · caso de uso CU-3 Resolver dudas con las preguntas frecuentes antes de contratar · prioridad importante · pantallas: landing.

**Reglas de negocio:**

- RN-1: Las preguntas frecuentes están dentro de la misma página.
- RN-2: Las respuestas son provisionales hasta que las validen Comercial y Legal.
- RN-3: La llamada a la acción tras las preguntas mantiene el mismo destino que el resto.

**Datos:**

- Pregunta · texto · obligatorio · frase interrogativa · ejemplo: ¿Tengo permanencia?
- Respuesta · texto · obligatorio · una a tres frases · ejemplo: No. Puedes cambiar de tarifa o darte de baja cuando quieras, sin penalización.
- Enlace a privacidad · enlace · obligatorio · texto con destino · ejemplo: Leer la política de privacidad
- Cierre: título · texto · obligatorio · frase · ejemplo: Contrata tu luz y gas hoy
- Cierre: llamada a la acción · texto · obligatorio · verbo más complemento · ejemplo: Contratar ahora

**No funcionales:**

- Accesibilidad WCAG 2.2 AA: estructura de encabezados, contraste, foco visible.
- Lectura en una sola columna desde 320 px.
- El brief no fija requisitos de rendimiento.

**Fuera del alcance de la historia:**

- Buscador de preguntas o chat de atención.
- Preguntas según la campaña de origen.
- Medir qué pregunta se consulta más.

Pendiente al exportar: PA-6: preguntas y respuestas definitivas y quién las valida; la barrera de conversión sigue sin definir., PA-7: requisitos legales sobre la información de datos personales., Hallazgo: las respuestas sobre plazo de activación (15 a 21 días) y los datos exigidos no vienen del brief; hay que confirmarlos., Datos de contacto (teléfono y email): sistemas no nombrados en el brief.

## ADDED Requirements

### Requirement: HU-3.1 Encuentro la respuesta a mi duda

Cuando busco la pregunta «¿Tengo permanencia?», el sistema SHALL garantizar que veo la respuesta «No. Puedes cambiar de tarifa o darte de baja cuando quieras, sin penalización.» y sigo en la misma página.
Se ve en el prototipo: Sí.

#### Scenario: HU-3.1 Encuentro la respuesta a mi duda (Camino feliz)

- **GIVEN** que estoy en la sección «Preguntas frecuentes»
- **WHEN** busco la pregunta «¿Tengo permanencia?»
- **THEN** veo la respuesta «No. Puedes cambiar de tarifa o darte de baja cuando quieras, sin penalización.»
- **AND** sigo en la misma página

### Requirement: HU-3.2 Están las seis preguntas aprobadas

Cuando leo la lista, el sistema SHALL garantizar que veo seis preguntas: permanencia, sin luz o gas durante el cambio, cuánto tarda en activarse, qué necesito para contratar, impuestos y qué se hace con los datos.
Se ve en el prototipo: Sí.

#### Scenario: HU-3.2 Están las seis preguntas aprobadas (Límite)

- **GIVEN** que estoy en la sección «Preguntas frecuentes»
- **WHEN** leo la lista
- **THEN** veo seis preguntas: permanencia, sin luz o gas durante el cambio, cuánto tarda en activarse, qué necesito para contratar, impuestos y qué se hace con los datos

### Requirement: HU-3.3 Paso a la llamada a la acción tras resolver la duda

Cuando pulso «Contratar ahora» en el cierre «Contrata tu luz y gas hoy», el sistema SHALL garantizar que se abre la pantalla «Contratar tu oferta de luz y gas».
Se ve en el prototipo: Sí.

#### Scenario: HU-3.3 Paso a la llamada a la acción tras resolver la duda (Camino feliz)

- **GIVEN** que acabo de leer una respuesta
- **WHEN** pulso «Contratar ahora» en el cierre «Contrata tu luz y gas hoy»
- **THEN** se abre la pantalla «Contratar tu oferta de luz y gas»

### Requirement: HU-3.4 Acudo a la política de privacidad desde la duda sobre datos

Cuando pulso «Leer la política de privacidad», el sistema SHALL garantizar que se abre la pantalla «Condiciones de la oferta y privacidad».
Se ve en el prototipo: Sí.

#### Scenario: HU-3.4 Acudo a la política de privacidad desde la duda sobre datos (Camino feliz)

- **GIVEN** que he leído la respuesta de «¿Qué hacéis con mis datos?»
- **WHEN** pulso «Leer la política de privacidad»
- **THEN** se abre la pantalla «Condiciones de la oferta y privacidad»

### Requirement: HU-3.5 Recorro las preguntas con teclado y lector de pantalla

Cuando pulso Tab por la sección de preguntas, el sistema SHALL garantizar que cada pregunta se lee como encabezado seguido de su respuesta y el foco visible llega a «Leer la política de privacidad» y luego a «Contratar ahora».
Se ve en el prototipo: Sí.

#### Scenario: HU-3.5 Recorro las preguntas con teclado y lector de pantalla (Accesibilidad)

- **GIVEN** que uso solo el teclado
- **WHEN** pulso Tab por la sección de preguntas
- **THEN** cada pregunta se lee como encabezado seguido de su respuesta
- **AND** el foco visible llega a «Leer la política de privacidad» y luego a «Contratar ahora»

### Requirement: HU-3.6 La duda no está entre las preguntas

Cuando llego al final de la sección, el sistema SHALL garantizar que veo «¿Tienes dudas antes de contratar? Llámanos o escríbenos:» con «Llamar a Naturgy» y «Escribir un email a Naturgy».
Se ve en el prototipo: Sí.

#### Scenario: HU-3.6 La duda no está entre las preguntas (Error)

- **GIVEN** que mi duda no coincide con ninguna de las seis preguntas
- **WHEN** llego al final de la sección
- **THEN** veo «¿Tienes dudas antes de contratar? Llámanos o escríbenos:» con «Llamar a Naturgy» y «Escribir un email a Naturgy»
