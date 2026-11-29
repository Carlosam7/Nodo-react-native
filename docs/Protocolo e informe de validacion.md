# Nodo

## Protocolo e informe de validación

Universidad del Norte

Taller de Diseño de Interacción y Programación Móvil

Diseño: Valery Bravo Londoño y Camilo Andrés Darce Hamburger.

Ingeniería: Carlos Alberto Arango Mejia, Carlos Andrés Galvis Pajaro, Esteban David Arnedo Dadul y Andrés Felipe Monserrat Ardila.

## 1. Introducción

Nodo es una aplicación móvil para el sistema de innovación de la Universidad del Norte. Facilita la publicación de ideas, la búsqueda de colaboradores, la formación de equipos y el seguimiento de proyectos. La validación combina un protocolo de usabilidad y pruebas técnicas con los resultados y evidencias disponibles del proyecto.

## 2. Objetivos y alcance

Comprobar que los estudiantes comprendan el propósito de Nodo y puedan completar sus tareas principales sin ayuda. Verificar también que la aplicación en React Native conserve los datos y aplique las reglas de negocio al interactuar con Roble.

Se evaluará el recorrido desde la exploración y creación de proyectos hasta la postulación, conformación del equipo y consulta del estado. También se revisarán las funciones de colaboración incorporadas en la versión actual. El protocolo contempla una validación de usabilidad con cinco estudiantes de diferentes carreras y una validación técnica con dos cuentas en dos celulares.

## 3. Metodología

Instalar o abrir la misma versión de Nodo en los dispositivos. Comprobar la conexión a internet y la disponibilidad de Roble. Preparar cuentas de prueba, un proyecto con cupos disponibles y datos ficticios. Registrar la fecha, versión, dispositivo y responsable de cada sesión. Informar a los participantes que se evalúa la aplicación, no sus capacidades, y solicitar autorización antes de grabar. Identificar a los participantes como P1 a P5, sin registrar contraseñas ni datos personales innecesarios.

## 4. Protocolo de validación

### 4.1. Prueba de comprensión

Mostrar la pantalla inicial sin explicar previamente la aplicación. Preguntar para qué creen que sirve y qué harían primero si quisieran crear un proyecto o participar en uno. Registrar sus respuestas y si identifican una acción adecuada sin ayuda.

Criterio de éxito: al menos cuatro de cinco estudiantes comprenden el propósito e identifican cómo empezar.

### 4.2. Prueba de usabilidad

Presentar el siguiente escenario: un estudiante tiene una idea y busca compañeros para desarrollarla. Otro estudiante quiere participar en un proyecto relacionado con sus habilidades.

Tarea 1. Crear una idea mediante la publicación de un proyecto con descripción, habilidades requeridas y cupos.

Tarea 2. Explorar ideas mediante el catálogo, la búsqueda y los filtros.

Tarea 3. Unirse a una idea mediante una postulación y consultar su estado.

Tarea 4. Crear un equipo mediante la aceptación de una solicitud desde la cuenta del líder.

Tarea 5. Recibir apoyo mediante la comunicación con un integrante aceptado en el chat del proyecto.

Tarea 6. Publicar un avance que describa un prototipo o una solución desarrollada. La publicación de archivos de prototipos no se considera verificada mediante esta tarea.

Tarea 7. Desarrollar una solución colaborativamente mediante el chat, la bitácora de avances y la consulta del estado.

Las tareas que requieren dos roles se ejecutarán con una cuenta de apoyo preparada por el equipo. El moderador leerá cada situación sin indicar dónde pulsar. Observará el recorrido y registrará si se completa sin ayuda, con ayuda o no se completa, además de errores, retrocesos por confusión y observaciones. Si el participante queda bloqueado, registrar el problema antes de ayudarlo.

Criterio principal: al menos cuatro de cinco estudiantes completan el flujo de crear un proyecto, postularse a otro y consultar su estado sin ayuda ni retrocesos por desorientación. Las demás tareas se registrarán individualmente como evidencia complementaria.

### 4.3. Prueba técnica

