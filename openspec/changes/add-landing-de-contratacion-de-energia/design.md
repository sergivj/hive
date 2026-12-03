# Landing de contratación de energía

## Context

La motivación y el alcance están en proposal.md.

Usuarios: Se sabe: público en general, visitas que todavía no han iniciado sesión. Se supone: son particulares (no empresas), residentes en España, que comparan ofertas de energía antes de decidir y llegan desde buscador, publicidad o campañas de email; una parte importante accede desde móvil.

**Casos de uso:**

- CU-1 Entender la propuesta y pulsar la llamada a la acción desde la primera pantalla. Visita particular sin sesión iniciada, que llega desde buscador, publicidad o email: Llega a la landing y quiere saber rápidamente qué le ofrece Naturgy → La visita entiende qué se le ofrece sin hacer scroll y pulsa la llamada a la acción. Queda pendiente definir qué producto se contrata (PA: qué se contrata), el destino y el texto del botón (PA: destino de la CTA), por lo que el contenido concreto no se puede fijar todavía.
- CU-2 Comparar y decidir revisando beneficios y precio u oferta con condiciones. Visita particular que compara ofertas de energía antes de decidir: Le interesa la propuesta pero quiere saber qué gana y cuánto cuesta antes de contratar → La visita dispone de la información de beneficios, precio y condiciones para decidir y hace clic en la misma llamada a la acción. Los datos concretos (precio, condiciones, vigencia, beneficios) no están definidos en el brief (PA: precio u oferta; PA: beneficios y validación); el caso debe prototiparse con contenido provisional marcado como tal.
- CU-3 Resolver dudas con las preguntas frecuentes antes de contratar. Visita particular con dudas que le frenan la decisión: Tiene una objeción o duda (condiciones, permanencia, proceso) y no se decide a contratar → La visita resuelve su duda sin salir de la página y continúa hacia la llamada a la acción. El contenido de las preguntas y quién lo valida está pendiente (PA: beneficios y preguntas frecuentes, Comercial y Legal), así que el caso no puede fijar qué preguntas se incluyen. Tampoco está definida la barrera de conversión que se quiere resolver.
- CU-4 Consultar la landing desde móvil en pantalla pequeña y contratar. Visita particular que accede desde móvil: Pulsa un anuncio o un enlace de email desde su teléfono → La experiencia completa es utilizable y legible en móvil y la llamada a la acción es accesible. El umbral de tiempo de carga en móvil está pendiente (métrica de tiempo de carga sin umbral), por lo que no se puede definir cuándo se considera aceptable.
- CU-5 Revisar información legal y de privacidad antes de dar el paso. Visita particular que quiere conocer las condiciones legales antes de contratar: Antes de pulsar la llamada a la acción quiere comprobar condiciones legales y tratamiento de sus datos → La visita encuentra la información legal sin fricción y gana confianza para continuar. Los requisitos legales concretos (información precontractual, cookies, protección de datos) son una pregunta abierta para Legal, así que el caso no define qué textos o avisos son obligatorios.

## Goals / Non-Goals

**Goals:** Que las visitas contraten la oferta desde la landing, a través de una única llamada a la acción. La cifra objetivo está pendiente (ver métricas y PA-3).

**Non-Goals:** Propuesta: área privada de cliente e inicio de sesión.; Propuesta: flujo completo de contratación posterior a la llamada a la acción (se asume que existe y la landing enlaza a él).; Propuesta: comparador o simulador de tarifas personalizado.; Propuesta: versión en otros idiomas distintos al castellano.

## Decisions

Lo completa desarrollo.

## Risks / Trade-offs

Lo completa desarrollo.

## Supuestos

