# Autenticación en LDAP - Jhon Esteba Molina

## 1. ¿Qué es la Autenticación LDAP?
La autenticación LDAP (Lightweight Directory Access Protocol) es el proceso mediante el cual un cliente (como una aplicación web o un sistema operativo) valida la identidad de un usuario contra una base de datos jerárquica denominada Directorio.

A diferencia de las bases de datos relacionales, LDAP está optimizado para operaciones de lectura y búsqueda, lo que lo hace ideal para la gestión centralizada de identidades. En este modelo, el servidor no solo verifica si el usuario existe, sino que también puede retornar atributos asociados (como el correo electrónico, el grupo de trabajo o el departamento) una vez que la identidad ha sido confirmada.

### Conceptos Clave

* **DN (Distinguished Name):** Es la ruta única y absoluta de un objeto en el directorio (ej. `uid=usuario,ou=IT,dc=empresa,dc=com`).

* **Bind (Enlace):** Es la operación que realiza la autenticación. Consiste en enviar las credenciales al servidor para establecer una sesión.

* **Entry (Entrada):** El registro del usuario que contiene sus atributos y contraseñas.

## 2. Flujo de Autenticación: Modelo "Search-then-Bind"
En entornos corporativos donde los usuarios están distribuidos en múltiples Unidades Organizativas (OU), el proceso de autenticación no puede ser directo. Se implementa un flujo de dos etapas denominado Search-then-Bind (Búsqueda y posterior Enlace), el cual garantiza flexibilidad y escalabilidad al sistema.

### Fase 1: Enlace Administrativo e Inicialización
El proceso comienza con el establecimiento de una conexión entre la aplicación y el servidor LDAP a través del protocolo TCP/IP. Debido a que el árbol de directorio es privado, la aplicación realiza un Bind Administrativo. Este primer enlace utiliza credenciales con privilegios de lectura para "abrir" el directorio y permitir que el sistema realice consultas sobre la estructura del dominio.

### Fase 2: Localización Dinámica del Objeto (Search)
Una vez establecida la sesión administrativa, la aplicación lanza una consulta de búsqueda utilizando un filtro específico, generalmente basado en el atributo UID (User ID) o CN (Common Name).

Ámbito de Búsqueda: La consulta recorre el árbol desde la raíz (Base DN) hacia abajo, abarcando todas las unidades organizativas.

Resultado: Si el usuario existe, el servidor devuelve su Distinguished Name (DN), que es la ruta absoluta y única del usuario en el directorio (ej. `uid=usuario,ou=IT,dc=empresa,dc=com`).

### Fase 3: Validación de Identidad (User Bind)
Con el DN exacto obtenido en la fase anterior, la aplicación intenta un segundo proceso de enlace (User Bind). En esta etapa, se envían al servidor las credenciales proporcionadas por el usuario final (DN + Contraseña).
Este es el punto crítico de seguridad: el servidor LDAP valida internamente el hash de la contraseña. Si la coincidencia es exacta, el servidor concede el acceso; de lo contrario, rechaza la conexión por credenciales inválidas.

### Fase 4: Recuperación de Atributos y Cierre
Tras una autenticación exitosa, el flujo permite realizar una última extracción de datos. La aplicación recupera atributos adicionales del objeto, tales como:

* **GidNumber:** Identificador numérico del grupo principal.

* **Common Name (CN):** Nombre completo del usuario para personalización de la interfaz.

* **MemberOf:** Listado de grupos a los que pertenece para el control de permisos.

Finalmente, una vez obtenidos los datos necesarios para la sesión, la aplicación cierra la conexión de forma segura para liberar recursos en el servidor.

### Resumen Técnico del Flujo
* **Conexión:** Apertura del socket hacia el servicio LDAP.

* **Pre-autenticación:** Enlace con cuenta de servicio para habilitar búsquedas.

* **Resolución de DN:** Localización del usuario en el árbol jerárquico.

