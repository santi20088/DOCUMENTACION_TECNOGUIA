---
title: "TecnoGuía – Documentación de requisitos, casos de uso e historias de usuario"
lang: es
---

**Proyecto:** TecnoGuía, plataforma web de alfabetización digital para adultos mayores\
**Versión del documento:** 4.1 final – 1 de diciembre de 2026\
**Base del análisis:** repositorio Tecnoguia_Final (backend FastAPI, frontend React + Vite, commit 3790d54 del 1 de diciembre de 2026), documentos previos v2.1 y la propuesta del proyecto.

# Contexto del proyecto (propuesta)

Esta parte recoge el planteamiento original de TecnoGuía: quiénes son sus actores, qué problema resuelve y qué objetivos y alcance se definieron. Las secciones 1 a 7 desarrollan ese planteamiento en requisitos, casos de uso e historias.

## Introducción de TecnoGuía

TecnoGuía es una plataforma web inclusiva que cierra la brecha digital en adultos mayores, transformando su interacción con internet en una experiencia guiada, segura y autónoma. Mediante asistencia por Inteligencia Artificial (TecnoIA), ciberseguridad preventiva y validaciones de aprendizaje, la plataforma evita frustraciones cognitivas y riesgos cibernéticos. El proyecto contempla su despliegue público en la nube de Google, garantizando alta disponibilidad y accesibilidad.

## Descripción del problema

Las interfaces digitales actuales son demasiado complejas para los adultos mayores, lo que genera aislamiento y los expone a fraudes. Ante esto, se necesita un entorno seguro que simplifique la tecnología y garantice un aprendizaje sin frustraciones.

**Pregunta problema:** ¿Cómo reducir la brecha digital y prevenir el fraude en adultos mayores mediante una plataforma web de asistencia guiada?

## Evidencia real que respalda el proyecto

Esta sección reúne datos verificables de fuentes oficiales (DANE, Centro Cibernético de la Policía Nacional, FBI IC3, W3C y Google Cloud) para comprobar que el problema que atiende TecnoGuía existe y que las decisiones de diseño tienen sustento. Cada cifra indica su año y su fuente; las fuentes completas están en la sección 9. Cuando no se encontró un dato más reciente o más específico, se dice de forma explícita.

### Un grupo grande y que crece

![Figura 1. Población de 60 años o más en Colombia (DANE).](png/poblacion.png){width=6.3in}

- En 2021 había **7,1 millones** de personas de 60 años o más, el **13,9 %** de la población colombiana (DANE, proyecciones basadas en el Censo 2018).
- Para 2030 el DANE proyecta **9.739.701** personas mayores, el **17,5 %** del total.
- En 2020, el **13,1 %** de las mujeres y el **12,6 %** de los hombres de 60 años o más no sabía leer ni escribir (DANE, ECV 2020).

**Qué significa para TecnoGuía:** el público objetivo ya es de millones de personas y aumentará; además, una parte no lee con fluidez. Por eso la plataforma necesita lectura en voz alta, órdenes de voz y frases cortas (RF-16, RF-17, RNF-03, RNF-05).

### La brecha digital

![Figura 2. Uso de internet en Colombia: total, zonas y personas mayores.](png/uso.png){width=6.3in}

![Figura 3. Hogares con internet en Colombia, 2024.](png/hogares.png){width=6.3in}

- En 2024, el **79,3 %** de las personas de 5 años o más usó internet: **84,6 %** en cabeceras y **61,7 %** en centros poblados y rural disperso (DANE, ENTIC Hogares 2024).
- Entre las personas de **60 años o más**, solo el **36,3 %** usó internet y el **63,7 %** no lo usó (DANE, ECV 2020).
- El **65,6 %** de los hogares tenía conexión a internet en 2024: **72,5 %** en cabeceras y **41,9 %** en el campo (DANE).

**Nota de verificación:** los boletines del DANE de 2024 que se revisaron no publican el uso de internet por grupos de edad. Por eso la cifra de 36,3 % para personas mayores es la más reciente que se pudo comprobar y es de 2020. Es probable que hoy sea más alta, pero la brecha entre el 79,3 % general y el valor de las personas mayores se mantiene como referencia. Conviene actualizarla cuando el DANE publique el dato por edad.

### Por qué no usan internet: es un problema de aprendizaje, no de acceso

![Figura 4. Razones de las personas mayores para no usar internet.](png/razones.png){width=6.3in}

- El **60,5 %** de las personas mayores que no usan internet dice que **no sabe usarlo**.
- El **26,8 %** no lo considera necesario y el **9,9 %** dice que es muy costoso.
- Solo el **1,7 %** menciona falta de cobertura y el **0,1 %** razones de seguridad o privacidad.

**Qué significa para TecnoGuía:** la barrera principal es no saber usarlo, no la conexión ni el precio. Esto respalda el módulo de tutoriales paso a paso con voz (RF-13 a RF-20) y la prueba de aprendizaje con quiz (RF-21 a RF-29).

### Qué hacen en internet quienes sí lo usan

![Figura 5. Actividades en internet de personas de 60 años o más.](png/actividades.png){width=6.3in}

- El **84,4 %** de las personas mayores que usan internet lo hace para **redes sociales**; el **43,1 %** para correo y solo el **12,8 %** para banca (DANE, ECV 2020).
- El celular es el dispositivo dominante: el **98,0 %** usa celular para acceder a internet, frente al **31,1 %** que usa computador (DANE, ECV 2020).

**Qué significa para TecnoGuía:** centrar el proyecto en redes sociales (objetivo general) responde al uso real, y el diseño debe pensarse primero para celular (RNF-02, RNF-15, RF-59).

### El riesgo: fraude digital

![Figura 6. Pérdidas por fraude de víctimas de 60 años o más en Estados Unidos (FBI IC3).](png/fbi.png){width=6.3in}

**Colombia (Policía Nacional, 2025):**

| Indicador | Cifra | Fuente |
|---|---|---|
| Denuncias por estafas en línea | **64.628** | Centro Cibernético Policial, citado por Noticias RCN |
| Incidentes cibernéticos atendidos | **más de 13.000** | Dijín y Centro Cibernético (balance del 31 de diciembre de 2025) |
| Incidentes por robo de cuentas de WhatsApp | **más de 1.300** | Centro Cibernético Policial |
| Modalidad principal | Suplantación de entidades financieras | Dijín y Centro Cibernético |

**Estados Unidos (referencia internacional, víctimas de 60 años o más):**

| Indicador | 2023 | 2024 |
|---|---|---|
| Víctimas o quejas | más de 101.000 | más de 147.000 |
| Pérdidas totales | más de US$ 3.400 millones | casi US$ 4.900 millones (+43 %) |
| Pérdida promedio | US$ 33.915 | cerca de US$ 83.000 |
| Estafa más costosa | Inversión (más de US$ 1.200 millones) | Inversión (más de US$ 1.800 millones) |

**Notas de verificación:**

- Las fuentes colombianas consultadas indican que la mayoría de los reportes viene de Bogotá, Medellín, Cali, Barranquilla y Cartagena, y que afecta sobre todo a personas de 18 a 30 años. **No se encontró una cifra oficial colombiana de fraude desagregada para mayores de 60 años**; por eso se usa el FBI como referencia internacional. Las cifras de Colombia y Estados Unidos no son comparables entre sí.
- Las cifras del FBI de 2024 se tomaron de la cobertura de AARP sobre el informe IC3 y son aproximadas («casi», «más de»). Para citarlas en un documento formal, verifique los valores exactos en el informe original.
- Las modalidades más costosas para mayores en el FBI son inversión, soporte técnico falso y estafas de confianza o romance. El soporte técnico falso ya tiene tarjeta en TecnoGuía (RF-35); **las estafas de inversión y las de romance o confianza no tienen tarjeta propia y conviene agregarlas**. La modalidad colombiana más frecuente, la suplantación de bancos y el robo de WhatsApp, queda cubierta por el detector de enlaces (RF-34) y por la tarjeta de clonación de WhatsApp.

### De la evidencia a los requisitos

| Evidencia | Qué implica | Requisitos que la atienden |
|---|---|---|
| 63,7 % de las personas mayores no usa internet y el 60,5 % de ellas dice no saber usarlo | Enseñar paso a paso, sin prisa y con voz | RF-13 a RF-20, RF-60 |
| 84,4 % de los usuarios mayores usa redes sociales | Centrar los contenidos en WhatsApp, Facebook, Instagram, TikTok y YouTube | RF-14, RF-21, RF-40 |
| 98,0 % accede desde el celular | Diseño móvil primero y botones grandes | RNF-01, RNF-02, RF-59 |
| 12 a 13 % no sabe leer ni escribir | Lectura en voz alta, voz y lenguaje sencillo | RF-16, RF-17, RF-36, RNF-03, RNF-05 |
| Fraude creciente: suplantación de bancos, robo de WhatsApp, soporte técnico falso, estafas de confianza | Alertas, detector de enlaces y guía de estafas | RF-30, RF-34, RF-35, RF-37, RF-61, RF-65 |
| El 41,9 % de los hogares rurales tiene internet | Que la plataforma siga funcionando con conexión débil y avise con claridad | RNF-16, RNF-24 |
| La población de 60+ pasará de 13,9 % a 17,5 % | Poder crecer en usuarios y contenido | RNF-23, RNF-28 |

### Accesibilidad: contraste de la paleta naranja y azul (RNF-26)

La guía WCAG 2.2 del W3C (criterio 1.4.3, nivel AA) exige un contraste de al menos **4,5:1** para texto normal y **3:1** para texto grande. La tabla muestra el contraste calculado con los colores reales de frontend/src/styles/tokens.css de la aplicación.

| Combinación | Colores | Contraste | ¿Cumple 4,5:1 (AA)? |
|---|---|---|---|
| Texto (--texto) sobre blanco | #1f2a3d sobre #ffffff | 14,41:1 | Sí |
| Texto sobre el fondo (--fondo) | #1f2a3d sobre #f4f6fa | 13,32:1 | Sí |
| Texto suave (--texto-suave) sobre el fondo | #5b6b84 sobre #f4f6fa | 5,00:1 | Sí |
| Azul (--azul) sobre blanco | #1e4d8c sobre #ffffff | 8,42:1 | Sí |
| Texto blanco sobre azul (--azul) | #ffffff sobre #1e4d8c | 8,42:1 | Sí |
| Texto blanco sobre azul oscuro (--azul-900) | #ffffff sobre #0b2456 | 14,99:1 | Sí |
| Texto oscuro sobre naranja (--naranja) | #1f2a3d sobre #f07a2a | 5,16:1 | Sí |
| Texto blanco sobre naranja (--naranja) | #ffffff sobre #f07a2a | 2,79:1 | No |
| Texto blanco sobre naranja oscuro (--naranja-oscuro) | #ffffff sobre #d9661a | 3,58:1 | Solo texto grande (3:1) |
| Naranja oscuro sobre naranja claro (--naranja-claro) | #d9661a sobre #fff1e6 | 3,24:1 | Solo texto grande (3:1) |
| Texto blanco sobre verde (--verde) | #ffffff sobre #16a34a | 3,30:1 | Solo texto grande (3:1) |
| Texto blanco sobre rojo (--rojo) | #ffffff sobre #dc2626 | 4,83:1 | Sí |

**Conclusión práctica:** los textos y el azul cumplen con holgura. El texto blanco sobre el naranja (--naranja) y sobre el verde no llega a 4,5:1, y el blanco sobre el naranja oscuro solo sirve para texto grande. Sobre el naranja conviene usar texto oscuro (5,16:1). Por eso el RNF-26 queda «Parcial»: falta revisar en qué pantallas hay texto blanco sobre naranja o verde.

