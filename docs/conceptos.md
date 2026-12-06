# Antes de empezar

## Qué pasa cuando abres una página web

Piensa en un **restaurante**: tú (el navegador) pides un plato al camarero (Apache); si el plato necesita cocina, el camarero se lo pasa al cocinero (PHP), que lo prepara y se lo devuelve; el camarero te lo sirve ya hecho.

```mermaid
sequenceDiagram
    actor U as Navegador
    participant A as Apache (servidor web)
    participant P as PHP (intérprete)
    U->>A: Petición: GET /tema2/prueba.php
    A->>A: Busca el archivo en la carpeta www
    A->>P: Es un .php: lo ejecuta
    P-->>A: Resultado: solo texto HTML
    A-->>U: Respuesta: 200 OK + HTML
    Note over U: El navegador nunca ve el código PHP,<br/>solo el resultado
```

!!! success "Idea clave"
    El código PHP **se ejecuta en el servidor**. Al navegador solo llega el resultado. Si alguna vez ves el código `<?php ... ?>` en pantalla, es señal de que Apache **no** está pasando el archivo a PHP.

## Las piezas

| Pieza | Qué es | Analogía |
|---|---|---|
| **Apache** | Servidor web: recibe peticiones y entrega archivos | El camarero |
| **PHP** | Lenguaje que genera páginas dinámicas | El cocinero |
| **MySQL / MariaDB** | Base de datos donde se guardan los datos | El almacén |
| **WampServer** | Paquete que instala todo lo anterior en Windows | Una cocina montada de fábrica |
| **localhost** | Tu propio equipo actuando como servidor | El restaurante de ensayo en casa |

## Dónde vive cada cosa

```mermaid
flowchart TD
    W["C:\wamp64"] --> WWW["www<br/>(DocumentRoot: la web)"]
    W --> BIN["bin"]
    BIN --> AP["apache2.4.71"]
    AP --> CONF["conf/httpd.conf<br/>configuración de Apache"]
    AP --> PHPBIN["bin/php.ini<br/>configuración de PHP"]
    WWW --> T2["tema2<br/>prueba.php, index.html..."]
```

## Cómo se lee cada práctica

Cada paso dice en qué máquina se hace:

- **PC real**: tu ordenador de siempre.
- **VM WAMP**: la máquina virtual con Windows 11 donde corre WampServer.

!!! question "¿Por qué una máquina virtual?"
    En el PC real, **Smart App Control** de Windows bloquea los programas sin firma digital y Apache de WampServer no la lleva, así que no arrancaba. Una VM aislada permite hacer la práctica sin tocar esa protección. Está explicado con detalle en la [práctica 2.1](tema2/p21-instalacion.md#incidencia-smart-app-control-bloquea-apache).
