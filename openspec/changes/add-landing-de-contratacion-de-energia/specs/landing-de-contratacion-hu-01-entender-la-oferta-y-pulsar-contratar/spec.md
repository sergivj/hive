# HU-1 Entender la oferta y pulsar Contratar ahora

## Purpose

Como Visita particular sin sesión iniciada, que llega desde buscador, publicidad o email, quiero entender qué me ofrece Naturgy en la primera pantalla y ver la llamada a la acción junto al titular, para pueda decidir en segundos si me interesa y dar el paso de contratar.

Origen HIVE: HU-1 Entender la oferta y pulsar Contratar ahora · caso de uso CU-1 Entender la propuesta y pulsar la llamada a la acción desde la primera pantalla · prioridad imprescindible · pantallas: landing.

**Reglas de negocio:**

- RN-1: La página es pública y no usa la carcasa ni la navegación del área privada.
- RN-2: Hay una sola llamada a la acción, con el mismo texto y el mismo destino en toda la página.
- RN-3: La página se publica en castellano.
- RN-4: Mientras Producto, Comercial y Legal no confirmen el contenido, la primera pantalla muestra el aviso «Contenido pendiente de validar».

**Datos:**

- Etiqueta de categoría · texto · obligatorio · texto corto · ejemplo: Luz y gas para particulares
- Titular · texto · obligatorio · una frase · ejemplo: Luz y gas para tu casa con Naturgy
- Propuesta de valor · texto · obligatorio · dos frases · ejemplo: El mismo precio de la energía durante 12 meses, sin permanencia y sin cortes de suministro al cambiarte.
- Aviso de contenido provisional · texto · obligatorio · etiqueta más párrafo · ejemplo: Provisional · Contenido pendiente de validar
- Texto de la llamada a la acción · texto · obligatorio · verbo más complemento · ejemplo: Contratar ahora

**No funcionales:**

- Accesibilidad WCAG 2.2 AA: contraste, foco visible, orden de tabulación, un único h1.
- Se ve bien desde 320 px de ancho, con el titular y el botón en la primera pantalla.
- El brief no fija umbral de tiempo de carga; queda pendiente.

**Fuera del alcance de la historia:**

- Variar el titular según el canal o la campaña de origen (PA-5 sin resolver).
- Cualquier paso del flujo de contratación posterior a la llamada a la acción.
- Versión en otros idiomas.

Pendiente al exportar: PA-1: qué se contrata exactamente., PA-3: línea base y objetivo de conversión., PA-4: destino y texto definitivo del botón., PA-5: canales y campañas a las que adaptar el mensaje., PA-6: validación del contenido por Comercial y Legal., PA-8: guía de marca.

## ADDED Requirements

### Requirement: HU-1.1 La propuesta y la llamada a la acción se ven sin hacer scroll

Cuando la página termina de cargar, el sistema SHALL garantizar que veo el titular «Luz y gas para tu casa con Naturgy» y veo el texto «El mismo precio de la energía durante 12 meses, sin permanencia y sin cortes de suministro al cambiarte.» y veo el botón «Contratar ahora» junto al titular, sin hacer scroll.
Se ve en el prototipo: Sí.

#### Scenario: HU-1.1 La propuesta y la llamada a la acción se ven sin hacer scroll (Camino feliz)

- **GIVEN** que abro la landing en un ancho de 1280 px sin sesión iniciada
- **WHEN** la página termina de cargar
- **THEN** veo el titular «Luz y gas para tu casa con Naturgy»
- **AND** veo el texto «El mismo precio de la energía durante 12 meses, sin permanencia y sin cortes de suministro al cambiarte.»
- **AND** veo el botón «Contratar ahora» junto al titular, sin hacer scroll

### Requirement: HU-1.2 La llamada a la acción lleva al siguiente paso

Cuando pulso «Contratar ahora», el sistema SHALL garantizar que se abre la pantalla «Contratar tu oferta de luz y gas».
Se ve en el prototipo: Sí.

#### Scenario: HU-1.2 La llamada a la acción lleva al siguiente paso (Camino feliz)

- **GIVEN** que estoy en la primera pantalla de la landing
- **WHEN** pulso «Contratar ahora»
- **THEN** se abre la pantalla «Contratar tu oferta de luz y gas»

### Requirement: HU-1.3 El contenido provisional se señala como tal

Cuando leo la primera pantalla, el sistema SHALL garantizar que veo la etiqueta «Provisional» y veo el aviso «Contenido pendiente de validar» con el texto sobre el producto, el precio, la vigencia, los beneficios y las preguntas frecuentes.
Se ve en el prototipo: Sí.

#### Scenario: HU-1.3 El contenido provisional se señala como tal (Límite)

- **GIVEN** que el contenido no está validado por Producto, Comercial y Legal
- **WHEN** leo la primera pantalla
- **THEN** veo la etiqueta «Provisional»
- **AND** veo el aviso «Contenido pendiente de validar» con el texto sobre el producto, el precio, la vigencia, los beneficios y las preguntas frecuentes

### Requirement: HU-1.4 La primera pantalla se maneja solo con teclado

Cuando pulso Tab desde el inicio de la página, el sistema SHALL garantizar que el foco llega a «Contratar ahora» con un indicador visible y pulsar Intro en el botón abre la pantalla de contratación y el contraste de texto del titular y del botón cumple WCAG 2.2 AA (4,5:1).
Se ve en el prototipo: Sí.

#### Scenario: HU-1.4 La primera pantalla se maneja solo con teclado (Accesibilidad)

- **GIVEN** que abro la landing y uso solo el teclado
- **WHEN** pulso Tab desde el inicio de la página
- **THEN** el foco llega a «Contratar ahora» con un indicador visible
- **AND** pulsar Intro en el botón abre la pantalla de contratación
- **AND** el contraste de texto del titular y del botón cumple WCAG 2.2 AA (4,5:1)

### Requirement: HU-1.5 El destino real de la llamada a la acción no se puede comprobar

Cuando pulso «Contratar ahora» en el prototipo, el sistema SHALL garantizar que el prototipo solo muestra la pantalla de revisión previa; el destino real no es comprobable.
Se ve en el prototipo: No.

#### Scenario: HU-1.5 El destino real de la llamada a la acción no se puede comprobar (Error)

- **GIVEN** que el destino final y el texto definitivo del botón están pendientes (PA-4)
- **WHEN** pulso «Contratar ahora» en el prototipo
- **THEN** el prototipo solo muestra la pantalla de revisión previa; el destino real no es comprobable
