# Tasks

Las tareas de implementación las añade desarrollo.

## 1. Pendientes del PO

- [ ] 1.1 Qué se contrata exactamente y si hay una única oferta. (PO / Producto Naturgy)
- [ ] 1.2 Precio, condiciones y vigencia definitivos, incluido el valor de €/kWh de luz y gas. (PO / Comercial Naturgy)
- [ ] 1.3 Unificar impuestos, precios y vigencia entre landing («Los precios no incluyen IVA», 31/03/2027) y pantalla de contratación («Impuestos incluidos», «Fecha pendiente de confirmar»).
- [ ] 1.4 Destino y texto definitivo del botón de la llamada a la acción. (PO / Equipo digital)
- [ ] 1.5 Flujo de contratación actual de Naturgy como punto de entrada de la llamada a la acción.
- [ ] 1.6 Línea base y objetivo de conversión, y canales y campañas a las que adaptar el mensaje. (PO / Marketing)
- [ ] 1.7 Validación del contenido de beneficios, preguntas y respuestas. (PO / Comercial y Legal)
- [ ] 1.8 Confirmar el plazo de activación (15 a 21 días) y los datos exigidos, que no vienen del brief.
- [ ] 1.9 Requisitos legales sobre información precontractual, cookies y protección de datos; confirmar los 14 días de desistimiento y el envío del resumen por email. (Legal Naturgy)
- [ ] 1.10 Gestor de consentimiento de cookies.
- [ ] 1.11 Guía de marca o sistema de diseño. (Diseño / Marca Naturgy)
- [ ] 1.12 Origen de los datos de la oferta (precio, condiciones, vigencia).
- [ ] 1.13 Teléfono y email de atención al cliente para «Llamar a Naturgy» y «Escribir un email a Naturgy».
- [ ] 1.14 Fijar destinos para «Aviso legal» y «Accesibilidad».
- [ ] 1.15 Umbral de tiempo de carga en móvil.
- [ ] 1.16 El PO debe confirmar que la pantalla de resumen previa a contratar se mantiene, al no figurar explícitamente en el alcance. (PO)

## 2. Historias sin preparar

- [ ] 2.1 HU-2 Revisar beneficios, precio y condiciones de la oferta: no es pequeña (INVEST S): Partir por pasos del flujo: (a) sección de beneficios; (b) bloque de oferta con condiciones en estado cargado; (c) estados cargando y error del bloque con reintento.

## 3. Verificación