### Respaldo para el despliegue en Google Cloud (RNF-28)

- Google publica para **Cloud Run** un objetivo de disponibilidad mensual de **99,95 %** (99,9 % en la región de Estocolmo). Equivale a unos **22 minutos** de caída al mes como máximo antes de que Google ofrezca créditos.
- Si la disponibilidad baja de 99,95 %, Google ofrece un crédito del **10 %** de la factura del servicio afectado (hasta 99,00 %), **25 %** (entre 95 y 99 %) y **50 %** (menos de 95 %). El crédito se debe solicitar en los 30 días siguientes.
- Esta garantía cubre Cloud Run (el servidor FastAPI en contenedor). La base de datos PostgreSQL y las demás piezas tienen sus propias condiciones, que no se verificaron para este documento.

## Objetivos

**Objetivo del sistema:** proveer una plataforma tecnológica accesible que facilite la alfabetización digital de adultos mayores mediante asistencia automatizada, seguridad preventiva y evaluaciones prácticas para ver si el usuario aprendió.

**Objetivo general:** desarrollar una plataforma web inclusiva con asistencia guiada, herramientas de ciberseguridad y evaluaciones interactivas para fomentar la autonomía digital en adultos mayores en sus redes sociales.

**Objetivos específicos:**

- **Analizar** los requerimientos de accesibilidad para crear interfaces intuitivas y de baja fricción cognitiva.
- **Diseñar** la arquitectura del sistema y la base de datos para gestionar el contenido educativo y el despliegue web.
- **Desarrollar** los módulos interactivos integrando asistencia con Inteligencia Artificial restringida solo a lo inclusivo de TecnoGuía, prevención de estafas y tutoriales paso a paso.
- **Implementar** un sistema de evaluación con simulaciones para medir y retroalimentar el aprendizaje en tiempo real.
- **Ejecutar** pruebas de usabilidad con adultos mayores para validar la efectividad y adaptabilidad de la plataforma.

## Alcance del proyecto

El proyecto contempla el diseño y desarrollo de la página web TecnoGuía, ejecutado bajo la **metodología en Cascada** por un equipo de desarrollo de cinco personas.

**Alcance funcional.** La página web centralizará herramientas de apoyo para el adulto mayor con estos módulos:

- **Asistencia inteligente (TecnoIA):** chat interactivo con soporte de entrada por voz, configurado para resolver dudas específicas sobre el uso de redes sociales (cómo publicar, cómo enviar mensajes, etc.) y navegación web básica de forma empática.
- **Módulo de aprendizaje:** guías audiovisuales y tutoriales interactivos paso a paso para enseñar el manejo de plataformas sociales desde cero.
- **Seguridad y prevención:** herramientas de protección en tiempo real, con alertas de seguridad, identificación de enlaces peligrosos y consejos contra estafas digitales.
- **Interfaz accesible:** diseño visual de alta accesibilidad (paleta naranja y azul) con botones grandes y menús simplificados, para reducir la fricción cognitiva del usuario.

**Alcance tecnológico.** Arquitectura cliente-servidor basada en el desarrollo y consumo de FastAPI para el backend, un frontend desarrollado en React y persistencia de datos en una base de datos relacional (PostgreSQL).

## Actores de TecnoGuía

| Actor | Descripción |
|---|---|
| Adulto mayor | Usuario principal de la página web. Interactúa con los tutoriales, el asistente TecnoIA y los módulos de seguridad para aprender a usar las redes sociales de forma segura. |
| Administrador | Gestiona la configuración del sistema, administra los permisos de los usuarios y monitorea el correcto funcionamiento de la plataforma. |
| Editor de contenido | Crea, actualiza y organiza los tutoriales paso a paso, el material audiovisual y los cuestionarios de evaluación. |
| API externa (TecnoIA / voz) | Servicio externo automatizado que procesa el reconocimiento de voz y genera las respuestas del chat interactivo de Inteligencia Artificial. |

## Requisitos adicionales derivados de la propuesta

Estos requisitos salen del planteamiento y no estaban cubiertos en las secciones 2 y 3.

| Código | Requisito | Prioridad | Estado en el código |
|---|---|---|---|
| RF-60 | El chat de TecnoIA debe aceptar entrada por voz además de texto. | Should | Pendiente (el reconocimiento de voz existe solo para órdenes de tutoriales) |
| RF-61 | TecnoIA debe limitar sus respuestas a temas de TecnoGuía: redes sociales, navegación web básica y seguridad, con tono empático. | Must | Parcial (el prompt actual es genérico: "temas tecnológicos") |
| RF-62 | Debe existir el rol Editor de contenido, que crea, actualiza y organiza tutoriales, material audiovisual y cuestionarios sin acceder a la gestión de usuarios. | Should | Pendiente (hoy solo existen los roles usuario y admin) |
| RF-63 | El sistema debe incluir guías audiovisuales (video o audio) dentro del módulo de aprendizaje. | Should | Parcial (hay 4 episodios de audio en Radio, pero faltan los archivos de audio y las imágenes de tutoriales; la carpeta solo trae un LEEME) |
| RF-64 | El sistema debe ofrecer evaluaciones con simulaciones que midan y retroalimenten el aprendizaje en tiempo real. | Should | Parcial (quiz con explicación y juegos; sin simulaciones de las apps) |
| RF-65 | El sistema debe emitir alertas de seguridad en tiempo real al usuario. | Could | Pendiente (hay análisis de enlaces bajo demanda, no alertas automáticas) |
| RF-66 | El sistema debe permitir ejecutar pruebas de usabilidad con adultos mayores y registrar sus resultados. | Should | Pendiente (actividad del proyecto, no de la aplicación) |
| RNF-26 | La interfaz debe usar una paleta naranja y azul de alta accesibilidad, con contraste suficiente (WCAG AA como referencia). | Must | Parcial (los colores de tokens.css cumplen 4,5:1 salvo el blanco sobre naranja y sobre verde; ver la tabla de contraste) |
| RNF-27 | La arquitectura debe ser cliente-servidor: backend FastAPI, frontend React y base de datos relacional PostgreSQL. | Must | Parcial (el código usa SQLite por defecto y admite MySQL) |
| RNF-28 | La plataforma debe desplegarse públicamente en la nube de Google (Google Cloud), con alta disponibilidad y HTTPS. | Must | Pendiente |
| RNF-29 | El desarrollo debe seguir la metodología en Cascada (requisitos, diseño, implementación, pruebas, despliegue) con entregables documentados por fase. | Must | En curso |

## Diferencias entre la propuesta y el código actual

- **Base de datos:** la propuesta indica PostgreSQL; el código usa SQLite y acepta MySQL. PostgreSQL se puede activar con la variable DB_URL (por ejemplo `postgresql+psycopg2://...`) agregando el controlador psycopg2 a requirements.txt.
- **Roles:** la propuesta define cuatro actores (adulto mayor, administrador, editor de contenido, API externa); el código implementa dos roles (usuario y admin) más los servicios externos.
- **TecnoIA:** la propuesta pide chat con voz; el inicio del usuario carga un chat externo (Botpress) y el backend tiene un servicio de chat por texto (OpenAI) sin pantalla propia. El chat no tiene entrada por voz.
- **Despliegue:** la propuesta contempla Google Cloud; hoy el sistema corre en red local.
- **Documentos del repositorio:** la carpeta docs (v2.1) sigue hablando de correo, MySQL y casos de uso UC-01 a UC-10; esta versión los reemplaza.
- La propuesta menciona un archivo de requisitos (Libro1.xlsx) que no estaba entre los archivos recibidos; si se comparte, se integra y se concilian los códigos.

# 1. Introducción técnica

## 1.1 Propósito

Este documento reúne los requisitos funcionales, los requisitos no funcionales, los casos de uso y las historias de usuario de TecnoGuía. Sirve como referencia común para el equipo de desarrollo, el Product Owner y quienes evalúen el proyecto.

## 1.2 Alcance del producto

TecnoGuía ayuda a personas mayores a usar redes sociales y servicios digitales con seguridad. Ofrece tutoriales paso a paso con voz, un quiz de 20 preguntas, herramientas de protección (detector de enlaces, guía de estafas, escudo de privacidad, contactos de emergencia), un traductor de palabras de internet, radio educativa, juegos, mapa de lugares cercanos y un panel de administración.

## 1.3 Tecnologías

- Frontend: React 18, Vite 6, React Router 6, Axios, Leaflet (mapas), Tailwind 4, lucide-react, qrcode.react, Web Speech API (voz), tipografía Poppins.
- Backend: FastAPI, SQLAlchemy 2, JWT (PyJWT), Werkzeug (hash de contraseñas), OpenAI (servicio de chat), Twilio (SMS, por su API HTTP).
- Base de datos: SQLite por defecto (tecnoguia.db); MySQL o PostgreSQL con la variable DB_URL.
- Servicios externos: OpenStreetMap (Nominatim, Overpass, OSRM), OpenAI, Twilio y Botpress (chat TecnoIA del inicio).

## 1.4 Actores

| Actor | Descripción |
|---|---|
| Usuario (adulto mayor) | Persona que aprende y usa las herramientas de la plataforma. Rol "usuario". |
| Administrador | Gestiona usuarios, actividad y contenido. Rol "admin". |
| Servidor API (FastAPI) | Valida sesión y roles, guarda y entrega los datos. |
| Servicio SMS (Twilio) | Envía al celular el código para recuperar la contraseña. |
| Servicio de IA (OpenAI) | Responde las preguntas del servicio de chat de TecnoIA. |
| Chat externo (Botpress) | Muestra el asistente TecnoIA en el inicio del usuario. |
| Servicios de mapas (OpenStreetMap) | Búsqueda de direcciones, lugares cercanos y rutas. |

## 1.5 Convenciones

- Prioridad MoSCoW: Must (indispensable), Should (importante), Could (deseable).
- Estado: **Implementado** (funciona de punta a punta en el código), **Parcial** (existe una parte, por ejemplo solo la pantalla o solo el servicio) o **Pendiente**.

# 2. Requisitos funcionales

## 2.1 Cuenta y acceso

