# Práctica 2.2 · Comprobar PHP y localizar la configuración

!!! abstract "Objetivo"
    Verificar que Apache entrega los archivos `.php` al intérprete de PHP y localizar los archivos de configuración que se usarán en prácticas posteriores.

```mermaid
flowchart LR
    A["Parte A<br/>prueba.php + phpinfo()"] --> B["Parte B<br/>httpd.conf · php.ini<br/>display_errors · error log"]
    B --> C["Parte C<br/>Reiniciar servicios<br/>y recomprobar"]
```

!!! danger "Si ves el código PHP en pantalla, para"
    No sigas con el Tema 3. Significa que Apache **no** está pasando el archivo a PHP o que no lo sirve WampServer. Revisa la URL, que la extensión real sea `.php` (y no `.php.txt`), el estado de los servicios y la versión de PHP seleccionada.

## Parte A · Ejecutar un archivo PHP

### 1. Crear `prueba.php` en `tema2`

Contenido del archivo (guardado en **UTF-8**, dentro de `C:\wamp64\www\tema2`):

```php
<?php echo "PHP está funcionando"; ?>
```

!!! question "¿Por qué `<?php ... ?>`?"
    Marca qué parte debe ejecutar PHP. Lo que queda fuera se envía tal cual. `echo` escribe texto en la respuesta que recibirá el navegador.

Hay varias formas de crear el archivo; todas dan el mismo resultado:

=== "Bloc de notas (el enunciado)"
    **Archivo → Guardar como** → `C:\wamp64\www\tema2\prueba.php` → tipo **Todos los archivos** → codificación **UTF-8**.

    !!! warning "Error típico"
        Si dejas el tipo «Documentos de texto» se guarda como `prueba.php.txt` y Apache no lo ejecuta.

=== "PowerShell por SSH"
    Desde el PC, dentro de `ssh wamp` (ver [Extra](extra-ssh-tunel.md)):

    ```powershell
    [System.IO.File]::WriteAllText('C:\wamp64\www\tema2\prueba.php','<?php echo "PHP está funcionando"; ?>',(New-Object System.Text.UTF8Encoding $false))
    type C:\wamp64\www\tema2\prueba.php
    ```

    Con `Set-Content -Encoding UTF8` PowerShell añade una marca invisible (BOM) al inicio, que PHP enviaría al navegador antes del contenido. Este comando guarda en UTF-8 limpio.

=== "VS Code con Remote - SSH"
    Con la extensión *Remote - SSH* de Microsoft, VS Code abre la carpeta `C:\wamp64\www\tema2` **de la VM** desde el PC; lo que se guarda se escribe directamente en el servidor, con resaltado de sintaxis PHP y UTF-8 por defecto.

### 2. Comprobar la respuesta con curl (opcional)

```powershell
curl.exe -I http://localhost/tema2/prueba.php
```

| Cabecera | Qué indica |
|---|---|
| `HTTP/1.1 200 OK` | Apache encontró el archivo |
| `X-Powered-By: PHP/8.5.13` | La respuesta la generó PHP: **prueba de que Apache lo entregó al intérprete** |
| `Content-Type: text/html; charset=UTF-8` | Se envía como HTML en UTF-8 |

!!! note "`curl.exe` y no `curl`"
    En PowerShell, `curl` es un alias de otro comando.

### 3. Abrirlo en el navegador

`http://localhost/tema2/prueba.php` → debe aparecer **«PHP está funcionando»**.

![prueba.php en el navegador](../img/p22/A07.jpg){ width="520" }

### 4. Ver el código fuente

Botón derecho → **Ver código fuente de la página** (o ++ctrl+u++). Debe verse solo el texto, **no** el bloque `<?php ... ?>`.

![Código fuente recibido: sin PHP](../img/p22/A08.png){ width="520" }

