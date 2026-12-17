# Actividad 5: Integración de inteligencia artificial local con Ollama

## 1. Información general

**Estudiante:** Norma Alice Isu Arteaga  
**Carrera:** Ingeniería de Sistemas  
**Universidad:** Universidad Privada Domingo Savio (UPDS)  
**Asignatura:** Diseño Web II  
**Proyecto:** Aplicación de gestión de tareas con asistente de inteligencia artificial local.

## 2. Descripción del proyecto

El proyecto consiste en una aplicación web desarrollada con Vue.js que permite organizar actividades personales mediante una interfaz sencilla. Incorpora un asistente de inteligencia artificial que utiliza Ollama para procesar preguntas y generar respuestas directamente desde un modelo instalado en el equipo.

La integración busca combinar la administración de tareas con una herramienta de asistencia que facilite la consulta de información sin depender de servicios externos de inteligencia artificial.

## 3. Proyecto base

Se tomó como referencia el proyecto Todo List, desarrollado originalmente por otra persona y publicado en GitHub.

- **Proyecto original:** https://github.com/mukhlisakhusanboyeva/Todo-List
- **Repositorio de esta actividad:** https://github.com/aliciaalvisarteaga2005-lgtm/actividad5-disenoweb2-isu

A partir de esta base se realizaron modificaciones en la organización de tareas, la presentación de la aplicación y la incorporación del asistente conversacional.

## 4. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Vue.js 3 | Desarrollo de la interfaz y sus componentes. |
| JavaScript | Funcionamiento de las tareas y comunicación con la IA. |
| HTML5 | Organización del contenido. |
| CSS3 | Diseño y presentación visual. |
| Vite | Herramienta para desarrollo y compilación. |
| Ollama | Ejecución local del modelo de inteligencia artificial. |
| Qwen 2.5 Coder 1.5B | Modelo local utilizado por el asistente. |
| Docker | Construcción y ejecución del entorno. |
| Nginx | Servidor web para publicar la aplicación en el puerto 8080. |

## 5. Instalación y configuración de Ollama

Ollama permite ejecutar modelos de inteligencia artificial localmente. Para preparar el entorno se instaló esta herramienta y se descargó el modelo utilizado por el asistente.

Comando para descargar el modelo:

```bash
ollama pull qwen2.5-coder:1.5b
```

Para comprobar los modelos disponibles:

```bash
ollama list
```

El servicio de Ollama utiliza el puerto `11434`.

Si el servicio no está iniciado, se puede ejecutar con:

```bash
ollama serve
```

Si aparece un mensaje indicando que el puerto ya está ocupado, puede significar que Ollama ya se encuentra ejecutándose.

## 6. Integración del asistente de inteligencia artificial

Se incorporó el componente `AssistantChat.vue`, encargado de gestionar la conversación entre el usuario y el modelo local.

La comunicación se realiza mediante la API de Ollama, utilizando el endpoint `/api/chat` y el método HTTP `POST`.

La solicitud incluye el nombre del modelo, los mensajes de la conversación y los parámetros de generación. El asistente procesa la respuesta y la presenta dentro de la interfaz.

Para facilitar la comunicación durante el desarrollo, se configuró un proxy en Vite. En el despliegue con Nginx, la ruta `/ollama/` se utiliza como intermediaria para enviar las solicitudes al servicio local.

### Funciones incorporadas

- Campo para escribir preguntas.
- Envío de mensajes al modelo local.
- Visualización de las respuestas generadas.
- Indicador de espera mientras se procesa una consulta.
- Mensajes de error cuando ocurre un problema de comunicación.
- Historial de conversaciones.
- Creación de nuevas conversaciones.
- Eliminación individual de conversaciones.
- Eliminación del historial.

Las conversaciones se almacenan en `localStorage`, lo que permite conservarlas en el navegador después de cerrar o actualizar la página.

## 7. Mejoras realizadas en la aplicación

Además de incorporar el asistente, se ampliaron las funciones de administración de tareas.

Entre las mejoras se encuentran:

