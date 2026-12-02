# ADR-0003: Qué es arquitectura y qué es infraestructura en SimiAccess

**Estado:** propuesto · 
**Integrantes:** 
1. Valentin Arenaza ccaccya
2. Yerymay Rayme Pimentel
3. Roger Paniura Ramos 

**Fecha:** 2026-12-02

## Contexto

SimiAccess es una aplicación web multimodal y adaptable a teléfonos y computadoras dirigida a personas quechuahablantes. Busca reducir las barreras lingüísticas y de comprensión de documentos mediante la extracción de texto de PDF e imágenes, su simplificación en español, su traducción al quechua chanka y la generación de audio en dicha variante. La aplicación mostrará las explicaciones escritas en español y quechua y permitirá escuchar esta última. No incluye preguntas por voz ni requiere registro de usuarios. Los resultados y documentos se guardarán únicamente si el usuario lo solicita.

El alcance es un MVP demostrativo para una hackathon, con presupuesto de S/ 0 y conexión de red hacia el backend. Se utilizarán modelos preentrenados sin entrenamiento propio. Se propone una arquitectura cliente-servidor y un backend monolítico modular en Python, con React en el cliente. Para garantizar que el demo no dependa de una instancia gratuita con memoria insuficiente, se propone ejecutar la inferencia en una computadora del equipo accesible desde el navegador del dispositivo de demostración. Vercel queda como candidato para alojar el frontend estático React y Render para una API ligera, previa validación. El demo integral local es la primera opción; publicar el frontend no garantiza acceso a la inferencia. No se ha acreditado todavía la implementación de estos componentes.

**Criterio de clasificación provisional:** arquitectura = estructura, contratos y propiedades observables del sistema; infraestructura = recursos, servicios y configuración que permiten ejecutarlo; ambas = una decisión con una promesa arquitectónica y una realización operativa diferenciables. Como no se dispone de la definición de «Puerta» de la guía completa, se interpreta 1 como difícil de revertir y 2 como reversible con costo moderado o bajo. El equipo debe contrastar esta nomenclatura con la guía docente. Los responsables indicados son roles, no asignaciones personales confirmadas.

## Tabla de decisiones

### Del sistema