```mermaid
sequenceDiagram
    participant N as Navegador
    participant A as Apache
    participant P as PHP
    N->>A: GET /tema2/prueba.php
    A->>P: Ejecuta el archivo
    P-->>A: «PHP está funcionando»
    A-->>N: Solo el resultado
```

### 5. Versión de PHP seleccionada

Menú de WampServer (clic izquierdo en el icono): **PHP 8.5.13**, con Apache 2.4.71. Coincide con la cabecera `X-Powered-By`.

![Menú de WampServer con las versiones](../img/p22/A09.jpg){ width="280" }

### 6. Comprobación adicional: `phpinfo()`

El profesor puede pedir una página temporal `info.php`:

```php
<?php phpinfo(); ?>
```

!!! question "¿Por qué se borra al terminar?"
    `phpinfo()` muestra toda la configuración de PHP: versión, módulos, rutas... Muy útil para localizar la configuración, pero también para un atacante. **En un servidor real nunca se deja.**

![Salida de phpinfo()](../img/p22/A11.jpg){ width="520" }

| Dato | Valor |
|---|---|
| Versión | PHP 8.5.13 (x64) |
| API del servidor | Apache 2 Handler (PHP como módulo de Apache) |
| `php.ini` cargado | `C:\wamp64\bin\apache\apache2.4.71\bin\php.ini` |

Al borrar `info.php`, la URL devuelve **404 Not Found**:

![404 tras borrar info.php](../img/p22/A12.jpg){ width="520" }

## Parte B · Localizar `httpd.conf` y `php.ini`

Solo se **localizan y leen**; no se modifican.

### `httpd.conf` (Apache)

Menú de WampServer → **Apache** → **httpd.conf** (se abre en el Bloc de notas).

![Menú Apache › httpd.conf](../img/p22/B2_menu_apache_httpdconf.png){ width="320" }
![httpd.conf abierto](../img/p22/B2_httpdconf_abierto.png){ width="560" }

Para buscar las directivas sin cambiarlas (útil si no funcionan los atajos de teclado):

```powershell
findstr /n /r "^Listen ^DocumentRoot ^[ ]*DirectoryIndex" C:\wamp64\bin\apache\apache2.4.71\conf\httpd.conf
```

| Parte | Significado |
|---|---|
| `findstr` | Busca texto dentro de un archivo |
| `/n` | Muestra el número de línea |
| `/r` | Permite patrones; `^` = «al principio de la línea» (ignora comentarios con `#`) |

![Directivas encontradas](../img/p22/B3_directivas_httpdconf_findstr.png){ width="560" }

| Directiva | Línea | Valor | Qué configura |
|---|---|---|---|
| `Listen` | 70 | `0.0.0.0:80` | Apache escucha en el puerto 80 de todas las direcciones IPv4 |
| `Listen` | 71 | `[::0]:80` | Lo mismo en IPv6 |
| `DocumentRoot` | 281 | `"${INSTALL_DIR}/www"` | Carpeta raíz de la web = `C:\wamp64\www` |
| `DirectoryIndex` | 317 | `index.php index.php3 index.html index.htm` | Qué archivo se entrega, por orden, si la URL es una carpeta |

!!! question "¿Por qué?"
    Es una oficina de atención al público: `Listen` es la **puerta** (el puerto 80), `DocumentRoot` es el **archivador** del que se sacan los documentos (la carpeta `www`) y `DirectoryIndex` es el **documento por defecto** que se entrega cuando alguien pide una carpeta entera.

Al terminar se cierra la pestaña y, si pregunta, se elige **No guardar**.

### `php.ini` (PHP)

Menú de WampServer → **PHP 8.5.13** → **php.ini [apache module]**.

![Menú PHP › php.ini](../img/p22/B5_menu_php_phpini.png){ width="320" }
![php.ini abierto](../img/p22/B5_phpini_abierto.png){ width="560" }

