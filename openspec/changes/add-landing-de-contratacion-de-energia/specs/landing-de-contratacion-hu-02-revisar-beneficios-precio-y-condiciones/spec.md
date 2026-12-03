# HU-2 Revisar beneficios, precio y condiciones de la oferta

## Purpose

Como Visita particular que compara ofertas de energía antes de decidir, quiero ver qué gano con la oferta, cuánto cuesta y bajo qué condiciones, para pueda decidir si contrato y pulse la misma llamada a la acción junto al precio.

Origen HIVE: HU-2 Revisar beneficios, precio y condiciones de la oferta · caso de uso CU-2 Comparar y decidir revisando beneficios y precio u oferta con condiciones · prioridad imprescindible · pantallas: landing.

**Reglas de negocio:**

- RN-1: Las condiciones de la oferta son visibles en la propia sección de precio u oferta.
- RN-2: La llamada a la acción se repite junto al precio con el mismo texto y destino que en la primera pantalla.
- RN-3: Los precios y condiciones mostrados son provisionales hasta que Comercial los confirme.
- RN-4: Si el bloque de oferta no carga, se informa de ello y se ofrece reintentar o contratar igualmente.

**Datos:**

- Beneficio: título · texto · obligatorio · texto corto · ejemplo: Precio fijo 12 meses
- Beneficio: descripción · texto · obligatorio · una o dos frases · ejemplo: Pagas lo mismo por cada kWh de luz y de gas durante todo el año, sin revisiones a mitad de contrato.
- Nombre de la oferta · texto · obligatorio · texto corto · ejemplo: Tarifa Hogar Luz y Gas
- Vigencia · fecha · obligatorio · dd/mm/aaaa · ejemplo: Hasta el 31/03/2027
- Destinatarios · texto · obligatorio · frase · ejemplo: Para viviendas con potencia contratada de hasta 10 kW
- Potencia (luz) · importe · obligatorio · 0,000 €/kW y día · ejemplo: 0,098 €/kW y día
- Término fijo (gas) · importe · obligatorio · 0,00 €/día · ejemplo: 0,12 €/día
- Duración del precio · texto · obligatorio · número y unidad · ejemplo: 12 meses
- Precio de la energía (luz y gas) · importe · obligatorio · €/kWh · ejemplo: El prototipo muestra la unidad €/kWh sin valor; el valor está pendiente
- Nota fiscal · texto · obligatorio · frase · ejemplo: Precios sin impuestos.

**No funcionales:**

- Accesibilidad WCAG 2.2 AA: estados cargando y error anunciados, foco visible, contraste.
- Una sola columna con precios y condiciones legibles a 320 px, sin scroll horizontal.
- El brief no menciona rendimiento ni seguridad para este bloque.

**Fuera del alcance de la historia:**

- Comparador o simulador de tarifas personalizado.
- Cálculo del precio según el consumo de la visita.
- Ofertas distintas o varias tarifas a la vez.

Pendiente al exportar: PA-1: qué se contrata y si hay una única oferta., PA-2: precio, condiciones y vigencia definitivos; falta el valor de €/kWh de luz y gas., PA-6: beneficios validados por Comercial y Legal., Hallazgo: la landing indica «Los precios no incluyen IVA» y la pantalla de contratación «Impuestos incluidos»; hay que unificar., Hallazgo: la landing indica vigencia «31/03/2027» y la pantalla de contratación «Fecha pendiente de confirmar».

**Le falta para estar preparada:**

- no es pequeña (INVEST S): Partir por pasos del flujo: (a) sección de beneficios; (b) bloque de oferta con condiciones en estado cargado; (c) estados cargando y error del bloque con reintento.

## ADDED Requirements

### Requirement: HU-2.1 Veo los beneficios al bajar tras la primera pantalla

Cuando hago scroll hasta «Por qué cambiarte a Naturgy», el sistema SHALL garantizar que veo tres beneficios: «Precio fijo 12 meses», «Sin permanencia» y «Sin cortes ni obras» y cada beneficio tiene su descripción.
Se ve en el prototipo: Sí.

#### Scenario: HU-2.1 Veo los beneficios al bajar tras la primera pantalla (Camino feliz)