- Creación, edición y eliminación de tareas.
- Organización de actividades por categorías.
- Filtros para visualizar todas las tareas, las pendientes y las completadas.
- Indicador visual del progreso.
- Resumen de las actividades registradas.
- Almacenamiento de información en el navegador.

Estas modificaciones permiten organizar las actividades desde una misma interfaz y consultar al asistente cuando se necesita ayuda.

## 8. Ejecución del proyecto

### Requisitos previos

Antes de iniciar la aplicación, se debe contar con:

- Node.js y npm.
- Docker.
- Docker Compose.
- Ollama instalado.
- Modelo `qwen2.5-coder:1.5b` descargado.

### Opción A. Ejecución en modo desarrollo

Ubicarse en la carpeta del proyecto:

```bash
cd ~/proyectos/actividad5-disenoweb2
```

Instalar las dependencias:

```bash
npm install
```

Iniciar el servidor de desarrollo:

```bash
npm run dev
```

Abrir en el navegador la dirección que indique Vite, normalmente:

```text
http://localhost:5173
```

### Opción B. Ejecución mediante Docker y Nginx

Primero, comprobar que Ollama esté disponible y que el modelo se encuentre instalado.

Desde la carpeta del proyecto, construir y ejecutar el contenedor:

```bash
docker compose up -d --build
```

Comprobar el estado:

```bash
docker ps
```

Consultar los registros del contenedor:

```bash
docker logs actividad5-nginx
```

La aplicación se publica en:

```text
http://localhost:8080
```

Para detener el contenedor:

```bash
docker compose down
```

**Nota:** La configuración de Nginx utiliza la red del equipo anfitrión para comunicarse con Ollama en `127.0.0.1:11434`. El servicio de Ollama debe permanecer activo para que el asistente pueda generar respuestas.

## 9. Dificultades encontradas y soluciones

Durante el desarrollo se presentaron algunos inconvenientes relacionados con la configuración del entorno y la integración de los componentes.

**Comunicación entre Vue y Ollama:** se necesitaba conectar la aplicación con un servicio que funciona localmente. Para resolverlo se configuró un proxy durante el desarrollo y una ruta de intermediación en Nginx para el despliegue.

**Administración de conversaciones:** se incorporó el almacenamiento local del navegador para conservar los mensajes y permitir la gestión de diferentes conversaciones.

**Disponibilidad de recursos:** la ejecución de modelos locales requiere memoria y capacidad de procesamiento. Por esta razón se eligió un modelo de tamaño reducido y se limitaron los parámetros de generación.

**Preparación del despliegue:** se organizó el proyecto mediante Docker y Nginx para disponer de una forma de publicación diferente al servidor de desarrollo de Vite.

## 10. Relación con el Objetivo de Desarrollo Sostenible 8

El proyecto se relaciona con el Objetivo de Desarrollo Sostenible 8, denominado Trabajo decente y crecimiento económico. La aplicación utiliza herramientas digitales para mejorar la organización de actividades, apoyar la productividad y facilitar el acceso a tecnologías de inteligencia artificial.

El uso de soluciones locales también permite explorar alternativas tecnológicas que pueden ejecutarse sin depender continuamente de plataformas externas. Estas capacidades contribuyen al desarrollo de habilidades digitales útiles para el ámbito académico y profesional.

## 11. Conclusión

La actividad permitió ampliar una aplicación de gestión de tareas mediante la incorporación de un asistente de inteligencia artificial ejecutado localmente. También permitió trabajar con Vue.js, JavaScript, Ollama, Docker y Nginx, comprendiendo la función que cumple cada herramienta dentro de una aplicación web.

El resultado integra funciones de organización personal y comunicación con un modelo local. Asimismo, el proyecto permite poner en práctica conocimientos de desarrollo frontend, configuración de servicios y preparación de un entorno de despliegue.

## 12. Referencias

Docker. (s. f.). *Docker documentation*. https://docs.docker.com/

Ollama. (s. f.). *Ollama documentation*. https://docs.ollama.com/

Vue.js. (s. f.). *Vue.js documentation*. https://vuejs.org/guide/

Vite. (s. f.). *Vite documentation*. https://vite.dev/guide/

Nginx. (s. f.). *Nginx documentation*. https://nginx.org/en/docs/
