# Despliegue Automatizado de Active Directory (alicante.local)

Este proyecto consiste en la configuración y despliegue desde cero de un entorno de Active Directory corporativo utilizando **Windows Server 2022** en **VMware Workstation**. 

El objetivo principal ha sido evitar el proceso manual de hacer clics en la interfaz gráfica para la creación de la infraestructura de la empresa, sustituyéndolo por **scripts de PowerShell** para automatizar la creación de departamentos y el alta masiva de empleados.

---

## 🛠️ Tecnologías utilizadas
* **Sistema Operativo:** Windows Server 2022
* **Entorno Virtual:** VMware Workstation
* **Automatización:** PowerShell
* **Base de datos de origen:** Archivo CSV

---

## 🚀 Pasos del proyecto

### 1. Configuración de Red e IP Estática
Para montar un Controlador de Dominio es obligatorio que el servidor tenga una dirección IP fija y que no cambie por DHCP. Configuré los parámetros de red a mano y apunté el DNS preferido a la propia máquina (`127.0.0.1` / `192.168.88.129`) para que el servidor resuelva su propio dominio.

* **IP:** `192.168.88.129`
* **Máscara:** `255.255.255.0`
* **Puerta de enlace:** `192.168.88.2`

#### Capturas de la fase de red:
* **Estado de red inicial antes de tocar nada:**
  <img width="1034" height="778" alt="Ipconfig Inicial" src="https://github.com/user-attachments/assets/262f2e25-5703-4bf2-9d63-54111666c283" />


* **Asignación manual de la IP fija y el DNS corporativo:**
  <img width="1029" height="773" alt="Configurar red estatica + DNS" src="https://github.com/user-attachments/assets/18965c05-d01b-4e38-bc22-eb02c6df801c" />


* **Comprobación de que el servidor sigue teniendo salida a internet:**
  <img width="1025" height="773" alt="Ping Google" src="https://github.com/user-attachments/assets/7ed0d9e0-0099-4b25-a03e-a12d39d3129e" />

---

### 2. Instalación de los Servicios de Dominio (AD DS)
En lugar de usar el asistente visual del Administrador del Servidor, utilicé PowerShell para instalar los binarios y las herramientas de gestión de Active Directory con una sola línea de comandos:

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```
<img width="1048" height="782" alt="Install AD" src="https://github.com/user-attachments/assets/e6917319-44e6-43af-9d41-8460e0002068" />

---

### 3. Creación del Bosque y Promoción a DC
   
Con los servicios instalados, promoví el servidor a Controlador de Dominio creando un nuevo bosque llamado alicante.local:
```powershell
Install-ADDSForest -DomainName "alicante.local" -Force
```
<img width="1032" height="779" alt="active-directory-domain-creation" src="https://github.com/user-attachments/assets/53f406c3-3eae-47a5-b6ec-7a0338a6197b" />
Tras el reinicio automático del sistema, la pantalla de bloqueo ya muestra el NetBIOS del nuevo dominio corporativo (ALICANTE\), confirmando que la máquina ya gestiona la red:
<img width="1024" height="787" alt="04-domain-login-screen" src="https://github.com/user-attachments/assets/c9b807fc-02f0-4937-bea3-f4be7ecd3511" />

---

### 4. Estructura de Departamentos (OUs)
Para organizar la empresa correctamente, creé las Unidades Organizativas (OUs) de los departamentos principales utilizando un bucle en PowerShell. Esto evita tener que crear las carpetas una a una a mano.
```powershell
$departamentos = @("IT", "Ventas", "Marketing", "RecursosHumanos", "Finanzas")

foreach ($dept in $departamentos) {
    New-ADOrganizationalUnit -Name $dept -Path "DC=alicante,DC=local" -Description "Departamento de $dept"
    Write-Host "Unidad Organizativa [$dept] creada con éxito." -ForegroundColor Green
}
```
<img width="1031" height="772" alt="05-powershell-ou-creation" src="https://github.com/user-attachments/assets/be44dfe1-800a-44a7-87e9-c23f42b0c424" />

---

### 5. Importación Automática de 50 Usuarios
La parte fuerte del laboratorio fue la carga de personal. Utilicé este archivo [usuarios.csv](./usuarios.csv) con una lista de 50 empleados distribuidos por departamentos. 

Después, ejecuté este script que lee el CSV línea por línea, genera las cuentas de usuario automáticamente, les asigna una contraseña segura por defecto (`Alicante2026!`) y los coloca directamente en la carpeta de su departamento:

```powershell
$usuarios = Import-Csv -Path "C:\usuarios.csv"
$passwordSecura = ConvertTo-SecureString "Alicante2026!" -AsPlainText -Force

foreach ($u in $usuarios) {
    $ouPath = "OU=$($u.Department),DC=alicante,DC=local"
    $parametros = @{
        GivenName             = $u.Firstname
        Surname               = $u.Lastname
        Name                  = "$($u.Firstname) $($u.Lastname)"
        SamAccountName        = $u.Username
        UserPrincipalName     = "$($u.Username)@alicante.local"
        Path                  = $ouPath
        AccountPassword       = $passwordSecura
        Enabled               = $true
        ChangePasswordAtLogon = $false
    }
    New-ADUser @parametros
    Write-Host "Usuario [$($u.Username)] creado con éxito en [$($u.Department)]." -ForegroundColor Cyan
}
```
<img width="855" height="851" alt="06-powershell-mass-import" src="https://github.com/user-attachments/assets/da31d2c7-48d4-4d00-9e87-189118fddb9e" />

---

### 6. Resultado Final
Para verificar que el script funcionó correctamente, abrí la herramienta visual de Usuarios y Equipos de Active Directory. Como se puede ver, todos los usuarios están creados en su correspondiente Unidad Organizativa con todos sus datos mapeados a la primera:

<img width="1916" height="880" alt="07-active-directory-final-results" src="https://github.com/user-attachments/assets/a147a50d-34cc-4bc3-8010-091627c173b1" />

---

### 7. Conclusiones del Laboratorio
Este proyecto me ha servido para poner en práctica varios conceptos clave de sistemas:

Gestión de Redes: Entender cómo configurar direccionamiento estático y la importancia del DNS interno en entornos Windows.

Automatización: Ver la diferencia real entre usar la interfaz gráfica (que habría requerido rellenar unas 150 ventanas flotantes para 50 usuarios) y usar scripts, reduciendo el tiempo de despliegue a unos pocos segundos y eliminando errores tipográficos.

Estructura Empresarial: Aprender a organizar recursos y cuentas de usuario simulando el organigrama de una empresa real.