| Código | Requisito | Prioridad | Estado |
|---|---|---|---|
| RF-01 | El sistema debe permitir crear una cuenta con nombre, número de celular colombiano de 10 dígitos y contraseña (mínimo 6 caracteres) con confirmación de contraseña. El correo es opcional en el servicio; si no se envía, se crea un correo interno. Todo registro nuevo recibe el rol "usuario" y estado "activo"; el rol nunca llega desde el formulario. | Must | Implementado |
| RF-02 | El sistema debe validar que no exista otra cuenta con el mismo celular o correo y responder con un mensaje claro (código 409). | Must | Implementado |
| RF-03 | El sistema debe permitir iniciar sesión con celular y contraseña y entregar un token de sesión con vigencia de 8 horas. | Must | Implementado |
| RF-04 | El sistema debe permitir iniciar sesión con un código de 6 dígitos enviado por SMS a un celular colombiano. El código vence a los 5 minutos, admite 5 intentos y solo se puede pedir uno nuevo cada 60 segundos. | Should | Pendiente (el código tiene los esquemas, pero no una ruta de inicio de sesión por SMS; los códigos SMS se usan para recuperar la contraseña) |
| RF-05 | Si el celular no tiene cuenta, el inicio por SMS debe pedir el nombre y crear la cuenta automáticamente. | Could | Pendiente (sin ruta en el servicio) |
| RF-06 | El sistema debe rechazar el inicio de sesión de cuentas inactivas con el mensaje "Esta cuenta está inactiva. Contacta a un administrador." | Must | Implementado |
| RF-07 | Tras iniciar sesión, el sistema debe redirigir al usuario a Inicio de usuario y al administrador al Panel de administración. | Must | Implementado |
| RF-08 | El sistema debe permitir recuperar la contraseña con el celular: el usuario pide un código de 6 dígitos por SMS (vence a los 5 minutos, admite 5 intentos y un pedido cada 60 segundos), la respuesta es genérica y no revela si el celular existe, y al verificar el código recibe un token de 15 minutos de un solo uso. | Must | Implementado (por SMS; sin credenciales de Twilio el código solo aparece en la terminal del servidor) |
| RF-09 | El sistema debe permitir restablecer la contraseña con el token de recuperación (mínimo 6 caracteres) y dejarlo inutilizable después. | Must | Implementado |
| RF-10 | El sistema debe permitir cerrar sesión eliminando el token local y regresando a la pantalla de inicio. | Must | Implementado |
| RF-11 | Si el token vence o no es válido (401), el sistema debe borrar la sesión local y llevar al inicio de sesión. | Must | Implementado |
| RF-12 | El sistema debe verificar el rol en el servidor en cada ruta protegida y responder 403 "No tienes permiso para esta sección." cuando no corresponda. | Must | Implementado |

## 2.2 Tutoriales

| Código | Requisito | Prioridad | Estado |
|---|---|---|---|
| RF-13 | El sistema debe mostrar el catálogo de 13 tutoriales con red social, título, descripción y duración, ordenados según el catálogo. | Must | Implementado |
| RF-14 | El sistema debe permitir filtrar los tutoriales por red social (WhatsApp, Facebook, Instagram, TikTok, YouTube) y por la opción Quiz. | Must | Implementado |
| RF-15 | El sistema debe guiar cada tutorial paso a paso mostrando "Paso X de Y" y exigir pulsar "Ya lo hice" antes de habilitar "Siguiente paso". | Must | Implementado |
| RF-16 | El sistema debe leer en voz alta cada paso (voz en español, velocidad reducida) y permitir detener la lectura. | Should | Implementado |
| RF-17 | El sistema debe aceptar órdenes de voz ("siguiente", "listo", "repetir", "volver"), activando el micrófono solo cuando el usuario lo pida. | Could | Implementado |
| RF-18 | El sistema debe guardar el progreso por usuario y tutorial con estado (no iniciado, en progreso, completado) y porcentaje de 0 a 100. | Must | Implementado |
| RF-19 | El sistema debe mostrar la etiqueta "Completado" y el botón "Repasar" en los tutoriales terminados y permitir repetir desde el paso 1. | Must | Implementado |
| RF-20 | El sistema debe mostrar una advertencia de seguridad y un resumen asociados a cada tutorial. | Should | Implementado |

## 2.3 Quiz

| Código | Requisito | Prioridad | Estado |
|---|---|---|---|
| RF-21 | El sistema debe presentar un quiz de 20 preguntas de opción múltiple sobre Instagram, Facebook, TikTok, WhatsApp y YouTube. | Must | Implementado |
| RF-22 | El sistema debe mezclar el orden de las preguntas y de las opciones en cada intento, calculando el puntaje con la respuesta correcta real. | Must | Implementado |
| RF-23 | El sistema debe indicar si la respuesta es correcta, mostrar la explicación y bloquear el cambio de respuesta. | Must | Implementado |
| RF-24 | El sistema debe permitir pausar y continuar el quiz, y volver a la pregunta anterior para revisarla. | Should | Implementado |
| RF-25 | El sistema debe mostrar la racha de aciertos consecutivos cuando sea mayor a 1. | Could | Implementado |
| RF-26 | Al finalizar, el sistema debe mostrar el puntaje (por ejemplo 14/20), un mensaje según el porcentaje y el mejor puntaje del dispositivo. | Must | Implementado |
| RF-27 | El sistema debe guardar el resultado en el servidor (puntaje, total, porcentaje, fecha), marcar el quiz como completado y registrar la actividad. | Must | Parcial (el servicio y la pantalla existen, pero el servicio busca el quiz «quiz_redes_sociales» en la tabla quizzes y seed.py no lo crea; sin esa fila responde 404) |
| RF-28 | El sistema debe entregar al usuario sus últimos 20 resultados (GET /api/quiz/resultados). | Should | Implementado |
| RF-29 | El sistema debe permitir volver a intentar el quiz o ir a repasar tutoriales. | Should | Implementado |

## 2.4 Seguridad y ayuda diaria

| Código | Requisito | Prioridad | Estado |
|---|---|---|---|
| RF-30 | El sistema debe mostrar un botón grande de llamada a la línea 123 y una lista de líneas nacionales (Policía, Bomberos, Cruz Roja Colombiana y otras). | Must | Implementado |
| RF-31 | El sistema debe permitir al usuario registrar contactos de emergencia con nombre, teléfono y parentesco; nombre y teléfono son obligatorios. | Must | Implementado |
| RF-32 | El sistema debe listar los contactos del usuario y permitir llamarlos con un toque (enlace tel:). | Must | Implementado |
| RF-33 | El sistema debe permitir eliminar contactos, y solo los propios (404 si el contacto no pertenece al usuario). | Must | Implementado |
| RF-34 | El sistema debe analizar un enlace pegado por el usuario y mostrar un semáforo (verde, amarillo, rojo) con una explicación sencilla, considerando marcas imitadas, dominios oficiales, acortadores de enlaces y terminaciones sospechosas. | Should | Implementado (análisis local en el navegador) |
| RF-35 | El sistema debe mostrar tarjetas de estafas comunes (premios falsos, suplantación de familiares, mensajes bancarios falsos, clonación de WhatsApp, ofertas de empleo falsas, códigos QR falsos, falso soporte técnico) con recomendaciones. | Should | Implementado |
| RF-36 | Las tarjetas de estafas deben permitir aumentar el tamaño de letra, activar alto contraste y leer el contenido en voz alta. | Should | Implementado |
| RF-37 | El sistema debe explicar cómo proteger la privacidad: público, solo amigos, solo yo, ubicación en tiempo real, permisos de apps, verificación en dos pasos y revisión periódica, con lectura en voz alta. | Should | Implementado |
| RF-38 | El sistema debe ofrecer un traductor de términos de internet con búsqueda por palabra, alias o emoji, filtro por categoría, ilustración y lectura en voz alta. | Could | Implementado |
| RF-39 | El sistema debe presentar fichas de aplicaciones útiles (Instagram, Facebook, WhatsApp, YouTube, TikTok, Google Maps) con su explicación. | Could | Implementado |
| RF-40 | El sistema debe ofrecer Radio TecnoGuía con 4 episodios (introducción, WhatsApp, redes sociales y seguridad en internet), con reproducción de audio, puntos clave y lectura en voz del guion. | Could | Parcial (los archivos de audio /audio/episodio-N.mp3 no están en el repositorio; la lectura en voz del guion sí funciona) |
| RF-41 | El sistema debe ofrecer tres juegos educativos: Sopa de letras, Adivina la pareja y Adivina la app, con lectura del resultado en voz alta y registro del progreso. | Could | Implementado |
| RF-42 | El sistema debe permitir ubicar al usuario (geolocalización), buscar direcciones y mostrar lugares cercanos en un radio de 5 km por categoría (educación, tecnología, restaurantes, hospitales, bibliotecas, bancos) y trazar la ruta en carro, a pie o en bicicleta. | Could | Implementado (usa servicios públicos de OpenStreetMap) |
| RF-43 | El sistema debe permitir al usuario consultar a TecnoIA con preguntas sobre tecnología y recibir respuestas en lenguaje sencillo. Solo usuarios con sesión iniciada. | Could | Parcial (servicio POST /api/chat listo, sin pantalla propia; el inicio carga un chat de Botpress) |
| RF-44 | El sistema debe permitir configurar el tamaño del texto (80 % a 160 %), el modo oscuro, los comandos de voz, la lectura en voz alta y las notificaciones, guardando las preferencias en el dispositivo. | Should | Implementado |
| RF-45 | El sistema debe contar con una pantalla de Historial del usuario. | Could | Pendiente (pantalla vacía) |

## 2.5 Administración

| Código | Requisito | Prioridad | Estado |
|---|---|---|---|
| RF-46 | El sistema debe mostrar al administrador el total de usuarios, usuarios activos, administradores, total de actividades y las 10 acciones más recientes. | Must | Implementado |
| RF-47 | El sistema debe permitir listar y buscar usuarios, y consultar el detalle de cada uno. | Must | Implementado |
| RF-48 | El sistema debe permitir editar nombre, correo, celular y estado (activo o inactivo) de un usuario, validando que el correo y el celular no pertenezcan a otra persona (409). | Must | Implementado |
| RF-49 | El sistema debe impedir que un administrador desactive o elimine su propia cuenta. | Must | Implementado |
| RF-50 | El sistema debe permitir eliminar usuarios. | Should | Implementado |
| RF-51 | El sistema debe registrar automáticamente la actividad (inicio de sesión, cuenta creada, tutorial completado, quiz completado, contacto agregado, restablecimiento de contraseña, edición de usuario) con fecha y hora. | Must | Implementado |
| RF-52 | El sistema debe permitir al administrador consultar el registro completo de actividades. | Should | Implementado |
| RF-53 | El sistema debe permitir al administrador crear, listar y eliminar tutoriales (con identificador tipo slug, título, descripción, ícono y orden). | Could | Implementado |
| RF-54 | El sistema debe permitir al administrador crear preguntas de quiz con sus respuestas y marcar la correcta. | Could | Implementado |

## 2.6 Datos y operación

| Código | Requisito | Prioridad | Estado |
|---|---|---|---|
| RF-55 | El sistema debe cargar el catálogo inicial (13 tutoriales y el quiz) desde data/catalogo.json con el comando seed.py, sin borrar datos existentes. | Must | Implementado |
| RF-56 | El sistema debe crear un administrador inicial y un usuario de prueba cuando se definen ADMIN_TELEFONO y ADMIN_CONTRASENA (y PRUEBA_TELEFONO y PRUEBA_CONTRASENA). | Must | Implementado |
| RF-57 | El sistema debe crear las tablas automáticamente al arrancar si no existen. | Must | Implementado |
| RF-58 | El sistema debe exponer una verificación de salud del API (GET /api/health) y documentación interactiva en /docs. | Should | Implementado |
| RF-59 | El sistema debe aceptar conexiones desde el celular en la misma red WiFi (CORS para localhost y redes privadas; el frontend usa el mismo host del servidor). | Must | Implementado |

# 3. Requisitos no funcionales

