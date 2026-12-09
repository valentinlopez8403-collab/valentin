# Reto 2: Protección de Información en Reposo — Policlínica

## 1. Objetivo General
Implementar y verificar controles de seguridad de la información en reposo en **Windows Server 2022** y **Ubuntu 24.04**, aplicando clasificación de datos, control de acceso basado en roles/grupos, cifrado de volúmenes, auditoría de acceso y gestión segura de credenciales.

## 2. Clasificación de Información y Matriz de Acceso
Niveles definidos para la policlínica: **Pública**, **Interna** y **Confidencial**.

| Clasificación | Recurso / Ruta | Grupo / Rol | Permiso NTFS | Permiso SMB | Auditoría |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pública | Portal / Información General | Todos / Público | Lectura | Lectura | Básica |
| Interna | Procedimientos y Turnos Internos | `GRP_Medico_Lectura` / `GRP_Clinica_Escritura` | Lectura / Modificar | Lectura / Cambiar | Éxito y Error |
| Confidencial | `E:\EXPEDIENTES` | `GRP_Medico_Lectura` | `Read, Synchronize` (`Allow`) | `Read` | Éxito y Error (SACL 4663) |
| Confidencial | `E:\EXPEDIENTES` | `GRP_Clinica_Escritura` | `Modify, Synchronize` (`Allow`) | `Change` | Éxito y Error (SACL 4663) |
| Confidencial | `E:\EXPEDIENTES` y Volumen `E:` | `BUILTIN\Administradores` | `FullControl` (`Allow`) | `Full` | Éxito y Error (SACL) |

## 3. Controles Implementados y Evidencias

### A. Windows Server 2022
* **Cifrado de volumen:** Unidad `E:` protegida con BitLocker (`XTS-AES 128`).
* **Permisos NTFS y SMB:** Reglas explícitas (`IsInherited = False`) y tipo `Allow` configuradas en `E:\EXPEDIENTES` para `BUILTIN\Administradores`, `GRP_Medico_Lectura` y `GRP_Clinica_Escritura`.
* **Auditoría:** Seguimiento de acceso a objetos (`SACL 4663`) habilitado y verificado en Event Viewer.
* **Matriz exportada:** Generada con PowerShell y respaldada en `C:\Matriz_Acceso_Policlinica.csv`.

![Matriz de acceso en PowerShell](img/matriz_powershell.png)

![Permisos NTFS Allow en E:\EXPEDIENTES](img/acl_expedientes_allow.png)

### B. Ubuntu 24.04
* **Cifrado de volumen:** Volumen secundario cifrado con LUKS2 y montado en `/mnt/clinica_data`.
* **Permisos POSIX / ACL:** Permisos `2770` (SGID) y listas de control de acceso configuradas sobre la carpeta de expedientes.
* **Gestión de secretos:** Credenciales de base de datos movidas desde `.env` hacia Docker `secrets`.

![Evidencia en Ubuntu 24.04](img/ubuntu_evidencia.png)

## 4. Alineación Normativa
* **NIST SP 800-53:** `SC-28` (Protección de la información en reposo) y `AC-3` (Control de acceso).
* **ISO/IEC 27001:** `A.8.24` (Uso de criptografía) y control de accesos por principio de menor privilegio.
* 