Usar dos celulares con cuentas diferentes. La cuenta A crea un proyecto con un cupo disponible. La cuenta B se postula. La cuenta A consulta la solicitud y la acepta. Verificar que B aparece como integrante, el cupo se reduce y el proyecto aparece en su perfil. Cerrar y abrir ambas aplicaciones y comprobar que los datos se conservan.

Repetir con otro proyecto para verificar el rechazo de una solicitud. Comprobar que no se permite la autopostulación, la postulación duplicada ni la aceptación cuando no hay cupos. Verificar que un integrante pueda publicar avances y utilizar el chat, pero no cambiar el estado del proyecto como líder. Comprobar las notificaciones internas cuando corresponda.

Criterio de éxito: la aceptación o el rechazo se conserva en Roble, los cupos y miembros coinciden con la decisión y los permisos se respetan. Registrar por separado cualquier falla de red o del servicio externo.

### 4.4. Registro y análisis

Por cada participante registrar: código, comprensión del propósito, identificación de la primera acción, resultado de cada tarea, ayudas, errores, retrocesos y observaciones. Por cada caso técnico registrar: dispositivo, cuenta, pasos, resultado esperado, resultado observado, estado y evidencia.

Calcular el porcentaje de participantes que cumplen cada criterio dividiendo el número de participantes que lo cumplen entre cinco y multiplicando por 100. No contar una tarea asistida como completada sin ayuda. Para las pruebas técnicas registrar aprobado, fallido o no ejecutado.

## 5. Resultados de validación

### 5.1. Evaluación de los recorridos de usuario

Se revisaron los recorridos definidos en el lienzo de alineación y su correspondencia con las pantallas y servicios del repositorio. Esta evaluación se basa en la estructura de la aplicación y no en observaciones de participantes.

Crear ideas. Existe una pantalla de creación de proyectos y un servicio que permite registrar iniciativas.

Explorar ideas. El catálogo incluye componentes de búsqueda, filtros por categoría y fichas de proyectos.

Unirse a una idea. La aplicación dispone de una pantalla de postulación, reglas de negocio y servicios para enviar solicitudes.

Crear un equipo. La administración de postulantes permite gestionar solicitudes. El modelo representa al equipo mediante el líder y los integrantes aceptados.

Recibir apoyo. El chat permite enviar y consultar mensajes entre el líder y los integrantes aceptados.

Publicar prototipos. La bitácora permite registrar avances mediante un título y una descripción. Esto permite comunicar el progreso de un prototipo, pero no acredita la publicación de archivos multimedia.

Desarrollar soluciones colaborativamente. Los módulos de chat, avances y estados permiten organizar la colaboración y consultar el progreso del proyecto.

Resultado de la revisión: se identificó una función relacionada con cada una de las siete tareas. La sexta se cubre mediante avances escritos, con la limitación indicada. La presencia de estas funciones no demuestra que los estudiantes completen las tareas sin ayuda.

El criterio de usabilidad establecido en el lienzo es que cuatro de cinco estudiantes completen el flujo prioritario sin asistencia. La revisión del código no permite medir este indicador.

### 5.2. Retroalimentación cualitativa

Varios estudiantes consideraron que Nodo tiene una interfaz sencilla, intuitiva y fácil de entender. Según el recuerdo general del equipo, la retroalimentación coincidió en estos aspectos.

La valoración cualitativa es favorable y coincide con el objetivo de diseño de facilitar la comprensión y la navegación. Esta retroalimentación no permite calcular tasas de éxito ni confirmar la ejecución de las siete tareas.

## 6. Resultados técnicos

### 6.1. Verificaciones reportadas

En el Pull Request 1, Implementar chat por proyecto y reorganizar la arquitectura, el equipo reportó 46 pruebas automatizadas aprobadas, verificaciones satisfactorias de TypeScript y lint, compilaciones generadas para web y Android y comprobaciones del funcionamiento del chat y de la eliminación visual de proyectos. También se reportó la creación de las columnas necesarias para chat y borrado lógico en Roble.

Fuente: https://github.com/Carlosam7/Nodo-react-native/pull/1

