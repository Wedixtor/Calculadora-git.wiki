# Guía de Instalación
## Objetivo
Proporcionar instrucciones claras para instalar y configurar el proyecto Calculadora Básica desarrollado en Python. Esta guía cubre los requisitos previos, los pasos detallados para la instalación y la configuración del entorno de desarrollo.

## Requisitos Previos
Antes de comenzar la instalación, asegúrate de tener lo siguiente:

Python: Asegúrate de tener Python 3.6 o superior instalado en tu sistema. Puedes descargarlo desde [python.org](https://www.python.org/downloads/).
Pip: La herramienta de gestión de paquetes de Python, pip, debería estar instalada. Generalmente, se instala automáticamente con Python.

## Pasos para la Instalación
### 1. Clonar el Repositorio
Clona el repositorio del proyecto desde GitHub usando el siguiente comando:
git clone https://github.com/Wedixtor/Calculadora-git

### 2. Navegar al Directorio del Proyecto
Accede al directorio del proyecto clonado:
cd Calculadora-git

### 3. Crear un Entorno Virtual (Opcional pero Recomendado)
Crear un entorno virtual ayuda a gestionar las dependencias del proyecto de manera aislada. Para crear un entorno virtual, ejecuta:
python -m venv venv


Activa el entorno virtual:
En Windows: venv\Scripts\activate
En macOS/Linux: source venv/bin/activate

### 4. Instalar Dependencias
Instala las dependencias necesarias para el proyecto usando el archivo requirements.txt:
pip install -r requirements.txt

### 5. Configurar el Entorno de Desarrollo
Si el proyecto requiere archivos de configuración adicionales, asegúrate de crear y configurar el archivo .env con las variables necesarias. Consulta la documentación del proyecto o el archivo .env.example si está disponible para saber qué variables de entorno son necesarias.

### 6. Ejecutar el Proyecto
Para ejecutar el proyecto y verificar que todo está funcionando correctamente, usa el siguiente comando:
python main.py


## Instalación en Diferentes Sistemas Operativos
En Windows
- Pre-requisitos: Instala [Python](https://www.python.org/downloads/) y [Git](https://git-scm.com/downloads) si aún no están instalados.
- Pasos de Instalación: Sigue los pasos descritos anteriormente para clonar el repositorio, crear el entorno virtual (opcional), instalar dependencias y ejecutar el proyecto.

En macOS
- Pre-requisitos: Instala [Homebrew](https://brew.sh/) y luego usa Homebrew para instalar Python si aún no está instalado (brew install python).
- Pasos de Instalación: Sigue los pasos mencionados anteriormente. Usa la terminal para ejecutar los comandos.

En Linux
- Pre-requisitos: Asegúrate de tener Python y Git instalados. Puedes instalar Python usando el gestor de paquetes de tu distribución, por ejemplo, sudo apt-get install python3 en Ubuntu.
- Pasos de Instalación: Ejecuta los comandos en la terminal como se describe para los sistemas operativos en general.

## Problemas Comunes y Soluciones
- Error al instalar dependencias: Verifica que el archivo requirements.txt esté presente y contenga las versiones correctas de las dependencias. Asegúrate de estar en el entorno virtual si lo estás utilizando.
- Problemas con el entorno virtual: Asegúrate de haber activado el entorno virtual antes de instalar dependencias o ejecutar el proyecto.