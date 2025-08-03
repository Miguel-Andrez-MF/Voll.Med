# Voll.Med API

<div align="center">

![Java](https://img.shields.io/badge/JAVA-17-orange?style=for-the-badge&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/SPRING%20BOOT-3.3.10-brightgreen?style=for-the-badge&logo=spring-boot&logoColor=white)
![MySQL](https://img.shields.io/badge/MYSQL-8.0+-blue?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/MAVEN-3.8+-red?style=for-the-badge&logo=apache-maven&logoColor=white)

# Sistema de Gestión Médica Voll.Med

### Tu clínica digital completa con gestión integral de médicos, pacientes y consultas

[Características](#características-principales) • [Tecnologías](#tecnologías-utilizadas) • [Instalación](#configuración-del-proyecto) • [Uso](#endpoints-principales) • [Arquitectura](#estructura-del-proyecto)

</div>

## Descripción del Proyecto

Voll.Med es una API REST completa diseñada para modernizar la gestión de clínicas médicas. Esta solución integral permite a las instituciones de salud digitalizar sus procesos administrativos, mejorando la eficiencia operativa y la experiencia tanto para el personal médico como para los pacientes.

## Características Principales

- **Gestión de Médicos**: Registro, actualización, listado y eliminación lógica de médicos
- **Gestión de Pacientes**: Administración completa de información de pacientes
- **Sistema de Consultas**: Reserva y cancelación de citas médicas
- **Autenticación JWT**: Sistema seguro de autenticación con tokens JWT
- **Documentación API**: Documentación automática con OpenAPI/Swagger
- **Base de Datos MySQL**: Persistencia de datos con JPA/Hibernate
- **Migraciones Flyway**: Control de versiones de base de datos
- **Validaciones**: Validación robusta de datos de entrada
- **Seguridad**: Implementación de Spring Security

## Tecnologías Utilizadas

- **Java 17**
- **Spring Boot 3.3.10**
- **Spring Security**
- **Spring Data JPA**
- **MySQL**
- **Flyway**
- **JWT (Auth0)**
- **Lombok**
- **OpenAPI/Swagger**
- **Maven**

## Requisitos Previos

- Java 17 o superior
- MySQL 8.0 o superior
- Maven 3.6 o superior

## Configuración del Proyecto

### 1. Clonar el Repositorio

```bash
git clone <url-del-repositorio>
cd Voll.Med
```

### 2. Configurar Base de Datos

1. Crear una base de datos MySQL llamada `vollmed_api`
2. Configurar las credenciales en `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost/vollmed_api
spring.datasource.username=tu_usuario
spring.datasource.password=tu_password
```

### 3. Configurar Variable de Entorno (Opcional)

Para mayor seguridad, configura la variable de entorno `JWT_SECRET`:

```bash
export JWT_SECRET=tu_secreto_super_seguro
```

### 4. Ejecutar el Proyecto

```bash
# Compilar y ejecutar
mvn spring-boot:run

# O alternativamente
mvn clean install
java -jar target/api-0.0.1-SNAPSHOT.jar
```

La aplicación estará disponible en: `http://localhost:8080`

## Documentación de la API

Una vez que la aplicación esté ejecutándose, puedes acceder a la documentación interactiva de la API en:

**Swagger UI**: `http://localhost:8080/swagger-ui.html`

## Endpoints Principales

### Autenticación
- `POST /login` - Iniciar sesión y obtener token JWT

### Médicos
- `POST /medicos` - Registrar nuevo médico
- `GET /medicos` - Listar médicos activos (con paginación)
- `PUT /medicos` - Actualizar datos de médico
- `DELETE /medicos/{id}` - Desactivar médico (eliminación lógica)
- `GET /medicos/{id}` - Obtener datos de un médico específico

### Pacientes
- `POST /pacientes` - Registrar nuevo paciente
- `GET /pacientes` - Listar pacientes activos
- `PUT /pacientes` - Actualizar datos de paciente
- `DELETE /pacientes/{id}` - Desactivar paciente
- `GET /pacientes/{id}` - Obtener datos de un paciente específico

### Consultas
- `POST /consultas` - Reservar nueva consulta
- `DELETE /consultas` - Cancelar consulta

## Estructura del Proyecto

```
src/main/java/med/voll/api/
├── controller/          # Controladores REST
├── domain/             # Entidades y lógica de negocio
├── infra/              # Configuraciones e implementaciones
└── ApiApplication.java # Clase principal de la aplicación
```

## Seguridad

La API implementa autenticación JWT con las siguientes características:

- Tokens JWT para autenticación
- Spring Security para protección de endpoints
- Validación de tokens en cada petición
- Headers de autorización requeridos para endpoints protegidos

## Base de Datos

El proyecto utiliza:

- **MySQL** como base de datos principal
- **JPA/Hibernate** para mapeo objeto-relacional
- **Flyway** para migraciones automáticas de base de datos
- **Eliminación lógica** en lugar de eliminación física de registros

## Desarrollo

### Ejecutar Tests

```bash
mvn test
```

### Perfiles de Configuración

- **Desarrollo**: Configuración por defecto
- **Test**: `application-test.properties`
- **Producción**: `application-prod.properties`

### Logs

Los logs SQL están habilitados por defecto para facilitar el desarrollo. Para deshabilitarlos en producción, modifica:

```properties
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=false
```


---

**Desarrollado con Spring Boot y las mejores prácticas de desarrollo de APIs REST.** 