| Código | Categoría | Requisito | Medida o verificación |
|---|---|---|---|
| RNF-01 | Usabilidad | La interfaz debe ser simple, con botones grandes, íconos claros y una sola acción principal por pantalla. | Botones de al menos 44 px (56 px en "Siguiente paso"); campos de formulario de al menos 48 px de alto |
| RNF-02 | Usabilidad móvil | Todas las pantallas deben verse completas, sin desplazamiento lateral, desde 360 px de ancho. | Prueba en celular en vertical y horizontal |
| RNF-03 | Accesibilidad | Debe haber lectura en voz alta, órdenes de voz, alto contraste, modo oscuro y texto ampliable al 160 %. | Verificación manual por pantalla |
| RNF-04 | Accesibilidad | Debe poder usarse con teclado y con etiquetas ARIA en los controles interactivos. | Navegación con Tab sin trampas de foco |
| RNF-05 | Idioma | Todo el contenido debe estar en español de Colombia, con frases cortas y lenguaje sencillo (sin tecnicismos o con su explicación). | Revisión de textos por el Product Owner |
| RNF-06 | Seguridad | Las contraseñas deben almacenarse con hash (Werkzeug), nunca en texto plano. | Revisión del campo contrasena_hash |
| RNF-07 | Seguridad | La sesión debe usar JWT firmado (HS256) con vigencia de 8 horas y los roles deben validarse en el servidor. | Pruebas de 401 y 403 |
| RNF-08 | Seguridad | Los códigos SMS deben guardarse con hash, vencer en 5 minutos, limitarse a 5 intentos y 1 solicitud por minuto. | Pruebas de límites |
| RNF-09 | Seguridad | El token de recuperación debe vencer en 15 minutos, ser de un solo uso y no revelar si el celular existe. | Pruebas de respuesta genérica |
| RNF-10 | Seguridad | Las claves (SECRET_KEY, OPENAI_API_KEY, Twilio) deben leerse de variables de entorno, no del código, y el archivo .env no debe subirse al repositorio. | Revisión de .gitignore y de la clave por defecto |
| RNF-11 | Seguridad | El CORS debe restringirse al dominio real en producción y la comunicación debe usar HTTPS. | Configuración de FRONTEND_ORIGIN y certificado |
| RNF-12 | Privacidad | Los datos personales deben limitarse a nombre, contacto y progreso; las preferencias y el mejor puntaje se guardan solo en el dispositivo. | Revisión del modelo de datos |
| RNF-13 | Rendimiento | Una pantalla debe cargar en menos de 3 segundos en red WiFi local. | Medición con herramientas del navegador |
| RNF-14 | Rendimiento | Los servicios del API deben responder en menos de 2 segundos en condiciones normales (excepto IA y mapas, que dependen de terceros). | Medición en /docs o con pruebas de carga ligera |
| RNF-15 | Disponibilidad | En red local el servidor debe escuchar en 0.0.0.0 (puerto 8000) y el frontend en el puerto 5173. | Acceso desde el celular |
| RNF-16 | Tolerancia a fallos | Si falla el guardado del progreso, el tutorial o el quiz deben seguir funcionando y avisar al usuario con un mensaje claro. | Prueba con el servidor apagado |
| RNF-17 | Compatibilidad | Debe funcionar en navegadores modernos (Chrome, Edge, Safari, Firefox). La voz depende de Web Speech API; si no existe, los botones aparecen deshabilitados y el resto sigue funcionando. | Prueba en cada navegador |
| RNF-18 | Compatibilidad | El reconocimiento de voz y la geolocalización requieren HTTPS fuera de localhost. | Prueba en un dominio publicado |
| RNF-19 | Portabilidad | La base de datos debe funcionar con SQLite sin instalación y poder cambiarse a MySQL o PostgreSQL con la variable DB_URL. | Prueba de arranque con cada base |
| RNF-20 | Mantenibilidad | El código debe separarse en frontend (pages, components, api, styles, hooks, data) y backend (app, models, database, seed) con nombres en español. | Revisión de estructura |
| RNF-21 | Integridad de datos | Debe haber restricciones de unicidad (correo, celular, slug, progreso por usuario y tutorial) y eliminación en cascada de datos dependientes. | Revisión de models.py |
| RNF-22 | Auditabilidad | Las acciones relevantes deben quedar en la tabla de actividades con fecha y hora. | Consulta del Panel > Actividades |
| RNF-23 | Escalabilidad | La arquitectura debe permitir pasar a una base de datos de servidor, publicar en la nube y mover los módulos locales (detector, estafas, privacidad, radio, traductor) al backend. | Plan de migración |
| RNF-24 | Dependencias externas | Los módulos con terceros (mapas, IA y SMS) deben degradar con mensajes claros cuando el servicio no responda. | Prueba sin conexión al servicio |
| RNF-25 | Documentación | Debe mantenerse documentación actualizada de instalación, red local, requisitos, casos de uso e historias. | Carpeta docs actualizada en cada versión |

Los requisitos RNF-26 a RNF-29 (paleta naranja y azul, arquitectura cliente-servidor con PostgreSQL, despliegue en Google Cloud y metodología en Cascada) están en la sección "Requisitos adicionales derivados de la propuesta".

# 4. Casos de uso

## 4.1 Lista de casos de uso

| Código | Caso de uso | Actor principal |
|---|---|---|
| CU-01 | Crear cuenta | Usuario |
| CU-02 | Iniciar sesión con contraseña | Usuario, Administrador |
| CU-03 | Iniciar sesión con código SMS | Usuario |
| CU-04 | Recuperar contraseña | Usuario |
| CU-05 | Cerrar sesión | Usuario, Administrador |
| CU-06 | Realizar un tutorial | Usuario |
| CU-07 | Presentar el quiz de redes sociales | Usuario |
| CU-08 | Gestionar contactos de emergencia y llamar | Usuario |
| CU-09 | Verificar un enlace sospechoso | Usuario |
| CU-10 | Consultar estafas y privacidad | Usuario |
| CU-11 | Buscar el significado de una palabra | Usuario |
| CU-12 | Explorar aplicaciones útiles | Usuario |
| CU-13 | Escuchar Radio TecnoGuía | Usuario |
| CU-14 | Jugar juegos educativos | Usuario |
| CU-15 | Buscar lugares y rutas en el mapa | Usuario |
| CU-16 | Configurar la accesibilidad | Usuario |
| CU-17 | Consultar a TecnoIA | Usuario |
| CU-18 | Consultar el resumen del sistema | Administrador |
| CU-19 | Administrar usuarios | Administrador |
| CU-20 | Consultar el registro de actividades | Administrador |
| CU-21 | Gestionar tutoriales y quizzes | Administrador |

## 4.2 Descripción detallada

### CU-01 · Crear cuenta

- **Actor:** Usuario nuevo.
- **Precondiciones:** el celular no está registrado.
- **Flujo principal:**
    1. El actor abre "Crear cuenta" desde el inicio de sesión.
    2. Escribe nombre, celular, contraseña y confirmación.
    3. Pulsa "Crear cuenta".
    4. El sistema valida los datos, crea la cuenta con rol usuario y estado activo, y registra la actividad "Cuenta creada".
    5. Muestra un mensaje de éxito y permite iniciar sesión.
- **Flujos alternos:**
    - A1: nombre vacío, celular que no tiene 10 dígitos, contraseña de menos de 6 caracteres o contraseñas distintas: el formulario no envía y muestra el error junto al campo.
    - A2: el celular ya existe: el sistema responde 409 "Ya existe una cuenta con ese número de celular."
- **Postcondiciones:** cuenta creada y actividad registrada.

### CU-02 · Iniciar sesión con contraseña

- **Actores:** Usuario o Administrador.
- **Precondiciones:** la cuenta existe y está activa. Si se usa el celular, este y el servidor están en la misma red.
- **Flujo principal:**
    1. El actor abre TecnoGuía y escribe su celular y contraseña.
    2. Pulsa "Ingresar al Sistema".
    3. El sistema valida las credenciales y crea un token de 8 horas.
    4. Guarda la sesión en el dispositivo y redirige según el rol (Inicio de usuario o Panel).
- **Flujos alternos:**
    - A1: credenciales incorrectas: 401 "Celular o contraseña incorrectos." sin cerrar el formulario.
    - A2: cuenta inactiva: 403 "Esta cuenta está inactiva. Contacta a un administrador."
    - A3: servidor inaccesible: mensaje "No fue posible iniciar sesión." (revisar IP, firewall y que el backend use --host 0.0.0.0).
- **Postcondiciones:** actividad "Inicio de sesión" registrada.

### CU-03 · Iniciar sesión con código SMS

- **Actores:** Usuario; Servicio SMS.
- **Precondiciones:** el actor tiene un celular colombiano de 10 dígitos que empieza por 3.
- **Flujo principal:**
    1. El actor escribe su celular y pide el código.
    2. El sistema normaliza el número (+57), genera un código de 6 dígitos, lo guarda con hash y lo envía por SMS (vence en 5 minutos).
    3. El actor escribe el código.
    4. El sistema lo verifica, marca el código como usado y entrega el token.
- **Flujos alternos:**
    - A1: número inválido: 400 "Escribe un celular colombiano de 10 dígitos..."
    - A2: segundo pedido antes de 60 s: 429 "Espera 60 segundos antes de pedir otro código."
    - A3: código vencido o inexistente: 400; código incorrecto: 400; más de 5 intentos: 429.
    - A4: celular sin cuenta: el sistema responde "requiere_nombre"; el actor escribe su nombre y se crea la cuenta (actividad "Cuenta creada con celular").
    - A5: sin credenciales de Twilio: en modo prueba el código sale en la terminal del servidor; con OTP_MODO_PRUEBA=false no se envía.
- **Postcondiciones:** actividad "Inicio de sesión con celular" registrada.
- **Estado:** no implementado en el código final. No hay ruta de inicio de sesión por SMS; los códigos SMS se usan solo en CU-04.

### CU-04 · Recuperar contraseña

- **Actores:** Usuario; Servicio SMS.
- **Flujo principal:**
    1. En el inicio de sesión pulsa "¿Olvidaste tu contraseña?" y escribe su celular.
    2. El sistema responde siempre con un mensaje genérico.
    3. Si la cuenta existe y está activa, genera un código de 6 dígitos, lo guarda con hash y lo envía por SMS (vence a los 5 minutos).
    4. El actor escribe el código y la nueva contraseña (mínimo 6 caracteres).
    5. El sistema verifica el código, lo marca como usado y entrega un token de recuperación de 15 minutos.
    6. El sistema actualiza el hash de la contraseña y el token deja de servir.
- **Flujos alternos:**
    - A1: código vencido o inexistente: 400 "El código venció o no existe. Pide uno nuevo."
    - A2: código incorrecto: 400 "El código no es correcto."; más de 5 intentos: 429 "Demasiados intentos. Pide un código nuevo."
    - A3: segundo pedido antes de 60 segundos: el sistema no envía otro código y muestra el mismo mensaje genérico.
    - A4: token vencido o ya usado: "El enlace de recuperación no es válido o expiró." o "El enlace de recuperación ya fue usado."
    - A5: falla el envío del SMS: se registra el error en el servidor y el usuario ve el mismo mensaje genérico.
- **Postcondiciones:** contraseña actualizada y actividad "Restableció su contraseña" registrada.

### CU-05 · Cerrar sesión

- **Actores:** Usuario o Administrador.
- **Flujo principal:** el actor pulsa "Cerrar Sesión"; el sistema elimina el token local y regresa a la pantalla de inicio.
- **Flujo alterno:** si el token vence (8 horas) o es inválido, la siguiente acción borra la sesión y redirige al inicio de sesión.

### CU-06 · Realizar un tutorial

- **Actor:** Usuario.
- **Precondiciones:** sesión iniciada; el tutorial existe en el catálogo.
- **Flujo principal:**
    1. El actor abre Tutoriales, filtra por red social (opcional) y elige uno.
    2. El sistema registra el tutorial "en progreso" y lee el paso 1 si la lectura automática está activa.
    3. El actor lee o escucha el paso, lo practica en su celular y pulsa "Ya lo hice".
    4. Pulsa "Siguiente paso"; el sistema actualiza el porcentaje de avance.
    5. En el último paso, el sistema registra "completado", muestra el resumen y guarda la actividad.
