# Procedencia de las capturas

**Verificación: 1 de diciembre de 2026.** Las doce imágenes se descargaron de enlaces incluidos en la documentación oficial de PyCharm, identificada como **2026.3 Help**. Se revisó su contenido visual y se comprobó que los archivos son imágenes PNG válidas.

No se ha generado, reconstruido ni modificado ninguna captura. Se han renombrado para ordenar las figuras de la guía. Las anotaciones verdes de la captura 05 y el recorte de la 11 ya estaban en los originales.

**Alcance de la comprobación:** la ruta de recursos contiene `2026.3`, pero eso no certifica que cada imagen se capturara con esa compilación. JetBrains conserva ejemplos con versiones anteriores de Python. La versión exacta del IDE no está identificada en estas capturas.

La guía utiliza Windows y Python **3.14**. Consulta los pies de imagen y las observaciones siguientes antes de copiar valores de un ejemplo.

| Captura | Archivo local | Dimensiones originales | Página oficial | Imagen original |
|---|---|---|---|---|
| 01 | [01-inicio.png](01-inicio.png) | 2734 × 1664 px | [Documentación](https://www.jetbrains.com/help/pycharm/run-for-the-first-time.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_welcome_window.png) |
| 02 | [02-nuevo-proyecto.png](02-nuevo-proyecto.png) | 2000 × 1440 px | [Documentación](https://www.jetbrains.com/help/pycharm/creating-empty-project.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_create_project.png) |
| 03 | [03-project-venv.png](03-project-venv.png) | 1198 × 252 px | [Documentación](https://www.jetbrains.com/help/pycharm/creating-empty-project.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/ij_create_python_project_venv.png) |
| 04 | [04-entorno-personalizado.png](04-entorno-personalizado.png) | 1620 × 659 px | [Documentación](https://www.jetbrains.com/help/pycharm/creating-empty-project.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_new_project_virtualenv.png) |
| 05 | [05-ventana-principal.png](05-ventana-principal.png) | 2982 × 2244 px | [Documentación](https://www.jetbrains.com/help/pycharm/quick-start-guide.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_main_window_overview.png) |
| 06 | [06-crear-archivo.png](06-crear-archivo.png) | 1632 × 1518 px | [Documentación](https://www.jetbrains.com/help/pycharm/creating-and-running-your-first-python-project.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_create_class.png) |
| 07 | [07-ejecutar.png](07-ejecutar.png) | 1202 × 486 px | [Documentación](https://www.jetbrains.com/help/pycharm/creating-and-running-your-first-python-project.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_run_script1.png) |
| 08 | [08-configuracion-ejecucion.png](08-configuracion-ejecucion.png) | 1600 × 1352 px | [Documentación](https://www.jetbrains.com/help/pycharm/run-debug-configuration.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_add_new_configuration.png) |
| 09 | [09-abrir-proyecto.png](09-abrir-proyecto.png) | 1122 × 454 px | [Documentación](https://www.jetbrains.com/help/pycharm/open-projects.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_openProject.png) |
| 10 | [10-interprete-existente.png](10-interprete-existente.png) | 1132 × 724 px | [Documentación](https://www.jetbrains.com/help/pycharm/configuring-python-interpreter.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_existing_virtualenv_environment.png) |
| 11 | [11-clonar-repositorio.png](11-clonar-repositorio.png) | 1582 × 568 px | [Documentación](https://www.jetbrains.com/help/pycharm/set-up-a-git-repository.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/get-from-vc-git.png) |
| 12 | [12-paquetes.png](12-paquetes.png) | 1068 × 648 px | [Documentación](https://www.jetbrains.com/help/pycharm/installing-uninstalling-and-upgrading-packages.html) | [PNG de JetBrains](https://resources.jetbrains.com/help/img/idea/2026.3/py_packages_tool_window_install.png) |

## Observaciones visuales

- **01:** Pantalla Home reciente, tema Islands Light y controles de macOS. No muestra el número de compilación del IDE.
- **02:** Proyecto Pure Python con uv y Python 3.12 seleccionados. La guía pide Project venv y 3.14. Ruta de macOS.
- **03:** Muestra Python 3.14, /usr/local/bin/python3.14 y una ruta IdeaProjects. Es un recurso compartido enlazado desde la ayuda de PyCharm; no demuestra la compilación del IDE de origen.
- **04:** Custom environment con Generate new, Virtualenv y Base Python 3.12. La guía pide 3.14; conserva sin cambios los valores de la imagen.
- **05:** Vista anotada originalmente por JetBrains con números verdes 1–9. Muestra Python 3.11, venv, un proyecto de ejemplo y atajos de macOS.
- **06:** Menú New de un proyecto de ejemplo; incluye Directory y Python File. La guía aplica el menú Python File a src.
- **07:** Menú de ejecución del ejemplo Car y atajos de macOS. Se explica que el nombre cambia según el archivo.
- **08:** Configuración de ejemplo con Python 3.11, script.py y rutas de macOS. Se utiliza para identificar campos, no para copiar valores.
- **09:** Diálogo de apertura con Attach, New Window, This Window y una preferencia para no volver a preguntar.
- **10:** Entorno existente Python 3.12.3 con .venv/bin/python de macOS. La guía indica 3.14 y .venv/Scripts/python.exe en Windows.
- **11:** URL de ejemplo JetBrains/samples y destino de macOS. El área publicada por JetBrains no incluye el botón Clone. Se conserva el recorte original.
- **12:** Búsqueda matplot en Python Packages. Es un ejemplo de interfaz, no una recomendación de paquetes para la práctica.

## Integridad y atribución

[procedencia.json](procedencia.json) registra la URL solicitada, la URL final tras redirecciones, el tamaño, las dimensiones y la huella SHA-256 de cada archivo. Permite comprobar que las copias incluidas siguen siendo las mismas que se verificaron.

Las imágenes y marcas pertenecen a JetBrains y sus respectivos titulares. No se les asigna una licencia libre por estar incluidas en este material. La documentación oficial y sus imágenes son fuentes externas al texto didáctico de la guía.

[Volver a la guía](../README.md)
