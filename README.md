# Proyecto: Alexa Skill de Tasas Binance (USDT a VES)

Este proyecto contiene el código fuente en Python para desplegar una skill de Alexa que consulta la tasa de cambio real y actualizada de Tether (USDT) a Bolívares Venezolanos (VES).

## Estructura del Proyecto

* **`lambda/`**: Contiene el código de backend en Python para AWS Lambda.
    * `requirements.txt`: Dependencias de Python requeridas (`ask-sdk-core`, `requests`).
    * `lambda_function.py`: Lógica principal de la skill e intenciones verbales.
* **`models/`**: Contiene los modelos de interacción de Alexa (Intents y utterances).
    * `es-ES.json`: El modelo de datos en español, que contiene frases como `"a cómo está el dólar"`.

## Sobre la API de Binance y P2P

> **Importante:** Binance dispone de una API de Spot, sin embargo, es frecuente que las operaciones en Venezuela se coticen principalmente bajo el esquema de Binance **P2P**. Como la API oficial pública de P2P está protegida y suele ser difícil de integrar sin autenticación o scraping, el código en `lambda_function.py` tiene un mecanismo de *fallback* para obtener la tasa usando el API de `yadio.io` (que promedia el VES en Binance P2P) como respaldo.

## Cómo implementar esta Skill

1. Desde tu cuenta de [Amazon Developer Console](https://developer.amazon.com/alexa/console/ask), crea una nueva skill.
2. Ingresa al apartado **Interaction Model > JSON Editor** y pega el contenido de `models/es-ES.json`. Construye (Build) el modelo.
3. Puedes hacer deploy del backend dirigiéndote a la pestaña **Code**:
   - Asegúrate de seleccionar o crear tu backend como **Alexa-Hosted (Python)**.
   - Reemplaza el contenido del archivo `lambda_function.py` por el de nuestra carpeta `lambda/`.
   - Modifica `requirements.txt` con las dependencias incluidas en nuestro archivo.
   - Presiona **Deploy**.
4. Finaliza probando la skill en la pestaña **Test** o desde tu altavoz Echo con la frase de invocación: *"Alexa, abre tasas de binance"* o *"Alexa, pregúntale a tasas de binance cuál es la tasa de hoy"*.
