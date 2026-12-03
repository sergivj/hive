# HU-6 Confirmar la oferta antes de continuar a contratar

## Purpose

Como Visita particular sin sesión iniciada, que llega desde buscador, publicidad o email, quiero revisar un resumen de la oferta y continuar con la contratación o volver, para dé el paso con seguridad y sin perder nada si me arrepiento.

Origen HIVE: HU-6 Confirmar la oferta antes de continuar a contratar · caso de uso CU-1 Entender la propuesta y pulsar la llamada a la acción desde la primera pantalla · prioridad imprescindible · pantallas: contratar.

**Reglas de negocio:**

- RN-1: La contratación completa es un flujo que ya existe y queda fuera; la landing enlaza a él.
- RN-2: El resumen es provisional hasta que Comercial confirme los datos.
- RN-3: Salir de la contratación no pierde nada porque aún no se ha dado ningún dato.

**Datos:**

- Precio estimado para un hogar medio · importe · obligatorio · €/mes · ejemplo: Valor pendiente de Comercial
- Luz · texto · obligatorio · 0,000 €/kWh · duración · ejemplo: 0,129 €/kWh · precio fijo 12 meses
- Gas · texto · obligatorio · 0,000 €/kWh · duración · ejemplo: 0,069 €/kWh · precio fijo 12 meses
- Permanencia · texto · obligatorio · texto corto · ejemplo: Sin permanencia
- Válida hasta · fecha · obligatorio · dd/mm/aaaa o pendiente · ejemplo: Fecha pendiente de confirmar

**No funcionales:**

- Accesibilidad WCAG 2.2 AA: diálogo con foco controlado, estados anunciados, contraste.
- Resumen legible y botones accesibles a 320 px.

**Fuera del alcance de la historia:**

- Los pasos de contratación posteriores.
- Recoger datos personales en esta pantalla.
- Calcular el precio con el consumo real.

Pendiente al exportar: PA-4: destino y texto del botón., PA-2: precio estimado, vigencia y condiciones., Hallazgo: el resumen muestra precios con impuestos incluidos y valores distintos a la landing, que los muestra sin impuestos; hay que unificarlos., Hallazgo: esta pantalla no figura explícitamente en el alcance del brief; el PO debe confirmar que se mantiene.

## ADDED Requirements

### Requirement: HU-6.1 Reviso el resumen y continúo

Cuando pulso «Continuar con la contratación, el sistema SHALL garantizar que veo el aviso «Aquí empieza la contratación actual de Naturgy» y el prototipo no muestra más pasos.
Se ve en el prototipo: Sí.

#### Scenario: HU-6.1 Reviso el resumen y continúo (Camino feliz)

- **GIVEN** que he llegado desde «Contratar ahora»
- **WHEN** pulso «Continuar con la contratación
- **THEN** veo el aviso «Aquí empieza la contratación actual de Naturgy»
- **AND** el prototipo no muestra más pasos

### Requirement: HU-6.2 Veo el resumen de la oferta

Cuando la pantalla carga, el sistema SHALL garantizar que veo «Luz 0,129 €/kWh · precio fijo 12 meses» y «Gas 0,069 €/kWh · precio fijo 12 meses» y veo «Sin permanencia» y «Fecha pendiente de confirmar» y veo la etiqueta «Provisional: pendiente de Comercial» y veo el enlace «Ver condiciones de la oferta y privacidad».
Se ve en el prototipo: Sí.

#### Scenario: HU-6.2 Veo el resumen de la oferta (Camino feliz)

- **GIVEN** que la pantalla está en estado «Ideal»
- **WHEN** la pantalla carga
- **THEN** veo «Luz 0,129 €/kWh · precio fijo 12 meses» y «Gas 0,069 €/kWh · precio fijo 12 meses»
- **AND** veo «Sin permanencia» y «Fecha pendiente de confirmar»
- **AND** veo la etiqueta «Provisional: pendiente de Comercial»
- **AND** veo el enlace «Ver condiciones de la oferta y privacidad»

### Requirement: HU-6.3 No se puede abrir la contratación

Cuando entro en ella, el sistema SHALL garantizar que veo «No hemos podido abrir la contratación» y veo los botones «Volver a intentarlo» y «Volver a la oferta».
Se ve en el prototipo: Sí.

#### Scenario: HU-6.3 No se puede abrir la contratación (Error)

- **GIVEN** que la pantalla está en estado «Error»
- **WHEN** entro en ella
- **THEN** veo «No hemos podido abrir la contratación»
- **AND** veo los botones «Volver a intentarlo» y «Volver a la oferta»

### Requirement: HU-6.4 Salgo de la contratación

Cuando pulso «Salir de la contratación», el sistema SHALL garantizar que veo «¿Salir de la contratación?» con «Volverás a la página de la oferta. Aún no has dado ningún dato, así que no pierdes nada.» y veo los botones «Seguir aquí» y «Salir».
Se ve en el prototipo: Sí.

#### Scenario: HU-6.4 Salgo de la contratación (Camino feliz)

- **GIVEN** que estoy en la pantalla de revisión
- **WHEN** pulso «Salir de la contratación»
- **THEN** veo «¿Salir de la contratación?» con «Volverás a la página de la oferta. Aún no has dado ningún dato, así que no pierdes nada.»
- **AND** veo los botones «Seguir aquí» y «Salir»

### Requirement: HU-6.5 El diálogo de salida se maneja con teclado

Cuando pulso Tab y luego Escape, el sistema SHALL garantizar que el foco permanece dentro del diálogo y Escape lo cierra y el foco vuelve a «Salir de la contratación».
Se ve en el prototipo: Sí.

#### Scenario: HU-6.5 El diálogo de salida se maneja con teclado (Accesibilidad)

- **GIVEN** que el diálogo «¿Salir de la contratación?» está abierto y uso solo teclado
- **WHEN** pulso Tab y luego Escape
- **THEN** el foco permanece dentro del diálogo
- **AND** Escape lo cierra y el foco vuelve a «Salir de la contratación»

### Requirement: HU-6.6 Abro el flujo real de contratación

Cuando pulso «Continuar con la contratación» en producción, el sistema SHALL garantizar que no se puede comprobar el paso real en el prototipo.
Se ve en el prototipo: No.

#### Scenario: HU-6.6 Abro el flujo real de contratación (Límite)

- **GIVEN** que el destino y el texto del botón están pendientes (PA-4)
- **WHEN** pulso «Continuar con la contratación» en producción
- **THEN** no se puede comprobar el paso real en el prototipo