- **Flujos alternos:**
    - A1: no practica: "Siguiente paso" permanece deshabilitado.
    - A2: orden de voz: "siguiente", "listo", "repetir" o "volver"; si dice "siguiente" sin practicar, responde "Primero practique el paso."
    - A3: sin conexión al guardar: el tutorial continúa y el avance se reintenta en el siguiente paso.
    - A4: el navegador no soporta voz: los botones de voz aparecen deshabilitados.
    - A5: repetir: reinicia desde el paso 1.
- **Postcondiciones:** progreso guardado; la tarjeta muestra "Completado" y "Repasar".

### CU-07 · Presentar el quiz de redes sociales

- **Actor:** Usuario.
- **Precondiciones:** sesión iniciada.
- **Flujo principal:**
    1. El actor abre el quiz desde Inicio o desde la tarjeta Quiz de Tutoriales.
    2. El sistema mezcla preguntas y opciones para este intento.
    3. El actor elige una opción; el sistema muestra si es correcta y la explicación.
    4. Pulsa "Siguiente" (la respuesta ya no cambia) y repite hasta la pregunta 20.
    5. Pulsa "Finalizar"; el sistema calcula el puntaje, actualiza el mejor puntaje del dispositivo, guarda el resultado y marca el quiz como completado.
    6. Muestra puntaje, mensaje según el porcentaje y mejor puntaje.
- **Flujos alternos:**
    - A1: pausa: "Pausar" oculta la pregunta hasta pulsar "Continuar".
    - A2: "Anterior" muestra la pregunta previa con su respuesta y explicación.
    - A3: error al guardar: "No se pudo guardar el resultado en el servidor. Revisa tu conexión." El puntaje sigue visible.
    - A4: "Volver a intentar" genera un nuevo orden; "Repasar tutoriales" lleva a Tutoriales.
- **Postcondiciones:** resultado en resultados_quiz, progreso del quiz en "completado" y actividad "Completó el quiz con X/20".

### CU-08 · Gestionar contactos de emergencia y llamar

- **Actor:** Usuario.
- **Flujo principal:**
    1. El actor abre Emergencia y ve el botón grande para llamar al 123.
    2. Agrega un contacto con nombre, teléfono y parentesco.
    3. El sistema valida y guarda el contacto; registra la actividad.
    4. El actor llama a un contacto o a una línea nacional desde la lista.
- **Flujos alternos:**
    - A1: campos vacíos: 400 "El nombre y el teléfono son obligatorios."
    - A2: eliminar: solo se eliminan contactos propios; si no le pertenece, 404 "Contacto no encontrado."

### CU-09 · Verificar un enlace sospechoso

- **Actor:** Usuario.
- **Flujo principal:** el actor pega un enlace; el sistema lo analiza en el navegador (marca imitada, dominio oficial, acortador, terminación sospechosa) y muestra el semáforo con una explicación sencilla y qué hacer antes de abrirlo.
- **Flujo alterno:** si el texto no tiene forma de enlace válido, el sistema pide revisar lo escrito.

### CU-10 · Consultar estafas y privacidad

- **Actor:** Usuario.
- **Flujo principal:** el actor abre "Evita estafas" o "Escudo de privacidad", recorre las tarjetas y, si lo desea, aumenta la letra, activa alto contraste o pulsa leer en voz alta.
- **Flujo alterno:** si el navegador no soporta voz, el contenido sigue disponible en texto.

### CU-11 · Buscar el significado de una palabra

- **Actor:** Usuario.
- **Flujo principal:** el actor escribe una palabra (o un emoji) o elige una categoría; el sistema lista los términos coincidentes, primero los que empiezan con lo escrito, con explicación e ilustración; el actor puede escucharla.
- **Flujo alterno:** sin coincidencias, muestra "No encontramos esa palabra" con sugerencias (WiFi, VPN, WhatsApp).

### CU-12 · Explorar aplicaciones útiles

- **Actor:** Usuario.
- **Flujo principal:** el actor abre Aplicaciones, elige una ficha (Instagram, Facebook, WhatsApp, YouTube, TikTok o Google Maps) y lee para qué sirve y cómo empezar; desde la ficha puede ir al tutorial relacionado.

### CU-13 · Escuchar Radio TecnoGuía

- **Actor:** Usuario.
- **Flujo principal:** el actor elige un episodio, reproduce el audio, lee los puntos clave y, si quiere, escucha el guion con la voz del navegador.
- **Flujo alterno:** si el archivo de audio no está disponible o no se puede reproducir, el actor puede usar la lectura en voz del guion.

### CU-14 · Jugar juegos educativos

- **Actor:** Usuario.
- **Flujo principal:** el actor abre Juegos, elige Sopa de letras, Adivina la pareja o Adivina la app y juega con ratón, toque o teclado; al ganar, el sistema lee el resultado y registra el progreso.
- **Flujo alterno:** si falla el guardado del progreso, el juego sigue disponible.

### CU-15 · Buscar lugares y rutas en el mapa

- **Actor:** Usuario; Servicios de mapas.
- **Flujo principal:**
    1. El actor abre Mapa; el sistema pide permiso de ubicación.
    2. Elige una categoría o busca una dirección.
    3. El sistema muestra lugares en un radio de 5 km.
    4. Selecciona un lugar y el modo de viaje (carro, a pie o bicicleta); el sistema traza la ruta.
- **Flujos alternos:**
    - A1: sin permiso o sin soporte de geolocalización: usa el centro inicial (Bogotá) o permite buscar manualmente.
    - A2: servicio de mapas no responde: muestra un mensaje de error sin cerrar la pantalla.

### CU-16 · Configurar la accesibilidad

- **Actor:** Usuario.
- **Flujo principal:** el actor abre Configuración y cambia tamaño del texto (80 % a 160 %), modo oscuro, comandos de voz, lectura en voz alta o notificaciones; el sistema aplica el cambio de inmediato y lo guarda en el dispositivo.

### CU-17 · Consultar a TecnoIA

- **Actores:** Usuario; Servicio de IA.
- **Flujo principal:** el actor escribe una pregunta sobre tecnología; el sistema la envía al modelo con las instrucciones de TecnoIA y muestra la respuesta en lenguaje sencillo.
- **Flujos alternos:** mensaje vacío, 400 "El mensaje está vacío."; servicio no disponible, 500 "Error al comunicarse con OpenAI."
- **Nota:** el servicio existe en el backend sin pantalla propia; el inicio del usuario carga un chat externo de Botpress.

### CU-18 · Consultar el resumen del sistema

- **Actor:** Administrador.
- **Flujo principal:** el administrador abre el Panel y ve total de usuarios, activos, administradores, actividades y las 10 acciones más recientes.
- **Flujo alterno:** un usuario sin rol de administrador recibe 403 "No tienes permiso para esta sección."

### CU-19 · Administrar usuarios

- **Actor:** Administrador.
- **Flujo principal:**
    1. Abre Usuarios, busca o filtra la lista y entra al detalle de un usuario.
    2. Pulsa Editar, cambia nombre, correo, celular o estado y guarda.
    3. El sistema valida, guarda y registra la actividad "Editó al usuario ...".
- **Flujos alternos:**
    - A1: desactivarse a sí mismo: 400 "No puedes desactivar tu propia cuenta de administrador."
    - A2: correo de otro usuario: 409 "Ese correo ya está registrado por otro usuario."
    - A3: eliminar usuario: permitido, salvo la propia cuenta (400).
    - A4: usuario inexistente: 404 "Usuario no encontrado."

### CU-20 · Consultar el registro de actividades

- **Actor:** Administrador.
- **Flujo principal:** el administrador abre Actividades y ve la lista completa con usuario, correo, acción, fecha y hora.

### CU-21 · Gestionar tutoriales y quizzes

- **Actor:** Administrador (y, según la propuesta, Editor de contenido).
- **Flujo principal:** el administrador abre Tutoriales o Quizzes, crea o elimina un tutorial, o agrega una pregunta con sus respuestas y la correcta; el sistema guarda y publica el cambio.
- **Flujos alternos:** slug con caracteres no permitidos (solo minúsculas, números, guion y guion bajo); tutorial con progreso: debe desactivarse y no eliminarse, para conservar el historial.
- **Nota:** las pantallas y los servicios /api/admin/tutoriales, /api/admin/quizzes y /api/admin/preguntas existen. Eliminar un tutorial lo borra junto con el progreso de los usuarios (eliminación en cascada), sin pedir desactivarlo antes; el servicio de preguntas crea el quiz si el slug no existe.

# 5. Historias de usuario

Formato: **Como** [rol] **quiero** [acción] **para** [beneficio]. Cada historia tiene criterios de aceptación (CA) y prioridad MoSCoW.

## Épica 1 – Acceso a la plataforma

### HU-01 · Crear una cuenta

**Como** persona nueva **quiero** registrarme con mi nombre, celular y contraseña **para** guardar mi avance.

- CA1: la contraseña tiene mínimo 6 caracteres y debe coincidir con la confirmación; si no, se muestra el error antes de enviar.
- CA2: si el identificador ya existe, aparece un mensaje claro (409).
- CA3: todo registro nuevo tiene rol "usuario"; el rol nunca se recibe del formulario.
- CA4: tras registrarme puedo iniciar sesión con esos datos.
- Prioridad: Must. Relación: RF-01, RF-02, CU-01.

### HU-02 · Iniciar sesión desde el celular

**Como** usuario **quiero** iniciar sesión desde mi teléfono **para** entrar a TecnoGuía sin computador.

- CA1: la pantalla se ve completa y sin desplazamiento lateral desde 360 px de ancho.
- CA2: los campos miden al menos 48 px de alto y no provocan zoom automático en iOS.
- CA3: el botón "Ingresar al Sistema" es visible sin desplazarse.
- CA4: si los datos son incorrectos, se muestra un mensaje y el formulario sigue abierto.
- CA5: el celular usa la misma IP del servidor para el API, no 127.0.0.1.
- Prioridad: Must. Relación: RF-03, RF-07, RF-59, CU-02.

### HU-03 · Entrar con un código por mensaje de texto

**Como** usuario que no recuerda su contraseña **quiero** recibir un código por SMS **para** entrar sin escribir claves largas.

- CA1: acepto el celular con o sin espacios y con o sin +57.
- CA2: el código tiene 6 dígitos y vence a los 5 minutos.
- CA3: puedo pedir otro código solo después de 60 segundos.
- CA4: tras 5 intentos fallidos debo pedir un código nuevo.
- CA5: si es mi primera vez, el sistema me pide mi nombre y crea la cuenta.
- Prioridad: Should. Relación: RF-04, RF-05, CU-03. Estado: pendiente (sin ruta de inicio de sesión por SMS).

### HU-04 · Recuperar mi contraseña

**Como** usuario que olvidó su contraseña **quiero** recibir un código por SMS **para** crear una nueva.

- CA1: la respuesta es igual exista o no la cuenta.
- CA2: el código tiene 6 dígitos, vence a los 5 minutos y puedo pedir otro solo después de 60 segundos.
- CA3: tras 5 intentos fallidos debo pedir un código nuevo.
- CA4: después de escribir el código correcto puedo crear mi nueva contraseña (mínimo 6 caracteres) y el código no se puede reusar.
- Prioridad: Must. Relación: RF-08, RF-09, CU-04.

### HU-05 · Cerrar sesión

**Como** usuario **quiero** cerrar sesión **para** que nadie entre a mi cuenta en un celular compartido.

- CA1: al cerrar sesión se elimina el token local y se vuelve a la pantalla de inicio.
- CA2: si el token vence, la siguiente acción me lleva al inicio de sesión.
- Prioridad: Must. Relación: RF-10, RF-11, CU-05.

