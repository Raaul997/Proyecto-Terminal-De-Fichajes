# Proyecto Terminal de Fichajes

Sistema de gestión de fichajes con base de datos centralizada, interfaz web y aplicación de escritorio en Java.

**Autores:** María del Pilar Peña y Raúl López  
**Fecha:** 29 de Mayo de 2025  
**Centro:** I.E.S. EL LAGO

---

## 📋 Descripción General

Sistema completo de control de fichajes (entrada/salida) con:
- ✅ Base de datos centralizada
- ✅ Interfaz web responsive
- ✅ Aplicación de escritorio en Java
- ✅ Panel de administración con reportes
- ✅ Exportación a XML

---

## 🗄️ Base de Datos

El sistema utiliza una BBDD con las siguientes tablas:

**Tablas principales:**
- **usuarios:** DNI, nombre, apellido, contraseña
- **fichajes:** ID, tipo (E/S), fecha, ID usuario
- **permisos:** ID, nivel de acceso
- **perfiles:** Admin, RRHH, Usuario

---

## 🌐 Interfaz Web

### Check-in / Check-out

Funcionalidades:
- ✓ Validación de DNI contra la BBDD
- ✓ Check-in obligatorio antes de Check-out
- ✓ Registro automático de hora y tipo de fichaje

### Panel de Administrador

Acceso con credenciales de administrador:
- DNI válido
- Contraseña correcta
- Perfil = Administrador

**Opciones disponibles:**
- Ver registros de usuarios
- Descargar tabla en XML
- Gestionar permisos

---

## 💻 Aplicación de Escritorio (Java)

### Pantalla de Acceso

Credenciales requeridas:
- DNI de usuario RRHH
- Contraseña
- Verificación de perfil

### Registro de Fichajes

Información mostrada:
- DNI del empleado
- Nombre y apellido
- Tipo de fichaje (Entrada/Salida)
- Fecha y hora exacta

### Estadísticas Semanales

Resumen que muestra:
- **Horas trabajadas:** Control semanal
- **Incidencias:** Entradas > 8:10 AM o salidas < 17:00
- **Estado:** 🟡 Amarillo (1 incidencia) / 🔴 Rojo (múltiples incidencias)

**Funciones adicionales:**
- 👤 Crear nuevos usuarios
- 🗑️ Eliminar usuarios
- 💾 Hacer copia de seguridad en ObjectDB

---

## 📦 Archivos del Proyecto

Incluye:
- Código fuente de la aplicación web
- Código de la aplicación Java
- Scripts de base de datos
- Configuración de conexión

---

## 🛠️ Tecnologías Utilizadas

- **Backend/Web:** HTML5, CSS3, JavaScript
- **Aplicación Escritorio:** Java
- **Base de Datos:** SQL (ObjectDB)
- **Autenticación:** DNI + Contraseña
- **Exportación:** XML

---

## ⚙️ Requisitos del Sistema

- Java 8 o superior (para aplicación de escritorio)
- Navegador moderno (para interfaz web)
- Acceso a base de datos
- Credenciales de usuario válidas

---

## 👥 Roles del Sistema

|        Rol        |                  Acceso                  |
|-------------------|------------------------------------------|
| **Administrador** | Gestión completa, reportes, descargas    |
| **RRHH**          | Visualización de registros, estadísticas |
| **Usuario**       | Check-in/Check-out únicamente            |

---

## 📝 Notas Importantes

- El DNI debe estar registrado en la BBDD para poder fichar
- No se puede hacer Check-out sin Check-in previo
- No se pueden usar ambos botones simultáneamente
- Las incidencias se registran automáticamente
- La copia de seguridad se almacena en ObjectDB

---

**Proyecto completado:** ✅  
**Estado:** Funcional y listo para producción
