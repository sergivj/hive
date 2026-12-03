# HU-5 Revisar condiciones, privacidad y cookies

## Purpose

Como Visita particular que quiere conocer las condiciones legales antes de contratar, quiero consultar las condiciones de la oferta y cómo se tratan mis datos y volver a la oferta, para gane confianza antes de pulsar la llamada a la acción.

Origen HIVE: HU-5 Revisar condiciones, privacidad y cookies · caso de uso CU-5 Revisar información legal y de privacidad antes de dar el paso · prioridad deseable · pantallas: condiciones-y-privacidad, landing.

**Reglas de negocio:**

- RN-1: Los textos legales y las condiciones los aporta Naturgy; mientras Legal no los valide, se marcan como provisionales.
- RN-2: Los datos sin definir se muestran como «Pendiente» y no se inventan.
- RN-3: Desde esta pantalla se puede volver a la oferta y contratar con la misma llamada a la acción.

**Datos:**

- Qué contratas · texto · obligatorio · frase · ejemplo: Suministro de luz y gas para tu vivienda
- Quién puede contratar · texto · obligatorio · frase · ejemplo: Particulares con vivienda en España
- Precio y descuentos · texto · obligatorio · texto o «Pendiente» · ejemplo: Pendiente de Comercial
- Vigencia de la oferta · fecha · dd/mm/aaaa o «Pendiente» · ejemplo: Pendiente
- Permanencia · texto · texto o «Pendiente» · ejemplo: Pendiente
- Responsable del tratamiento · texto · obligatorio · nombre o «Pendiente de Legal» · ejemplo: Pendiente de Legal
- Fecha de actualización · fecha · dd/mm/aaaa o «pendiente» · ejemplo: Fecha de actualización pendiente

**No funcionales:**

- Accesibilidad WCAG 2.2 AA: contraste, foco visible, encabezados.
- Una columna legible desde 320 px.
- El brief menciona protección de datos y cookies solo como pregunta abierta (PA-7); no se fijan requisitos.

**Fuera del alcance de la historia:**

- Banner o panel de consentimiento de cookies con sus ajustes.
- Ejercicio real de derechos de protección de datos.
- Redactar los textos legales.

Pendiente al exportar: PA-7: requisitos legales, cookies y protección de datos., PA-2: precio, vigencia y permanencia., Hallazgo: los 14 días de desistimiento y el envío del resumen por email no vienen del brief; Legal debe confirmarlos., Hallazgo: la landing enlaza a esta pantalla desde pie de página y oferta; falta fijar destinos para «Aviso legal» y «Accesibilidad».

## ADDED Requirements

### Requirement: HU-5.1 Abro las condiciones desde la oferta

Cuando pulso «Ver condiciones completas de la oferta», el sistema SHALL garantizar que se abre «Condiciones de la oferta y privacidad» y veo las secciones «Condiciones de la oferta», «Información precontractual», «Protección de datos» y «Cookies».
Se ve en el prototipo: Sí.

#### Scenario: HU-5.1 Abro las condiciones desde la oferta (Camino feliz)

- **GIVEN** que estoy en la landing con la oferta cargada
- **WHEN** pulso «Ver condiciones completas de la oferta»
- **THEN** se abre «Condiciones de la oferta y privacidad»
- **AND** veo las secciones «Condiciones de la oferta», «Información precontractual», «Protección de datos» y «Cookies»

### Requirement: HU-5.2 Los datos sin definir se muestran como pendientes

Cuando leo «Precio y descuentos» y «Responsable del tratamiento», el sistema SHALL garantizar que veo «Pendiente de Comercial» y «Pendiente de Legal» y veo el aviso «Textos provisionales» y la etiqueta «Pendiente de validar por Legal».
Se ve en el prototipo: Sí.

#### Scenario: HU-5.2 Los datos sin definir se muestran como pendientes (Límite)

- **GIVEN** que estoy en estado «Con contenido»
- **WHEN** leo «Precio y descuentos» y «Responsable del tratamiento»
- **THEN** veo «Pendiente de Comercial» y «Pendiente de Legal»
- **AND** veo el aviso «Textos provisionales» y la etiqueta «Pendiente de validar por Legal»

### Requirement: HU-5.3 Vuelvo a la oferta y contrato

Cuando pulso «Volver a la oferta», el sistema SHALL garantizar que regreso a la landing en la sección de la oferta y sigo viendo «Contratar ahora».
Se ve en el prototipo: Sí.

#### Scenario: HU-5.3 Vuelvo a la oferta y contrato (Camino feliz)

- **GIVEN** que he leído las condiciones
- **WHEN** pulso «Volver a la oferta»
- **THEN** regreso a la landing en la sección de la oferta
- **AND** sigo viendo «Contratar ahora»

### Requirement: HU-5.4 Las condiciones no cargan

Cuando entro en ella, el sistema SHALL garantizar que veo «No hemos podido cargar las condiciones» y veo «Revisa tu conexión y vuelve a intentarlo. La oferta sigue disponible.» y veo el botón «Volver a intentarlo».
Se ve en el prototipo: Sí.

#### Scenario: HU-5.4 Las condiciones no cargan (Error)

- **GIVEN** que la pantalla está en estado «Error»
- **WHEN** entro en ella
- **THEN** veo «No hemos podido cargar las condiciones»
- **AND** veo «Revisa tu conexión y vuelve a intentarlo. La oferta sigue disponible.»
- **AND** veo el botón «Volver a intentarlo»

### Requirement: HU-5.5 Navegación con teclado y anuncio de estados

Cuando entro en la pantalla y pulso Tab, el sistema SHALL garantizar que el foco llega primero a «Volver a la oferta» y los encabezados siguen un orden lógico y el estado «Cargando las condiciones de la oferta…» se anuncia al lector de pantalla.
Se ve en el prototipo: Sí.

#### Scenario: HU-5.5 Navegación con teclado y anuncio de estados (Accesibilidad)

- **GIVEN** que uso solo teclado y lector de pantalla
- **WHEN** entro en la pantalla y pulso Tab
- **THEN** el foco llega primero a «Volver a la oferta»
- **AND** los encabezados siguen un orden lógico
- **AND** el estado «Cargando las condiciones de la oferta…» se anuncia al lector de pantalla

### Requirement: HU-5.6 El contenido legal definitivo

Cuando se publica la página, el sistema SHALL garantizar que no hay criterio sobre qué textos son obligatorios hasta resolver PA-7.
Se ve en el prototipo: No.

#### Scenario: HU-5.6 El contenido legal definitivo (Límite)

- **GIVEN** que Legal debe aportar los textos obligatorios
- **WHEN** se publica la página
- **THEN** no hay criterio sobre qué textos son obligatorios hasta resolver PA-7
