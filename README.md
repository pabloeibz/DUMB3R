# DUMB3R

Un IDE de escritorio para programar LEGO MINDSTORMS EV3 en Basic Plus, con interfaz modernizada y temas personalizables.

DUMB3R es una versión fanmade de Clev3r (https://clev3r.ru) (basada en el código fuente de Clev3r 1.7.0.0). Mantiene el editor, el compilador y el intérprete de Basic Plus (.bp, una variante ampliada de EV3 Basic) y renueva la interfaz, la conexión con el ladrillo y las herramientas de diagnóstico.

⚠️ Estado: beta. El proyecto se ha desarrollado y revisado sin acceso a un EV3 físico durante todas las fases. Algunas funciones (Bluetooth, Port View, batería) están pendientes de validación con hardware real. Consulta Estado y limitaciones.

Características
Apariencia
14 temas agrupados en tres familias:
Claros: Light, Solarized Light, Mint, Lavender.
Oscuros: Dark, Midnight, Monokai, Nord, Dracula.
Alto contraste: Dark y Light inspirados en VS Code y en Arduino IDE, además de las paletas Graphite y Paper.
Galería de temas en una ventana independiente, con una miniatura real de cada tema (editor, sintaxis, selección, pestañas y barra de estado). Un clic lo aplica al instante.
Seis colores de acento (azul, violeta, verde, naranja, rosa y cian) para los temas que no fijan el suyo.
El tema afecta a todo: interfaz, editor, ayuda, lista de ficheros del ladrillo y menú de autocompletado (Intellisense), incluidos sus colores y su barra de desplazamiento.
Contornos marcados al pasar el ratón o seleccionar en los temas de alto contraste, al estilo VS Code.
Los colores de sintaxis personalizados por el usuario se conservan.
Conexión con el EV3
Soporte para USB, Bluetooth y Wi‑Fi.
El selector de conexión muestra solo dispositivos EV3, con su nombre.
Indicador de batería (voltaje, porcentaje y un icono que se vacía según el nivel) que pasa a amarillo al 30 % o menos. Sin ladrillo conectado muestra --.-- V · -- %.
Port View en vivo: sensores 1‑4 y motores A‑D con el dispositivo detectado y su valor. Con un clic puedes cambiar el modo de un sensor o poner a cero el contador de un motor.
Ayuda y navegación
Panel de ayuda con buscador en vivo y botones de expandir / contraer todo.
Panel Brick para explorar, descargar y subir ficheros del ladrillo, con hover y selección acordes al tema.
Requisitos
Windows 10 u 11.
.NET Framework 4.8.
Para compilar: Visual Studio 2019 o 2022 con la carga de trabajo Desarrollo de escritorio con .NET.
Un LEGO MINDSTORMS EV3 (para conectarte y ejecutar programas).
Compilación
Clona el repositorio.
Si descargas un .zip, desbloquéalo antes de extraerlo (clic derecho → Propiedades → Desbloquear) o ejecuta en PowerShell:
powershell
Get-ChildItem -Path . -Recurse | Unblock-File

Si no, Visual Studio no procesará los archivos .resx (error MSB3821). 2. Abre Clever.sln. 3. Elige la configuración Release y la plataforma Any CPU. 4. Selecciona Clever como proyecto de inicio y usa Compilar → Recompilar solución. 5. Ejecuta Clever.exe desde la carpeta de salida.

El proyecto auxiliar InterpreterConsole apunta a .NET Core 3.1, que ya no tiene soporte. Genera solo una advertencia y no es necesario para ejecutar la aplicación gráfica.

Uso rápido
Abre DUMB3R y escribe tu programa en Basic Plus.
Pulsa Appearance para abrir la galería de temas.
Conecta el EV3 desde la pestaña Brick y elige tu ladrillo en el selector.
Compila y ejecuta; usa el Port View para comprobar sensores y motores en tiempo real.
Estado y limitaciones
Esta versión no se ha probado con un EV3 físico. Están pendientes de validar: detección Bluetooth, lectura de batería, Port View y su convivencia con un programa en ejecución.
La detección de EV3 por Bluetooth es heurística (dirección LEGO 00:16:53, clase de dispositivo "robot" o nombre que contiene "EV3").
El menú de autocompletado sustituye la barra de desplazamiento nativa por un indicador temático; no se puede arrastrar con el ratón.
Si encuentras fallos, abre un issue indicando versión de Windows, tipo de conexión y, si hay, el mensaje de error completo.
Créditos

DUMB3R es un proyecto de aficionado, sin ninguna afiliación con LEGO® ni con los autores originales.

Clev3r original: iCheh (RoboMaks), código; op[ti]mum, pruebas; ATOMo, diseño de la GUI. Sitio del proyecto: https://clev3r.ru.
EV3 Basic, de c0pperdragon, base del lenguaje.
ScintillaNET, de Jacob Slusser, motor del editor de código.

LEGO® y MINDSTORMS® son marcas registradas del Grupo LEGO.

Licencia

DUMB3R se distribuye bajo la GNU General Public License v3.0, la misma licencia que el proyecto original Clev3r, del que deriva.

En la práctica, esto significa que puedes usar, estudiar, modificar y redistribuir el programa, siempre que:

conserves los avisos de copyright y de licencia de Clev3r y de este proyecto;
indiques claramente los cambios que hagas;
distribuyas cualquier versión derivada bajo la misma licencia (GPL-3.0) y con su código fuente disponible.

Los componentes de terceros (EV3 Basic y ScintillaNET) conservan sus propias licencias; consúltalas en sus repositorios.

LEGO® y MINDSTORMS® son marcas registradas del Grupo LEGO, que no patrocina ni respalda este proyecto.
