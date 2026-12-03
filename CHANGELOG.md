# Historial de cambios - SMART HOUSE

Este archivo registra la evolución del proyecto SMART HOUSE a partir de los cambios realizados en el repositorio.

## [1.4.0] - Integración continua en la nube y publicación automática

- Se incorporó GitHub Actions para automatizar la construcción de las imágenes Docker.
- Se implementó CircleCI como segundo servicio de integración continua en la nube.
- Se automatizó la construcción de las imágenes del backend y frontend mediante CircleCI.
- Se incorporaron pruebas automatizadas para verificar la comunicación entre los contenedores.
- Se configuró la autenticación con Docker Hub mediante variables de entorno protegidas.
- Se implementó la publicación automática de las imágenes del backend y frontend en Docker Hub.

## [1.3.0] - Integración y automatización CI

- Se mejoró la prueba de comunicación entre los servicios mediante Docker Compose.
- Se corrigieron problemas en las pruebas de comunicación de Jenkins.
- Se incorporó la construcción de imágenes Docker con etiquetas asociadas al número de compilación y al identificador corto del commit.

## [1.2.0] - Integración con Jenkins

- Se implementó la integración continua mediante Jenkins y Docker.
- Se incorporó el pipeline como código mediante el archivo Jenkinsfile.
- Se integró la ejecución de las etapas de obtención del código, construcción y pruebas.

## [1.1.0] - Contenerización de la aplicación

- Se agregó la configuración de Docker para los servicios de SMART HOUSE.
- Se incorporó Docker Compose para la orquestación de los contenedores.
- Se agregaron pruebas de comunicación entre los servicios.

## [1.0.0] - Versión inicial

- Se creó la primera versión de la aplicación SMART HOUSE.
- Se incorporaron los archivos principales de la aplicación, interfaz y servidor.
- Se estableció la estructura inicial del proyecto.
