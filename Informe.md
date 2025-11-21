# **Contenerización de una Aplicación React con Backend MockAPI usando Docker**

## **1. Título**

**Implementación de contenedores Docker para una aplicación React y un servicio Backend MockAPI**

## **2. Tiempo de duración**

**Tiempo estimado:** 2 horas y 30 minutos (150 minutos)

## **3. Fundamentos**

### **React**

Docker Compose es una herramienta para definir y ejecutar aplicaciones de múltiples contenedores. Es la clave para lograr una experiencia de desarrollo e implementación optimizada y eficiente.

Compose simplifica el control de toda la pila de aplicaciones, facilitando la gestión de servicios, redes y volúmenes en un único archivo de configuración YAML. Luego, con un solo comando, se crean e inician todos los servicios desde dicho archivo.

### **MockAPI**

MockAPI es un backend simulado que permite obtener datos falsos mediante endpoints REST. Es útil para pruebas, prototipos y desarrollo frontend sin depender de un servidor real.

### **Dockerfile y Multi-Stage Build**

MySQL es un sistema de gestión de bases de datos relacional (RDBMS) ampliamente utilizado en entornos web. Almacena la información estructurada que WordPress utiliza, como publicaciones, usuarios, configuraciones y comentarios. Es rápido, confiable y compatible con la mayoría de los lenguajes de programación y sistemas operativos.

<p align="center"> <img src="images/1.jpg" alt="Figura 1. Dockerfile" width="800px"> </p>

## **4. Conocimientos previos**

Para realizar esta práctica, el estudiante necesita tener claros los siguientes temas:

- Comandos esenciales de **Linux/Docker**
- Uso de **Docker** e imágenes base
- Conceptos esenciales del **frontend con React**
- Manejo de **Node.js** y scripts npm
- Conocimiento básico sobre **APIs** y consumo de servicios

## **5. Objetivos a alcanzar**

- Ejecutar una aplicación React desde un repositorio remoto.
- Crear un Dockerfile para generar la imagen del frontend.
- Construir una imagen y levantar un contenedor funcional.
- Comprobar la interacción entre frontend y backend.

## **6. Equipo necesario**

- Computador con sistema operativo **Windows, Linux o macOS**
- **Docker Desktop** instalado (versión 24.x o superior)
- Acceso a **terminal o línea de comandos**
- Navegador web (Google Chrome, Firefox o Edge)
- Conexión a internet estable

## **7. Material de apoyo**

- Documentación oficial de Docker
- Documentación oficial de Nginx
- Manual de React
- Documentación del repositorio MockAPI
- Conceptos de redes en Docker

## **8. Procedimiento**

### **Paso 1: Clonar el repositorio del frontend**

```bash
git clone https://github.com/Daviddotcoms/suda-frontend-s6
cd suda-frontend-s6
```
Para ejecutar los proyecto:

```bash
npm install
npm run dev
```

<p align="center"> <img src="images/figura1.png" alt="Figura 1. Dependencias instaladas " width="800px"> </p>

### **Paso 2: Ejecutar el proyecto localmente y verificar su funcionamientos**
Antes de contenerizar una aplicación es importante asegurarse de que funciona correctamente en modo local. Esto permite identificar errores del código o dependencias faltantes antes de crear la imagen Docker, lo cual evita reconstrucciones innecesarias y facilita la depuración.

Una vez iniciado, se accede desde el navegador a la URL que indica la terminal, normalmente:

```bash
http://localhost:5173
```

<p align="center"> <img src="images/figura2.png" alt="Figura 2. Frontend levantado" width="800px"> </p>

### **Paso 3: Crear Dockerfile para el frontend**

Dockerfile del frontend:
```bash
# Stage 1: build
FROM node:18-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

RUN npm run build

# Stage 2: nginx to serve static files on port 8000
FROM nginx:stable-alpine

RUN rm -rf /usr/share/nginx/html/*

COPY --from=build /app/dist /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8000
CMD ["nginx", "-g", "daemon off;"]
```

