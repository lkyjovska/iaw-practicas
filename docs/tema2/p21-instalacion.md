# Práctica 2.1 · Instalar el servidor y comprobar Apache

!!! abstract "Objetivo"
    Instalar WampServer, iniciar Apache, servir una página HTML desde `localhost` y entender cómo se relaciona la **ruta de un archivo** con su **URL**.

```mermaid
flowchart LR
    A["Descargar<br/>instalador"] --> B["Instalar<br/>Visual C++"]
    B --> C["Instalar<br/>WampServer"]
    C --> D{"¿Icono<br/>verde?"}
    D -- Sí --> E["Probar<br/>http://localhost"]
    D -- "No (Apache OFF)" --> F["Smart App Control:<br/>usar una VM"]
    F --> C
    E --> G["Crear tema2/index.html"]
    G --> H["Relacionar ruta y URL"]
```

## Parte A · Instalar WampServer

### 1. Descargar el instalador

Se descarga el instalador **completo de 64 bits** desde la web oficial de WampServer. El disco C tenía poco espacio, así que todo se guardó en `D:\Descargas`.

![Instalador de WampServer en D:\Descargas](../img/p21/02.jpg){ width="520" }

!!! failure "Error típico"
    Un archivo de ~32 MB **no es el instalador**: es solo la actualización del gestor. El completo pesa unos 477 MB.

### 2. Instalar Visual C++ (requisito)

Apache y PHP están hechos con Visual C++ y necesitan sus bibliotecas (*redistributables*).

!!! question "¿Por qué?"
    Es como el combustible de un coche: WampServer no trae todo lo que necesita para funcionar y lo busca en Windows. Si falta, el instalador avisa con `NOT INSTALLED`.

![Aviso del instalador: paquetes de Visual C++ sin instalar](../img/p21/06.jpg){ width="300" }

La guía solo citaba la versión x64, pero hacían falta las de **x86 y x64**. Se resolvió con el paquete «todo en uno» *VisualCppRedist AIO* de abbodi1406 y reiniciando el equipo.

### 3. Ejecutar el instalador como administrador

Clic derecho → **Ejecutar como administrador**. Pasos del asistente:

=== "1 · Información"
    Leer el aviso (cerrar antes otros servidores web que usen el puerto 80).

    ![Pantalla de información](../img/p21/11.jpg){ width="420" }

=== "2 · Carpeta"
    Elegir una carpeta en la raíz del disco y **sin espacios**: `C:\wamp64`.

    ![Carpeta de destino](../img/p21/12.jpg){ width="420" }

=== "3 · Navegador y editor"
    Aceptar Edge y el Bloc de notas que propone el instalador.

    ![Navegador predeterminado](../img/p21/13.jpg){ width="420" }

=== "4 · Fin"
    ![Asistente finalizado](../img/p21/16.jpg){ width="420" }

## Incidencia: Smart App Control bloquea Apache

En el **PC real** el icono no se puso verde: apareció «2 out of 3 services started» con **Apache64 OFF**.

![Apache64 OFF al arrancar](../img/p21/17.jpg){ width="480" }

![Imagen incorrecta: libexpat.dll bloqueada](../img/p21/19.png){ width="480" }

```mermaid
flowchart LR
    A["Windows 11<br/>Smart App Control: Activado"] --> B{"¿El programa<br/>tiene firma digital?"}
    B -- Sí --> C["Se ejecuta"]
    B -- "No (Apache de Wamp)" --> D["Bloqueado:<br/>«Una directiva de Control<br/>de aplicaciones bloqueó el archivo»"]
```

!!! question "¿Por qué pasa?"
    Smart App Control actúa como un portero que solo deja pasar a quien lleva identificación (firma digital). Los ejecutables de Apache de WampServer no la llevan, así que los bloquea. Una vez desactivado **no se puede volver a activar** sin reinstalar Windows, por eso **no se desactivó** en el PC real.

![Smart App Control en modo Activado](../img/p21/20.jpg){ width="480" }

### Solución: una máquina virtual

