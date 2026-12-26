# Instalar Terraform CLI en Windows

Terraform CLI es el ejecutable `terraform.exe` que permite validar y ejecutar configuraciones de infraestructura. Puede instalarse en Windows y guardarse en cualquier unidad; no es necesario usar `C:`. En esta guía se usa `D:\\` como ejemplo.

## Opciones de instalación

| Opción | Cuándo usarla | Consideraciones |
| --- | --- | --- |
| Descarga manual (ZIP) | Se quiere elegir la carpeta, por ejemplo `D:\\tools\\terraform` | Requiere agregar esa carpeta a `PATH` y gestionar actualizaciones manualmente. |
| Chocolatey | Ya se administra software con Chocolatey | El paquete de Terraform para Chocolatey no está mantenido por HashiCorp. |

HashiCorp también publica descargas binarias para Windows en su [página oficial de instalación](https://developer.hashicorp.com/terraform/install). Selecciona la arquitectura correspondiente al equipo (normalmente AMD64 en Windows de 64 bits).

Para comprobar la arquitectura del procesador antes de descargar, ejecuta en PowerShell:

```powershell
Get-CimInstance Win32_Processor | Select-Object -ExpandProperty Architecture
```

El resultado es un número: `9` corresponde a **AMD64 (x64)** y `12` a **ARM64**. Descarga la opción que coincida con ese resultado. También puedes mostrar el nombre del procesador con:

```powershell
Get-CimInstance Win32_Processor | Select-Object -ExpandProperty Name
```

## Opción 1: instalación manual en D:

1. Descarga el ZIP de Terraform para Windows desde [HashiCorp Terraform Install](https://developer.hashicorp.com/terraform/install).
2. Crea una carpeta para el ejecutable, por ejemplo `D:\\tools\\terraform`.
3. Extrae `terraform.exe` del ZIP dentro de esa carpeta. Terraform se distribuye como un único ejecutable.
4. Agrega `D:\\tools\\terraform` al `PATH` de usuario o del sistema:
   - Abre **Editar las variables de entorno del sistema** desde Inicio.
   - En **Variables de usuario** (solo tu cuenta) o **Variables del sistema** (todos los usuarios), selecciona `Path` y pulsa **Editar**.
   - Pulsa **Nuevo**, agrega `D:\\tools\\terraform` y acepta las ventanas.
5. Cierra y vuelve a abrir PowerShell o CMD para que recoja el `PATH` actualizado.

También puedes crear la carpeta desde PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path 'D:\tools\terraform'
```

### Agregar la carpeta al PATH desde PowerShell

Para agregar `D:\tools\terraform` al `PATH` de tu usuario, ejecuta esta línea en PowerShell:

```powershell
[Environment]::SetEnvironmentVariable('Path', "$([Environment]::GetEnvironmentVariable('Path', 'User'));D:\tools\terraform", 'User')
```

El cambio persistirá para futuras sesiones. Cierra y abre PowerShell y verifica:

```powershell
Get-Command terraform
terraform -version
```

Si quieres usarlo en la sesión actual sin abrir otra ventana, añade la carpeta también al `PATH` del proceso actual:

```powershell
$env:Path = "D:\tools\terraform;$env:Path"
terraform -version
```

El comando anterior solo crea la carpeta; descarga y extrae el ZIP desde el sitio oficial. Si prefieres no cambiar `PATH`, puedes ejecutar Terraform indicando la ruta completa, por ejemplo `D:\tools\terraform\terraform.exe -version`.

## Opción 2: Chocolatey

Si Chocolatey ya está instalado, abre PowerShell o CMD con los permisos necesarios para instalar paquetes y ejecuta:

```powershell
choco install terraform
```

El instalador del paquete administra la ubicación del ejecutable y normalmente lo deja disponible en `PATH`. HashiCorp advierte que no mantiene Chocolatey ni su paquete de Terraform; consulta la página del paquete antes de usarlo en un entorno controlado.

## Verificar la instalación

En una terminal nueva, ejecuta:

```powershell
terraform -version
terraform -help
Get-Command terraform
```

- `terraform -version` debe mostrar la versión instalada.
- `terraform -help` debe listar los subcomandos disponibles.
- `Get-Command terraform` muestra qué ejecutable resolverá PowerShell. Para comprobar su ubicación exacta, usa `Get-Command terraform | Select-Object -ExpandProperty Source`.

Si PowerShell indica que `terraform` no se reconoce, confirma que el `PATH` incluye la carpeta que contiene `terraform.exe` y abre una terminal nueva. En la instalación manual en D:, debe aparecer `D:\tools\terraform`.

## Referencias

- [Instalar Terraform CLI (HashiCorp)](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)
- [Descargas oficiales de Terraform](https://developer.hashicorp.com/terraform/install)