## Épica 2 – Aprender con tutoriales

### HU-06 · Elegir un tutorial por red social

**Como** usuario **quiero** filtrar los tutoriales por red social **para** aprender lo que más necesito.

- CA1: los filtros se desplazan horizontalmente en el celular sin romper el diseño.
- CA2: cada tarjeta muestra red, título, descripción y duración.
- CA3: la opción "Quiz" muestra solo la tarjeta del quiz.
- Prioridad: Must. Relación: RF-13, RF-14.

### HU-07 · Seguir un tutorial paso a paso

**Como** usuario **quiero** avanzar un paso a la vez y practicarlo **para** no perderme en la aplicación.

- CA1: no puedo pasar al siguiente paso sin pulsar "Ya lo hice".
- CA2: un indicador muestra en qué paso voy ("Paso 2 de 3").
- CA3: el botón "Siguiente paso" mide al menos 56 px de alto en el celular.
- Prioridad: Must. Relación: RF-15, CU-06.

### HU-08 · Escuchar el paso en voz alta

**Como** usuario con baja visión **quiero** que la aplicación lea cada paso **para** seguir el tutorial sin leer la pantalla.

- CA1: al entrar a un paso se lee automáticamente si la lectura está activa.
- CA2: puedo detener la lectura con el botón "Detener".
- CA3: si el navegador no soporta voz, el botón aparece deshabilitado y la página sigue funcionando.
- Prioridad: Should. Relación: RF-16, RNF-03.

### HU-09 · Controlar el tutorial con la voz

**Como** usuario **quiero** decir "siguiente", "listo", "repetir" o "volver" **para** no tener que tocar la pantalla.

- CA1: el micrófono solo se activa al pulsar "Dar una orden de voz".
- CA2: si no se reconoce la orden, el sistema no avanza.
- CA3: decir "siguiente" sin haber practicado responde "Primero practique el paso."
- Prioridad: Could. Relación: RF-17.

### HU-10 · Guardar mi avance

**Como** usuario **quiero** que la plataforma recuerde qué tutoriales terminé **para** retomarlos después.

- CA1: al abrir un tutorial se registra "en progreso".
- CA2: al terminar el último paso se registra "completado" y la tarjeta muestra "Completado".
- CA3: sin conexión, el tutorial sigue funcionando y el avance se reintenta en el siguiente paso.
- CA4: puedo pulsar "Repasar" o "Repetir tutorial" para empezar de nuevo.
- Prioridad: Must. Relación: RF-18, RF-19.

## Épica 3 – Quiz de redes sociales

### HU-11 · Responder el quiz

**Como** usuario **quiero** responder preguntas de opción múltiple y ver la explicación **para** entender mis errores.

- CA1: hay 20 preguntas sobre Instagram, Facebook, TikTok, WhatsApp y YouTube.
- CA2: al elegir una opción veo si es correcta y su explicación; no puedo cambiarla.
- CA3: "Siguiente" se activa solo después de responder.
- CA4: se muestra la racha de aciertos cuando es mayor a 1.
- Prioridad: Must. Relación: RF-21, RF-23, RF-25.

### HU-12 · Orden distinto en cada intento

**Como** usuario que repite el quiz **quiero** que preguntas y opciones cambien de lugar **para** no memorizar posiciones.

- CA1: cada intento muestra las 20 preguntas en orden aleatorio.
- CA2: las opciones también se mezclan.
- CA3: el puntaje se calcula con la respuesta correcta real, sin importar el orden mostrado.
- Prioridad: Must. Relación: RF-22.

### HU-13 · Pausar el quiz y volver atrás

**Como** usuario **quiero** pausar y volver a la pregunta anterior **para** atender algo y revisar lo que respondí.

- CA1: "Pausar" oculta la pregunta y muestra "Quiz en pausa"; "Continuar" regresa exactamente donde quedé.
- CA2: en pausa no puedo elegir opciones.
- CA3: "← Anterior" está deshabilitado en la primera pregunta y, al usarlo, veo mi respuesta y la explicación sin poder cambiarla.
- Prioridad: Should. Relación: RF-24.

### HU-14 · Ver y guardar mi resultado

**Como** usuario **quiero** ver mi puntaje y que quede registrado **para** conocer mi avance.

- CA1: al finalizar veo el puntaje (por ejemplo 14/20) y un mensaje según el porcentaje.
- CA2: se guarda el mejor puntaje en el dispositivo y el resultado en el servidor.
- CA3: si el envío falla, veo "No se pudo guardar el resultado en el servidor. Revisa tu conexión."
- CA4: puedo consultar mis últimos 20 resultados.
- Prioridad: Must. Relación: RF-26, RF-27, RF-28.

### HU-15 · Volver a intentar el quiz

**Como** usuario **quiero** reintentar **para** mejorar mi puntaje.

- CA1: "Volver a intentar" reinicia con un nuevo orden aleatorio.
- CA2: "Repasar tutoriales" me lleva a la pantalla de tutoriales.
- Prioridad: Should. Relación: RF-29.

## Épica 4 – Seguridad y ayuda diaria

### HU-16 · Llamar rápido en una emergencia

**Como** usuario **quiero** un botón grande para llamar al 123 y ver las líneas nacionales **para** pedir ayuda sin buscar números.

- CA1: el botón de llamada al 123 es grande y visible sin desplazarse.
- CA2: la pantalla lista Policía, Bomberos, Cruz Roja y otras líneas con enlace de llamada.
- Prioridad: Must. Relación: RF-30, CU-08.

### HU-17 · Registrar contactos de emergencia

**Como** usuario **quiero** guardar a mis familiares con su teléfono **para** llamarlos con un toque.

- CA1: nombre y teléfono son obligatorios.
- CA2: puedo eliminar un contacto; solo veo y elimino los míos.
- CA3: puedo llamar al contacto desde la lista.
- Prioridad: Must. Relación: RF-31, RF-32, RF-33.

### HU-18 · Identificar enlaces sospechosos

**Como** usuario **quiero** pegar un enlace y ver si es seguro **para** no caer en fraudes.

- CA1: el resultado usa un semáforo (verde, amarillo, rojo) con una explicación sencilla.
- CA2: se detectan marcas imitadas, acortadores y terminaciones sospechosas.
- CA3: la página explica qué hacer antes de abrir el enlace.
- Prioridad: Should. Relación: RF-34, CU-09.

### HU-19 · Conocer las estafas más comunes

**Como** usuario **quiero** ver tarjetas con estafas comunes **para** reconocerlas a tiempo.

- CA1: incluye premios falsos, suplantación de familiares, mensajes bancarios falsos, clonación de WhatsApp, ofertas de empleo falsas, códigos QR falsos y falso soporte técnico.
- CA2: cada tarjeta permite aumentar la letra, activar alto contraste y leer en voz alta.
- Prioridad: Should. Relación: RF-35, RF-36.

### HU-20 · Proteger mi privacidad

**Como** usuario **quiero** aprender a configurar mi privacidad **para** controlar quién ve mis fotos y publicaciones.

- CA1: hay tarjetas sobre público, solo amigos, solo yo, ubicación en tiempo real, permisos de apps, verificación en dos pasos y revisión periódica.
- CA2: puedo escuchar cada tarjeta en voz alta.
- Prioridad: Should. Relación: RF-37.

### HU-21 · Entender palabras de internet

**Como** usuario **quiero** buscar el significado de términos como "stories", "hashtag" o "VPN" **para** entender los mensajes que recibo.

- CA1: puedo buscar por palabra, alias o emoji, y filtrar por categoría.
- CA2: si no hay resultados, veo sugerencias.
- CA3: puedo escuchar la explicación.
- Prioridad: Could. Relación: RF-38, CU-11.

### HU-22 · Conocer aplicaciones útiles

**Como** usuario **quiero** ver fichas de las apps más comunes **para** saber para qué sirve cada una.

- CA1: hay fichas de Instagram, Facebook, WhatsApp, YouTube, TikTok y Google Maps.
- Prioridad: Could. Relación: RF-39.

### HU-23 · Escuchar radio y jugar para aprender

**Como** usuario **quiero** escuchar episodios y jugar **para** aprender de forma amena.

- CA1: hay 4 episodios con audio, puntos clave y lectura del guion.
- CA2: hay tres juegos: Sopa de letras, Adivina la pareja y Adivina la app.
- CA3: los juegos se pueden usar con el teclado y al ganar se lee el resultado en voz alta.
- Prioridad: Could. Relación: RF-40, RF-41.

### HU-24 · Encontrar lugares cercanos

**Como** usuario **quiero** ver en un mapa hospitales, bancos, bibliotecas y otros servicios cercanos **para** llegar fácilmente.

- CA1: el sistema pide permiso de ubicación y, si no lo doy, permite buscar una dirección.
- CA2: puedo filtrar por categoría y ver lugares en un radio de 5 km.
- CA3: puedo ver la ruta en carro, a pie o en bicicleta.
- Prioridad: Could. Relación: RF-42, CU-15.

### HU-25 · Ajustar la aplicación a mi vista

**Como** usuario **quiero** agrandar el texto y usar modo oscuro **para** leer con comodidad.

- CA1: el tamaño del texto va de 80 % a 160 %.
- CA2: los cambios se aplican al instante y se recuerdan en ese dispositivo.
- Prioridad: Should. Relación: RF-44, CU-16.

### HU-26 · Consultar a TecnoIA

**Como** usuario **quiero** hacer preguntas sobre tecnología en lenguaje sencillo **para** resolver dudas sin llamar a alguien.

- CA1: solo usuarios con sesión iniciada pueden usar el chat.
- CA2: si el servicio de IA falla, veo un mensaje de error sin cerrar la página.
- Prioridad: Could (falta la pantalla). Relación: RF-43, CU-17.

## Épica 5 – Administración

### HU-27 · Ver el resumen del sistema

**Como** administrador **quiero** ver cuántos usuarios hay y la actividad reciente **para** vigilar el uso de la plataforma.

- CA1: el resumen muestra usuarios, activos, administradores y total de actividades.
- CA2: un usuario sin rol de administrador recibe 403.
- Prioridad: Must. Relación: RF-46, CU-18.

### HU-28 · Administrar usuarios

**Como** administrador **quiero** buscar, editar, activar, desactivar o eliminar usuarios **para** mantener la plataforma segura.

- CA1: no puedo desactivar ni eliminar mi propia cuenta.
- CA2: no puedo usar un correo o un celular que ya pertenece a otro usuario (409).
- CA3: un usuario inactivo no puede iniciar sesión.
- Prioridad: Must. Relación: RF-47 a RF-50, CU-19.

### HU-29 · Consultar la actividad de los usuarios

**Como** administrador **quiero** ver el historial de acciones **para** dar seguimiento al avance de cada persona.

- CA1: se listan inicios de sesión, cuentas creadas, tutoriales y quizzes completados, contactos agregados y cambios de contraseña, con fecha y hora.
- Prioridad: Should. Relación: RF-51, RF-52, CU-20.

### HU-30 · Gestionar tutoriales y quizzes

**Como** administrador (o editor de contenido) **quiero** crear tutoriales y preguntas de quiz **para** mantener el contenido actualizado.

- CA1: el slug solo admite minúsculas, números, guion y guion bajo.
- CA2: los cambios se reflejan en la pantalla de tutoriales.
- CA3: un tutorial con progreso registrado no se elimina; se marca como inactivo (no se cumple: el servicio actual lo elimina junto con el progreso).
- Prioridad: Could (fase siguiente). Relación: RF-53, RF-54, RF-62, CU-21.