- [ ] 3.1 HU-1.1 · Componente: A 1280 px y sin sesión, al cargar se ven el titular «Luz y gas para tu casa con Naturgy», la propuesta de valor y el botón «Contratar ahora» sin hacer scroll.
- [ ] 3.2 HU-1.2 · Extremo a extremo: Al pulsar «Contratar ahora» en la primera pantalla se abre «Contratar tu oferta de luz y gas».
- [ ] 3.3 HU-1.3 · Componente: La primera pantalla muestra la etiqueta «Provisional» y el aviso «Contenido pendiente de validar» con el texto sobre producto, precio, vigencia, beneficios y preguntas frecuentes.
- [ ] 3.4 HU-1.4 · Componente: Con Tab desde el inicio el foco llega a «Contratar ahora» con indicador visible, Intro abre la contratación y el contraste del titular y del botón es de al menos 4,5:1.
- [ ] 3.5 HU-1.5 · Manual: Con el destino definido (PA-4), «Contratar ahora» lleva al flujo real de contratación; en el prototipo solo se ve la pantalla de revisión previa.
- [ ] 3.6 HU-2.1 · Componente: En «Por qué cambiarte a Naturgy» se ven «Precio fijo 12 meses», «Sin permanencia» y «Sin cortes ni obras», cada uno con su descripción.
- [ ] 3.7 HU-2.2 · Integración: Con la oferta cargada se ve «Tarifa Hogar Luz y Gas», «Hasta el 31/03/2027», «0,098 €/kW y día», «0,12 €/día», «Precios sin impuestos.» y el enlace «Ver condiciones completas de la oferta».
- [ ] 3.8 HU-2.3 · Extremo a extremo: «Contratar ahora» junto al precio abre «Contratar tu oferta de luz y gas».
- [ ] 3.9 HU-2.4 · Integración: Si la carga de la oferta falla se ve «No hemos podido cargar el precio de la oferta» con los botones «Volver a intentarlo» y «Contratar ahora».
- [ ] 3.10 HU-2.5 · Integración: Al pulsar «Volver a intentarlo» aparece «Cargando condiciones de la oferta» y después el bloque pasa a «Oferta cargada».
- [ ] 3.11 HU-2.6 · Componente: El lector de pantalla anuncia «No hemos podido cargar el precio de la oferta» y «Volver a intentarlo» se alcanza con Tab y se activa con Intro.
- [ ] 3.12 HU-3.1 · Componente: En «Preguntas frecuentes», «¿Tengo permanencia?» muestra «No. Puedes cambiar de tarifa o darte de baja cuando quieras, sin penalización.» sin salir de la página.
- [ ] 3.13 HU-3.2 · Componente: La lista contiene exactamente seis preguntas: permanencia, cortes durante el cambio, plazo de activación, requisitos, impuestos y datos.
- [ ] 3.14 HU-3.3 · Extremo a extremo: «Contratar ahora» en el cierre «Contrata tu luz y gas hoy» abre «Contratar tu oferta de luz y gas».
- [ ] 3.15 HU-3.4 · Extremo a extremo: Tras leer «¿Qué hacéis con mis datos?», «Leer la política de privacidad» abre «Condiciones de la oferta y privacidad».
- [ ] 3.16 HU-3.5 · Componente: Cada pregunta se lee como encabezado con su respuesta y con Tab el foco llega a «Leer la política de privacidad» y luego a «Contratar ahora».
- [ ] 3.17 HU-3.6 · Componente: Al final de la sección se ve «¿Tienes dudas antes de contratar? Llámanos o escríbenos:» con «Llamar a Naturgy» y «Escribir un email a Naturgy».
- [ ] 3.18 HU-4.1 · Componente: A 320 px se ven el titular y «Contratar ahora» y no hay scroll horizontal.
- [ ] 3.19 HU-4.2 · Componente: A 320 px, beneficios, oferta, preguntas frecuentes y cierre van en una sola columna, sin texto cortado ni scroll horizontal.
- [ ] 3.20 HU-4.3 · Componente: A 320 px «Contratar ahora» tiene al menos 24 x 24 px de área de pulsación y abre la contratación sin zoom.
- [ ] 3.21 HU-4.4 · Componente: Con el bloque en «Error» a 320 px, «No hemos podido cargar el precio de la oferta» y los botones se ven completos sin scroll horizontal.
- [ ] 3.22 HU-4.5 · Componente: Con el texto al 200 % en 320 px el contenido sigue legible y los botones no se solapan con el texto.
- [ ] 3.23 HU-4.6 · Manual: Medir la carga en móvil en producción; no hay umbral en segundos hasta que se defina.
- [ ] 3.24 HU-5.1 · Integración: «Ver condiciones completas de la oferta» abre «Condiciones de la oferta y privacidad» con «Condiciones de la oferta», «Información precontractual», «Protección de datos» y «Cookies».
- [ ] 3.25 HU-5.2 · Integración: En «Con contenido», «Precio y descuentos» muestra «Pendiente de Comercial» y «Responsable del tratamiento» «Pendiente de Legal», con el aviso «Textos provisionales».
- [ ] 3.26 HU-5.3 · Extremo a extremo: «Volver a la oferta» regresa a la landing en la sección de la oferta, donde sigue «Contratar ahora».
- [ ] 3.27 HU-5.4 · Integración: En estado «Error» se ve «No hemos podido cargar las condiciones», «Revisa tu conexión y vuelve a intentarlo. La oferta sigue disponible.» y el botón «Volver a intentarlo».
- [ ] 3.28 HU-5.5 · Componente: Con teclado el foco llega primero a «Volver a la oferta», los encabezados siguen orden lógico y «Cargando las condiciones de la oferta…» se anuncia al lector.
- [ ] 3.29 HU-5.6 · Manual: Al publicar, Legal aporta los textos obligatorios; no hay criterio hasta resolver PA-7.
- [ ] 3.30 HU-6.1 · Extremo a extremo: Al pulsar «Continuar con la contratación» desde «Contratar ahora» aparece «Aquí empieza la contratación actual de Naturgy» y no hay más pasos.
- [ ] 3.31 HU-6.2 · Componente: En estado «Ideal» se ven «Luz 0,129 €/kWh · precio fijo 12 meses», «Gas 0,069 €/kWh · precio fijo 12 meses», «Sin permanencia», «Fecha pendiente de confirmar», «Provisional: pendiente de Comercial» y el enlace a condiciones y privacidad.
- [ ] 3.32 HU-6.3 · Integración: En estado «Error» se ve «No hemos podido abrir la contratación» con «Volver a intentarlo» y «Volver a la oferta».
- [ ] 3.33 HU-6.4 · Componente: «Salir de la contratación» abre «¿Salir de la contratación?» con «Seguir aquí» y «Salir».
- [ ] 3.34 HU-6.5 · Componente: Con el diálogo abierto el foco no sale de él con Tab; Escape lo cierra y el foco vuelve a «Salir de la contratación».
- [ ] 3.35 HU-6.6 · Manual: En producción, «Continuar con la contratación» abre el paso real una vez definidos destino y texto (PA-4).
