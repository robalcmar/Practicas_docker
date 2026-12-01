Fase 1:
    docker pull nginx:alpine

Fase 2:
    docker create --name alpine-server -it -p 8080:80 nginx:alpine
    
    curl localhost:8080

    docker cp index.html alpine-server:/usr/share/nginx/html

PASO 5:
    / # chown -R root:root /usr/share/nginx/html
    / # find /usr/share/nginx/html -type d -exec chmod 755 {} \;
    / # find /usr/share/nginx/html -type f -exec chmod 644 {} \;
    / # ls -l /usr/share/nginx/html/

PASO 6:
    docker logs -f alpine-server

PASO 7:
    docker commit alpine-server desarrollador/mi_imagen_alpine:tag

PASO 8:
    docker save desarrollador/mi_imagen_alpine:tag > mi_imagen_alpine.tar

PASO 9:
    docker rmi desarrollador/mi_imagen_alpine:tag
    
    docker stop alpine-server

    docker rm alpine-server

PASO 10:
    docker load -i "/home/robalcmar/Escritorio/Practicas_docker/P01 - Servidor HTML/mi_imagen_alpine.tar"

    docker run -it -p8080:80 desarrollador/mi_imagen_alpine:tag

