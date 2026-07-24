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

## Notas  
No se sube node_modules ni .env al repositorio.  
El id de los servicios se genera automáticamente.  
Es una pre‑entrega básica sin base de datos ni rutas adicionales.

---