# 6. Matriz de trazabilidad

| Caso de uso | Historias | Requisitos funcionales |
|---|---|---|
| CU-01 Crear cuenta | HU-01 | RF-01, RF-02 |
| CU-02 Iniciar sesión | HU-02 | RF-03, RF-06, RF-07, RF-12, RF-59 |
| CU-03 Iniciar con SMS | HU-03 | RF-04, RF-05 |
| CU-04 Recuperar contraseña | HU-04 | RF-08, RF-09 |
| CU-05 Cerrar sesión | HU-05 | RF-10, RF-11 |
| CU-06 Realizar tutorial | HU-06 a HU-10 | RF-13 a RF-20 |
| CU-07 Presentar quiz | HU-11 a HU-15 | RF-21 a RF-29 |
| CU-08 Emergencia | HU-16, HU-17 | RF-30 a RF-33 |
| CU-09 Verificar enlace | HU-18 | RF-34 |
| CU-10 Estafas y privacidad | HU-19, HU-20 | RF-35 a RF-37 |
| CU-11 Traductor | HU-21 | RF-38 |
| CU-12 Aplicaciones | HU-22 | RF-39 |
| CU-13 Radio y CU-14 Juegos | HU-23 | RF-40, RF-41 |
| CU-15 Mapa | HU-24 | RF-42 |
| CU-16 Configuración | HU-25 | RF-44 |
| CU-17 TecnoIA | HU-26 | RF-43, RF-60, RF-61 |
| CU-18 Resumen | HU-27 | RF-46 |
| CU-19 Administrar usuarios | HU-28 | RF-47 a RF-50 |
| CU-20 Actividades | HU-29 | RF-51, RF-52 |
| CU-21 Tutoriales y quizzes (admin) | HU-30 | RF-53, RF-54, RF-62 |

# 7. Hallazgos técnicos para el equipo

Se revisó el repositorio final (commit 3790d54) contra esta documentación. Frente a la versión 4.0, el código ya agregó los servicios de administración de tutoriales y quizzes, el guardado del resultado del quiz, la protección de rutas por rol en el frontend y sacó tecnoguia.db del control de versiones. Quedan estas diferencias; conviene resolverlas antes de la entrega o la demostración.

| N.º | Hallazgo | Efecto | Sugerencia |
|---|---|---|---|
| 1 | El servicio POST /api/quiz busca el quiz «quiz_redes_sociales» en la tabla quizzes, pero seed.py lo carga como un tutorial más y no crea esa fila. | En una base nueva, guardar el resultado del quiz responde 404 hasta que un administrador cargue una pregunta con ese slug. | Crear el quiz en seed.py o cargar sus preguntas desde el panel antes de usarlo. |
| 2 | SECRET_KEY tiene un valor por defecto en el código y OTP_MODO_PRUEBA es «true» por omisión. El archivo tecnoguia.db ya no se versiona (.gitignore), pero sigue en el historial del repositorio con datos de usuarios. | Riesgo al publicar: sesiones que se pueden falsificar con la clave por defecto, códigos SMS que solo salen en la terminal y datos personales recuperables del historial. | Definir una SECRET_KEY real, usar OTP_MODO_PRUEBA=false en producción y, si el repositorio es público, limpiar el historial y cambiar las contraseñas de esas cuentas. |
| 3 | En App.jsx la ruta /inicio-usuario está declarada entre las rutas públicas (con el chat) y otra vez dentro del grupo protegido; gana la primera. RutaProtegida solo revisa el almacenamiento del navegador. | La pantalla de inicio del usuario abre sin sesión. Los servicios sí validan el token en el servidor. | Dejar solo la ruta protegida y montar ChatBot dentro de ella. |
| 4 | TecnoIA: el servicio POST /api/chat no tiene pantalla y su indicación es genérica («temas tecnológicos»). El inicio carga un chat externo de Botpress desde el componente ChatBot. La pantalla Historial está vacía. | No hay certeza de que el asistente se limite a los temas de TecnoGuía; Historial no muestra nada. | Confirmar la configuración de Botpress (o crear la pantalla del chat propio) y completar o retirar Historial. |
| 5 | Los pasos de los tutoriales y las preguntas del quiz están escritos en el frontend. seed.py carga los 13 tutoriales y el quiz, pero no los pasos ni las preguntas; esas tablas solo se llenan desde el panel (preguntas) o quedan vacías (pasos). | El catálogo no se sirve desde la base de datos. | Servir tutoriales y preguntas desde la base de datos. |
| 6 | Existen los servicios /api/preferencias y /api/lugares y sus tablas, pero el frontend guarda las preferencias en el navegador y el mapa no guarda lugares. El detector de enlaces, las estafas, la privacidad, la radio y el traductor usan solo contenido local. | Esas tablas y servicios no se usan. | Conectar las pantallas o dejarlos como trabajo futuro. |
| 7 | Faltan los archivos de audio de Radio (/audio/episodio-N.mp3) y las imágenes de los tutoriales (solo hay un LEEME en public/img/tutoriales). | Los episodios no se reproducen en audio. | Agregar los archivos o retirar las referencias. |
| 8 | La carpeta docs del repositorio (v2.1) habla de correo y numera los casos de uso UC-01 a UC-10, y README_RED.txt todavía menciona la recuperación por correo. La propuesta pide PostgreSQL; el código usa SQLite por defecto y MySQL con DB_URL. | Confusión al instalar y al revisar. | Reemplazar docs por esta versión, actualizar el README y aclarar que PostgreSQL requiere agregar su controlador. |
| 9 | La carpeta backend/server contiene un servidor Node (index.js) para recuperar la contraseña con Twilio Verify. Sus funciones buscarUsuarioPorTelefono y actualizarPassword son plantillas sin conectar, y la aplicación usa el flujo de FastAPI. El inicio de sesión por SMS (RF-04 y RF-05) no tiene ruta. | Código duplicado que no se usa; esas funciones no están disponibles. | Retirar backend/server o conectarlo; crear las rutas de SMS o retirarlas de la propuesta. |
| 10 | La propuesta define el rol Editor de contenido; el código solo tiene usuario y admin. | El editor no puede existir con permisos propios. | Agregar el rol y limitar sus rutas al contenido. |

# 8. Diagramas del sistema

Los diagramas siguientes están hechos a partir del repositorio final y de la información de este documento. Sirven para revisar el diseño con el equipo y con el Product Owner.

## 8.1 Arquitectura cliente-servidor

![Figura 7. Arquitectura cliente-servidor de TecnoGuía.](png/arquitectura.png){width=6.3in}

El navegador (React) habla con el servidor FastAPI por HTTPS y JSON con token JWT. El servidor guarda los datos en la base relacional y consulta OpenAI y Twilio; el navegador consulta directamente OpenStreetMap y el chat de Botpress. El recuadro punteado muestra el despliegue objetivo en Google Cloud, que sigue pendiente (RNF-28).

## 8.2 Casos de uso por módulo

![Figura 8. Casos de uso agrupados por módulo y actores.](png/cu.png){width=6.3in}

Los 21 casos de uso de la sección 4 quedan agrupados en siete módulos. El usuario participa en seis; el administrador, en administración y acceso; los servicios externos apoyan el acceso (SMS), la ayuda diaria (mapas) y TecnoIA.

## 8.3 Modelo de datos

![Figura 9. Modelo de datos.](png/er.png){width=6.3in}

Muestra las 14 tablas de backend/models.py. Los pasos de los tutoriales y las preguntas del quiz siguen escritos en el frontend (hallazgo 5), y las tablas de preferencias y lugares guardados aún no las usa el frontend (hallazgo 6).

### Diccionario de datos

Base de datos tecnoguia_db (MySQL), 14 tablas. Los campos y las llaves se verificaron contra backend/models.py; los tipos y las descripciones vienen del documento «TecnoGuía – Modelo de datos» del equipo. PK = llave primaria, FK = llave foránea, UQ = único.

### 8.3.1 Tabla: usuarios

Personas registradas en TecnoGuía (adultos mayores y administradores).

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador único del usuario |
| nombre | VARCHAR(120) |  | Nombre completo. Obligatorio |
| correo | VARCHAR(150) | UQ | Correo de acceso. Único, obligatorio, indexado |
| telefono | VARCHAR(13) | UQ | Teléfono en formato +573XXXXXXXXX (validado por CHECK). Único, obligatorio |
| contrasena_hash | VARCHAR(255) |  | Contraseña cifrada. Obligatoria |
| rol | VARCHAR(20) |  | Valores permitidos: 'usuario' o 'admin'. Por defecto 'usuario' |
| estado | VARCHAR(20) |  | Valores permitidos: 'activo' o 'inactivo'. Por defecto 'activo' |
| fecha_registro | DATETIME |  | Se asigna automáticamente al registrarse |
| codigo_hash | VARCHAR(64) |  | Opcional. Columna agregada con ALTER TABLE |

### 8.3.2 Tabla: preferencias_usuario

Preferencias de accesibilidad de cada usuario (relación 1 a 1 con usuarios).

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| usuario_id | INT | PK, FK | Usuario dueño de las preferencias. Borrado en cascada |
| tamano_texto | INT |  | Tamaño de texto entre 50 y 200. Por defecto 100 |
| modo_oscuro | TINYINT(1) |  | Modo oscuro activado (1 = sí). Por defecto 0 |
| comandos_voz | TINYINT(1) |  | Comandos de voz activados. Por defecto 1 |
| leer_en_voz | TINYINT(1) |  | Lectura en voz alta activada. Por defecto 0 |
| notificaciones | TINYINT(1) |  | Notificaciones activadas. Por defecto 0 |
| fecha_actualizacion | DATETIME |  | Se asigna al crear y se actualiza en cada cambio |

### 8.3.3 Tabla: actividades

Registro de acciones realizadas dentro de la plataforma.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador de la actividad |
| usuario_id | INT | FK | Usuario que realizó la acción. Obligatorio, indexado. Borrado en cascada |
| accion | VARCHAR(255) |  | Descripción de la acción. Obligatoria |
| fecha | DATETIME |  | Fecha y hora de la acción. Automática, indexada |

### 8.3.4 Tabla: tutoriales

Tutoriales de alfabetización digital.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del tutorial |
| slug | VARCHAR(80) | UQ | Identificador amigable para URL. Único, obligatorio |
| titulo | VARCHAR(150) |  | Título del tutorial. Obligatorio |
| red | VARCHAR(50) |  | Red o aplicación del tutorial. Obligatoria. Por defecto 'General' |
| descripcion | TEXT |  | Descripción completa. Opcional |
| icono | VARCHAR(50) |  | Nombre o ruta del ícono. Opcional |
| duracion | VARCHAR(30) |  | Duración aproximada. Opcional |
| resumen | TEXT |  | Resumen corto. Opcional |
| seguridad | TEXT |  | Recomendaciones de seguridad. Opcional |
| orden | INT |  | Posición en la lista. Por defecto 0, indexada |
| publicado | TINYINT(1) |  | Publicado (1 = sí). Por defecto 1 |
| creado_por_id | INT | FK | Usuario que creó el tutorial. Opcional; si se borra el usuario queda en NULL |
| fecha_creacion | DATETIME |  | Fecha de creación. Automática |

### 8.3.5 Tabla: pasos_tutorial

Pasos ordenados de cada tutorial.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del paso |
| tutorial_id | INT | FK | Tutorial al que pertenece. Obligatorio. Borrado en cascada |
| numero | INT |  | Número del paso. Obligatorio, único junto con tutorial_id |
| texto | TEXT |  | Explicación del paso. Obligatoria |
| practica | TEXT |  | Ejercicio práctico del paso. Obligatorio |

