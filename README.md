# Turno Minero

Aplicación web Laravel para la gestión de equipos y flota minera. Permite registrar máquinas, consultar por filtros y administrar sus estados.

## Código fuente

El archivo `Proyecto-Turno-Minero.zip` contiene el proyecto completo. Fue preparado sin el archivo `.env`, dependencias instaladas ni archivos temporales.

## Ejecución local

1. Descomprime el ZIP.
2. Instala dependencias con `composer install`.
3. Copia `.env.example` a `.env` y configura la conexión a tu base de datos.
4. Ejecuta `php artisan key:generate` y `php artisan migrate --seed`.
5. Inicia con `php artisan serve`.

Este repositorio guarda el código fuente; para ejecutar Laravel necesitas un servidor PHP y una base de datos compatibles.