- SUP-1 (sin confirmar): El público son particulares en España; no se incluyen empresas.
- SUP-2 (sin confirmar): Existe ya un flujo de contratación al que la llamada a la acción puede enlazar.
- SUP-3 (sin confirmar): Naturgy aporta los textos legales, las condiciones de la oferta y la identidad de marca.
- SUP-4 (sin confirmar): La landing se publica en castellano.
- SUP-5 (sin confirmar): Una parte relevante del tráfico llega desde móvil, por lo que el diseño parte del ancho pequeño.

## Prototipo y diseño

**Pantallas:**

- landing: Luz y gas para tu casa con Naturgy (CU-1, CU-2, CU-3, CU-4, CU-5)
- condiciones-y-privacidad: Condiciones de la oferta y privacidad (CU-5, CU-2, CU-4)
- contratar: Contratar tu oferta de luz y gas (CU-1, CU-2, CU-3, CU-4, CU-5)

## Contratos

Provisional: sale de la UAT de HIVE. El documento de integración lo completa desarrollo.

### Operaciones

| Id | Operación | Tipo | Sistema | Entrada | Salida | Errores | Historias |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OP-1 | Consultar oferta vigente | Consulta | Origen de los datos de la oferta (precio, condiciones, vigencia) |  | Nombre de la oferta, Vigencia, Destinatarios, Potencia (luz), Término fijo (gas), Duración del precio, Precio de la energía (luz y gas), Nota fiscal | HU-2.4: No se puede cargar el precio de la oferta: se muestra «No hemos podido cargar el precio de la oferta» con reintento y contratación directa. | HU-2 |
| OP-2 | Consultar condiciones de la oferta y privacidad | Consulta | sin identificar |  | Qué contratas, Quién puede contratar, Precio y descuentos, Vigencia de la oferta, Permanencia, Responsable del tratamiento, Fecha de actualización | HU-5.4: No se pueden cargar las condiciones: se muestra «No hemos podido cargar las condiciones» con reintento. | HU-5 |
| OP-3 | Abrir contratación | Comando | Flujo de contratación actual de Naturgy | Texto de la llamada a la acción |  | HU-6.3: No se puede abrir la contratación: se muestra «No hemos podido abrir la contratación» con reintento y vuelta a la oferta. | HU-1, HU-6 |

### Datos

| Entidad | Dónde se guarda | Datos personales | Campos |
| --- | --- | --- | --- |
| oferta | Origen de los datos de la oferta (precio, condiciones, vigencia) | No | Nombre de la oferta, Vigencia, Destinatarios, Potencia (luz), Término fijo (gas), Duración del precio, Precio de la energía (luz y gas), Nota fiscal |
| condicion-legal | sin identificar | No | Qué contratas, Quién puede contratar, Precio y descuentos, Vigencia de la oferta, Permanencia, Responsable del tratamiento, Fecha de actualización |

## Open Questions

- PA-1: ¿Qué se contrata exactamente: luz, gas, ambos o un servicio adicional? ¿Es una única oferta? (responde: PO / Producto Naturgy)
- PA-2: ¿Cuál es el precio u oferta que se muestra, con qué condiciones y hasta qué fecha es válida? (responde: PO / Comercial Naturgy)
- PA-3: ¿Cuál es la conversión actual y qué objetivo se busca (en %) y en qué plazo? (responde: PO / Marketing)
- PA-4: ¿A dónde lleva la llamada a la acción: formulario propio, teléfono, flujo de contratación existente? ¿Cuál es el texto del botón? (responde: PO / Equipo digital)
- PA-5: ¿De qué canales llega el tráfico y hay campañas concretas a las que adaptar el mensaje? (responde: Marketing)
- PA-6: ¿Qué beneficios y qué preguntas frecuentes hay que incluir, y quién valida su contenido? (responde: PO / Comercial y Legal)
- PA-7: ¿Hay requisitos legales o regulatorios (información precontractual, consentimiento de cookies, protección de datos) que la página deba cumplir? (responde: Legal Naturgy)
- PA-8: ¿Existe guía de marca o sistema de diseño que deba usarse? (responde: Diseño / Marca Naturgy)
