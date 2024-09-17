# Preguntas Frecuentes (FAQ)
## 1. ¿Cómo instalar el proyecto?
Para instalar el proyecto, sigue estos pasos:

- Clona el repositorio usando el comando git clone https://github.com/Wedixtor/Calculadora-git.git.
- Navega al directorio del proyecto con cd Calculadora-git.
- (Opcional) Crea un entorno virtual con python -m venv venv y actívalo.
- Instala las dependencias necesarias usando pip install -r requirements.txt.
- Ejecuta el proyecto con python main.py.

## 2. ¿Cómo se utilizan las funciones de la calculadora?
Cada función realiza una operación matemática básica:

- Suma: Suma(value1, value2) suma dos valores.
- Resta: subtraction(value1, value2) resta el segundo valor del primero.
- Multiplicación: multiplier(value1, value2) multiplica dos valores.
- División: dividedanger(value1, value2) divide el primer valor entre el segundo, manejando la división por cero.

## 3. ¿Qué hacer si el programa muestra un error al ejecutar?
Aquí algunos pasos para solucionar errores comunes:

- Error de Importación: Asegúrate de haber instalado todas las dependencias necesarias. Revisa requirements.txt y vuelve a ejecutar pip install -r requirements.txt.
- Error en el Código: Verifica que no haya errores de sintaxis o problemas en el código. Revisa los mensajes de error proporcionados en la consola para identificar el problema específico.

## 4. ¿Cómo manejar errores de división por cero?
La función dividedanger maneja la división por cero devolviendo un mensaje de error en lugar de intentar la división. Asegúrate de que el divisor no sea cero antes de llamar a la función.