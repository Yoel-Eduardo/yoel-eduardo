# Legajo de Hallazgos — Auditoría Web

**Seguridad y Auditoría Informática**
**Caso: (OWASP Juice Shop)**

> **Instrucciones:** por cada prueba que realizaste, llena un hallazgo. En "Evidencia" describe con tus palabras qué hiciste y qué resultado viste (puedes pegar el texto del resultado).

---

## 1. Ficha del equipo

| Campo | Detalle |
| --- | --- |
| Nombres y Apellidos | Yhon Yoel Quispe Eduardo |
| Sistema auditado | Juice Shop (empresa simulada Cóndor Andino S.A.C.) |
| Fecha de la prueba | 03/12/2026 |
| Entorno (URL) | http://localhost:3000 |

---

## 2. Resumen de hallazgos

*(Completa esta tabla al final.)*

| # | Hallazgo | OWASP | STRIDE | Severidad |
| --- | --- | --- | --- | --- |
| 1 | XSS en el buscador | A03 Injection | Tampering | Alta |
| 2 | Documentos confidenciales en /ftp | A01 Broken Access Control | Information Disclosure | Alta |
| 3 | Preguntas de seguridad débiles | A07 Authentication Failures | Spoofing | Alta |
| 4 | Panel admin expone datos de usuarios | A01 Broken Access Control | Information Disclosure | Alta |
| 5 | Manejo inadecuado de errores | A05 Security Misconfiguration | Information Disclosure | Media |

---

## 3. Ejemplo resuelto (modelo)

### Hallazgo N° 1: 

**Prueba realizada:** En el campo email del login se ingreso a travez de 'OR 1=1-- y en contraseña cualquiera

**Evidencia (lo que observamos):** El sistema concedio el acceso como administrador sin credenciales

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se entra con 'OR 1=1-- sin credenciales validas |
| **Criterio** | Inteccion (injection), debe usar consultas parametrizadas |
| **Causa** | La entrada del usuario permiteconcatenar dentro de la consulta SQL |
| **Efecto** | Acceso no autorizado como administrador |
| **Recomendación** | Usar consultas parametrizadas y validación de entrada |

---

## 4. Tus hallazgos (llena uno por cada prueba)

### Hallazgo N° 1 : XSS en el buscador

**Prueba realizada:** En el buscador se ingresó un iframe con javascript:alert('xss')

**Evidencia (lo que observamos):** Se ejecutó el código y salió una alerta con el texto "xss"

| Elemento | Descripción |
| --- | --- |
| **Condición** | El buscador ejecuta el código que escribe el usuario |
| **Criterio** | Inyección (XSS), la entrada debe validarse y escaparse |
| **Causa** | La búsqueda se muestra en la página sin filtrar |
| **Efecto** | Robo de sesión o datos de otros usuarios |
| **Recomendación** | Escapar la salida y usar una política CSP |

### Hallazgo N° 2 : Documentos confidenciales en /ftp

**Prueba realizada:** Se revisó robots.txt y se entró a la ruta /ftp que aparecía bloqueada

**Evidencia (lo que observamos):** Se pudo ver y abrir documentos confidenciales sin iniciar sesión

| Elemento | Descripción |
| --- | --- |
| **Condición** | La carpeta /ftp es pública y robots.txt la revela |
| **Criterio** | Control de acceso roto, los archivos internos deben pedir autenticación |
| **Causa** | La carpeta no tiene control de acceso |
| **Efecto** | Fuga de información confidencial (Ley 29733) |
| **Recomendación** | Quitar los archivos del servidor y restringir el acceso |

### Hallazgo N° 3 : Preguntas de seguridad débiles

**Prueba realizada:** En "Forgot Password" se pusieron los correos de bender, ciso y support

**Evidencia (lo que observamos):** El sistema mostró la pregunta de seguridad de cada cuenta, fáciles de adivinar

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se puede cambiar la contraseña solo respondiendo una pregunta |
| **Criterio** | Fallas de autenticación, la recuperación debe ser segura |
| **Causa** | No se usa código al correo ni límite de intentos |
| **Efecto** | Robo de cuentas ajenas (Ley 30096) |
| **Recomendación** | Usar código o enlace al correo y MFA |

### Hallazgo N° 4 : Panel admin expone datos de usuarios

**Prueba realizada:** Con la sesión de admin se entró a /#/administration

**Evidencia (lo que observamos):** Se vio la lista de todos los usuarios con sus correos y los comentarios de clientes

| Elemento | Descripción |
| --- | --- |
| **Condición** | El panel admin muestra datos personales de todos los usuarios |
| **Criterio** | Control de acceso roto, aplicar mínimo privilegio |
| **Causa** | Ruta fácil de encontrar y sin controles extra |
| **Efecto** | Exposición de datos personales (Ley 29733) |
| **Recomendación** | Validar roles en el servidor y usar MFA para admin |

### Hallazgo N° 5 : Manejo inadecuado de errores

**Prueba realizada:** Se enviaron datos inesperados para provocar un error

**Evidencia (lo que observamos):** El sistema mostró un error con detalles técnicos internos

| Elemento | Descripción |
| --- | --- |
| **Condición** | Los errores muestran información interna al usuario |
| **Criterio** | Mala configuración, se deben mostrar mensajes genéricos |
| **Causa** | No hay manejo de errores controlado |
| **Efecto** | El atacante obtiene información para otros ataques |
| **Recomendación** | Mostrar mensajes genéricos y guardar el detalle en logs |

---

## 5. Lista de cotejo (antes de entregar)

- [ ] Cada hallazgo describe en texto la prueba y lo que se observó
- [ ] Cada hallazgo está clasificado en una categoría OWASP
- [ ] Cada hallazgo tiene una recomendación concreta (un control)
- [ ] Se completó la tabla resumen con la severidad de cada uno
- [ ] Se menciona al menos una implicancia legal (Ley 29733 o 30096)
