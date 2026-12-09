# Reto 2 / Examen Final: Protección de Información en Reposo — Policlínica (`clinica_azuero`)

## 1. Objetivo General
Implementar, configurar y verificar controles de seguridad de la información en reposo sobre **Windows Server 2022 (`SRV5947WIN`)** y **Ubuntu 24.04 (`SRV5947LNX`)**, incluyendo clasificación de datos, permisos NTFS/SMB y POSIX/ACL, cifrado de volúmenes, auditoría de acceso, despliegue seguro de PostgreSQL en Docker con secretos y auditoría de permisos excesivos.

## 2. Clasificación de Información y Matriz de Acceso
Niveles de clasificación definidos: **Pública**, **Interna** y **Confidencial**.

| Clasificación | Recurso / Ruta | Grupo / Rol | Permiso NTFS / POSIX | Permiso SMB / Acceso | Auditoría |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pública | Portal / Información General | Todos / Público | Lectura | Lectura | Básica |
| Interna | Procedimientos y Turnos Internos | `GRP_Medico_Lectura` / `GRP_Clinica_Escritura` | Lectura / Modificar | Lectura / Cambiar | Éxito y Error |
| Confidencial | `E:\EXPEDIENTES` | `GRP_Medico_Lectura` | `Read, Synchronize` (`Allow`) | `Read` | Éxito y Error (SACL 4663) |
| Confidencial | `E:\EXPEDIENTES` | `GRP_Clinica_Escritura` | `Modify, Synchronize` (`Allow`) | `Change` | Éxito y Error (SACL 4663) |
| Confidencial | `E:\EXPEDIENTES` y Volumen `E:` | `BUILTIN\Administradores` | `FullControl` (`Allow`) | `Full` | Éxito y Error (SACL) |

## 3. Verificación de Matriz y Permisos NTFS en Windows Server 2022 (`SRV5947WIN`)
Paso a paso realizado en la consola de PowerShell (Administrador):
* **Creación de la matriz:** Se definió la variable `$matriz` con objetos (`[PSCustomObject]`) para las clasificaciones **Pública**, **Interna** y **Confidencial**, y se guardó el script en `C:\matriz.ps1`.
* **Visualización y exportación a CSV:** Se mostró la tabla con `$matriz | Format-Table -AutoSize` y se exportó a `C:\Matriz_Acceso_Policlinica.csv` usando `-NoTypeInformation -Encoding UTF8` (corrigiendo errores tipográficos previos como `UFT8`, `$matri` o `-AutoSie`).
* **Revisión de permisos NTFS en `E:\EXPEDIENTES`:** Se consultó `Get-Acl "E:\EXPEDIENTES" | Select-Object -ExpandProperty Access` y se corrigió la columna `AccessControlType` para confirmar:
  * `BUILTIN\Administradores`: `FullControl`, `Allow`, `IsInherited = False`.
  * `WIN-LKN3IDR4IN7\GRP_Medico_Lectura`: `Read, Synchronize`, `Allow`, `IsInherited = False`.
  * `WIN-LKN3IDR4IN7\GRP_Clinica_Escritura`: `Modify, Synchronize`, `Allow`, `IsInherited = False`.
* **Validación de auditoría y cifrado:** Se verificó la auditoría de acceso a objetos (`SACL 4663`) y el cifrado BitLocker (`XTS-AES 128`) en el volumen `E:`.

## 4. Paso 4: Preparación de Infraestructura y Base del Stack (`clinica_azuero`)
En el paso 4 se preparó la base de infraestructura en `SRV5947LNX` para que el stack de `clinica_azuero` contara con estructura, almacenamiento persistente y parámetros base listos antes del despliegue final:
* **Organización del proyecto:** Se estructuró la carpeta de trabajo `~/stack_clinica` y la estructura de archivos necesaria para administrar el servicio con Docker Compose.
* **Almacenamiento persistente:** Se definió la ruta en el host `/mnt/datos_docker/clinica_data/pgdata` para que los datos de PostgreSQL vivan fuera del ciclo de vida efímero del contenedor.
* **Parámetros iniciales de la base de datos:** Se configuraron el nombre de la base (`clinica_azuero`), el usuario (`app_clinica`) y la imagen (`postgres:16-alpine`) sobre la que luego se aplicó el manejo seguro de secretos y las pruebas de funcionamiento.

## 5. Paso 5: Despliegue Seguro de PostgreSQL en Docker y Gestión de Secretos
En el paso 5 se levantó la base de datos de `clinica_azuero` en Docker sobre `SRV5947LNX` cuidando que la contraseña no quedara expuesta y que los datos persistieran:
* **Instalación y desbloqueo de Docker:**
  * Se reparó un bloqueo pendiente de `dpkg` con `sudo`.
  * Se instalaron `docker.io` y `docker-compose-v2` (dejando fuera `docker` solo, que no existía como paquete).
* **Protección de la contraseña y exclusiones Git:**
  * Se guardó la clave de la base en `./secrets/db_password.txt` con permisos `600` (solo accesible para su dueño).
  * Se configuró `.gitignore` para excluir `.env` y `secrets/` y evitar subir credenciales por accidente.
* **Ajuste de `docker-compose.yml`:**
  * Se corrigió la sintaxis (`services:` en plural y los `:` faltantes).
  * Se configuró Docker para leer la clave desde `/run/secrets/db_password` usando `POSTGRES_PASSWORD_FILE` y conectar el almacenamiento en `/mnt/datos_docker/clinica_data/pgdata:/var/lib/postgresql/data` con `restart: unless-stopped`.
* **Arranque y comprobación:**
  * Se levantó el contenedor `postgres:16-alpine` (`docker compose up -d` y verificación con `docker compose ps`).
  * Se verificó que el secreto no apareciera como contraseña en texto plano dentro de las variables de entorno (`docker compose exec db env | grep -i password`).
  * Se confirmó que PostgreSQL aceptaba conexiones (`docker compose exec db pg_isready -U app_clinica -d clinica_azuero`).
  * Se revisaron los archivos de la base de datos en el disco persistente (`/mnt/datos_docker/clinica_data/pgdata`).

## 6. Paso 6: Auditoría y Corrección de Permisos Excesivos
* **Paso 1 — Preparar los scripts:**
  * En Linux (`SRV5947LNX`) se creó y habilitó con `chmod +x` el script `~/scripts/check-perms.sh` para auditar escritura para otros (`o+w`), permisos `777` y binarios/archivos con `SUID` o `SGID`.
  * En Windows Server (`SRV5947WIN`) se creó `C:\Audit-SharePermissions.ps1` para detectar recursos SMB y rutas NTFS con permisos amplios (`FullControl` o `Modify` para grupos amplios como `Everyone` / `Todos`, `Users` o `Authenticated Users`).
* **Paso 2 — Simular el fallo:**
  * En Windows se creó `C:\EXPEDIENTES` y se asignó permiso amplio de prueba (`FullControl`) al grupo **Todos** (`*S-1-1-0`) mediante