- **GIVEN** que estoy en la landing con la oferta cargada
- **WHEN** hago scroll hasta «Por qué cambiarte a Naturgy»
- **THEN** veo tres beneficios: «Precio fijo 12 meses», «Sin permanencia» y «Sin cortes ni obras»
- **AND** cada beneficio tiene su descripción

### Requirement: HU-2.2 Veo el precio y las condiciones con la oferta cargada

Cuando llego a ese bloque, el sistema SHALL garantizar que veo «Tarifa Hogar Luz y Gas» y «Hasta el 31/03/2027» y veo «0,098 €/kW y día» de potencia y «0,12 €/día» de término fijo de gas y veo «Precios sin impuestos.» y la condición «Los precios no incluyen IVA (21 %) ni el impuesto eléctrico.» y veo el enlace «Ver condiciones completas de la oferta».
Se ve en el prototipo: Sí.

#### Scenario: HU-2.2 Veo el precio y las condiciones con la oferta cargada (Camino feliz)

- **GIVEN** que el bloque «Tu oferta de luz y gas» está en estado «Oferta cargada»
- **WHEN** llego a ese bloque
- **THEN** veo «Tarifa Hogar Luz y Gas» y «Hasta el 31/03/2027»
- **AND** veo «0,098 €/kW y día» de potencia y «0,12 €/día» de término fijo de gas
- **AND** veo «Precios sin impuestos.» y la condición «Los precios no incluyen IVA (21 %) ni el impuesto eléctrico.»
- **AND** veo el enlace «Ver condiciones completas de la oferta»

### Requirement: HU-2.3 Pulso la llamada a la acción repetida junto a la oferta

Cuando pulso «Contratar ahora» junto al precio, el sistema SHALL garantizar que se abre la pantalla «Contratar tu oferta de luz y gas».
Se ve en el prototipo: Sí.

#### Scenario: HU-2.3 Pulso la llamada a la acción repetida junto a la oferta (Camino feliz)

- **GIVEN** que estoy viendo el bloque de oferta cargada
- **WHEN** pulso «Contratar ahora» junto al precio
- **THEN** se abre la pantalla «Contratar tu oferta de luz y gas»

### Requirement: HU-2.4 El bloque de oferta no carga

Cuando llego a él, el sistema SHALL garantizar que veo «No hemos podido cargar el precio de la oferta» y veo «Comprueba tu conexión y vuelve a intentarlo. También puedes contratar ya: verás el precio y las condiciones antes de firmar.» y veo los botones «Volver a intentarlo» y «Contratar ahora».
Se ve en el prototipo: Sí.

#### Scenario: HU-2.4 El bloque de oferta no carga (Error)

- **GIVEN** que el bloque de oferta está en estado «Error»
- **WHEN** llego a él
- **THEN** veo «No hemos podido cargar el precio de la oferta»
- **AND** veo «Comprueba tu conexión y vuelve a intentarlo. También puedes contratar ya: verás el precio y las condiciones antes de firmar.»
- **AND** veo los botones «Volver a intentarlo» y «Contratar ahora»

### Requirement: HU-2.5 Reintento tras el error

Cuando pulso «Volver a intentarlo», el sistema SHALL garantizar que veo «Cargando condiciones de la oferta» y después el bloque pasa a «Oferta cargada».
Se ve en el prototipo: Sí.

#### Scenario: HU-2.5 Reintento tras el error (Límite)

- **GIVEN** que veo «No hemos podido cargar el precio de la oferta»
- **WHEN** pulso «Volver a intentarlo»
- **THEN** veo «Cargando condiciones de la oferta»
- **AND** después el bloque pasa a «Oferta cargada»

### Requirement: HU-2.6 El error se anuncia y se maneja con teclado

Cuando aparece el mensaje de error, el sistema SHALL garantizar que el lector de pantalla anuncia «No hemos podido cargar el precio de la oferta» y «Volver a intentarlo» se alcanza con Tab y se activa con Intro.
Se ve en el prototipo: Sí.

#### Scenario: HU-2.6 El error se anuncia y se maneja con teclado (Accesibilidad)

- **GIVEN** que el bloque de oferta pasa a estado de error y uso lector de pantalla y teclado
- **WHEN** aparece el mensaje de error
- **THEN** el lector de pantalla anuncia «No hemos podido cargar el precio de la oferta»
- **AND** «Volver a intentarlo» se alcanza con Tab y se activa con Intro