<p align="center"> <img src="images/figura3.png" alt="Figura 3. Dockerfile del frontend" width="800px"> </p>

### **Paso 4: Crear archivo nginx.conf**

En otra pestaña del navegador, ingresar a:

```bash
server {
    listen 8000;
    server_name _;
    
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
```

<p align="center"> <img src="images/figura4.png" alt="Figura 4. Archivo nginx.conf" width="800px"> </p>

### ¿Por qué se debe crear el archivo nginx.conf? ###

React genera archivos estáticos después del build, pero Nginx no sabe cómo manejarlos por defecto para aplicaciones SPA (Single Page Application).
Por eso se crea un archivo nginx.conf, cuyo objetivo es:

- Indicar en qué puerto debe escuchar Nginx (8000)
- Decirle dónde están los archivos del build
- Utilizar `try_files` para que React maneje las rutas internas (evitar errores 404)

Sin este archivo, la aplicación podría no servir correctamente las rutas o no levantarse en el puerto requerido.

### **Paso 5: Construir la imagen Docker**
En este paso Docker lee el Dockerfile y crea una imagen que contiene todo lo necesario para ejecutar la aplicación.

```bash
docker build -t suda-frontend-s7 .
```
<p align="center"> <img src="images/figura5.png" alt="Figura 5. Construcción de la imagen del frontend" width="800px"> </p>

### **Paso 6: Ejecutar el contenedor**
Aquí Docker levanta un contenedor basado en la imagen creada.
```bash
docker run -d --name Fronted -p 8000:8000 suda-frontend-s7  
```
<p align="center"> <img src="images/figura6.png" alt="Figura 6. Contenedor frontend ejecutándose" width="800px"> </p>

### **Paso 7: Preparar backend MockAPI**
Clonar repositorio:
```bash
git clone https://github.com/Daviddotcoms/mockAPI
cd mockAPI
```
Instalar dependencias
```bash
npm install
npm start
```
El backend estará disponible en:

http://localhost:3100

<p align="center"> <img src="images/figura7.png" alt="Figura 7. Backend funcionando localmente" width="800px"> </p>

### **Paso 8: Crear Dockerfile para el Backend**

Dockerfile del backend:
```bash
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3001
CMD ["npm", "start"]
```
Construir y ejecutar:

```bash
docker build -t mockapi-back .
docker run -d --name Backend -p 3001:3001 mockapi-back    
```

<p align="center"> <img src="images/figura8.png" alt="Figura 8. Contenedores frontend y backend funcionando" width="800px"> </p>

### Prueba de funcionamiento
Si el backend está apagado, el frontend no mostrará los usuarios:
<div style="display: flex; justify-content: space-between;">
  <img src="images/figura9.png" width="48%">
  <img src="images/figura10.png" width="48%">
</div>

## **9. Resultados esperados**

Al finalizar la práctica, el estudiante obtiene:

- Un contenedor frontend que sirve la aplicación React por Nginx en el puerto **8000**.
- Un contenedor backend MockAPI funcionando en el puerto **3001**.
- Comunicación exitosa entre frontend y backend.
- Dockerfiles completamente funcionales.

<p align="center"> <img src="images/figura11.png" alt="Frontend funcionando en puerto 8000" width="800px"> </p>

## **10. Bibliografía**

- React (2025). Documentación oficial. https://es.react.dev/
- Docker (2025). Referencia de Dockerfile. https://docs.docker.com/reference/dockerfile/
- Docker (2025). Construcción de imágenes con multi-stage builds. https://docs.docker.com/build/building/multi-stage/
- Material de clase / documento proporcionado. Recuperado de: https://drive.google.com/file/d/1oBSxZxquooYbV0HJd1v5gUkl0aKh51_i/preview?pli=1