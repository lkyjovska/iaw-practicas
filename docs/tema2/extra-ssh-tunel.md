# Extra · SSH y túnel permanente a la VM

!!! info "Esto es un añadido"
    No lo pide el enunciado. Sirve para **manejar la máquina virtual desde el PC** y **ver su web en el navegador del PC** sin abrir puertos ni tocar el firewall.

```mermaid
flowchart LR
    subgraph PC["PC real"]
        B["Navegador<br/>localhost:18080"] --> S["Cliente ssh"]
    end
    subgraph VM["VM WAMP"]
        O["Servidor OpenSSH<br/>puerto 22"] --> AP["Apache + PHP<br/>localhost:80"]
    end
    S == "túnel SSH cifrado" ==> O
```

!!! question "Analogía"
    El túnel es un **pasillo privado** entre tu PC y la VM. Todo lo que entra por el extremo del PC (puerto 18080) sale por el otro extremo, dentro de la VM, justo en el Apache (puerto 80). Para Apache, la petición viene de su propia casa.

## 1. Instalar el servidor SSH en la VM

**VM · PowerShell como administrador:**

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

Puede tardar varios minutos y pide reiniciar. Después:

```powershell
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Server*'
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
ipconfig
```

![sshd en estado Running y la IP de la VM](../img/p21/39.jpg){ width="480" }

## 2. Si da «Connection timed out»: perfil de red

Con la red de la VM en perfil **Público**, Windows rechaza conexiones entrantes (SSH, ping). Se cambia a **Privado**, sin crear ni modificar reglas de firewall:

```powershell
Get-NetConnectionProfile
Set-NetConnectionProfile -InterfaceIndex 9 -NetworkCategory Private
```

![Red de la VM como Public](../img/p21/45.jpg){ width="420" }
![Perfil cambiado a Private](../img/p21/46.jpg){ width="480" }

## 3. Conectar desde el PC

Un alias en `C:\Users\<usuario>\.ssh\config` evita escribir la IP:

```text
Host wamp
    HostName 192.168.50.48
    User lenka
```

!!! warning "La IP puede cambiar"
    Con DHCP, la IP de la VM puede variar al reiniciar. Se le puso una **IP fija** (`192.168.50.48`, red VMnet8) para que el alias no se rompa.

**PC · PowerShell:**

```powershell
ssh wamp
```

La primera vez pregunta si se confía en el equipo (`yes`). Al escribir la contraseña **no se ve nada**: es normal.

![Sesión SSH abierta en la VM](../img/p21/47.jpg){ width="520" }

Una vez dentro se usan comandos de **CMD/PowerShell de Windows** (no de Linux):

![hostname, dir y type dentro de la sesión](../img/p21/48.jpg){ width="440" }

```powershell
scp .\archivo.php wamp:C:/wamp64/www/    # copiar un archivo a la VM (desde el PC)
```

## 4. Túnel manual

**PC · PowerShell** (comprobar con `hostname` que **no** estás dentro de la VM):

```powershell
ssh -N -L 18080:localhost:80 wamp
```

| Parte | Qué hace |
|---|---|
| `-L 18080:localhost:80` | Lo que llegue al puerto 18080 del PC va, por SSH, al puerto 80 de la VM |
| `-N` | No abre sesión de comandos; solo mantiene el túnel (el cursor queda en blanco: es correcto) |
| `wamp` | El alias del `config` |

Abre `http://localhost:18080/tema2/`. La ventana debe quedarse abierta.

??? example "Cómo se descubrió la necesidad del túnel"
    Abrir `http://192.168.50.x/tema2/` desde el PC daba *tiempo agotado*, aunque el puerto 22 respondía: el puerto 80 entrante no está permitido en la VM, y no se quiere tocar el firewall.

    ![Acceso directo por IP: tiempo agotado](../img/p21c/12.jpg){ width="440" }
    ![Puerto 22 accesible: la red funciona](../img/p21c/13.jpg){ width="440" }

## 5. Entrar sin contraseña: clave SSH

```mermaid
flowchart LR
    K["Clave privada<br/>(PC, protegida con frase)"] -- "demuestra quién eres" --> V["Clave pública<br/>(en la VM)"]
    V --> OK["Acceso sin contraseña"]
```

**PC · PowerShell** (pide una *passphrase*; guárdala bien y **no la publiques nunca**):

```powershell
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_wamp -C "pc-a-wamp"
Get-Content $env:USERPROFILE\.ssh\id_ed25519_wamp.pub
```

**VM · PowerShell como administrador** (en Windows, para usuarios administradores la clave pública va en un archivo especial con permisos estrictos):

```powershell
Add-Content -Path C:\ProgramData\ssh\administrators_authorized_keys -Value '<AQUÍ LA CLAVE PÚBLICA>'
icacls.exe C:\ProgramData\ssh\administrators_authorized_keys /inheritance:r /grant "*S-1-5-32-544:F" /grant "*S-1-5-18:F"
```

!!! danger "Clave privada"
    Solo se comparte la `.pub`. El archivo sin extensión (`id_ed25519_wamp`) es secreto y **nunca** se sube a GitHub.

**PC · PowerShell como administrador** (agente que recuerda la clave para no teclear la frase cada vez):

```powershell
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519_wamp
```

