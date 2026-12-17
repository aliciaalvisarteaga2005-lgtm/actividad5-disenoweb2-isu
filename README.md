
# Actividad 5: Integración de IA local con Ollama

## 1. Descripción del proyecto

Este proyecto consiste en una aplicación web desarrollada con Vue.js que permite registrar, organizar y administrar tareas personales y de trabajo. Además, integra un asistente inteligente que utiliza Ollama para responder consultas mediante un modelo de inteligencia artificial ejecutado localmente.

## 2. Proyecto base

Se utilizó como punto de partida el proyecto Todo-List:

https://github.com/mukhlisakhusanboyeva/Todo-List

Se realizaron modificaciones en la interfaz, la administración de tareas y la integración de inteligencia artificial.

## 3. Tecnologías utilizadas

- Vue.js 3.
- JavaScript.
- HTML5.
- CSS3.
- Vite.
- Ollama.
- Modelo qwen2.5-coder:1.5b.

## 4. Instalación y ejecución

### Requisitos

- Node.js y npm.
- Ollama instalado.
- Modelo qwen2.5-coder:1.5b descargado.

### Instalar dependencias

```bash
npm install
```

### Descargar el modelo

```bash
ollama pull qwen2.5-coder:1.5b
```

### Iniciar Ollama

Si el servicio no está iniciado:

```bash
ollama serve
```

### Ejecutar el proyecto

En otra terminal, dentro de la carpeta del proyecto:

```bash
npm run dev
```

Abrir en el navegador la dirección que muestra Vite, normalmente:

http://localhost:5173/

## 5. Integración de inteligencia artificial

Se incorporó un componente de chat desarrollado en Vue.js. Este componente se comunica con la API local de Ollama mediante una solicitud HTTP al endpoint `/api/chat`.

Se configuró un proxy en Vite para conectar el frontend con el servicio local de Ollama.

El modelo utilizado es `qwen2.5-coder:1.5b`, que procesa las consultas sin necesidad de utilizar servicios externos de inteligencia artificial.

## 6. Funcionalidades incorporadas

- Registro de tareas personales y de trabajo.
- Edición y eliminación de tareas.
- Organización mediante filtros.
- Visualización del progreso de las actividades.
- Asistente inteligente conectado a Ollama.
- Indicador de espera mientras el asistente genera una respuesta.
- Mensajes de error cuando no se puede establecer la conexión.
- Historial de conversaciones.
- Creación de nuevas conversaciones.
- Eliminación individual de conversaciones.
- Opción para borrar todo el historial.
- Almacenamiento del historial en el navegador mediante localStorage.

## 7. Mejoras visuales

Se mejoró la presentación de la aplicación mediante una interfaz organizada, paneles de resumen, indicadores de progreso, botones de acciones y adaptación a pantallas pequeñas.

También se incorporó un panel lateral para consultar las conversaciones anteriores.

## 8. Dificultades encontradas

Durante el desarrollo se presentaron dificultades relacionadas con la conexión entre Vue.js y Ollama, la configuración del proxy y el consumo de memoria del modelo.

Estas dificultades se atendieron mediante la configuración del servidor de desarrollo de Vite y la utilización de un modelo ligero que puede ejecutarse en el equipo local.

## 9. Relación con el ODS 8

El proyecto se relaciona con el Objetivo de Desarrollo Sostenible 8: Trabajo decente y crecimiento económico.

La aplicación promueve la organización de actividades y el uso de herramientas tecnológicas para mejorar la productividad. La integración de inteligencia artificial local permite explorar soluciones digitales que pueden apoyar el desarrollo de habilidades tecnológicas y profesionales.

## 10. Repositorio

https://github.com/aliciaalvisarteaga2005-lgtm/actividad5-disenoweb2-isu
