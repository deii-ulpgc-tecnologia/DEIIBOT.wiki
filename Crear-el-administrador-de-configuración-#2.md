# Explicación del código

En este documento se comentaran los dos archivos correspondientes a esta tarea.

---

## Configuración

En este archivo se declaran las variables correspondientes a los roles del servidor, con una etiqueta con su nombre y un id representativo. También tiene los permisos que tendrá el bot junto a los ajuste de idioma y hora, a esto le juntamos los identificadores de algunos canales importantes.

---

## Lectura y validación

El programa tiene un funcionamiento en base una interfaz y una verificación de 4 módulos, a continuación se explica el código.

Para que funcione el import usamos la siguiente función en la terminal: 
``npm install --save-dev @types/node``
* ``node:fs``, permite interactuar con el disco duro comprobando si un archivo existe, leerlo, escribirlo, etc.
* ``node:path`` , construye rutas de archivos de forma segura sin importar el sistema operativo.

La interfaz no genera código real al compilar por tanto es perfecto para el diseño del bot, de tal forma de que cuando se cargue la configuración tendremos las variables iniciadas.

Se crea también un filtro de seguridad que es una comprobación en tiempo de ejecución, teniendo una función principal y los cuatro módulos independientes para detener el arranque.
* Se obtiene la ruta de la carpeta raíz donde se ejecuto el comando para encender el DEIIBOT
* Si el archivo ``settings.json`` o esta en otra carpeta, se avisa en que ruta exacta esta.
* Se lee el archivo de forma síncrona, el programa espera hasta terminar de leerlo antes de pasar a la siguiente línea.
* Transforma la cadena de texto del disco a un objeto de JavaScript, atrapando errores de sintaxis.

Al final si no ha ocurrido ningún error se llama a la función principal para ejecutar el bot.