| # | Decisión | Tipo | Puerta | Quién decide | Qué costaría cambiarla |
|---|---|---|---|---|---|
| S01 | Cliente web responsive en React (Vite y JavaScript propuestos), backend Python con API REST; monolito modular (FastAPI propuesto). | Arquitectura | 1 | Equipo técnico | Alto: reescribir componentes y contratos. |
| S02 | Aceptar PDF e imágenes; extraer texto con PyMuPDF y OCR Tesseract (propuestos), sin interpretación general de imágenes no textuales. | Arquitectura | 2 | Backend | Medio: sustituir adaptadores y ajustar pruebas. |
| S03 | Simplificar el texto en español antes de traducir; conservar cifras, fechas, negaciones y advertencias relevantes. Algoritmo/modelo pendiente de evaluación. | Arquitectura | 2 | IA y backend | Medio: ajustar calidad y pruebas de fidelidad. |
| S04 | Traducir mediante NLLB-200 preentrenado (variante distilled-600M propuesta; spa_Latn → quy_Latn) y evaluar QNIA como alternativa o complemento, pendiente de identificar su modelo y licencia. | Arquitectura | 2 | IA | Medio: adaptar interfaz, tokenización y pruebas lingüísticas. |
| S05 | Generar voz en quechua chanka mediante facebook/mms-tts-quy; entregar explicación escrita bilingüe y audio. | Arquitectura | 2 | IA y frontend | Medio: cambiar adaptador TTS y formato si fuese necesario. |
| S06 | Acceso como invitado sin cuentas; no habrá preguntas por voz en el MVP. | Arquitectura | 1 | Equipo | Alto si se agregan identidad, sesiones persistentes y control de acceso. |
| S07 | Guardado voluntario y descarga de resultados; conservar SQLite como tecnología prevista, con ubicación pendiente. Se propone descarga directa para el demo y evaluar SQLite WebAssembly o IndexedDB para historial privado del navegador; no persistir documentos en el servidor por defecto. | Ambas | 1 | Frontend y equipo | Medio-alto: migrar esquema y redefinir persistencia y privacidad. |
| S08 | Procesamiento en el backend, separado del navegador: CPU/GPU de una computadora del equipo para el demo; evaluar nube solo si pasa pruebas sin costo. | Ambas | 2 | Backend e infraestructura | Medio: cambiar endpoint, configuración y recursos de cómputo. |
| S09 | No conservar archivos en el backend tras el procesamiento; validar tipo y tamaño, evitar contenido en logs; en demo local usar archivos ficticios o anonimizados y red controlada. | Ambas | 1 | Equipo | Alto si se introduce almacenamiento remoto de datos personales. |
| S10 | Mantener el gasto incremental del demo en S/ 0 usando hardware existente y herramientas gratuitas. | Ambas | 2 | Equipo | Medio: cambiar servicios, cuotas y presupuesto. |
| S11 | Vercel como candidato para frontend estático React y Render para API ligera (no para cargar modelos sin prueba). Región de backend cloud pendiente; no hay región cloud desplegada para el demo local. | Infraestructura | 2 | Infraestructura | Bajo-medio: reconfigurar URL, región y despliegue. |
| S12 | Si falla OCR, traducción o voz, informar al usuario; no mostrar resultados inventados ni afirmar traducción certificada. | Arquitectura | 2 | Backend y frontend | Medio: ajustar contratos de error y pruebas. |

### Del pipeline

| # | Decisión | Tipo | Puerta | Quién decide | Qué costaría cambiarla |
|---|---|---|---|---|---|
| P01 | Usar GitHub Issues/Projects, ramas por tarea y PR que incluyan Closes #N. | Infraestructura | 2 | Equipo | Bajo: migrar flujo y tablero. |
| P02 | Proteger main; requerir al menos una aprobación de otro integrante y, al existir CI, comprobaciones exitosas. | Infraestructura | 2 | Administrador del repositorio | Bajo: cambiar reglas y permisos. |
| P03 | CI con GitHub Actions: comprobar Markdown inicialmente; añadir pruebas Python y React (npm ci, lint, tests y npm run build, según scripts disponibles) cuando existan sus componentes; usar dobles de IA para no descargar modelos en cada PR. | Infraestructura | 2 | Equipo técnico | Bajo-medio: modificar workflows y dependencias. |
| P04 | Autenticación del pipeline mediante GITHUB_TOKEN con permisos mínimos. OIDC y claves cloud no aplican al demo local; no almacenar secretos en Git. Si se adopta cloud, evaluar OIDC soportado o secretos de alcance mínimo. | Infraestructura | 2 | Infraestructura | Bajo-medio: modificar permisos y credenciales. |
| P05 | Despliegue manual del demo desde un commit aprobado de main; no CD automático en esta etapa. | Infraestructura | 2 | Responsable de demo | Bajo: automatizar y definir entorno. |
| P06 | Documentar ejecución reproducible en infra/ (dependencias, comandos, configuración y ruta de modelos); preparar configuración de Vercel/Render solo como opción condicionada; documentar URL de API y CORS o proxy del mismo origen. | Infraestructura | 2 | Infraestructura | Bajo-medio: actualizar archivos de configuración. |
| P07 | Validar el flujo completo, fidelidad lingüística y costo antes de aprobar la versión del demo; revisión humana con hablante de quechua chanka, cuando se disponga. | Ambas | 2 | Equipo y revisor | Medio: cambiar casos de prueba y criterios de aceptación. |

## Las «ambas», partidas