* **Autenticación Real:** Verificación de contraseña mediante un nuevo enlace.

* **Extracción:** Lectura de metadatos y pertenencia a grupos.

* **Finalización:** Cierre de la comunicación.

## 3. Codigo PHP

* ### index.php

<details>
<summary><b>Haz clic aquí para ver el código de index.php</b></summary>

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login Corporativo | Empresa</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-slate-900 h-screen flex items-center justify-center p-4">
    <div class="bg-white p-8 rounded-2xl shadow-2xl w-full max-w-md border-t-8 border-blue-600">
        <div class="text-center mb-8">
            <div class="inline-block p-4 bg-blue-100 rounded-full mb-4">
                <svg class="w-10 h-10 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
                </svg>
            </div>
            <h1 class="text-3xl font-extrabold text-slate-800">Directorio Central</h1>
            <p class="text-slate-500 mt-2">Identificación de Usuario Multi-OU</p>
        </div>
        
        <form method="POST" action="login.php" class="space-y-6">
            <div>
                <label class="block text-sm font-bold text-slate-700 mb-2">Nombre de Usuario:</label>
                <input type="text" name="user" placeholder="Ej: fin1" required
                    class="w-full px-4 py-3 border border-slate-300 rounded-lg focus:ring-4 focus:ring-blue-100 focus:border-blue-500 outline-none transition duration-200">
            </div>
            <div>
                <label class="block text-sm font-bold text-slate-700 mb-2">Contraseña:</label>
                <input type="password" name="pass" placeholder="••••••••" required
                    class="w-full px-4 py-3 border border-slate-300 rounded-lg focus:ring-4 focus:ring-blue-100 focus:border-blue-500 outline-none transition duration-200">
            </div>
            <button type="submit" 
                class="w-full bg-blue-600 text-white font-bold py-3 rounded-lg hover:bg-blue-700 shadow-lg hover:shadow-blue-500/30 transition duration-300 transform active:scale-95">
                AUTENTICAR
            </button>
        </form>
    </div>
</body>
</html>
```
</details>

* ### login.php
<details>
<summary><b>Haz clic aquí para ver el código de login.php</b></summary>

```php
<?php
echo '<script src="https://cdn.tailwindcss.com"></script>';
echo '<body class="bg-slate-900 flex items-center justify-center h-screen p-4">';

// --- CONFIGURACIÓN ---
$ldap_host = "ldap://localhost";
$base_dn = "dc=empresa,dc=com";
$admin_dn = "cn=admin,dc=empresa,dc=com";
$admin_pass = "hades22"; // <--- CAMBIA ESTO POR TU CLAVE REAL

$ldapconn = ldap_connect($ldap_host);
ldap_set_option($ldapconn, LDAP_OPT_PROTOCOL_VERSION, 3);

