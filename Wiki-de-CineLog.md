# Home (Página de inicio de la Wiki)

## Wiki de **CineLog**

Este proyecto consiste en el desarrollo de una aplicación web social para amantes del cine. Permite a los usuarios llevar un diario de las películas que ven, puntuarlas, escribir reseñas, marcar favoritas y descubrir qué están viendo otros usuarios.

La aplicación está desarrollada en **PHP**, siguiendo el patrón de arquitectura **Modelo-Vista-Controlador (MVC)**, tomando como base la estructura de la plantilla del curso (`plantillaAW-main`). Adicionalmente, utilizaremos la librería intervention/image para firmar un formato específico para las imágenes de la aplicación web.

### Índice de contenidos

1. **Roles de Usuario**
2. **Casos de Uso**
3. **Modelo E-R**

---

# 1. Roles de Usuario

El acceso a las funcionalidades se gestiona mediante `src/Seguridad/Seguridad.php`, dividiendo a los usuarios en tres perfiles:

| Rol | Descripción | Nivel de Acceso |
| :--- | :--- | :--- |
| **1.1. Invitado (Visitante)** | Usuario sin cuenta o sin sesión iniciada. | Exploración pública: ver películas populares, fichas técnicas, notas medias y reseñas de la comunidad. |
| **1.2. Cinéfilo (Usuario registrado)** | Usuario autenticado con perfil propio (`genericUser.png` o avatar personalizado). | Escribir, editar y borrar sus propias reseñas, puntuar (de 1 a 5 estrellas), gestionar su *Watchlist* (pendientes) y dar *Like* a reseñas. |
| **1.3. Administrador / Moderador** | Encargado de mantener el catálogo y la comunidad limpia. | Control total: añadir, editar y eliminar películas del catálogo global, moderar y borrar reseñas ofensivas y gestionar usuarios. |

---

# 2. Casos de Uso

A continuación se detallan los casos de uso organizados por actor:

## 2.1. Actor: Invitado (Público)

* **CU-01: Explorar catálogo y actividad reciente**
  * **Descripción:** El usuario accede a la portada y visualiza las películas mejor valoradas, los estrenos añadidos recientemente y las últimas reseñas publicadas por la comunidad.
  * **Filtros:** Búsqueda por título/director y filtrado por género o año de estreno.

* **CU-02: Consultar ficha de película y sus reseñas**
  * **Descripción:** Al seleccionar un póster, se muestra la ficha técnica (sinopsis, año, director, duración), la puntuación media calculada a partir de los votos de los usuarios y el listado completo de reseñas.

* **CU-03: Consultar perfil público de un usuario**
  * **Descripción:** Permite visitar el perfil de cualquier cinéfilo para ver sus películas favoritas, su actividad reciente y sus reseñas publicadas.

* **CU-04: Registrarse e iniciar sesión**
  * **Descripción:** Creación de una cuenta nueva (validación de email/username y encriptación de contraseña con `Seguridad.php`) e inicio de sesión mediante variables de sesión PHP.

## 2.2. Actor: Cinéfilo (Usuario registrado)

* **CU-05: Registrar película vista (Log) y escribir reseña**
  * **Descripción:** El usuario marca una película como vista, le asigna una puntuación de **1 a 5 estrellas** (o medias estrellas), indica la fecha en la que la vio y escribe una crítica/reseña opcional (con opción de marcar *"Contiene spoilers"*).

* **CU-06: Editar o eliminar reseña propia**
  * **Descripción:** El autor de una reseña puede modificar su puntuación o texto en cualquier momento, o eliminarla por completo (recalculando automáticamente la nota media de la película).

* **CU-07: Gestionar Watchlist (Películas pendientes)**
  * **Descripción:** El usuario puede añadir o quitar películas de su lista personal de *"Quiero ver"* con un solo clic desde la ficha o la tarjeta de la película.

* **CU-08: Dar "Me gusta" (Like) a reseñas de otros usuarios**
  * **Descripción:** Interacción social básica que permite apoyar reseñas interesantes de otros miembros y sumar un contador de likes en cada crítica.

* **CU-09: Personalizar perfil de usuario**
  * **Descripción:** Editar biografía, cambiar contraseña y subir una foto de perfil propia (sustituyendo a `genericUser.png`).

## 2.3. Actor: Administrador / Moderador

* **CU-10: Gestión del catálogo de películas (CRUD)**
  * **Alta:** Añadir nuevas películas al sistema subiendo su póster a `media/img/` e introduciendo título, director, año, género y sinopsis.
  * **Edición y baja:** Corregir metadatos de películas existentes o eliminar entradas duplicadas/erróneas.

* **CU-11: Moderación de reseñas**
  * **Descripción:** El administrador puede eliminar cualquier reseña publicada por los usuarios si incumple las normas de la comunidad (spam, insultos o spoilers sin avisar).

* **CU-12: Gestión de usuarios**
  * **Descripción:** Visualizar el listado de usuarios registrados, otorgar permisos de administrador o suspender cuentas problemáticas.

# 3. Modelo E-R
<img width="1453" height="555" alt="E-R Cinelog" src="https://github.com/user-attachments/assets/fb59ae35-17c2-4bb3-b136-7f53e0853823" />