| # | Promesa arquitectónica | Realización de infraestructura |
|---|---|---|
| S07 | El usuario decide qué conservar y puede eliminarlo. | Descarga explícita de archivos al dispositivo; SQLite previsto, ubicación por validar (SQLite WASM en navegador como candidato). IndexedDB es alternativa propuesta para historial local; sin persistencia cloud por defecto. |
| S08 | El navegador consume una API y no necesita cargar los modelos de IA. | Backend e inferencia en equipo de demo CPU/GPU, mismo equipo o red controlada; cloud opcional previa prueba. |
| S09 | Los archivos no quedan retenidos en el servidor y no se exponen en registros. | Directorio temporal, limpieza al terminar incluso ante errores, límites de carga y logs sin texto; HTTPS si se publica en internet. |
| S10 | El MVP no requiere pagos ni suscripciones para el usuario o equipo. | Hardware existente, modelos con licencia compatible con demo no comercial y herramientas gratuitas. No se autoriza consumo facturable. |
| P07 | La explicación conserva significado y es comprensible en quechua chanka. | CI con fixtures no sensibles, pruebas locales de extremo a extremo y revisión humana documentada. |

## Dónde corre cada pieza

| Pieza | Servicio o ubicación propuesta | Región / persistencia |
|---|---|---|
| React (Vite propuesto) | Navegador de computadora o teléfono; frontend servido localmente en el demo. | Perú, dispositivo del usuario. |
| Frontend público opcional | Vercel, alojamiento estático del build de React. | CDN gestionada; no se selecciona región física. |
| SQLite y archivos guardados | Descargas en el dispositivo; historial SQLite pendiente de validar en entorno web (SQLite WASM candidato). | Local, bajo control del usuario; sin guardado remoto por defecto. |
| API Python/FastAPI | Computadora del equipo, accesible por la red controlada del demo. | Perú, sin región cloud. |
| Extracción PDF/OCR y simplificación | Mismo proceso o módulos del backend. | Equipo del demo, datos temporales. |
| NLLB-200 / QNIA (pendiente) | Inferencia en CPU/GPU local, según disponibilidad y medición. | Equipo del demo; pesos de modelo en disco local, sin conservar documentos. |
| MMS-TTS-QUY | Backend local, audio temporal. | Equipo del demo. |
| Repositorio y CI | GitHub y runners hospedados de GitHub Actions. | Servicio gestionado; región física no confirmada ni seleccionada. |
| API ligera opcional | Render Free, solo si es viable y sin costo; no se asume conexión automática a inferencia local. | Región por confirmar (Oregon candidata); sistema de archivos efímero. |

Flujo: PDF/imagen → extracción → simplificación en español → traducción quechua chanka → síntesis de voz → respuesta bilingüe y audio → guardado local opcional.

Render Free ofrece 512 MB de RAM, insuficientes para asumir que NLLB-200 distilled-600M y PyTorch se ejecutarán sin problemas. Vercel tiene límites de empaquetado y ejecución. Por ello no se promete un servicio de inferencia público gratuito. La alternativa local requiere acceso del navegador al backend (mismo equipo o red controlada) y comprobar memoria y rendimiento. Se recomienda servir el build React y la API bajo un mismo origen local para el demo. Si se publica el frontend en Vercel, el backend debe ser accesible por HTTPS desde el navegador y configurar CORS si usa otro origen; no se supone que Vercel pueda acceder a un servidor privado local. Si se exige un despliegue público, se debe revisar este ADR antes de aprobarlo.

## Cómo se lo pedimos a la IA

**Pedido original (resumen de la interacción):** «SimiAccess es un proyecto multimodal que recibe un PDF o imagen para que el usuario quechuahablante pueda escuchar una explicación en su idioma, en palabras sencillas. Hazme preguntas antes de iniciar. Elaborar el ADR-0003 siguiendo las secciones de la plantilla y el trabajo mediante PR». Luego se especificaron inicialmente Flutter, Python, quechua chanka, NLLB-200/QNIA, MMS-TTS-QUY, SQLite, acceso invitado, guardado opcional, presupuesto S/ 0 y alcance de hackathon. Posteriormente el equipo cambió el alcance del MVP a una aplicación web React en lugar de Flutter móvil.

