# Cartoon Network · Galería de series animadas

Página web estática inspirada en el portal de Cartoon Network, con una galería de series animadas, construida con HTML5 y Tailwind CSS.

**[Ver demo en vivo](https://aldair-desarrollador-de-software.github.io/Cartoon-Network/)**

<img width="1366" height="768" alt="Captura de la página principal" src="https://github.com/user-attachments/assets/3116e2d6-adcf-4121-9343-95be96a6655b" />

> [!NOTE]
> Este proyecto es una **maqueta de interfaz (front-end)** sin afiliación con Cartoon Network. Los enlaces del menú y el botón **CHECK ALL GAMES** son visuales y todavía no abren ninguna sección.

## Contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Instalación](#instalación)
- [Cómo usarlo](#cómo-usarlo)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Personalización](#personalización)
- [Despliegue](#despliegue)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Contribuir](#contribuir)
- [Créditos y aviso legal](#créditos-y-aviso-legal)

## Características

- Encabezado con logotipo y menú: Games, Meme Maker, Climate Champions, Videos, Toon Cup y Apps.
- Galería de 15 tarjetas de series animadas.
- Cuadrícula adaptable: 1 columna en móvil, 2 en pantallas medianas y 4 en pantallas grandes.
- Botón destacado al final de la galería.

## Tecnologías

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la página |
| [Tailwind CSS](https://tailwindcss.com/) | Estilos, cargado mediante Play CDN |

No requiere Node.js, dependencias ni proceso de compilación.

## Instalación

### Requisitos

- Un navegador web moderno.
- Conexión a internet (Tailwind CSS y las imágenes se cargan desde servidores externos).
- [Git](https://git-scm.com/), opcional, para clonar el repositorio.

### Pasos

```bash
git clone https://github.com/Aldair-Desarrollador-de-Software/Cartoon-Network.git
cd Cartoon-Network
```

También puedes descargar el proyecto desde **Code → Download ZIP** en GitHub.

## Cómo usarlo

Haz doble clic en `index.html` para abrirlo en tu navegador.

Si prefieres un servidor local:

```bash
# Con Python 3 (en Windows puede ser "python" en lugar de "python3")
python3 -m http.server 8000
```

Después abre <http://localhost:8000>. En Visual Studio Code también puedes usar la extensión **Live Server**.

Una vez abierta la página, desplázate para recorrer la galería de series.

## Estructura del proyecto

```text
Cartoon-Network/
├── index.html    # Página completa: encabezado, galería y botón
└── README.md     # Documentación
```

## Personalización

Todos los cambios se hacen en `index.html`.

### Agregar una serie

Copia este bloque dentro de la `<section>` de la galería y cambia la imagen y el título:

```html
<article class="bg-white rounded-lg overflow-hidden shadow-md">
  <figure>
    <img src="URL_DE_LA_IMAGEN" alt="Nombre de la serie" class="w-full h-48 object-cover" />
    <figcaption class="p-4">
      <h3 class="text-lg font-bold">Nombre de la serie</h3>
    </figcaption>
  </figure>
</article>
```

### Otros ajustes

| Qué cambiar | Dónde |
|---|---|
| Color de fondo | Clase `bg-blue-400` de `<body>` |
| Número de columnas | Clases `grid-cols-*` de la `<section>` |
| Opciones del menú | Etiqueta `<nav>` |
| Logotipo | `<img>` dentro de `<header>` |
| Icono de la pestaña | `<link rel="icon">` |

Para que el menú funcione, crea secciones cuyo `id` coincida con cada enlace, por ejemplo `<section id="games">`.

## Despliegue

Al ser un sitio estático, funciona en cualquier hosting de archivos. Para publicar tu propia copia con GitHub Pages:

1. Haz un *fork* del repositorio.
2. Entra a **Settings → Pages**.
3. En **Source**, selecciona **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/ (root)`, y guarda.

El sitio quedará disponible en `https://TU-USUARIO.github.io/Cartoon-Network/`.

## Limitaciones conocidas

- Los enlaces del menú apuntan a secciones que aún no existen.
- El botón **CHECK ALL GAMES** no tiene funcionalidad.
- El menú del encabezado no está adaptado a pantallas pequeñas.
- Algunos textos alternativos (`alt`) no coinciden con el título de su tarjeta.
- El Play CDN de Tailwind está pensado para desarrollo; en producción conviene compilar el CSS.
- Las imágenes dependen de sitios de terceros y pueden dejar de estar disponibles.

## Contribuir

1. Haz un *fork* del proyecto.
2. Crea una rama: `git checkout -b mejora/nombre-de-la-mejora`
3. Guarda tus cambios: `git commit -m "Describe la mejora"`
4. Sube la rama: `git push origin mejora/nombre-de-la-mejora`
5. Abre un *Pull Request*.

## Créditos y aviso legal

Desarrollado por [Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software).

Proyecto sin fines oficiales. Cartoon Network, las series, sus personajes, imágenes y logotipos pertenecen a sus respectivos titulares.
