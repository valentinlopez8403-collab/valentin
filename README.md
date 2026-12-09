# Reto 2 / Examen Final: Protección de Información en Reposo — Policlínica (`clinica_azuero`)

## 1. Objetivo General
Implementar y verificar controles de seguridad de la información en reposo en **Windows Server 2022 (`SRV5947WIN`)** y **Ubuntu 24.04 (`SRV5947LNX`)**, abarcando clasificación de datos, control de acceso basado en grupos/roles, cifrado de volúmenes, auditoría de eventos, despliegue seguro de base de datos en contenedores y auditoría de permisos excesivos.

## 2. Clasificación de Información y Matriz de Acceso
Niveles de clasificación definidos para la operación: **Pública**, **Interna** y **Confidencial**.

| Clasificación | Recurso / Ruta | Grupo / Rol | Permiso NTFS / POSIX | Permiso SMB / Acceso | Auditoría |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pública | Portal / Información General | Todos / Público | Lectura | Lectura | Básica |
| Interna | Procedimientos y Turnos Internos | `GRP_Medico_Lectura` / `GRP_Clinica_Escritura` | Lectura / Modificar | Lectura / Cambiar | Éxito y Error |
| Confidencial | `E:\EXPEDIENTES` | `GRP_Medico_Lectura` | `Read, Synchronize` (`Allow`) | `Read` | Éxito y Error (SACL 4663) |
| Confidencial | `E:\EXPEDIENTES` | `GRP_Clinica_Escritura` | `Modify, Synchronize` (`Allow`) | `Change` | Éxito y Error (SACL 4663) |
| Confidencial | `E:\EXPEDIENTES` y Volumen `E:` | `BUILTIN\Administradores` | `FullControl` (`Allow`) | `Full` | Éxito y Error (SACL) |

## 3. Controles Base en Windows Server 2022 y Ubuntu 24.04
* **Windows Server 2022:** Unidad `E:` cifrada con BitLocker (`XTS-AES 128`), permisos NTFS explícitos (`IsInherited = False`, `Allow`) y SMB sobre `E:\EXPEDIENTES`, auditoría de objetos (`SACL 4663`) verificada en Event Viewer y matriz respaldada en `C:\Matriz_Acceso_Policlinica.csv`.
* **Ubuntu 24.04:** Volumen cifrado con LUKS2 (`aes-xts-plain64`, `argon2id`), montado en `/mnt/datos_docker` y configurado en `/etc/crypttab` y `/etc/fstab`, con directorio `/mnt/datos_docker/clinica_data` (`root:adm`, `750` y ACL para `usradmin`).

## 4. Paso 4: Preparación de Infraestructura y Base del Stack (`clinica_azuero`)
En el paso 4 se preparó la base de infraestructura para que el stack de `clinica_azuero` contara con estructura ordenada, almacenamiento persistente y parámetros iniciales antes del endurecimiento y despliegue:
* **Organización del proyecto:** Se estructuró la carpeta de trabajo `~/stack_clinica` y los archivos necesarios para gestionar el servicio mediante Docker Compose.
* **Almacenamiento persistente:** Se definió `/mnt/datos_docker/clinica_data/pgdata` en el host para que los datos de PostgreSQL permanezcan fuera del ciclo de vida efímero del contenedor.
* **Parámetros iniciales de la base de datos:** Se establecieron la base `clinica_azuero`, el usuario `app_clinica` y la imagen `postgres:16-alpine` como base para aplicar luego la gestión de secretos y las pruebas operativas.

## 5. Paso 5: Despliegue Seguro de PostgreSQL en Docker y Gestión de Secretos
En el paso 5 se levantó la base de datos `clinica_azuero` en `SRV5947LNX` protegiendo las credenciales y asegurando la persistencia de los datos:
* **Instalación y desbloqueo de Docker:** Se reparó un bloqueo pendiente de `dpkg` con `sudo` y se instalaron `docker.io` y `docker-compose-v2` (omitiendo `docker` como paquete inexistente).
* **Protección de credenciales:** La contraseña de la base se guardó en `./secrets/db_password.txt` con permisos `600`, se configuró `.gitignore` para excluir secretos y `.env`, y se montó en el contenedor mediante `POSTGRES_PASSWORD_FILE: /run/secrets/db_password`.
* **Ajuste de `docker-compose.yml` y validación:** Se corrigió la sintaxis del archivo (`services:`, volúmenes en `/mnt/datos_docker/clinica_data/pgdata:/var/lib/postgresql/data` y `restart: unless-stopped`), se levantó `postgres:16-alpine`, se comprobó que la clave no quedara expuesta en texto plano en las variables de entorno, se validó la disponibilidad con `pg_isready` y se verificaron los archivos persistidos en el disco.

## 6. Paso 6: Auditoría y Corrección de Permisos Excesivos
* **Paso 1 — Preparar los scripts:** Se crearon los scripts de auditoría `~/scripts/check-perms.sh` en Linux (`SRV5947LNX`) y `C:\Audit-SharePermissions.ps1` en Windows Server (`SRV5947WIN`) para detectar permisos amplios.
* **Paso 2 — Simular el fallo:** En Windows se creó `C:\EXPEDIENTES` y se asignó permiso amplio de prueba (`FullControl`) al grupo **Todos** (`*S-1-1-0`).
* **Paso 3 — Detectar con el script:** Se ejecutó `Audit-SharePermissions.ps1` y se verificó que detectara el permiso excesivo de `Todos` (`FullControl`).
* **Paso 4 — Corregir y verificar:** Se eliminó el permiso con `icacls /remove:g "*
