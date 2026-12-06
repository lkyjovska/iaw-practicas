# IAW · Prácticas paso a paso

Documentación de las prácticas de **Implantación de Aplicaciones Web (IAW)** de 2º de ASIR (Redes), explicada **para principiantes**: qué se hace, **por qué** se hace y cómo comprobar que ha salido bien.

!!! tip "¿Eres nueva en esto?"
    Empieza por [Antes de empezar](conceptos.md): en cinco minutos entenderás qué es un servidor web, qué hace PHP y para qué sirve cada pieza.

## El mapa de las prácticas

```mermaid
flowchart LR
    A["Antes de empezar<br/>conceptos"] --> B["2.1 Instalar<br/>WampServer"]
    B --> C["2.2 Comprobar PHP<br/>y configuración"]
    C --> D["Extra<br/>SSH y túnel permanente"]
    C -.-> E["Siguientes prácticas<br/>(Tema 3 en adelante)"]
    classDef hecho fill:#b2dfdb,stroke:#00796b,color:#000
    classDef pend fill:#eeeeee,stroke:#9e9e9e,color:#555,stroke-dasharray: 4 3
    class A,B,C,D hecho
    class E pend
```

| Práctica | Qué se consigue |
|---|---|
| [2.1 · Instalar WampServer](tema2/p21-instalacion.md) | Apache, PHP y MySQL funcionando en local |
| [2.2 · Comprobar PHP y configuración](tema2/p22-php-config.md) | Un `.php` que se ejecuta y los archivos `httpd.conf` y `php.ini` localizados |
| [Extra · SSH y túnel permanente](tema2/extra-ssh-tunel.md) | Manejar la máquina virtual desde el PC y ver su web en `localhost:18080` |

## Cómo está organizada cada práctica

- :material-target: **Objetivo**: qué se quiere lograr.
- :material-laptop: **Dónde se ejecuta**: cada comando indica en qué equipo va (PC real o máquina virtual).
- :material-help-circle: **¿Por qué?**: la razón de cada paso, con analogías sencillas.
- :material-camera: **Capturas** reales del proceso y una tabla de **problemas y soluciones**.

## Entorno de trabajo

```mermaid
flowchart LR
    subgraph PC["PC real (anfitrión)"]
        N["Navegador"]
        T["Terminal / SSH"]
    end
    subgraph VM["Máquina virtual «WAMP»<br/>Windows 11 · VMware"]
        W["WampServer<br/>Apache + PHP + MySQL/MariaDB"]
    end
    T -- "SSH (puerto 22)" --> VM
    N -- "túnel: localhost:18080" --> W
```

| Componente | Versión |
|---|---|
| WampServer | 3.4.3 (64 bits) |
| Apache | 2.4.71 |
| PHP | 8.5.13 |
| MySQL / MariaDB | 9.7.4 / 11.4.14 |

!!! info "Autora"
    Lenka Kyjovska · 2º ASIR (Redes) · IES Politécnico Jesús Marín (Málaga).
