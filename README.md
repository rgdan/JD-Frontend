<div align="center">

# JustDoItCloud

**Frontend** · Una interfaz para mantener usuarios y tareas en orden.

`HTML` &nbsp; `CSS` &nbsp; `JavaScript`

[Inicio rápido](#inicio-rápido) · [Configuración](#configuración) · [Backend](https://github.com/rgdan/JD-Backend)

</div>

---

## El proyecto

JustDoItCloud permite gestionar usuarios y sus tareas desde el navegador. Este repositorio contiene la interfaz; la API vive en [JD-Backend](https://github.com/rgdan/JD-Backend).

| Servicio | Dirección local |
| :--- | :--- |
| Interfaz | `http://localhost:5500` |
| API | `http://localhost:8080` |

## Inicio rápido

**Antes de empezar:** necesita Python 3 y el [backend](https://github.com/rgdan/JD-Backend) en ejecución.

### 01 · Iniciar el backend

Siga las instrucciones de [JD-Backend](https://github.com/rgdan/JD-Backend) y compruebe que la API esté disponible en `http://localhost:8080` con CORS habilitado.

### 02 · Iniciar la interfaz

Desde la carpeta `JD-Frontend`, ejecute:

```sh
python3 -m http.server 5500
```

### 03 · Abrir JustDoItCloud

Visite [localhost:5500](http://localhost:5500) en el navegador y cree un usuario o ingrese con uno existente.

## Configuración

La dirección del backend se define en `BASE_URL`, dentro de [js/api.js](js/api.js). Si la API se ejecuta en otra dirección o puerto, actualice ese valor.

---

<div align="center">
<sub>JustDoItCloud · Backend + Frontend</sub>
</div>