if ($ldapconn) {
    $user = $_POST['user'];
    $pass = $_POST['pass'];

    // 1. Login Administrativo para buscar
    $bind_admin = @ldap_bind($ldapconn, $admin_dn, $admin_pass);

    if ($bind_admin) {
        // 2. Buscar al usuario en todo el árbol para saber su DN y su GID
        $filter = "(uid=$user)";
        $search = ldap_search($ldapconn, $base_dn, $filter);
        $entries = ldap_get_entries($ldapconn, $search);

        if ($entries["count"] > 0) {
            $user_dn = $entries[0]["dn"];
            $user_cn = $entries[0]["cn"][0];
            $gidNumber = $entries[0]["gidnumber"][0];

            // 3. Intentar Login real del Usuario
            if (@ldap_bind($ldapconn, $user_dn, $pass)) {
                
                // --- EXTRACCIÓN DE DATOS ADICIONALES ---
                
                // Extraer el OU del DN (usa regex para sacar lo que esté después de ou=)
                preg_match('/ou=([^,]+)/i', $user_dn, $matches);
                $user_ou = isset($matches[1]) ? $matches[1] : "No definida";

                // Buscar el nombre del grupo usando el gidNumber
                $group_filter = "(&(objectClass=posixGroup)(gidNumber=$gidNumber))";
                $group_search = ldap_search($ldapconn, $base_dn, $group_filter);
                $group_entries = ldap_get_entries($ldapconn, $group_search);
                $group_name = ($group_entries["count"] > 0) ? $group_entries[0]["cn"][0] : "Desconocido";

                // --- DISEÑO DE ÉXITO ---
                echo "
                <div class='bg-white rounded-2xl shadow-2xl overflow-hidden max-w-md w-full border-l-8 border-green-500'>
                    <div class='bg-green-50 p-6 flex items-center'>
                        <div class='bg-green-500 p-2 rounded-full text-white mr-4'>
                            <svg class='w-8 h-8' fill='none' stroke='currentColor' viewBox='0 0 24 24'><path stroke-linecap='round' stroke-linejoin='round' stroke-width='3' d='M5 13l4 4L19 7'/></svg>
                        </div>
                        <h2 class='text-2xl font-black text-green-800 uppercase tracking-tight'>¡Acceso Concedido!</h2>
                    </div>
                    <div class='p-8 space-y-4'>
                        <div class='flex justify-between border-b pb-2'>
                            <span class='text-slate-500 font-medium'>Nombre Completo:</span>
                            <span class='text-slate-800 font-bold'>$user_cn</span>
                        </div>
                        <div class='flex justify-between border-b pb-2'>
                            <span class='text-slate-500 font-medium'>Unidad (OU):</span>
                            <span class='text-slate-800 font-bold bg-blue-100 px-2 rounded'>$user_ou</span>
                        </div>
                        <div class='flex justify-between border-b pb-2'>
                            <span class='text-slate-500 font-medium'>Grupo Principal:</span>
                            <span class='text-slate-800 font-bold'>$group_name</span>
                        </div>
                        <div class='flex justify-between'>
                            <span class='text-slate-500 font-medium'>ID de Grupo:</span>
                            <span class='text-slate-800 font-mono'>$gidNumber</span>
                        </div>
                    </div>
                    <div class='p-4 bg-slate-50 text-center'>
                        <a href='index.php' class='text-blue-600 font-bold hover:underline'>← Cerrar Sesión</a>
                    </div>
                </div>";

            } else {
                // ERROR: Contraseña incorrecta
                mostrarError("Contraseña incorrecta", "Verifique su password e intente de nuevo.");
            }
        } else {
            // ERROR: Usuario no existe
            mostrarError("Usuario no encontrado", "El UID <b>'$user'</b> no existe en el directorio.");
        }
    } else {
        mostrarError("Falla de Enlace Admin", "No se pudo autenticar el servicio administrativo LDAP.");
    }
}
ldap_close($ldapconn);

// Función para mostrar errores bonitos
function mostrarError($titulo, $mensaje) {
    echo "
    <div class='bg-white rounded-xl shadow-xl p-8 max-w-sm w-full border-b-8 border-red-500'>
        <div class='text-red-500 mb-4'>
            <svg class='w-16 h-16 mx-auto' fill='none' stroke='currentColor' viewBox='0 0 24 24'><path stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z'/></svg>
        </div>
        <h2 class='text-xl font-bold text-center text-slate-800 mb-2 uppercase'>$titulo</h2>
        <p class='text-slate-600 text-center mb-6'>$mensaje</p>
        <a href='index.php' class='block w-full bg-slate-800 text-white text-center py-2 rounded-lg font-bold hover:bg-slate-700 transition'>VOLVER</a>
    </div>";
}
echo '</body>';
?>
```
</details>

## 4. Evidencias

![localhost](capturas/ldapsearch.png)

![localhost](capturas/ldapwhoami.png)

![localhost](capturas/login.png)

![localhost](capturas/error.png)

![localhost](capturas/correcto1.png)

![localhost](capturas/correcto2.png)

