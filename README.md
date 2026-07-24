# Administrador de Servicios

Este es un proyecto simple hecho en Node.js para practicar la estructura básica de un proyecto backend y el uso de módulos. La idea es manejar una lista de servicios como si fuera un sistema de turnos.

---

## Instalación  
Instalar dependencias:

```  
npm install  
```

Crear un archivo .env en la raíz del proyecto con:

```  
PORT=8080  
NODE_ENV=development  
```

(El archivo .env no se sube al repositorio)

---

## Ejecutar el proyecto

```
npm start  
```

---

## Variables de entorno  
El proyecto usa dos variables:

PORT → puerto del servidor  
NODE_ENV → entorno de ejecución  

En el archivo .env.example están los nombres sin valores.

---

## Clase ServiceManager  
La clase se encarga de manejar un listado de servicios en memoria.  
Se ocupa de:

Crear servicios nuevos
Listar todos los servicios
Buscar servicios por ID
Actualizar servicios existentes
Eliminar servicios
Validar campos obligatorios
Generar el ID automáticamente

Cada servicio tiene:

id  
name  
description  
duration  
price  
category  
available  

### Métodos  
getServices() → devuelve todos los servicios  
getServiceById(id) → busca un servicio por id  
addService(data) → agrega un servicio nuevo  
updateService(id, data) → actualiza un servicio existente  
deleteService(id) → elimina un servicio por id  

---
## Validaciones
Los métodos POST y PUT requieren los siguientes campos:

name (string)
description (string)
duration (number)
price (number)
category (string)
available (boolean)

Si falta algún campo → 400 Bad Request
Si el servicio no existe → 404 Not Found
El ID no puede modificarse manualmente.

---

## Generación de ID
El ID se genera automáticamente de forma incremental dentro del ServiceManager.
No puede ser modificado ni enviado desde el cliente.

---

## Filtros en GET /api/services
El endpoint permite filtrar servicios usando query params:

?category=salud
?available=true

Si no se envía ningún filtro, se devuelven todos los servicios.
Los filtros pueden combinarse.

---

### Endpoints REST

## GET /api/services
Devuelve todos los servicios.
Permite filtros opcionales por categoría y disponibilidad.

## GET /api/services/:sid
Devuelve un servicio por id.
200 si existe
404 si no existe

## POST /api/services
Crea un servicio nuevo.
201 si se crea
400 si faltan campos
El id se genera automáticamente

## PUT /api/services/:sid
Actualiza un servicio existente.
200 si existe
404 si no existe
No permite modificar el id

## DELETE /api/services/:sid
Elimina un servicio.
200 si existe
404 si no existe

---

## Ejemplo de creación de servicio (POST)

```
POST /api/services`
{
  "name": "Masaje descontracturante",
  "description": "Sesión de 60 minutos",
  "duration": 60,
  "price": 7000,
  "category": "salud",
  "available": true
}
```

Respuesta:

```
201 Created
{
  "id": 3,
  "name": "Masaje descontracturante",
  "description": "Sesión de 60 minutos",
  "duration": 60,
  "price": 7000,
  "category": "salud",
  "available": true
}
```
--- 

## Ejemplo de error

```
400 Bad Request
{
  "error": "Faltan campos obligatorios"
}
```
---

## app.js
Configura Express, los middlewares y las rutas del proyecto.

## server.js
Levanta el servidor en el puerto definido en el archivo .env.

---

## Ruta base
Todas las operaciones se realizan bajo la ruta:

```
/api/services
```

## Notas  
No se sube node_modules ni .env al repositorio.  
El id de los servicios se genera automáticamente.  
Es una pre‑entrega básica sin base de datos ni rutas adicionales.

---
