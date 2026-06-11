# Informe de Práctica: Automatización de Entornos Backend y Interfaz Frontend con Docker Compose

## 1. Título

Contenerización de la aplicación web institucional ISTEPS mediante la orquestación de un frontend en React y un backend en Node.js utilizando Docker Compose y una red virtual bridge aislada.

## 2. Tiempo de duración

45 minutos

## 3. Fundamentos

El desarrollo de arquitecturas web modernas basadas en el desacoplamiento de componentes (Cliente-Servidor) exige soluciones eficientes para garantizar que tanto la interfaz de usuario como las APIs lógicas coexistan y se comuniquen de forma idéntica en cualquier computadora. El pilar central de esta práctica es **Docker Compose**, una herramienta diseñada para definir y gestionar aplicaciones multi-contenedor. Mediante un único archivo de configuración estructurado en formato YAML, se centraliza el ciclo de vida de los servicios del frontend y del backend del ISTEPS, eliminando la necesidad de levantar cada entorno manualmente y asegurando que compartan las mismas políticas de red y variables de entorno.

Para optimizar el despliegue de soluciones institucionales, se aplicó el principio de Aislamiento de Entornos por Contenedores Independientes. Tradicionalmente, correr un proyecto de React con Vite y una API en Node.js de forma local expone al desarrollador a conflictos de versiones de software instalados en el sistema operativo host. En esta práctica se crearon Dockerfiles específicos: el backend corre bajo un entorno controlado de Node 18, mientras que el frontend se ejecuta sobre Node 20 para cumplir estrictamente con los requerimientos técnicos de la última versión de Vite. Esto previene de raíz el error de incompatibilidad CustomEvent is not defined mediante el empaquetado de dependencias aisladas.

![Flujo de trabajo de empaquetado independiente con Dockerfiles a la medida para los contenedores de backend y frontend de ISTEPS](img/dockerfiles_isteps.png)

Otro concepto crítico abordado es la Comunicación de Servicios mediante Redes Virtuales Bridge. Por defecto, los contenedores de Docker nacen completamente aislados del mundo exterior y entre sí. Para permitir que el frontend de React consuma la API de carreras institucionales, se configuró una red virtual de tipo *bridge* compartida llamada `isteps-net`. Esta infraestructura de red interna faculta a los contenedores para descubrirse mutuamente utilizando los nombres de los servicios declarados como hosts lógicos, protegiendo y encapsulando el tráfico de datos del proyecto sin necesidad de exponer puertos innecesarios de la máquina anfitriona.

![Esquema conceptual de la red bridge isteps-net enlazando el contenedor frontend de React con el contenedor de la API backend](img/network_bridge_isteps.png)

Finalmente, la flexibilidad del entorno se apoyó en la Inyección Dinámica de Variables de Entorno. Configurar direcciones URL estáticas dentro del código del frontend (*hardcoding*) rompe con los principios de portabilidad del software. Mediante la declaración de directivas de entorno en Docker Compose, se inyectó la variable `VITE_API_URL` apuntando al puerto del servidor backend. Esto permite que la aplicación de React reconozca dinámicamente la ubicación de la API REST en tiempo de ejecución, facilitando la mutabilidad del ecosistema entre entornos de desarrollo local y producción sin alterar una sola línea de código fuente.

## 4. Conocimientos previos

Para realizar esta práctica el estudiante necesitó:

- Comprensión de la arquitectura multi-contenedor y la orquestación de servicios desacoplados en entornos locales mediante archivos de automatización YAML.

- Entendimiento de la sintaxis, directivas y estructuración de instrucciones de empaquetado dentro de un Dockerfile, específicamente para la gestión de entornos de ejecución basados en Node.js.

- Conceptos básicos de desarrollo web frontend y backend, incluyendo el manejo de peticiones asíncronas HTTP (fetch/CORS) y la creación de APIs REST bajo el patrón Cliente-Servidor.

- Manejo de redes virtuales en Docker para la interconexión de aplicaciones independientes y la inyección de configuraciones dinámicas a través de variables de entorno.

## 5. Objetivos a alcanzar

