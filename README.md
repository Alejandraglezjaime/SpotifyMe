# SpotifyMe

## Resumen
SpotifyMe es una aplicación móvil para Android que permite explorar y descubrir música mediante la API oficial de Spotify. 
Incluye autenticación de usuarios con Firebase, gestión de favoritos y redirección a la aplicación oficial de Spotify para la reproducción de canciones.

## Descripción
SpotifyMe es una aplicación móvil para Android diseñada para brindar una experiencia clara y personalizada en la exploración y descubrimiento de música.

La plataforma incorpora un sistema de **autenticación de usuarios** que garantiza el acceso exclusivo a cuentas registradas mediante **correo electrónico y contraseña**, gestionadas de manera segura a través de **Firebase Authentication**.

La aplicación permite la creación de nuevos usuarios, el inicio de sesión y la recuperación de contraseña mediante un proceso automatizado que envía un correo electrónico para restablecer la clave de acceso.

<div style="display: flex; justify-content: space-between;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/login.jpg?raw=true" alt="Login" style="width: 30%;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/crearCuenta.jpg?raw=true" alt="Crear cuenta" style="width: 30%;">
</div>

SpotifyMe se integra con la **API oficial de Spotify** para ofrecer información actualizada sobre artistas, álbumes, canciones y lanzamientos recientes. Asimismo, permite la reproducción de música mediante la **redirección directa a la aplicación oficial de Spotify**, garantizando una experiencia fluida y familiar para el usuario.

La aplicación está compuesta por **cinco pantallas principales**, cada una diseñada para optimizar la interacción del usuario con el contenido musical.

## Pantalla de Inicio

Esta pantalla está organizada en tres secciones principales:

- **Descubre nuevos artistas**: Galería con artistas destacados, mostrando su nombre e imagen. Al seleccionar uno, el usuario es redirigido a su perfil dentro de la aplicación oficial de Spotify.
- **Nuevos lanzamientos**: Muestra estrenos musicales recientes de forma objetiva.
- **Explorar por género**: Permite seleccionar géneros musicales como *pop*, *rock* y *reguetón* para mostrar recomendaciones específicas.

<div style="display: flex; justify-content: space-between;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/inicio1.jpg?raw=true" alt="Inicio sección 1" style="width: 30%;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/inicio2.jpg?raw=true" alt="Inicio sección 2" style="width: 30%;">
</div>

## Pantalla de Búsqueda

Permite buscar artistas y visualizar su perfil completo, que incluye:

- Imagen del artista  
- Nivel de popularidad  
- Número de seguidores  
- Tipo de artista  
- Género musical  

Al seleccionar un artista, se reproduce automáticamente la primera canción de su álbum más reciente.  
Debajo del perfil se muestran listas deslizables con:

- Álbumes del artista  
- Canciones más populares  

Cada canción y álbum cuenta con un botón en forma de corazón que permite guardarlos en la sección de **Favoritos**.

<div style="display: flex; justify-content: space-between;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/buscador1.jpg?raw=true" alt="Perfil del artista" style="width: 30%;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/buscador2.jpg?raw=true" alt="Álbumes y canciones" style="width: 30%;">
</div>


## Pantalla Descubre y Favoritos

### Descubre
Presenta una canción aleatoria con información relevante como imagen, nombre, popularidad y artista. Incluye:

- **Escuchar**: Reproduce un fragmento de la canción.
- **Aleatorio**: Genera una nueva canción distinta.

### Favoritos
Muestra una lista con las canciones y álbumes guardados por el usuario, permitiendo eliminar elementos según su preferencia.

<div style="display: flex; justify-content: space-between;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/descubre.jpg?raw=true" alt="Descubre" style="width: 30%;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/fav.jpg?raw=true" alt="Favoritos" style="width: 30%;">
</div>

## Perfil de Usuario

Muestra la información del usuario autenticado:

- Imagen de perfil (o inicial del nombre)
- Nombre completo
- Correo electrónico

Incluye un botón para **Cerrar sesión**, que redirige a la pantalla de inicio de sesión.

<div style="display: flex; justify-content: center;">
    <img src="https://github.com/Alejandraglezjaime/SpotifyMe/blob/main/assetsReadme/perfil.jpg?raw=true" alt="Perfil de usuario" style="width: 30%;">
</div>

## Tecnologías utilizadas
- Java  
- Android Studio  
- Firebase Authentication  
- Firebase Firestore  
- Spotify API  

## Estado del proyecto
Proyecto académico / personal.