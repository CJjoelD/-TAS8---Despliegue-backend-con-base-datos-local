Práctica: Despliegue de una Aplicación Backend con Docker Compose, PostgreSQL y pgAdmin
1. Título

Automatización del despliegue de una aplicación Backend utilizando Docker Compose, PostgreSQL y pgAdmin mediante Multi-Stage Build

2. Tiempo de duración

120 minutos

3. Fundamentos

Docker es una plataforma de virtualización ligera que permite empaquetar aplicaciones y sus dependencias en contenedores. Los contenedores garantizan que una aplicación funcione de manera consistente independientemente del entorno donde se ejecute. Esta tecnología es ampliamente utilizada en el desarrollo de software moderno debido a su facilidad de despliegue, portabilidad y escalabilidad.

Docker Compose es una herramienta que permite definir y administrar múltiples contenedores mediante un archivo YAML. Gracias a esta herramienta es posible iniciar servicios relacionados como aplicaciones web, bases de datos y herramientas de administración utilizando un único comando. Esto facilita la automatización y reduce errores durante el despliegue.

PostgreSQL es un sistema de gestión de bases de datos relacional de código abierto reconocido por su robustez, seguridad y rendimiento. En esta práctica se utilizó PostgreSQL como base de datos principal para almacenar la información de la aplicación backend.

pgAdmin es una herramienta gráfica que facilita la administración de servidores PostgreSQL. Permite crear bases de datos, consultar tablas, ejecutar consultas SQL y monitorear el estado del servidor desde una interfaz web.

Otro concepto importante es el uso de archivos .env, los cuales permiten almacenar variables de entorno para evitar incluir credenciales o configuraciones sensibles directamente dentro del código o archivos de configuración.

Finalmente, se utilizó la técnica Multi-Stage Build en Docker. Esta técnica divide la construcción de una imagen en varias etapas. En la primera etapa se compila la aplicación utilizando herramientas de desarrollo y en la segunda únicamente se copia el resultado final necesario para la ejecución. Esto permite reducir significativamente el tamaño de la imagen final, mejorar la seguridad y optimizar el despliegue.

Figura 3-1. Arquitectura Docker Compose

Insertar imagen aquí

/images/arquitectura-docker-compose.png
Figura 3-2. Flujo de Multi-Stage Build

Insertar imagen aquí

/images/multistage-build.png
4. Conocimientos previos

Para realizar esta práctica es necesario conocer los siguientes temas:

Comandos básicos de Linux.
Uso de terminal Bash.
Manejo de archivos y directorios.
Uso de Docker y Docker Compose.
Conceptos básicos de contenedores.
Bases de datos relacionales.
PostgreSQL.
Variables de entorno.
Uso de Visual Studio Code.
Navegadores web.
Conceptos básicos de Spring Boot.
Uso de Git y GitHub.
5. Objetivos a alcanzar
Implementar una base de datos PostgreSQL utilizando Docker.
Configurar pgAdmin para la administración de PostgreSQL.
Crear una imagen Docker para una aplicación backend.
Implementar Docker Compose para automatizar el despliegue.
Utilizar variables de entorno mediante archivos .env.
Aplicar la técnica Multi-Stage Build para optimizar la imagen Docker.
Verificar la conectividad entre la aplicación backend y PostgreSQL.
Validar el correcto funcionamiento de la aplicación mediante peticiones HTTP.
6. Equipo necesario
Computador con Windows 10/11, Linux o macOS.
Visual Studio Code.
Docker Desktop.
WSL2 (Windows Subsystem for Linux).
Ubuntu 22.04 en WSL2.
Docker Engine.
Docker Compose v2.
Git.
Conexión a Internet.
Navegador web (Chrome, Firefox o Edge).
7. Material de apoyo
Docker Documentation
Docker Compose Documentation
PostgreSQL Documentation
pgAdmin Documentation
Spring Boot Documentation
Guía de la asignatura.
Cheat Sheet Linux.
8. Procedimiento
Paso 1. Clonar el repositorio
git clone https://github.com/maguaman2/tendencias-mar22-security.git
cd tendencias-mar22-security
Figura 8-1. Clonación del repositorio

<img src="img/figura8-1-clonacion.png" alt="figura8-1-clonacion" width="600"/>

Paso 2. Verificar la estructura del proyecto
ls

Resultado:

README.md
mvnw
pom.xml
src

<img src="img/LS.png">


Se creó el archivo .env para almacenar las variables de entorno necesarias para PostgreSQL y pgAdmin.


<img src="img/ENV.png">

Se creó un Dockerfile utilizando Multi-Stage Build para optimizar la construcción de la imagen.

<img src="img/Dockerfile.png">

Paso 5. Crear docker-compose.yml

Se configuraron los servicios:

PostgreSQL
pgAdmin
Backend Spring Boot
Figura 8-5. Archivo docker-compose.yml

Insertar captura del archivo docker-compose.yml.

<img src="img/dockercomposeyml.png">
Paso 6. Construir las imágenes
docker compose build

La construcción fue exitosa generando la imagen del backend.

Paso 7. Levantar los contenedores
docker compose up -d

<img src="img/docker up.png">


Paso 8. Verificar contenedores activos
docker ps

Se verificó que PostgreSQL, pgAdmin y el backend estuvieran activos.

Figura 8-8. Contenedores en ejecución

<img src="img/docker ps.png">

Paso 9. Verificar los logs del backend
docker logs security-backend

Se confirmó el inicio exitoso de Spring Boot.

Paso 10. Acceder al endpoint de usuarios
curl http://localhost:8082/users

La aplicación devolvió correctamente la lista de usuarios almacenados en PostgreSQL.

Figura 8-10. Respuesta del endpoint /users

<img src="img/localhost.png>


Paso 11. Acceder a pgAdmin

Se ingresó a:

http://localhost:5050

y se configuró la conexión con PostgreSQL.

<img src="img/pgadmin.png>

9. Resultados esperados

Al finalizar la práctica se obtuvo un entorno completamente funcional compuesto por tres contenedores Docker: PostgreSQL, pgAdmin y la aplicación backend Spring Boot. Se verificó la correcta comunicación entre los servicios utilizando Docker Compose y variables de entorno definidas en el archivo .env.

Además, se implementó la técnica Multi-Stage Build para optimizar la construcción de la imagen Docker, reduciendo su tamaño y mejorando el proceso de despliegue. Finalmente, se comprobó el funcionamiento de la aplicación mediante el endpoint /users, el cual devolvió exitosamente los registros almacenados en la base de datos PostgreSQL.


<img src="img/imagenfinal.png>

10. Bibliografía

Docker Inc. (2025). Docker Documentation. Recuperado de https://docs.docker.com/

Docker Inc. (2025). Docker Compose Documentation. Recuperado de https://docs.docker.com/compose/

PostgreSQL Global Development Group. (2025). PostgreSQL Documentation. Recuperado de https://www.postgresql.org/docs/

pgAdmin Development Team. (2025). pgAdmin Documentation. Recuperado de https://www.pgadmin.org/docs/

VMware. (2025). Spring Boot Documentation. Recuperado de https://spring.io/projects/spring-boot