- Estructurar un archivo docker-compose.yml en la raíz del proyecto para automatizar el despliegue conectado y simultáneo del servidor de la API institucional y la interfaz de usuario de React.

- Diseñar e implementar Dockerfiles independientes y compatibles, ajustando las versiones del entorno de ejecución de Node.js (Node 20) para mitigar conflictos técnicos con el empaquetador Vite.

- Asegurar el correcto aislamiento de tráfico y la conectividad interna entre los microservicios del ISTEPS mediante la definición explícita de una red virtual tipo bridge compartida.

- Validar el funcionamiento del ecosistema levantado consumiendo dinámicamente la entidad de carreras vigentes desde el backend y renderizándola en una tabla web adaptada a la identidad cromática institucional.

## 6. Equipo necesario

- Computador con Windows / Docker Desktop activo.

- Entorno de ejecución de Docker Engine configurado para la descarga de imágenes oficiales de servidores desde Docker Hub (imágenes node-alpine).

- Editor de código fuente Visual Studio Code.

- Terminal de comandos del sistema (Símbolo del Sistema / CMD).

## 7. Material de apoyo

- Documentación oficial de Docker: Dockerfile reference y guías de orquestación multipropósito con Docker Compose.

- Documentación oficial de Vite: Configuración del CLI para entornos de desarrollo contenerizados y exposición de hosts mediante la bandera host.

- Código fuente de la web institucional de la Economía Social, Popular y Solidaria (ISTEPS) para la extracción de la paleta de colores corporativa y la oferta académica de Cuenca.
  
## 8. Procedimiento

### Paso 1: Estructuración y preparación del entorno de trabajo
Se creó una carpeta principal en el escritorio llamada `mi-proyecto-docker`. Inicialmente, se accedió a la subcarpeta backend para inicializar el proyecto de Node.js mediante npm y se instalaron Express y CORS. Posteriormente, se regresó a la raíz para inicializar la aplicación frontend de React utilizando la herramienta Vite para configurar una arquitectura cliente-servidor limpia enfocada en el instituto ISTEPS.

Comandos Utilizados:
- cd backend
- npm init -y
- npm install express cors
- cd ..
- npm create vite@latest frontend -- --template react

### Paso 2: Configuración del Backend de la API Institucional
Dentro de la carpeta backend, se editó el archivo package.json para agregar el script de inicio ejecutable por Docker. A continuación, se implementó el archivo lógico index.js, donde se habilitó CORS para evitar bloqueos del navegador y se programó el endpoint REST /api/carreras que expone la oferta académica del ISTEPS. Finalmente, se diseñó un Dockerfile basado en una imagen ligera de Node para automatizar su empaquetamiento.

Código Principal Utilizado (backend/Dockerfile):
- FROM node:18-alpine
- WORKDIR /app
- COPY package*.json ./
- RUN npm install
- COPY . .
- EXPOSE 5000
- CMD ["npm", "start"]

### Paso 3: Interfaz Gráfica con React y Corrección de Versiones (Frontend)
Se modificó el archivo src/App.jsx de React para capturar los datos desde la variable de entorno `VITE_API_URL` y pintar la tabla adaptada a la identidad cromática crema y verde del ISTEPS. Durante la compilación inicial del Dockerfile del frontend con node:18-alpine, el contenedor falló arrojando el error CustomEvent is not defined. Se diagnosticó que la versión nativa de Vite requería un entorno moderno, por lo que se corrigió elevando la imagen base a Node 20.

Código Principal Utilizado (frontend/frontend/Dockerfile):
- FROM node:20-alpine
- WORKDIR /app
- COPY package*.json ./
- RUN npm install
- COPY . .
- EXPOSE 5173
- CMD ["npm", "run", "dev", "--", "--host"]

### Paso 4: Orquestación del Ecosistema Multi-Contenedor
En la raíz del proyecto se configuró el archivo docker-compose.yml. Para corregir el error crítico de ruta `failed to read dockerfile: open Dockerfile: no such file or directory` detectado mediante el comando tree, se descubrió que la instalación de Vite anidó una subcarpeta interna. Se solventó modificando la directiva de construcción hacia ./frontend/frontend. Se enlazaron ambos servicios bajo la red virtual bridge isteps-net.

