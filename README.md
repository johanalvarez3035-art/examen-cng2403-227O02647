$readme = @'

\# Portal de análisis comercial



Portal web estático para mostrar indicadores de ventas y demanda, empaquetado en una imagen Docker con Nginx para que sea reproducible. Proyecto del Examen práctico 3 de Herramientas de Software en la Nube (CNG-2403).



\## Requisitos

\- Docker instalado e iniciado



\## Cómo ejecutar el portal



1\. Construir la imagen:



\~\~\~

docker build -t portal-comercial:v1 .

\~\~\~



2\. Ejecutar dos contenedores independientes:



\~\~\~

docker run -d --name portal-1 -p 8081:80 portal-comercial:v1

docker run -d --name portal-2 -p 8082:80 portal-comercial:v1

\~\~\~



3\. Abrir en el navegador:

\- http://localhost:8081

\- http://localhost:8082



4\. Detener y limpiar:



\~\~\~

docker stop portal-1 portal-2

docker rm portal-1 portal-2

\~\~\~



\## Contenido

\- `index.html`: portal con tres espacios para indicadores

\- `Dockerfile`: imagen basada en nginx:alpine

\- `arquitectura.md`: esquema de despliegue en un clúster

'@

\[System.IO.File]::WriteAllText("$PWD\\README.md", $readme)

