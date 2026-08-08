

# Timelapse Slicer

## ¿Qué es esto?

Este es un programa automatizado para fotógrafos que desean crear imágenes TimeSlice sin necesidad de instalar complementos de Photoshop.

Actualización de la versión 2.0.0:

Nueva característica añadida. Ahora este programa puede generar secuencias de fotos `slicelapse`. Puedes ver un video de demostración [aquí](https://youtu.be/I7bmBJokcgU)

&nbsp;

## Antes de usar esta herramienta

Utiliza Lightroom u otro programa de edición de fotos para procesar toda la secuencia de timelapse y mover todas las imágenes con corrección de color (jpg) a una carpeta. Se recomienda LRTimelapse.

Todos los archivos de imagen deben tener las mismas dimensiones.

&nbsp;

## Cómo usar esta herramienta

1. Instala el paquete. Escribe el siguiente comando en la terminal:

    ```python
    !pip install timelapse_slicer
    ```

2. Importa el paquete, configura los parámetros y ejecuta el programa:

    ```python
    from timelapse_slicer import timelapse_slicer
    timelapse_slicer.slicer(original_dir, number_of_slices, mode, ignore_mode)

    Parameters 参数:
    original_dir="YOUR FILE PATH 文件夹路径" 
    number_of_slices="INTEGER 切片数量" default=22
    mode="standard/gradient/timelapse/all" default=all
    ignore_mode="early/late" 为提高切片质量，程序会自动忽略部分图片，可选择序列前或后。
    ```

    Descripción de modos:

    `standard`: Solo se generará la imagen de corte temporal estándar.

    `gradient`: Solo se generará la imagen de corte temporal con degradado.

    `timelapse`: Se generará la imagen de corte temporal con degradado y la secuencia `slicelapse`.

    `all` (por defecto): Se generarán las imágenes de corte temporal estándar y con degradado, así como la secuencia `slicelapse`.

    Modo de ignorado (`ignore_mode`):

    Este modo se utiliza para mejorar la generación de la secuencia `slicelapse`. Determina si se deben ignorar las imágenes al principio (`early`) o al final (`late`) de la secuencia, si es necesario. El programa ignorará automáticamente aquellas que puedan afectar la secuencia.

3. El programa creará varias carpetas dentro del directorio original. Son `Processed`, `Processedmulti`, `Final` y `Slicelapse`. Todos los cortes se guardarán en el directorio `Processed`. La imagen final se almacenará en el directorio `Final`. Habrá dos imágenes finales. Una es el corte temporal normal y la otra es la imagen con transición en degradado.

4. Relájate y ¡DISFRUTA!

&nbsp;

## Mis resultados

![Final Result](https://raw.githubusercontent.com/petez-sufe/TimeSlice/main/Final.jpg)

![Final Gradient Result](https://raw.githubusercontent.com/petez-sufe/TimeSlice/main/Final_Gradient.jpg)

&nbsp;

## Licencia

Distribuido bajo la Licencia MIT. Consulta `LICENSE.txt` para obtener más información.

## Contacto

Xi Zhao - xz3068@columbia.edu - instagram@starchaserpete

Enlace del proyecto: [https://github.com/petez-sufe/timelapse_slicer](https://github.com/petez-sufe/timelapse_slicer)