### 8.3.6 Tabla: progreso_usuario

Avance de cada usuario en cada tutorial.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del registro de progreso |
| usuario_id | INT | FK | Usuario que avanza. Borrado en cascada |
| tutorial_id | INT | FK | Tutorial en curso. Borrado en cascada. Único junto con usuario_id |
| estado | VARCHAR(20) |  | Valores permitidos: 'no_iniciado', 'en_progreso', 'completado'. Por defecto 'no_iniciado' |
| porcentaje | INT |  | Avance entre 0 y 100. Por defecto 0 |
| puntaje | INT |  | Puntaje obtenido. Opcional |
| fecha_actualizacion | DATETIME |  | Se actualiza automáticamente en cada cambio |

### 8.3.7 Tabla: quizzes

Cuestionarios o evaluaciones sobre temas digitales.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del quiz |
| slug | VARCHAR(50) | UQ | Identificador amigable para URL. Único, obligatorio |
| titulo | VARCHAR(150) |  | Título del quiz. Obligatorio |
| descripcion | TEXT |  | Descripción del quiz. Opcional |
| publicado | TINYINT(1) |  | Publicado (1 = sí). Por defecto 1 |
| creado_por_id | INT | FK | Usuario administrador que creó el quiz. Opcional; si se borra el usuario queda en NULL |
| fecha_creacion | DATETIME |  | Fecha de creación. Automática |

### 8.3.8 Tabla: preguntas_quiz

Preguntas que pertenecen a un quiz.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador de la pregunta |
| quiz_id | INT | FK | Quiz al que pertenece. Obligatorio. Borrado en cascada |
| tema | VARCHAR(50) |  | Tema de la pregunta. Obligatorio |
| orden | INT |  | Posición dentro del quiz. Por defecto 0, único junto con quiz_id |
| texto | TEXT |  | Enunciado de la pregunta. Obligatorio |
| explicacion | TEXT |  | Explicación de la respuesta correcta. Obligatoria |

### 8.3.9 Tabla: respuestas_quiz

Opciones de respuesta de cada pregunta.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador de la opción |
| pregunta_id | INT | FK | Pregunta a la que pertenece. Borrado en cascada |
| texto | VARCHAR(255) |  | Texto de la opción. Obligatorio |
| es_correcta | TINYINT(1) |  | Es la respuesta correcta (1 = sí). Por defecto 0 |
| orden | INT |  | Posición de la opción. Por defecto 0, único junto con pregunta_id |

### 8.3.10 Tabla: resultados_quiz

Resultado final de un usuario al presentar un quiz.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del resultado |
| usuario_id | INT | FK | Usuario que presentó el quiz. Borrado en cascada |
| quiz_id | INT | FK | Quiz presentado. Borrado en cascada |
| puntaje | INT |  | Respuestas correctas. Entre 0 y total_preguntas |
| total_preguntas | INT |  | Total de preguntas del intento. Por defecto 0 |
| porcentaje | INT |  | Porcentaje de aciertos. Entre 0 y 100 |
| fecha | DATETIME |  | Fecha y hora del intento. Automática |

### 8.3.11 Tabla: respuestas_usuario

Respuesta dada por el usuario a cada pregunta de un intento.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador de la respuesta |
| resultado_id | INT | FK | Intento al que pertenece. Borrado en cascada. Único junto con pregunta_id |
| pregunta_id | INT | FK | Pregunta respondida. Borrado en cascada |
| respuesta_id | INT | FK | Opción elegida. Opcional; si se borra la opción queda en NULL |
| es_correcta | TINYINT(1) |  | Obligatorio. Se copia al responder para conservar el historial |
| fecha | DATETIME |  | Fecha y hora de la respuesta. Automática |

### 8.3.12 Tabla: lugares_guardados

Lugares de interés guardados por el usuario.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del lugar |
| usuario_id | INT | FK | Usuario que guardó el lugar. Obligatorio, indexado. Borrado en cascada |
| nombre | VARCHAR(150) |  | Nombre del lugar. Obligatorio |
| categoria | VARCHAR(50) |  | Tipo de lugar. Opcional |
| direccion | VARCHAR(255) |  | Dirección. Opcional |
| latitud | DECIMAL(9,6) |  | Obligatoria. Entre -90 y 90 |
| longitud | DECIMAL(9,6) |  | Obligatoria. Entre -180 y 180 |
| fecha_creacion | DATETIME |  | Fecha en que se guardó. Automática |

### 8.3.13 Tabla: contactos_emergencia

Contactos configurados por el usuario para emergencias.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del contacto |
| usuario_id | INT | FK | Usuario dueño del contacto. Obligatorio, indexado. Borrado en cascada |
| nombre | VARCHAR(120) |  | Nombre del contacto. Obligatorio |
| telefono | VARCHAR(30) |  | Teléfono del contacto. Obligatorio |
| parentesco | VARCHAR(50) |  | Relación con el usuario. Obligatoria. Por defecto 'Familiar' |
| fecha_creacion | DATETIME |  | Fecha de creación. Automática |

### 8.3.14 Tabla: codigos_otp

Códigos de un solo uso enviados por SMS. No tiene llave foránea hacia usuarios.

| Campo | Tipo de dato | Llave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del código |
| telefono | VARCHAR(13) |  | Teléfono al que se envió. Obligatorio, indexado |
| codigo_hash | VARCHAR(64) |  | Código cifrado. Obligatorio |
| creado | DATETIME |  | Fecha de generación. Automática |
| expira | DATETIME |  | Fecha de vencimiento. Obligatoria, indexada |
| intentos | INT |  | Intentos de validación. Por defecto 0 |
| usado | TINYINT(1) |  | Ya fue usado (1 = sí). Por defecto 0 |

### 8.3.15 Relaciones entre tablas

Son 16 relaciones. «0..1 a N» significa que la llave foránea es opcional.

| Tabla origen | Cardinalidad | Tabla destino | Descripción |
|---|---|---|---|
| usuarios | 1 a 1 | preferencias_usuario | tiene |
| usuarios | 1 a N | actividades | registra |
| usuarios | 1 a N | progreso_usuario | avanza |
| tutoriales | 1 a N | progreso_usuario | tiene avance de |
| tutoriales | 1 a N | pasos_tutorial | tiene pasos |
| usuarios | 0..1 a N | tutoriales | crea |
| usuarios | 1 a N | lugares_guardados | guarda |
| usuarios | 1 a N | contactos_emergencia | configura |
| usuarios | 0..1 a N | quizzes | crea |
| usuarios | 1 a N | resultados_quiz | obtiene |
| quizzes | 1 a N | resultados_quiz | se evalúa en |
| quizzes | 1 a N | preguntas_quiz | contiene |
| preguntas_quiz | 1 a N | respuestas_quiz | tiene opciones |
| resultados_quiz | 1 a N | respuestas_usuario | detalla |
| preguntas_quiz | 1 a N | respuestas_usuario | es respondida en |
| respuestas_quiz | 0..1 a N | respuestas_usuario | es elegida en |

## 8.4 Secuencia: recuperar la contraseña con código SMS

![Figura 10. Secuencia del caso de uso CU-04.](png/secuencia.png){width=6.3in}

Muestra el orden de los mensajes entre el usuario, el frontend, la API, la base de datos y Twilio, con los límites de seguridad (60 segundos entre pedidos, 5 minutos de vigencia y 5 intentos). Es el único flujo de códigos SMS que está implementado.

## 8.5 Fases de la metodología en Cascada

![Figura 11. Estado de las fases del proyecto.](png/cascada.png){width=6.3in}

Ubica el avance en las cinco fases del RNF-29. Lo pendiente es lo que más pesa para la entrega: pruebas de usabilidad con adultos mayores (RF-66) y despliegue en Google Cloud (RNF-28).

## 8.6 Estado de los requisitos funcionales

![Figura 12. Estado y prioridad de los requisitos funcionales.](png/estado.png){width=6.3in}

De los 66 requisitos funcionales, **53 están implementados (80 %)**, 6 son parciales y 7 están pendientes. Los 34 requisitos Must son la base del producto; los que aún no están completos son RF-27, RF-61 (ver la sección 7).


# 9. Fuentes y notas de verificación

## 9.1 Fuentes consultadas

**Colombia**

- DANE. Boletín técnico ENTIC Hogares 2024 (1 de agosto de 2025): [bol-ENTICHogares-2024.pdf](https://www.dane.gov.co/files/operaciones/ENTIC/bol-ENTICHogares-2024.pdf). Uso de internet 79,3 %, hogares con internet 65,6 %.
- DANE. Boletín técnico ECV 2024 (24 de abril de 2025): [bol-ECV-2024.pdf](https://www.dane.gov.co/files/operaciones/ECV/bol-ECV-2024.pdf). Hogares con internet 65,6 %; no publica uso por edad.
- DANE. Nota estadística «Personas mayores en Colombia: hacia la inclusión y la participación» (2022): [oct-2022-nota-estadistica-personas-mayores-en-colombia.pdf](https://www.dane.gov.co/files/investigaciones/notas-estadisticas/oct-2022-nota-estadistica-personas-mayores-en-colombia.pdf). Población 60+, analfabetismo, uso de internet (ECV 2020).
- Colprensa en El País (31 de diciembre de 2025): [Cibercrimen en Colombia cierra 2025 con 13 mil casos](https://www.elpais.com.co/colombia/cibercrimen-en-colombia-cierra-2025-con-13-mil-casos-alerta-por-modalidades-de-fraude-3146.html). Balance de la Dijín y el Centro Cibernético Policial.
- Marketing4eCommerce (diciembre de 2025), con datos del Centro Cibernético Policial y Noticias RCN: [Colombia presentó más de 64 mil denuncias por fraudes digitales](https://marketing4ecommerce.co/fraudes-digitales-colombia-denuncias-por-estafa/).

**Internacional**

- FBI, IC3. [Elder Fraud, in Focus](https://www.fbi.gov/news/stories/elder-fraud-in-focus) (cifras 2023) e [Informe anual IC3 2024](https://ic3.gov/AnnualReport/Reports/2024_IC3Report.pdf).
- AARP. [Cobertura del informe del FBI 2024](https://www.aarp.org/money/scams-fraud/fbi-report-fraud-2024/) (cifras de mayores de 60 en 2024).
- W3C. [Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).
- Google Cloud. [Cloud Run Service Level Agreement](https://cloud.google.com/run/sla).

## 9.2 Notas de verificación

- Las cifras de **personas mayores** (uso de internet, razones y actividades) son de la ECV 2020 porque es el último dato por edad que se pudo comprobar en fuentes oficiales. Los datos de 2024 solo están por total, zona y departamento.
- Las cifras del **FBI de 2024** son aproximadas porque se tomaron de una fuente secundaria (AARP). Las de 2023 vienen de la publicación del FBI.
- Los valores de la tabla de **contraste** se calcularon con la fórmula de luminancia relativa de WCAG 2.2 y los colores de tokens.css. No se revisó en qué pantallas se usa cada combinación.
- El **modelo de datos** (figura 9) y su diccionario, la arquitectura (figura 7) y la secuencia (figura 10) se tomaron del código del repositorio (commit 3790d54).
- Los conteos de la figura 12 se calcularon de las tablas de requisitos de este mismo documento.
- El estado «Implementado» significa que el código tiene la función de punta a punta; no se ejecutó la aplicación ni se probó con credenciales reales de Twilio, OpenAI o Botpress.
