# Actividad 9 · Estilos con Sass y SCSS

Práctica de Desarrollo de Interfaces (2.º DAM).

- **Autor:** Ricardo Crespo
- **Repositorio:** estilosSass_RicardoCrespo
- **Rama de trabajo:** desarrollo

## Aplicación publicada

https://estilos-sass-ricardo-crespo.vercel.app/home

## Objetivo

Aplicar estilos SCSS a una página de Ionic y Angular con variables,
anidamiento de selectores y la compilación integrada de Angular.

## Funcionamiento

- Título rojo, centrado y en mayúsculas.
- Botón azul alineado a la derecha mediante Flexbox.
- Imagen adaptable, centrada y con un borde verde de 3 px.

Las variables SCSS centralizan los colores, el espaciado y el grosor
del borde. Angular transforma los estilos en CSS al servir o compilar
la aplicación.

## Estructura

- src/app/home/home.page.html: título, botón e imagen.
- src/app/home/home.page.scss: variables y estilos de Home.
- src/assets/imagen.jpg: imagen de ejemplo.
- angular.json: configuración de SCSS y del proceso de compilación.

## Tecnologías

Ionic 9, Angular 22, TypeScript, Sass (SCSS) y Flexbox.

## Ejecución local

Requisitos: Node.js y npm.

```bash
npm ci
npm start
```

Abre la dirección indicada por la terminal. Los cambios en SCSS
se recompilan automáticamente.

## Compilación

```bash
npm run build
```