**Corrección incorporada en el borrador:** el cambio confirmado a React exige revisar el almacenamiento de navegador, los comandos de CI y el alojamiento estático. Vite, la descarga explícita y la ubicación de SQLite son propuestas, no decisiones aprobadas. Además, la idea inicial de desplegar todo en Render o Vercel se separó de la necesidad de inferencia. Al contrastar los límites de memoria y ejecución con el tamaño de los modelos, se propuso el cómputo local para el demo y nube únicamente como opción validada. Además, se distinguió traducción de simplificación: NLLB y TTS por sí solos no garantizan explicaciones en lenguaje sencillo. Las recomendaciones técnicas de esta corrección quedan pendientes de validación del equipo.

## Consecuencias

- Beneficios: interfaz web responsive accesible, sin instalar una app nativa, salida escrita y auditiva bilingüe, menor fricción al no exigir registro, separación de módulos y menor costo operativo del demo.
- Limitaciones: requiere conexión al backend; la demo local no equivale a un servicio público ni a una aplicación con modo offline. El navegador necesita acceso al backend. OCR se limita a texto legible; fotos sin texto, manuscritos y PDF complejos pueden fallar. Traducción y pronunciación requieren validación por hablantes de quechua chanka.
- Riesgos: latencia, memoria y errores de traducción; no usar la salida como traducción médica/legal certificada. Emplear archivos ficticios o anonimizados para la hackathon. No comercializar modelos con licencia CC BY-NC 4.0 sin revisar condiciones.
- Mitigaciones: limitar cargas inicialmente (propuesta: 5 MB y 3 páginas), dividir texto en segmentos adecuados al modelo, medir latencia y RAM, conservar información crítica al simplificar, informar errores y borrar temporales. Los límites son propuestas de MVP, no mediciones.
- Pendientes: confirmar Vite, framework de backend, ubicación de SQLite, OCR, algoritmo de simplificación, identificación/licencia de QNIA, ubicación definitiva de inferencia, roles y definición de puerta según la guía; verificar hardware, flujo bilingüe, audio y guardado/borrado. No entrenar modelos en esta fase.

## Evidencia

- Repositorio: https://github.com/valexall/simiAccess — al revisar, main mostraba `.gitignore` y `traduccion.py` (comprobación de PyTorch/CUDA); no es evidencia de inferencia implementada.
- NLLB-200: https://huggingface.co/facebook/nllb-200-distilled-600M
- Código de idioma: https://huggingface.co/spaces/UNESCO/nllb/blob/main/flores.py
- MMS-TTS Ayacucho: https://huggingface.co/facebook/mms-tts-quy/blob/main/README.md
- Límites de Render: https://render.com/docs/compute-plans y https://render.com/docs/free
- React en Vercel: https://vercel.com/kb/guide/deploying-react-with-vercel
- Vite: https://vite.dev/guide/static-deploy.html
- Límites de Vercel: https://vercel.com/docs/functions/limitations
- Protección de ramas: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches
- Tablero/Issues: [enlaces reales pendientes]. PR del esqueleto: [pendiente]. PR de decisiones del sistema: [pendiente]. PR del pipeline: [pendiente]. PR de ambas y ubicación: [pendiente]. PR de IA y consecuencias: [pendiente].
- CI ejecutada: [enlace a ejecución real pendiente]. Infraestructura: [ruta y PR pendiente, después del ADR]. Prueba de demo y revisión lingüística: [evidencias pendientes].

No se considera aceptado este ADR hasta que el equipo revise las propuestas y adjunte la evidencia real de los PR y sus aprobaciones.