Código Principal Utilizado (docker-compose.yml):
- services:
-   isteps-backend: [build: ./backend, container_name: contenedor-backend-isteps, ports: ["5000:5000"]]
-   isteps-frontend: [build: ./frontend/frontend, container_name: contenedor-frontend-isteps, ports: ["5173:5173"], environment: ["VITE_API_URL=http://localhost:5000"], depends_on: [isteps-backend]]
- networks: [isteps-net: [driver: bridge]]

### Paso 5: Construcción, Despliegue y Validación del Entorno
Desde el CMD, se ejecutó la orquestación forzando la compilación limpia de los Dockerfiles modificados. Docker descargó las imágenes de Node 18 y Node 20, instaló las dependencias y levantó los contenedores en la red bridge virtual de forma estable y sin errores. Finalmente, se abrió el navegador web para validar el correcto funcionamiento de la app del ISTEPS.

Comandos de Despliegue Utilizados:
- docker compose up --build

Direcciones de Validación en el Navegador:
- http://localhost:5000/api/carreras (Endpoint de la API REST del Backend)
- http://localhost:5173 (Interfaz de la Oferta Académica del ISTEPS en React)

Figura 1-1. Diagrama de la práctica.

<div align="center">
  <img src="img/diagrama.svg" alt="Figura 1-1" width="800"/>
  <p><b>Figura 1-1. Diagrama de la práctica.</b></p>
</div>

## 9. Resultados obtenidos (Evidencias)

Los resultados obtenidos al finalizar la práctica son los siguientes:

- **Orquestación Automática Cliente-Servidor:** Se logró automatizar el despliegue conectado y simultáneo de los servicios lógicos y gráficos del ISTEPS usando Docker Compose. Ambos componentes se levantaron de forma estable en segundo plano, quedando completamente vinculados y aislados dentro de la red virtual interna `isteps-net`.

![Evidencia 1: Captura de la terminal de comandos o de Docker Desktop mostrando los contenedores contenedor-backend-isteps y contenedor-frontend-isteps en estado 'Running' o 'Recreated' de forma exitosa](img/evidencia1.png)

- **Corrección de Compatibilidad en el Despliegue del Frontend:** Se validó la correcta construcción de las imágenes personalizadas de Node.js. Al actualizar la base del Dockerfile del frontend a Node 20-alpine, se resolvió de forma definitiva el error crítico de Vite, logrando que el contenedor compile las dependencias de React y exponga el host correctamente para la red bridge.

![Evidencia 2: Captura de los logs de la terminal mostrando la inicialización exitosa de Vite en el puerto 5173 con el mensaje 'VITE v8.0.16 ready in 260 ms' y las rutas locales expuestas](img/evidencia2.png)

- **Sincronización Dinámica de Datos e Interfaz Institucional:** Se comprobó la comunicación directa entre contenedores y el mapeo hacia la máquina física host. Al ingresar desde el navegador anfitrión a `http://localhost:5173`, se renderizó con éxito la página del ISTEPS cargando dinámicamente en la tabla la oferta académica de carreras enviada desde la API REST del backend.

![Evidencia 3: Captura del navegador web en la dirección http://localhost:5173 mostrando la interfaz estilizada en verde y crema del ISTEPS con la tabla de carreras capturadas dinámicamente desde el backend](img/evidencia3.png)

## 10. Bibliografía

- Docker Inc. (2026). *Referencia de Docker Compose y orquestación de servicios mediante archivos YAML*. Docker Docs. https://docs.docker.com/compose/

- Node.js Foundation. (2026). *Imagen oficial de Node.js en Docker Hub y uso de entornos ligeros basados en Alpine Linux*. Docker Hub. https://hub.docker.com/_/node

- Vite Dev. (2026). *Guía de configuración y despliegue de aplicaciones contenerizadas mediante la interfaz de línea de comandos (CLI)*. Vite Docs. https://vite.dev/guide/

- ExpressJS. (2026). *Habilitación del middleware CORS en servidores Express para el intercambio de recursos de origen cruzado*. Express Documentation. https://expressjs.com/en/resources/middleware/cors.html