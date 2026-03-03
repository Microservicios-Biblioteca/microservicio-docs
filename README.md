# Taller Biblioteca – Documentación y Entregables

## 1. Descripción general

Este repositorio contiene la documentación y artefactos de apoyo del taller de microservicios de la Biblioteca. El sistema está compuesto por cuatro microservicios en Spring Boot:

- microservicio-usuarios (puerto 8081)
- microservicio-catalogo (puerto 8082)
- microservicio-circulacion (puerto 8083)
- microservicio-notificacion (puerto 8084)

Todos los servicios están asegurados con Keycloak (JWT OAuth2 Resource Server) y documentados con Swagger / OpenAPI (springdoc).

## 2. Entregables

1. **Código fuente actualizado de los microservicios de la biblioteca**  
	- Incluye la configuración de seguridad con Spring Security + OAuth2 Resource Server.  
	- Integración con Keycloak como proveedor de tokens JWT.  
	- Endpoints REST documentados con anotaciones OpenAPI.

2. **Archivo de configuración de Keycloak exportado**  
	- Archivo JSON de exportación de realm: `realm-export.json`.  
	- Define el realm de la biblioteca, roles (ADMIN, BIBLIOTECARIO, USUARIO, NOTIFICADOR), clientes públicos para cada microservicio y usuarios de prueba.  
	- Permite recrear el entorno de autenticación y autorización del taller.

3. **Pantallazos de la Documentación de la API generada por Swagger/OpenAPI**  
	- Capturas de Swagger UI para cada microservicio.  
	- Evidencian los endpoints expuestos, sus descripciones y códigos de respuesta.

## 3. Swagger / OpenAPI – Evidencias

Swagger UI se encuentra habilitado en cada microservicio en las siguientes URLs:

- Usuarios: `http://localhost:8081/swagger-ui.html`
- Catálogo: `http://localhost:8082/swagger-ui.html`
- Circulación: `http://localhost:8083/swagger-ui.html`
- Notificación: `http://localhost:8084/swagger-ui.html`

### 3.1. Microservicio de Usuarios

![Swagger Usuarios](images/swagger-usuarios.png)

### 3.2. Microservicio de Catálogo

![Swagger Catálogo](images/swagger-catalogo.png)

### 3.3. Microservicio de Circulación

![Swagger Circulación](images/swagger-circulacion.png)

### 3.4. Microservicio de Notificación

![Swagger Notificación](images/swagger-notificacion.png)

## 4. Pruebas con Postman

Para validar los flujos de autenticación, autorización y seguridad entre microservicios se utilizó una colección de Postman que:

- Obtiene tokens JWT desde Keycloak para distintos roles (ADMIN, BIBLIOTECARIO, USUARIO, NOTIFICADOR).
- Invoca los endpoints de cada microservicio con el header `Authorization: Bearer <token>`.
- Incluye pruebas de acceso denegado (403) y no autenticado (401).

### 4.1. Vista general de la colección

![Colección Postman](images/postman-view.jpeg)

### 4.2. Ejemplo de acceso denegado por permisos insuficientes

![Postman Acceso Denegado](images/postman-acceso-denegado.png)

## 5. Cómo reproducir

1. **Importar realm en Keycloak** usando `realm-import.json` incluido en este directorio.  
2. **Levantar los microservicios** con `mvnw spring-boot:run` en cada módulo.  
3. **Abrir Swagger UI** en cada puerto para explorar y probar los endpoints.  
4. **Ejecutar la colección de Postman** para validar flujos completos de autenticación, préstamo, devolución y notificaciones.

Con estos artefactos se cubren los entregables del taller: código fuente actualizado, configuración de Keycloak y evidencia visual de la documentación generada por Swagger/OpenAPI, junto con las pruebas de seguridad realizadas con Postman.