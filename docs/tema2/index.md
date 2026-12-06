# Tema 2 · Entorno para trabajar con PHP

**Objetivo del tema:** dejar montado en Windows un servidor local con Apache y PHP, saber **dónde está su configuración** y comprobar que todo funciona antes de empezar a programar (Tema 3).

```mermaid
flowchart TD
    A["2.1 Instalar WampServer<br/>y comprobar Apache"] --> B["Parte C<br/>Crear index.html en tema2"]
    B --> C["Parte D<br/>Ruta física ⇄ URL"]
    C --> D["2.2 Ejecutar un .php<br/>(prueba.php)"]
    D --> E["Localizar httpd.conf y php.ini"]
    E --> F["Reiniciar servicios y recomprobar"]
    F --> G(["Listo para el Tema 3"])
    X["Extra: SSH y túnel permanente"] -.-> D
```

| Práctica | Partes | Página |
|---|---|---|
| **2.1** | A instalar · B comprobar Apache · C `index.html` · D ruta y URL | [Ir](p21-instalacion.md) |
| **2.2** | A ejecutar PHP · B localizar `httpd.conf` y `php.ini` · C reiniciar y comprobar | [Ir](p22-php-config.md) |
| **Extra** | SSH, alias, túnel permanente | [Ir](extra-ssh-tunel.md) |

!!! warning "Regla de la profe"
    No se toca el firewall de Windows en las prácticas. Por eso, para ver la web de la máquina virtual desde el PC se usa un **túnel SSH** en lugar de abrir puertos.