!!! question "¿Por qué «[apache module]»?"
    WampServer tiene un `php.ini` por situación. El `[apache module]` es el que usa PHP cuando lo ejecuta Apache (nuestro caso); el `[FCGI - CLI]` es el de la línea de comandos. Editar el equivocado no tendría efecto en las páginas web.

### `display_errors`

```powershell
findstr /n /r "^display_errors" C:\wamp64\bin\apache\apache2.4.71\bin\php.ini
```

![display_errors = On](../img/p22/B6_display_errors.png){ width="560" }

Resultado: **`display_errors = On`** (línea 506).

!!! warning "Producción"
    `On` escribe los errores en la propia página: útil mientras se aprende. En un servidor real debe estar en `Off`, porque un mensaje de error puede revelar rutas, código o datos de la base de datos. En producción los errores se guardan en un registro.

### Registro de errores de Apache

Menú **Apache** → *Files & Documentation* → **Apache error log**.

![apache_error.log](../img/p22/B7_apache_error_log.png){ width="560" }

!!! tip "El primer sitio donde mirar"
    Cuando Apache no arranca, la pantalla no explica la causa: queda escrita en este registro (un error de sintaxis en `httpd.conf`, un puerto ocupado...).

## Parte C · Reiniciar y recomprobar

Menú de WampServer → zona **Services** → **Restart All Services**. Esperar a que el icono vuelva a **verde**.

!!! question "¿Por qué hay que reiniciar tras cambiar la configuración?"
    Apache y PHP leen `httpd.conf` y `php.ini` **solo al arrancar** y los guardan en memoria. Un cambio en el archivo no surte efecto hasta el siguiente arranque, igual que un reglamento nuevo no se aplica hasta que el personal lo lee. Además, reiniciar permite comprobar que el servicio arranca con la configuración nueva; si falla, el motivo está en el registro de errores. En esta práctica no se modificó nada: el reinicio sirvió para comprobar que todo seguía en orden.

```mermaid
flowchart LR
    A["Editar<br/>httpd.conf / php.ini"] --> B["Restart All Services"]
    B --> C{"¿Icono verde?"}
    C -- Sí --> D["Recomprobar<br/>prueba.php"]
    C -- No --> E["Mirar Apache error log"]
    E --> A
```

Se repitió `http://localhost/tema2/prueba.php` y volvió a aparecer «PHP está funcionando».

![prueba.php tras reiniciar (navegador de la VM)](../img/p22/C_prueba_navegador_vm.png){ width="520" }

Y desde el PC, a través del [túnel SSH](extra-ssh-tunel.md): `http://localhost:18080/tema2/prueba.php`.

![prueba.php desde el PC por el túnel](../img/p22/C_prueba_php_por_tunel.png){ width="520" }

## Conclusiones

- Apache entrega los `.php` al intérprete: el navegador recibe solo el resultado.
- La cabecera `X-Powered-By: PHP/8.5.13` y el menú de WampServer confirman la versión.
- Ubicaciones: `httpd.conf` en `C:\wamp64\bin\apache\apache2.4.71\conf\` y `php.ini` en `C:\wamp64\bin\apache\apache2.4.71\bin\`.
- `info.php` (con `phpinfo()`) se elimina al terminar.

## Resumen de comandos

| Equipo | Comando / código | Para qué |
|---|---|---|
| VM | `<?php echo "PHP está funcionando"; ?>` | Contenido de `prueba.php` |
| VM | `curl.exe -I http://localhost/tema2/prueba.php` | Ver `200 OK` y `X-Powered-By` |
| VM | `findstr /n /r "^Listen ^DocumentRoot ^[ ]*DirectoryIndex" ...httpd.conf` | Localizar directivas |
| VM | `findstr /n /r "^display_errors" ...php.ini` | Ver `display_errors` |
| VM | `<?php phpinfo(); ?>` | Página temporal de configuración |
| Navegador | ++ctrl+u++ | Ver el código fuente recibido |