El repositorio contiene pruebas de aplicación, sesión, límites de arquitectura, repositorios y presentación. También incluye scripts de verificación y pruebas SQL relacionadas con migraciones y concurrencia. La existencia de estos archivos no demuestra por sí sola que todas las pruebas hayan sido ejecutadas en la versión final.

Fuente: https://github.com/Carlosam7/Nodo-react-native/tree/main/tests

### 6.2. Evaluación técnica de los flujos

Creación de proyectos y postulaciones. El repositorio separa las operaciones de creación de proyectos, envío de postulaciones y consulta de solicitudes mediante servicios de aplicación y repositorios de Roble.

Aceptación, rechazo y cupos. Existen reglas de aplicación y un servicio de decisión. La propuesta SQL incorporada en el segundo Pull Request aborda la actualización conjunta de la solicitud y los cupos para reducir inconsistencias.

Persistencia. La aplicación utiliza repositorios conectados a Roble y mecanismos de almacenamiento de sesión. Esta estructura permite recuperar información persistida, aunque su comportamiento al reabrir la aplicación en dos celulares requiere una ejecución específica.

Permisos. El servicio de chat restringe su acceso al líder y a los integrantes aceptados. La publicación de avances comprueba si el autor es líder o integrante y aplica las reglas correspondientes al cambio de estado.

Notificaciones. La versión actual incorpora un servicio de consulta, registro y marcado de notificaciones como leídas, junto con una pantalla para visualizarlas.

Resultado de la revisión: las operaciones y controles principales tienen una implementación identificable en el código. Los resultados de ejecución disponibles corresponden a las verificaciones reportadas en el primer Pull Request. La revisión estática no sustituye la prueba de integración con dos celulares ni confirma el estado de las migraciones en Roble.

## 7. Hallazgos e iteraciones

El Pull Request 1 identificó que la aceptación de solicitudes y la actualización de cupos se realizaban en operaciones separadas. El Pull Request 2 incorporó una propuesta de decisión atómica mediante PostgreSQL y migraciones para notificaciones internas. También añadió el servicio de notificaciones y ajustes en el manejo de sesión web. Estos cambios se integraron en la rama principal. No se dispone de un resultado de ejecución que confirme la aplicación de la decisión atómica en el entorno final de Roble.

Fuente: https://github.com/Carlosam7/Nodo-react-native/pull/2

La reorganización de la arquitectura, el chat, la edición y ocultamiento de proyectos y las notificaciones son cambios documentados en el repositorio. La revisión identifica como aspectos prioritarios la consistencia de cupos, la persistencia de solicitudes y la claridad del recorrido entre la postulación y la incorporación al equipo.

Se recomienda comprobar la decisión atómica en Roble, repetir las pruebas automatizadas sobre la versión final y evaluar los recorridos con estudiantes para determinar si las acciones pueden completarse sin asistencia.

### 7.1. Criterios de mejora

Si no se alcanza el criterio de comprensión, revisar los textos, iconos y pantalla inicial. Si falla la usabilidad, ajustar los pasos donde los participantes se desorientan. Si falla una regla técnica, corregirla y repetir la prueba; si depende de Roble, documentar la restricción. Diseño liderará la prueba con usuarios e Ingeniería la prueba técnica, con apoyo mutuo.

## 8. Conclusiones

Nodo cuenta con módulos que permiten explorar proyectos, publicar ideas, gestionar postulaciones, conformar equipos y compartir avances. El equipo reportó 46 pruebas automatizadas aprobadas y verificaciones satisfactorias de compilación, tipos y estilo de código en una versión anterior a la incorporación de notificaciones.

La revisión del repositorio permite establecer la cobertura funcional de los recorridos y reconocer las restricciones del sistema. La retroalimentación cualitativa aportada por el equipo señala una percepción favorable de la simplicidad y comprensión de la interfaz. Estos resultados no permiten establecer porcentajes de éxito de usuarios ni confirmar una prueba en dos dispositivos.

## 9. Referencias

Lienzo de alineación interdisciplinaria, secciones 3 y 6. Protocolo de entrega final del Taller de Diseño de Interacción.

Repositorio: https://github.com/Carlosam7/Nodo-react-native