Y el alias queda así (dos entradas: una con túnel y otra solo para terminal):

```text
Host wamp
    HostName 192.168.50.48
    User lenka
    IdentityFile ~/.ssh/id_ed25519_wamp
    LocalForward 18080 localhost:80
    ServerAliveInterval 30
    ServerAliveCountMax 3
    ExitOnForwardFailure yes

Host wamp-shell
    HostName 192.168.50.48
    User lenka
    IdentityFile ~/.ssh/id_ed25519_wamp
    ClearAllForwardings yes
```

| Opción | Para qué |
|---|---|
| `LocalForward` | Define el túnel dentro del alias |
| `ServerAliveInterval/CountMax` | Detecta conexiones caídas (cada 30 s, 3 fallos) |
| `ExitOnForwardFailure yes` | Si no puede abrir el puerto, sale en lugar de quedarse a medias |
| `wamp-shell` + `ClearAllForwardings` | Terminal normal que **no** intenta abrir el puerto 18080 (ya ocupado por el túnel permanente) |

## 6. Túnel permanente (arranca solo)

Un script que reintenta si el túnel se cae, lanzado por una **tarea programada** al iniciar sesión.

**PC** · `D:\Scripts\tunel-wamp.ps1` (con un registro para saber qué pasa si falla):

```powershell
while ($true) {
    "$(Get-Date -Format s) lanzando ssh" | Out-File -Append D:\Scripts\tunel.log
    ssh -N -o BatchMode=yes wamp 2>&1 | Out-File -Append D:\Scripts\tunel.log
    "$(Get-Date -Format s) ssh terminó (código $LASTEXITCODE)" | Out-File -Append D:\Scripts\tunel.log
    Start-Sleep -Seconds 15
}
```

`BatchMode=yes` evita que ssh se quede esperando una contraseña que nadie va a teclear. Si la VM está apagada, ssh falla, el script espera 15 segundos y reintenta: **el túnel aparece solo unos segundos después de que la VM esté lista**.

!!! tip "Leer el registro"
    ```powershell
    Get-Content D:\Scripts\tunel.log -Tail 15
    ```
    Los errores largos de ssh (*connection timed out*, *connection refused*) son normales mientras la VM arranca. Si la última línea es «lanzando ssh» sin «terminó», el túnel está conectado.

```mermaid
flowchart LR
    I["Inicio de sesión"] --> T["Tarea 'Tunel WAMP'"] --> SC["tunel-wamp.ps1"] --> SSH["ssh -N wamp"]
    SSH --> D{"¿Conexión<br/>mantenida?"}
    D -- Sí --> OK["Túnel activo<br/>localhost:18080"]
    D -- No --> W["Espera 15 s"] --> SSH
    AG["ssh-agent<br/>(clave cargada)"] -.-> SSH
```

??? example "Ejemplo para crear la tarea (PowerShell como administrador)"
    ```powershell
    $accion  = New-ScheduledTaskAction -Execute "powershell.exe" -Argument '-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File "D:\Scripts\tunel-wamp.ps1"'
    $disparo = New-ScheduledTaskTrigger -AtLogOn
    Register-ScheduledTask -TaskName "Tunel WAMP" -Action $accion -Trigger $disparo
    ```

!!! warning "Que no se pare sola"
    Por defecto, Windows **detiene las tareas programadas a las 72 horas** y puede pararlas al pasar a batería. Para un túnel permanente hay que quitar ese límite y hacer que se relance si falla (PowerShell como administrador):

    ```powershell
    $s = New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1) -MultipleInstances IgnoreNew
    Set-ScheduledTask -TaskName "Tunel WAMP" -Settings $s
    (Get-ScheduledTask -TaskName "Tunel WAMP").Settings | Select-Object ExecutionTimeLimit, RestartCount
    ```

    Debe salir `ExecutionTimeLimit` = `PT0S` (sin límite) y `RestartCount` = `999`.

**Gestión:**

```powershell
Stop-ScheduledTask  -TaskName "Tunel WAMP"
Start-ScheduledTask -TaskName "Tunel WAMP"
Test-NetConnection -ComputerName 127.0.0.1 -Port 18080   # TcpTestSucceeded : True = túnel activo
```

!!! success "Qué se consigue"
    Con la VM encendida, `http://localhost:18080/tema2/` funciona desde cualquier red (casa o aula): el túnel va por la red interna entre el PC y la VM. Solo se ve **desde tu propio PC** (el puerto escucha en `localhost`). La VM tiene que estar encendida: tras reiniciar el PC hay que **encenderla a mano** (no arranca sola) y el túnel se conecta en cuanto responde.

## Resumen de comandos

| Equipo | Comando | Para qué |
|---|---|---|
| PC | `ssh wamp` | Sesión en la VM (y túnel) |
| PC | `ssh wamp-shell` | Solo terminal, sin túnel |
| PC | `scp .\archivo.php wamp:C:/wamp64/www/` | Copiar un archivo |
| PC | `ssh -N -L 18080:localhost:80 wamp` | Túnel manual |
| VM | `Get-Service sshd` | Comprobar el servidor SSH |
| VM | `ipconfig` | Ver la IP |
| PC | `Test-NetConnection 127.0.0.1 -Port 18080` | ¿Túnel activo? |
