# Primeros proyectos Python con PyCharm

**1.º DAW · Guía de trabajo para el alumnado**  
**Entorno de clase:** Windows, Python **3.14.x** y un entorno virtual por proyecto.  
**Documentación contrastada:** PyCharm **2026.3**, consultada el **1 de diciembre de 2026**.

Al terminar podrás crear o abrir un proyecto, organizar su código y documentación, ejecutar un programa con el intérprete correcto y trabajar con un repositorio de GitHub.

> **Antes de seguir las imágenes:** son capturas originales publicadas por JetBrains en su documentación vigente. Varias utilizan macOS, otros nombres de proyecto o Python 3.11/3.12. En clase debes elegir **Python 3.14** y tus propias rutas. Que una imagen esté publicada en la ayuda 2026.3 no demuestra que se tomara con esa compilación: JetBrains reutiliza ejemplos. Las diferencias concretas se indican en cada pie de imagen. No se han recreado ni retocado las capturas.

## Índice

1. [Antes de empezar](#antes-de-empezar)
2. [Elige cómo vas a empezar](#elige-como-empezar)
3. [Crear un proyecto nuevo](#crear-proyecto)
4. [Conocer la ventana de trabajo](#ventana-trabajo)
5. [Organizar las carpetas src y doc](#estructura)
6. [Ejecutar y comprobar Python 3.14](#ejecutar)
7. [Abrir un proyecto que ya tienes](#abrir)
8. [Configurar o recuperar el intérprete](#interprete)
9. [Clonar un proyecto desde GitHub](#clonar)
10. [Instalar y compartir dependencias](#dependencias)
11. [Preparar el archivo .gitignore](#gitignore)
12. [Resolver problemas habituales](#problemas)
13. [Comprobación final](#comprobacion)
14. [Fuentes y diferencias de versión](#fuentes)

<a id="antes-de-empezar"></a>
## 1. Antes de empezar

Necesitas **PyCharm**, **Python 3.14.x** y, si vas a clonar repositorios, **Git**. 

Puedes obtenerlos en las páginas oficiales de [PyCharm](https://www.jetbrains.com/pycharm/download/), [Python para Windows](https://www.python.org/downloads/windows/) y [Git](https://git-scm.com/install/)

También puedes realizar la instalación desde PowerShell *(recuerda abrirla con la opción Ejecutar como administrador)*:

```powershell
winget install --id JetBrains.Toolbox -e
winget install --id Python.Python.3.14 -e
winget install --id Git.Git -e
winget install --id GitHub.cli -e
```

| Concepto | Qué significa |
|---|---|
| **PyCharm** | El IDE: reúne editor, ejecución, depuración y otras herramientas. |
| **Intérprete Python** | El programa que ejecuta los archivos `.py`. Instalar el IDE y disponer del intérprete son cosas distintas. |
| **Proyecto** | La carpeta que agrupa el código, la documentación y su configuración. |
| **Entorno virtual** | Una instalación de trabajo asociada al proyecto, con sus propios paquetes. La llamaremos `.venv`. |
| **Git / GitHub** | Git registra versiones; GitHub aloja repositorios y permite compartirlos. |

En PowerShell puedes comprobar Python y Git:

```powershell
py -3.14 --version
git --version
```

El primer comando debe indicar `Python 3.14.x`; la última cifra puede variar. Si `py` no existe, localiza Python desde el selector de intérpretes de PyCharm. No basta con que `python --version` muestre cualquier versión: para esta guía necesitamos **3.14**.

Usaremos como ejemplo la carpeta `practica030`. Puedes guardarla dentro de tu carpeta de proyectos, por ejemplo `C:\Users\Alumno\PycharmProjects\practica030`. Sustituye `Alumno` por tu usuario. Usa nombres breves y descriptivos, preferiblemente sin espacios ni tildes.

<a id="elige-como-empezar"></a>
## 2. Elige cómo vas a empezar

Abre PyCharm. Si aparece una opción para importar ajustes y no tienes una configuración anterior, puedes omitirla. Al cerrar todos los proyectos se muestra la pantalla de inicio.

![Captura 01. Pantalla de inicio PyCharm Home con Open, New y Clone Repository.](assets/01-inicio.png)

*Captura 01 — Inicio de PyCharm. [Fuente: JetBrains, primer inicio](https://www.jetbrains.com/help/pycharm/run-for-the-first-time.html). La imagen utiliza macOS y el tema Islands Light. En versiones anteriores verás una pantalla Welcome diferente.*

| Tu situación | Acción | Continúa en |
|---|---|---|
| Vas a empezar desde cero. | **New Project**; en la pantalla Home busca la creación de proyectos en **New**. | [Apartado 3](#crear-proyecto). |
| La carpeta del proyecto ya está en tu equipo. | **Open**. | [Apartado 7](#abrir). |
| El profesor te ha dado un repositorio de GitHub. | **Clone Repository**, **Clone** o **Get from VCS**, según versión. | [Apartado 9](#clonar). |

**New Python File** crea un archivo suelto; para esta práctica queremos un proyecto con varias carpetas. **Connect to Remote** permite trabajar en otro equipo o servidor y no se utiliza aquí. Los controles **Theme**, **Keymap** y **Plugins** cambian el aspecto, los atajos y las extensiones del IDE.

> Si vas a clonar, no crees antes un proyecto vacío dentro de la carpeta de destino. La clonación creará la copia local del repositorio.

<a id="crear-proyecto"></a>
## 3. Crear un proyecto nuevo

### 3.1. Abre New Project

Selecciona **New Project** desde el inicio. Si ya hay un proyecto abierto, utiliza **File → New Project**. En Windows, el menú principal puede estar dentro del botón de las tres líneas de la esquina superior izquierda.

![Captura 02. Ventana New Project con ubicación, opciones de Git y tipo de intérprete.](assets/02-nuevo-proyecto.png)

*Captura 02 — Creación de un proyecto. [Fuente: JetBrains, crear proyecto Python](https://www.jetbrains.com/help/pycharm/creating-empty-project.html). El ejemplo oficial tiene seleccionado **uv**, muestra Python **3.12** y una ruta de macOS. Para esta guía cambia a **Project venv** y **3.14**, como se indica a continuación.*

Configura estas opciones:

| Opción | Para qué sirve | Qué elegir en esta práctica |
|---|---|---|
| **Pure Python** | Crea un proyecto Python sin un framework web. | Selecciónala. No necesitas Django, Flask ni FastAPI. |
| **Location** | Carpeta raíz del proyecto; su último componente determina el nombre. | Tu carpeta `practica030`. |
| **Create Git repository** | Inicia el historial Git local. | Márcala si empiezas desde cero y vas a usar Git. No publica nada en GitHub. |
| **Create a welcome script** / **Create a main.py welcome script** | Añade un programa de ejemplo. | Desmárcala: crearemos nuestro archivo en `src`. |
| **Interpreter type** | Decide cómo se prepara el entorno de ejecución. | **Project venv**. |
| **Python version** | Versión base con la que se crea el entorno. | **Python 3.14**. |
| **Create / Cancel** | Confirma o cancela la creación. | Pulsa **Create** después de revisar los campos. |

PyCharm puede recordar el último tipo de entorno utilizado. Comprueba la selección aunque parezca correcta por defecto.

### 3.2. Selecciona Project venv y Python 3.14

![Captura 03. Project venv seleccionado con Python 3.14 como intérprete base.](assets/03-project-venv.png)

*Captura 03 — Entorno virtual del proyecto. [Fuente: JetBrains, crear proyecto Python](https://www.jetbrains.com/help/pycharm/creating-empty-project.html). Esta captura sí muestra **Python 3.14**. Su ruta `/usr/local/bin/python3.14` y la carpeta `IdeaProjects` son ejemplos de JetBrains; no debes copiarlas en Windows. Es un recurso compartido que aparece en la ayuda oficial de PyCharm.*

Con **Project venv**, PyCharm crea `.venv` dentro de la raíz del proyecto. El Python instalado en el equipo sirve como base; los paquetes que instales para la práctica quedarán en este entorno.

Si no aparece 3.14, usa el selector o el botón de carpeta para localizar su ejecutable. Si no está instalado, instala la versión indicada por el profesor y vuelve a seleccionarla. Si el IDE ofrece descargar Python, comprueba la versión antes de aceptar: «la más reciente» puede ser distinta de 3.14.

**¿Qué significan las otras alternativas?**

| Alternativa | Uso |
|---|---|
| **uv** | Gestiona entornos y dependencias con la herramienta uv. Es una alternativa válida, pero esta guía utiliza venv. |
| **Base conda** | Usa el entorno base de una instalación Conda. No es el entorno independiente que buscamos aquí. |
| **Custom environment** | Permite elegir un entorno existente o configurar manualmente uno nuevo. |

### 3.3. Si necesitas la configuración personalizada

No hace falta entrar aquí si **Project venv** funciona. Esta opción resulta útil para indicar una ruta concreta o reutilizar un entorno.

![Captura 04. Custom environment con Generate new, Virtualenv, Base Python y Location.](assets/04-entorno-personalizado.png)

*Captura 04 — Configuración personalizada. [Fuente: JetBrains, crear proyecto Python](https://www.jetbrains.com/help/pycharm/creating-empty-project.html). La captura muestra **Base Python 3.12**: en clase selecciona **3.14**. En otras versiones el campo se llama **Base interpreter**.*

| Opción | Significado y elección |
|---|---|
| **Generate new** | Crear un entorno nuevo para este proyecto. |
| **Select existing** | Usar uno que ya existe; no crea una copia. |
| **Type → Virtualenv** | Crear un entorno virtual local. |
| **Base Python / Base interpreter** | Ejecutable de Python **3.14** instalado en el equipo. |
| **Location**, junto al entorno | Carpeta del entorno: `<carpeta del proyecto>\.venv`. Para crear uno nuevo, el destino debe estar vacío o no existir. |
| **Inherit packages from base interpreter** | Da acceso a paquetes del Python base. Déjala **desmarcada** para mantener el aislamiento. |

No confundas las dos ubicaciones: la **Location del proyecto** termina en `practica030`; la **Location del entorno** termina en `practica030\.venv`.

Pulsa **Create** y espera a que el IDE termine de preparar el proyecto.

<a id="ventana-trabajo"></a>
## 4. Conocer la ventana de trabajo

![Captura 05. Vista general del IDE con nueve zonas señaladas por JetBrains.](assets/05-ventana-principal.png)

*Captura 05 — Zonas del IDE. [Fuente: JetBrains, guía de inicio rápido](https://www.jetbrains.com/help/pycharm/quick-start-guide.html). Los números verdes ya forman parte del original. Se muestra una sesión de depuración de otro proyecto, con Python **3.11**, carpeta `venv` y atajos de macOS. Tu proyecto utilizará **3.14** y `.venv`.*

| Número de la imagen | Zona | Para qué la usarás |
|---|---|---|
| 1 | Barra superior | Elegir proyecto y configuración; ejecutar, depurar o detener. |
| 2 | **Project** | Ver, crear y abrir archivos y carpetas. |
| 3 | Editor | Escribir el código. |
| 4 | Menú contextual | Acceder a acciones con el botón derecho. |
| 5 | Navegación | Identificar la ubicación del archivo. |
| 6 | Margen del editor | Ver números de línea, acciones de ejecución y puntos de interrupción. |
| 7 | Barra lateral del editor | Desplazarte y localizar avisos. |
| 8 | Ventanas de herramientas | Consultar la ejecución o depuración. Aquí aparece **Debug**. |
| 9 | Barra de estado | Consultar codificación, sangría y entorno Python. |

**Run** muestra la salida del programa y permite introducir datos cuando el código usa `input()`. **Terminal** ejecuta comandos del sistema. **Python Console** evalúa instrucciones de Python interactivamente. Son herramientas diferentes.

<a id="estructura"></a>
## 5. Organizar las carpetas src y doc

Vamos a separar el código de la documentación:

1. En **Project**, haz clic derecho sobre la **carpeta raíz** → **New → Directory**. Crea `src`.
2. Repite el paso para crear `doc`, también en la raíz.
3. Sobre `src`, selecciona **New → Python File**. Escribe `cadenas_practica`; PyCharm añadirá `.py`.
4. Sobre `doc`, selecciona **New → File** y crea `index.md` para tus notas.
5. En la raíz crea `README.md` y `.gitignore` mediante **New → File**, si aún no existen.

![Captura 06. Menú New con Directory, Python Package y Python File.](assets/06-crear-archivo.png)

*Captura 06 — Crear carpetas y archivos. [Fuente: JetBrains, primer proyecto](https://www.jetbrains.com/help/pycharm/creating-and-running-your-first-python-project.html). La imagen abre el menú sobre la raíz de un proyecto de ejemplo. Tú debes abrirlo sobre **src** al crear el archivo Python. La lista puede variar según los complementos instalados.*

**Directory** crea una carpeta. **Python File** crea un archivo de código. **File** permite crear otros archivos, como Markdown. **Python Package** está pensado para paquetes Python; no lo necesitamos para estos primeros scripts.

La estructura de trabajo será:

```text
practica030/
├── src/
│   └── cadenas_practica.py
├── doc/
│   └── index.md
├── README.md
├── .gitignore
├── requirements.txt       # Solo si hay dependencias externas
├── .venv/                 # Entorno local; no se sube a GitHub
├── .idea/                 # Ajustes locales del IDE en esta práctica
└── .git/                  # Historial Git, si has iniciado o clonado un repositorio
```

En `README.md` explica qué hace la práctica y cómo ejecutarla. En `doc/index.md` puedes anotar decisiones, ejemplos y dificultades. Escribe al menos una línea en cada documento: Git guarda archivos, no carpetas vacías.

No guardes código dentro de `.venv` ni edites manualmente `.git`. PyCharm gestiona `.idea`.

> **Opcional:** botón derecho sobre `src` → **Mark Directory as → Sources Root** ayuda al IDE a reconocer esa carpeta como raíz de código. No es necesario para ejecutar el archivo de esta guía y no instala el proyecto como un paquete. Esta organización sencilla no sustituye la configuración de empaquetado que estudiarás más adelante. [Referencia de JetBrains sobre carpetas](https://www.jetbrains.com/help/pycharm/configuring-folders-within-a-content-root.html).

<a id="ejecutar"></a>
## 6. Ejecutar y comprobar Python 3.14

### 6.1. Escribe un programa de comprobación

En `src/cadenas_practica.py`, si es un archivo nuevo, escribe:

```python
import sys


def main() -> None:
    """Comprueba la ejecución y el entorno de la práctica."""
    print("¡Hola, Python desde PyCharm!")
    print(f"Python: {sys.version_info.major}.{sys.version_info.minor}")
    print(f"Intérprete: {sys.executable}")
    print(f"Entorno virtual: {sys.prefix != sys.base_prefix}")


if __name__ == "__main__":
    main()
```

Si el profesor ya te ha entregado ese archivo con ejercicios, **consérvalo** y crea `src/comprobar_entorno.py` para esta prueba.

### 6.2. Ejecuta el archivo correcto

Haz clic derecho en el archivo → **Run 'cadenas_practica'**. También puedes pulsar el triángulo verde del margen, junto al bloque `if __name__ == "__main__":`, y elegir **Run**.

![Captura 07. Menú del margen para ejecutar o depurar un archivo Python.](assets/07-ejecutar.png)

*Captura 07 — Ejecutar un archivo. [Fuente: JetBrains, primer proyecto](https://www.jetbrains.com/help/pycharm/creating-and-running-your-first-python-project.html). El ejemplo oficial se llama `Car`; en tu menú aparecerá el nombre de tu archivo. Los atajos visibles son de macOS.*

La salida debe contener:

```text
¡Hola, Python desde PyCharm!
Python: 3.14
Intérprete: ...\practica030\.venv\Scripts\python.exe
Entorno virtual: True
```

La línea del intérprete tendrá la ruta real de tu equipo; los puntos suspensivos solo abrevían el ejemplo. PyCharm añadirá normalmente `Process finished with exit code 0`: el proceso terminó sin comunicar un error. Esto no demuestra por sí solo que un ejercicio esté bien resuelto.

**Comprueba las tres cosas:** versión **3.14**, ejecutable dentro de **`.venv`** y **`True`**. Si alguna no coincide, revisa el [apartado 8](#interprete).

En el mapa de teclas habitual de Windows/Linux, `Shift + F10` ejecuta la **configuración seleccionada** y `Shift + F9` la depura. El botón superior también utiliza esa configuración: puede ejecutar otro archivo aunque estés viendo este en el editor. Para evitar dudas, comienza con el menú contextual del archivo.

### 6.3. Entiende la configuración de ejecución

Abre **Run → Edit Configurations** si necesitas revisar qué se está ejecutando. La primera ejecución suele crear una configuración temporal automáticamente.

![Captura 08. Configuración de ejecución Python con intérprete, script y directorio de trabajo.](assets/08-configuracion-ejecucion.png)

*Captura 08 — Configuración de ejecución. [Fuente: JetBrains, Run/debug configurations](https://www.jetbrains.com/help/pycharm/run-debug-configuration.html). La imagen usa Python **3.11**, `script.py` y rutas de macOS. Sustitúyelos por tu entorno 3.14 y tu archivo.*

| Campo | Qué debes comprobar |
|---|---|
| **Name** | Nombre identificativo, por ejemplo `cadenas_practica`. |
| **Python Interpreter** | El entorno `.venv` de **este proyecto**, basado en Python 3.14. |
| **script / Script path** | Ruta a `src/cadenas_practica.py`, o a `comprobar_entorno.py` si creaste la prueba aparte. |
| **Parameters** | Argumentos del programa. Déjalo vacío para este ejemplo. |
| **Working directory** | Carpeta desde la que el programa resuelve rutas relativas. Para estas prácticas, selecciona expresamente la raíz `practica030`. |
| **Environment variables** | Variables disponibles durante la ejecución. Mantén las predeterminadas en esta prueba. |
| **Paths to .env files** | Archivos que aportan variables de entorno. No necesitas ninguno para este ejemplo. |
| **Store as project file** | Permite guardar una configuración para compartirla. No es necesario aquí. |
| **Modify options** | Muestra ajustes adicionales, que varían según la versión. |

Las opciones **Add content roots / Add source roots to PYTHONPATH** añaden carpetas del proyecto a las rutas de búsqueda de módulos; no instalan bibliotecas. Mantén los valores iniciales para este ejercicio.

Pulsa **Apply / OK** para guardar. **Run** ejecuta; **Cancel** descarta los cambios pendientes. Si el programa trabaja con archivos, no des por hecho que el directorio de trabajo coincide con la raíz: una configuración automática puede usar la carpeta del script. [Referencia de los parámetros](https://www.jetbrains.com/help/pycharm/run-debug-configuration-python.html).

<a id="abrir"></a>
## 7. Abrir un proyecto que ya tienes

1. Si lo has recibido comprimido, **extrae el ZIP** primero.
2. Selecciona **Open** desde el inicio o **File → Open**.
3. Elige la **carpeta raíz del proyecto**, donde están `src`, `doc` y `README.md`. No elijas solo el archivo `.py`, ni la carpeta `.venv`.
4. Confirma la apertura. Si PyCharm pregunta cómo abrirlo, elige la opción que corresponda.

![Captura 09. Diálogo Open Project con Attach, New Window y This Window.](assets/09-abrir-proyecto.png)

*Captura 09 — Dónde abrir el proyecto. [Fuente: JetBrains, apertura de proyectos](https://www.jetbrains.com/help/pycharm/open-projects.html). Este diálogo puede no aparecer si ya guardaste una preferencia.*

| Opción | Resultado |
|---|---|
| **New Window** | Abre otra ventana y mantiene la actual. Es útil para comparar dos prácticas. |
| **This Window** | Sustituye el proyecto mostrado en esa ventana; no borra sus archivos. |
| **Attach** | Añade el proyecto a la misma ventana. Evítalo al empezar para no mezclar prácticas. |
| **Don't ask again** | Recuerda la elección para futuras aperturas. Déjalo sin marcar mientras aprendes. |
| **Cancel** | Cancela esta apertura. |

Si aparece **Trust Project**, comprueba que has abierto tu proyecto o el repositorio indicado por el profesor. Para un origen desconocido, **Preview in Safe Mode** permite revisarlo con limitaciones. [Información oficial sobre confianza en proyectos](https://www.jetbrains.com/help/pycharm/project-security.html).

Después de abrir, comprueba el intérprete y ejecuta la prueba. Para continuar otro día, utiliza la lista de proyectos recientes o **File → Recent Projects**. Cerrar el proyecto no lo elimina.

<a id="interprete"></a>
## 8. Configurar o recuperar el intérprete

Abrir o clonar una carpeta no garantiza que el entorno esté preparado. Una ruta guardada en otro ordenador puede no existir en el tuyo.

En la ayuda **2026.3**, la ruta documentada es:

**File → Settings → Project Structure → Interpreter**.

También puedes usar el selector de Python de la barra de estado → **Settings**. En versiones anteriores, busca **Python Interpreter** dentro de **Project: nombre del proyecto** o **Python**. Si no encuentras la ruta exacta, escribe `interpreter` en el buscador de ajustes.

### Si todavía no hay entorno

1. En **Project Structure**, pulsa **Add Interpreter → Add Local Interpreter**.
2. Elige **Generate new → Virtualenv**.
3. Selecciona Python **3.14** como base y `<raíz del proyecto>\.venv` como destino.
4. Deja **Inherit packages from base interpreter** desmarcado y confirma.

Los campos equivalen a los explicados en la captura 04. [Referencia: crear un entorno virtual](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html).

### Si ya existe un entorno válido en este equipo

Selecciona **Add Interpreter → Add Local Interpreter → Select existing → Python** y localiza su ejecutable:

```text
Windows:      <raíz del proyecto>\.venv\Scripts\python.exe
Linux/macOS:  <raíz del proyecto>/.venv/bin/python
```

![Captura 10. Selección de un intérprete Python existente.](assets/10-interprete-existente.png)

*Captura 10 — Reutilizar un entorno. [Fuente: JetBrains, configurar intérprete](https://www.jetbrains.com/help/pycharm/configuring-python-interpreter.html). El ejemplo muestra **Python 3.12.3** y `.venv/bin/python` de macOS. En Windows selecciona **`.venv\Scripts\python.exe`** y verifica que pertenece a **3.14**.*

**Python path** pide el ejecutable, no la carpeta `.venv`. Confirma con **OK**, comprueba que queda seleccionado para el proyecto y vuelve a ejecutar el programa de prueba.

> Un entorno virtual no debe copiarse de otro equipo ni subirse al repositorio. Se vuelve a crear en su nueva ubicación y se reinstalan las dependencias. Cambiar únicamente el nombre que aparece en el IDE no convierte un entorno 3.12 en uno 3.14. [Referencia de Python sobre entornos virtuales](https://docs.python.org/3.14/library/venv.html).

**Alternativa por terminal**, si necesitas crear el entorno manualmente y `.venv` aún no existe: abre una terminal situada en la raíz del proyecto y ejecuta:

```powershell
py -3.14 -m venv .venv
```

Después selecciónalo en PyCharm mediante **Select existing**. No ejecutes este paso encima de un entorno que ya contiene trabajo o dependencias que quieras conservar.

<a id="clonar"></a>
## 9. Clonar un proyecto desde GitHub

Clonar descarga el código y su historial Git. No es lo mismo que descargar un ZIP, que no incluye ese historial.

1. Accede al repositorio indicado por el profesor. Si trabajas con GitHub Classroom, acepta primero la tarea y utiliza **el repositorio que se haya creado para ti**.
2. En GitHub, abre **Code → Local → HTTPS** y copia la dirección del repositorio. No copies el enlace a un archivo, una carpeta o una página del enunciado.
3. En PyCharm selecciona **Clone Repository / Clone**. Con un proyecto abierto, la ayuda actual ofrece **Git → Clone** o **VCS → Get from Version Control**, según esté activa la integración con Git.
4. Completa el diálogo y pulsa **Clone**.

![Captura 11. Clone Repository con Version control, URL, Directory y Shallow clone.](assets/11-clonar-repositorio.png)

*Captura 11 — Clonar un repositorio. [Fuente: JetBrains, configurar Git](https://www.jetbrains.com/help/pycharm/set-up-a-git-repository.html). La URL de `JetBrains/samples` es solo el ejemplo oficial. Sustitúyela por la del profesor o por tu repositorio de Classroom. La imagen muestra el área de campos; el botón de confirmación queda fuera del recorte original publicado.*

| Campo u opción | Qué introducir |
|---|---|
| **Repository URL** | Permite clonar mediante una dirección conocida. |
| **Version control** | **Git**. |
| **URL** | Dirección HTTPS del repositorio que debes utilizar. |
| **Directory** | Carpeta local de destino, nueva o vacía. Comprueba dónde quedará antes de clonar. |
| **GitHub**, en la barra lateral | Permite iniciar sesión y elegir un repositorio de tu cuenta. Es una alternativa a pegar la URL. |
| **Shallow clone with a history truncated to…** | Descarga un historial limitado. Déjalo **desmarcado** para conservar el historial completo en clase. |

Los repositorios públicos normalmente se pueden clonar por HTTPS sin iniciar sesión. Para uno privado debes autenticarte con una cuenta que tenga acceso; sigue el proceso que ofrezca PyCharm. Si Git no está disponible, instálalo y revisa **Settings → Version Control → Git**.

Tras clonar:

1. Abre el proyecto y lee su `README.md`.
2. Crea o selecciona `.venv` con **Python 3.14**, según el [apartado 8](#interprete).
3. Instala las dependencias, si las hay, siguiendo el [apartado 10](#dependencias).
4. Ejecuta el archivo indicado en el enunciado y verifica el intérprete.

No vuelvas a iniciar un repositorio Git dentro de `src`: el clon ya tiene su `.git` en la raíz. Si lo clonaste previamente con otra herramienta, utiliza **Open** sobre esa carpeta.

**Clonar**, **commit** y **push** son pasos distintos: clonar crea tu copia; commit registra cambios localmente; push los envía al remoto. Crear un proyecto o hacer un commit no entrega automáticamente la práctica en GitHub. Sigue las instrucciones de entrega del profesor. [Referencia de JetBrains sobre GitHub](https://www.jetbrains.com/help/pycharm/manage-projects-hosted-on-github.html).

<a id="dependencias"></a>
## 10. Instalar y compartir dependencias

El programa de comprobación usa únicamente la biblioteca estándar (`sys`): **no necesita instalar paquetes**. Lo mismo ocurre con muchos ejercicios iniciales de cadenas.

Cuando una práctica necesite bibliotecas externas, instálalas en el entorno del proyecto. Abre **Terminal** y sitúate en la raíz. Estos comandos usan directamente el Python de `.venv`, así que no dependen de que la terminal lo haya activado automáticamente:

```powershell
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
.\.venv\Scripts\python.exe -m pip list
```

La primera salida debe ser **3.14.x**. La ruta que muestra `pip --version` debe pertenecer a `.venv`.

### Instalar lo que pide el proyecto

Si el repositorio incluye `requirements.txt`, utiliza:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Si el profesor pide añadir una biblioteca concreta, puedes instalarla por nombre. Por ejemplo, **solo si la práctica utiliza requests**:

```powershell
.\.venv\Scripts\python.exe -m pip install requests
```

En Linux/macOS, el ejecutable equivalente para estos comandos es `./.venv/bin/python`.

### Instalar desde la interfaz

También puedes abrir **View → Tool Windows → Python Packages**, buscar el paquete exacto y pulsar **Install**. Verifica antes qué intérprete tiene seleccionado el proyecto.

![Captura 12. Búsqueda de paquetes e instalación desde Python Packages.](assets/12-paquetes.png)

*Captura 12 — Gestor de paquetes. [Fuente: JetBrains, instalar paquetes](https://www.jetbrains.com/help/pycharm/installing-uninstalling-and-upgrading-packages.html). La búsqueda `matplot` y sus resultados ilustran la interfaz: no son dependencias de esta práctica. Busca siempre el nombre exacto que necesites.*

### Registrar dependencias para otro equipo

Si has creado un proyecto sencillo con un entorno limpio y necesitas guardar sus paquetes instalados, genera `requirements.txt` desde ese entorno:

```powershell
.\.venv\Scripts\python.exe -m pip freeze | Out-File -Encoding utf8 requirements.txt
```

Este comando **sobrescribe** el archivo e incluye también dependencias indirectas. Revisa el resultado y no lo uses para sustituir sin criterio el archivo proporcionado por el profesor. Se indica UTF-8 para que también funcione correctamente desde Windows PowerShell clásico.

Sube `requirements.txt` al repositorio, pero no `.venv`. El fichero registra paquetes; no instala ni fija por sí solo la versión de Python. Anota también **Python 3.14** en el README del proyecto. Si el repositorio usa `pyproject.toml` y un gestor como uv o Poetry, sigue sus instrucciones de instalación; no mezcles procedimientos automáticamente. [Referencia de JetBrains sobre requirements.txt](https://www.jetbrains.com/help/pycharm/managing-dependencies.html).

<a id="gitignore"></a>
## 11. Preparar el archivo .gitignore

En la raíz del proyecto, crea `.gitignore` con **New → File**. El nombre lleva un punto inicial y **no** debe terminar en `.txt`. Si ya existe, revisa sus reglas antes de añadir otras.

Para estas prácticas puedes utilizar:

```gitignore
# Entornos virtuales locales
.venv/
venv/

# Archivos generados por Python
__pycache__/
*.py[cod]

# Ajustes locales de PyCharm: decisión para estas prácticas
.idea/

# Variables locales y posibles credenciales
.env
.env.*
!.env.example

# Archivos auxiliares del sistema operativo
.DS_Store
Thumbs.db
```

Cada línea indica qué archivos nuevos debe ignorar Git. La excepción `!.env.example` permite compartir una plantilla de variables **sin valores privados**. Ignorar toda `.idea` es una elección sencilla para estas prácticas, no una regla universal: otros equipos comparten parte de la configuración del IDE.

**Sí deben guardarse en el repositorio:** `src`, `doc`, `README.md`, `.gitignore` y `requirements.txt` cuando corresponda. Si tu documentación usa imágenes, incluye también su carpeta `assets` y conserva los enlaces relativos.

Antes de confirmar cambios, revisa la ventana **Commit** o ejecuta:

```powershell
git status --short
```

No fuerces la inclusión de `.venv`. Si un archivo ya estaba siendo seguido por Git, añadirlo a `.gitignore` no lo retira del historial ni deja de seguirlo; habrá que corregir su seguimiento por separado. [Referencia oficial de Git sobre gitignore](https://git-scm.com/docs/gitignore).

<a id="problemas"></a>
## 12. Resolver problemas habituales

| Problema | Qué revisar |
|---|---|
| No aparece Python 3.14. | Comprueba que está instalado y selecciona su ejecutable base. No elijas otra versión solo porque aparece primero. |
| **No interpreter** o **Invalid environment**. | Revisa la ruta en el apartado 8. Si el entorno procedía de otro equipo, crea uno local. |
| El programa muestra Python 3.12 o `Entorno virtual: False`. | Cambia el intérprete del proyecto y revisa también el de la configuración de ejecución. |
| Se ejecuta otro archivo. | Usa el botón derecho sobre el archivo correcto → **Run** y revisa la configuración superior. |
| `ModuleNotFoundError`. | Instala la dependencia en el mismo `.venv` que ejecuta el programa; comprueba el nombre del módulo y del paquete. |
| PowerShell bloquea `Activate.ps1`. | Puedes usar directamente `.\.venv\Scripts\python.exe`, como en esta guía, sin activar el entorno ni cambiar políticas. |
| Un archivo de datos no se encuentra. | Revisa **Working directory** y la ruta utilizada por el programa. |
| El programa parece detenido en una pregunta. | Haz clic en **Run**, escribe el dato solicitado y pulsa Intro. Puede estar esperando un `input()`. |
| GitHub responde que el repositorio no existe o deniega el acceso. | Comprueba la URL, la cuenta con la que has iniciado sesión y los permisos del repositorio. |
| No se ve una carpeta en GitHub. | Comprueba que contiene archivos y que estos se han incluido en un commit y enviado con push. |
| Los menús no coinciden con las capturas. | Consulta **Help → About**, revisa las notas de versión de esta guía y busca la acción por su nombre. |

<a id="comprobacion"></a>
## 13. Comprobación final

Antes de comenzar los ejercicios, verifica:

- [ ] He creado, abierto o clonado la **carpeta raíz correcta**.
- [ ] El proyecto usa un entorno **`.venv` propio**.
- [ ] El programa de comprobación muestra **Python 3.14**, un ejecutable dentro de `.venv` y **`True`**.
- [ ] Tengo el código en `src` y la documentación en `doc`.
- [ ] Sé distinguir **Run**, **Terminal** y **Python Console**.
- [ ] He revisado el archivo y el directorio de trabajo de la configuración de ejecución.
- [ ] He instalado las dependencias solo si el proyecto las necesita.
- [ ] `.gitignore` excluye el entorno y los archivos generados.
- [ ] Si he clonado, trabajo en el repositorio que me corresponde.

**Pequeña comprobación personal:** explica con tus palabras por qué compartir `src` y `requirements.txt` es útil, pero copiar `.venv` a otro ordenador no es la forma de preparar su entorno.

<a id="fuentes"></a>
## 14. Fuentes y diferencias de versión

### Qué se ha verificado

Las capturas **01–12** se descargaron directamente de recursos enlazados en páginas oficiales de JetBrains y se revisaron visualmente el **1 de diciembre de 2026**. Se conservan sus bytes originales, sin traducciones superpuestas, recortes añadidos ni cambios de valores. La numeración se aplica a los nombres de archivo y a los pies de imagen.

En [assets/FUENTES.md](assets/FUENTES.md) encontrarás la página de procedencia, el enlace directo y las diferencias observadas para cada captura. [assets/procedencia.json](assets/procedencia.json) conserva las dimensiones, el tamaño y la huella SHA-256 de cada archivo para poder comprobar su integridad.

**No se ha verificado la compilación exacta del IDE con la que JetBrains tomó cada imagen**, ya que las capturas no la identifican. Se ha verificado su publicación en la ayuda vigente **2026.3**. Los nombres de usuario, proyectos, paquetes y versiones de los ejemplos oficiales no son instrucciones para la práctica.

### Diferencias que puedes encontrar

- **Inicio:** la pantalla Home reciente usa una disposición distinta de las antiguas Welcome; la clonación puede llamarse **Clone**, **Clone Repository** o **Get from VCS**.
- **Ajustes:** la ayuda 2026.3 sitúa la selección del intérprete en **Project Structure**; otras versiones muestran **Python Interpreter** bajo Project o Python.
- **Entornos:** un campo puede llamarse **Base Python** o **Base interpreter**. La selección predeterminada puede ser uv o la última utilizada: elige expresamente **Project venv**.
- **Sistema operativo:** las imágenes muestran principalmente macOS. En Windows se usa **File → Settings**; en macOS, el menú **PyCharm → Settings/Preferences**. Los atajos dependen del mapa de teclas configurado.
- **Edición y complementos:** algunas plantillas, herramientas o acciones de las imágenes pueden requerir funcionalidades adicionales. El recorrido de esta guía usa un proyecto Python local.
- **Proyectos con pyproject.toml:** la ayuda actual describe un modo de espacios de trabajo que puede detectar subproyectos y sus entornos. Si el repositorio ya trae esa configuración, respeta su README y no la sustituyas por la estructura de ejemplo.

### Referencias oficiales

| Tema | Documentación |
|---|---|
| Inicio | [Run PyCharm for the first time](https://www.jetbrains.com/help/pycharm/run-for-the-first-time.html) |
| Creación | [Create a Python project](https://www.jetbrains.com/help/pycharm/creating-empty-project.html) · [Create and run your first project](https://www.jetbrains.com/help/pycharm/creating-and-running-your-first-python-project.html) |
| Interfaz | [Quick start guide](https://www.jetbrains.com/help/pycharm/quick-start-guide.html) |
| Carpetas | [Configure folders within a content root](https://www.jetbrains.com/help/pycharm/configuring-folders-within-a-content-root.html) |
| Intérpretes | [Configure a Python interpreter](https://www.jetbrains.com/help/pycharm/configuring-python-interpreter.html) · [Configure a virtualenv environment](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html) |
| Compatibilidad | [Supported languages](https://www.jetbrains.com/help/pycharm/supported-languages.html) |
| Apertura | [Open, reopen, and close projects](https://www.jetbrains.com/help/pycharm/open-projects.html) · [Project security](https://www.jetbrains.com/help/pycharm/project-security.html) |
| Ejecución | [Run/debug configurations](https://www.jetbrains.com/help/pycharm/run-debug-configuration.html) · [Python configuration parameters](https://www.jetbrains.com/help/pycharm/run-debug-configuration-python.html) |
| Git y GitHub | [Set up a Git repository](https://www.jetbrains.com/help/pycharm/set-up-a-git-repository.html) · [Manage projects hosted on GitHub](https://www.jetbrains.com/help/pycharm/manage-projects-hosted-on-github.html) |
| Dependencias | [Install packages](https://www.jetbrains.com/help/pycharm/installing-uninstalling-and-upgrading-packages.html) · [Use requirements.txt](https://www.jetbrains.com/help/pycharm/managing-dependencies.html) |
| Python 3.14 | [venv — Creation of virtual environments](https://docs.python.org/3.14/library/venv.html) |
| Archivos ignorados | [Git — gitignore](https://git-scm.com/docs/gitignore) |

Las imágenes y marcas pertenecen a **JetBrains y sus respectivos titulares**. Se identifican sus fuentes originales; esta guía no atribuye a esas imágenes una licencia libre ni implica que JetBrains haya elaborado o avalado el material didáctico.