Se creó en VMware Workstation una VM llamada **WAMP** con Windows 11 (4 GB de RAM, 2 procesadores, disco de 64 GB, red NAT), guardada en `D:\VMs\WAMP`.

!!! tip "Dato"
    Windows 11 exige un TPM virtual, así que VMware pide una contraseña de cifrado: se cifraron **solo los archivos necesarios para el TPM**.

![Smart App Control en modo Evaluación dentro de la VM](../img/p21/27.jpg){ width="480" }

En la VM, Smart App Control está en modo **Evaluación** (no bloquea), así que Apache sí arranca. La instalación de WampServer se repitió dentro de la VM, en `C:\wamp64`.

## Parte B · Comprobar que Apache responde

Con WampServer en marcha, el icono de la bandeja debe ponerse **verde**. Al principio puede salir «Apache64 OFF» mientras termina de iniciar: hay que esperar.

![Servicios arrancando](../img/p21/28.jpg){ width="440" }

Abre `http://localhost/` (o `http://127.0.0.1/`): aparece la página de **Servidor Wamp**.

![Página http://localhost con la bandeja en verde](../img/p21/30.jpg){ width="520" }

### Versiones instaladas

| Componente | Versión | Detalle |
|---|---|---|
| WampServer | 3.4.3 (64 bits) | |
| Apache | 2.4.71 | Puerto 80 |
| PHP | 8.5.13 | Módulo de Apache |
| MySQL | 9.7.4 | Puerto 3306 |
| MariaDB | 11.4.14 | Puerto 3307 |
| phpMyAdmin / Adminer | 5.2.3 / 6.3.0 | En «Tus alias» |

### Parar, reiniciar y configuración

Clic izquierdo en el icono de la bandeja:

![Menú de WampServer](../img/p21/31.jpg){ width="300" }

| Qué | Dónde |
|---|---|
| Detener servicios | Menú › **Stop All Services** |
| Reiniciar servicios | Menú › **Restart All Services** |
| Carpeta web (DocumentRoot) | `C:\wamp64\www` |
| Configuración de Apache | `C:\wamp64\bin\apache\apache2.4.71\conf\httpd.conf` |
| Configuración de PHP | `C:\wamp64\bin\apache\apache2.4.71\bin\php.ini` |

## Parte C · Crear una página HTML propia

!!! abstract "Objetivo"
    Crear `C:\wamp64\www\tema2\index.html` y verla en el navegador.

**1. Comprobar que existe la carpeta `www`** (VM, PowerShell):

```powershell
dir C:\wamp64\www
```

![Contenido de www antes de crear tema2](../img/p21c/01.png){ width="480" }

**2. Crear la carpeta `tema2`** (VM):

```powershell
mkdir C:\wamp64\www\tema2
```

!!! question "¿Por qué?"
    Todo lo que cuelgue de `www` es accesible desde el navegador. Una carpeta llamada `tema2` se convierte en la dirección `/tema2/`. Se usa un nombre **sin espacios, tildes ni símbolos** para evitar problemas en las URL.

![La carpeta tema2 dentro de www](../img/p21c/02.png){ width="480" }

**3. Crear `index.html`** (VM). Se puede hacer con el Bloc de notas (*Guardar como* → «Todos los archivos» → UTF-8) o por línea de comandos:

```powershell
Set-Content -Encoding UTF8 -Path C:\wamp64\www\tema2\index.html -Value '<!doctype html>','<html lang="es">','<head><meta charset="utf-8"><title>Prueba Tema 2</title></head>','<body><h1>Apache funciona</h1><p>Mi servidor local está respondiendo.</p></body>','</html>'
```

!!! warning "Comillas en PowerShell"
    El texto va entre **comillas simples** para que las comillas dobles del HTML no se interpreten. Escapar con `\"` solo vale al llamar a PowerShell desde `cmd`: dentro de PowerShell esas barras se escriben en el archivo y lo estropean.

![Comando y contenido final de index.html](../img/p21c/03.jpg){ width="520" }

**4. Probar con curl** (VM):

```powershell
curl.exe -i http://localhost/tema2/
```

Debe devolver `HTTP/1.1 200 OK` y el HTML. **200 OK** significa «encontrado y entregado».

![Respuesta 200 OK de Apache](../img/p21c/04.jpg){ width="520" }

**5. Verlo en el navegador** de la VM: `http://localhost/tema2/`.

![La página en el navegador](../img/p21c/05.jpg){ width="520" }

### Si Apache no responde

```mermaid
flowchart TD
    A["curl: error (7)<br/>Failed to connect to localhost:80"] --> B{"¿WampServer<br/>iniciado?"}
    B -- No --> C["Abrirlo y esperar a que<br/>termine «Start services»"]
    B -- Sí --> D["Get-NetTCPConnection -LocalPort 80"]
    D --> E["Get-Process -Id PID<br/>¿es httpd.exe?"]
    C --> F["Repetir curl"]
    E --> F
```

![Error de conexión: nada escuchando en el puerto 80](../img/p21c/06.jpg){ width="480" }

En este caso WampServer no estaba iniciado. Se comprobó qué escuchaba en el puerto 80:

```powershell
Get-NetTCPConnection -LocalPort 80
Get-Process -Id <PID>
```

![Puerto 80 en escucha](../img/p21c/09.jpg){ width="480" }
![El proceso es httpd.exe, el Apache de WAMP](../img/p21c/10.jpg){ width="480" }

## Parte D · Relación entre ruta física y URL

```mermaid
flowchart LR
    subgraph Disco["Ruta física (en el disco)"]
        R["C:\wamp64\www\tema2\index.html"]
    end
    subgraph Web["URL (en el navegador)"]
        U["http://localhost/tema2/index.html"]
    end
    R -- "C:\wamp64\www = http://localhost" --> U
```

| Ruta del archivo | URL local |
|---|---|
| `C:\wamp64\www\tema2\index.html` | `http://localhost/tema2/index.html` |
| `C:\wamp64\www\tema2\imagenes\foto.jpg` | `http://localhost/tema2/imagenes/foto.jpg` |

!!! question "Con otras palabras"
    La carpeta `www` es la **raíz** de la web: es lo que la URL llama `/`. Todo lo que está dentro se traduce al camino de la URL: `tema2` pasa a ser `/tema2/` y `imagenes` pasa a ser `/tema2/imagenes/`. Por eso, si el archivo no está dentro de `www`, el navegador no puede encontrarlo.

Si la URL apunta a una carpeta sin nombre de archivo (`/tema2/`), Apache entrega el `index.html` de esa carpeta (directiva `DirectoryIndex`, que se ve en la [práctica 2.2](p22-php-config.md#parte-b-localizar-httpdconf-y-phpini)).

## Resumen de incidencias

| Nº | Problema | Causa | Solución |
|---|---|---|---|
| 1 | Descarga de 32 MB que no instala | Era la actualización del gestor | Bajar el instalador completo (477 MB) |
| 2 | El instalador pide paquetes de Visual C++ | Hacen falta VC 2012, 2013 y V14 en x86 **y** x64 | Paquete AIO de abbodi1406 y reiniciar |
| 3 | Apache no arranca en el PC real | Smart App Control bloquea binarios sin firma | Hacer la práctica en una VM Windows 11 |
| 4 | La VM no arrancaba desde la ISO | No se pulsó tecla a tiempo | Elegir SATA CDROM en el Boot Manager |
| 5 | `prueba.php` se guardaba como `.txt` | Tipo «Documentos de texto» | Elegir «Todos los archivos» |
| 6 | `curl` fallaba con error (7) | WampServer no estaba iniciado | Iniciarlo y esperar al icono verde |

## Conclusiones

- WampServer 3.4.3 queda funcionando en una VM: **Apache 2.4.71, PHP 8.5.13, MySQL 9.7.4 y MariaDB 11.4.14**.
- Se sabe dónde se paran/reinician los servicios y dónde están `httpd.conf` y `php.ini`.
- `www` es la raíz de la web: la ruta del archivo dentro de `www` forma la URL.
- Smart App Control explica por qué en el PC real no funciona Apache; se comentó con la profesora.
