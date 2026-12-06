# Terminal Cuantitativa — Sistema Módulo VI

Proyecto académico de análisis técnico y backtesting desarrollado en Python
para el Módulo VI del Diplomado en Finanzas Bursátiles Cuantitativas con Python.

Permite visualizar información de mercado, calcular indicadores técnicos
y comparar estrategias Long-Only contra Buy & Hold.

## Aplicación y repositorio

- Aplicación: https://sistemamodulo6-jq4mobkcd3fyxyka9hxhs9.streamlit.app/
- Repositorio: https://github.com/carlossm23/SISTEMAMODULO6

## Funcionalidades

La aplicación incluye tres pestañas:

1. **Análisis Gráfico:** precios, medias móviles, Bandas de Bollinger,
   Parabolic SAR y paneles de volumen y osciladores.
2. **Desglose Técnico:** lecturas de indicadores y posiciones actuales
   de las estrategias individuales y conjuntas.
3. **Evaluación y Backtesting:** comparación de una estrategia seleccionada
   contra Buy & Hold, con evolución del capital y métricas de desempeño.

Incluye ocho familias de indicadores:

- Medias móviles simples y exponenciales (SMA/EMA).
- Bandas de Bollinger.
- Oscilador estocástico.
- On-Balance Volume (OBV).
- MACD.
- ADX e indicadores direccionales (+DI y −DI).
- RSI.
- Parabolic SAR.

Se implementan 24 estrategias individuales y 3 estrategias conjuntas.

## Activos y parámetros

La cesta configurada contiene:

AAPL, MSFT, NVDA, AMZN, META, TSLA, BTC-USD y AMXB.MX.

La aplicación permite seleccionar horizontes de 6 meses, 1 año, 2 años
y 4 años, y modificar parámetros de los indicadores desde la barra lateral.

Los precios se utilizan en la moneda de cotización del instrumento.
No se realiza conversión cambiaria. AMXB.MX cotiza en MXN.

## Organización del proyecto

| Archivo o carpeta | Responsabilidad |
|---|---|
| `app.py` | Interfaz de Streamlit, descarga interactiva y visualizaciones. |
| `src/indicators.py` | Cálculo de indicadores técnicos. |
| `src/strategies.py` | Reglas de entrada, salida y construcción de posiciones. |
| `src/backtester.py` | Rendimientos, curvas de capital y métricas. |
| `src/scanner.py` | Escaneo de la cesta y generación de archivos de resultados. |
| `.github/workflows/scanner.yml` | Configuración de ejecución automática del escáner. |
| `data/latest_market_scan.json` | Resultado del último escaneo guardado. |
| `data/signals_log.csv` | Registro acumulado de resultados del escáner. |
| `requirements.txt` | Dependencias y versiones mínimas. |
| `.gitignore` | Exclusión de entornos virtuales y archivos temporales. |

## Instalación local en Windows

Ejecutar en Símbolo del sistema:

```cmd
git clone https://github.com/carlossm23/SISTEMAMODULO6.git
cd SISTEMAMODULO6
python -m venv venv
venv\Scripts\activate.bat
python -m pip install -r requirements.txt
```

Si el repositorio ya está descargado, comenzar desde el comando `cd`
en su ubicación correspondiente.

El workflow utiliza Python 3.10. Las dependencias principales son
pandas, NumPy, yfinance, Streamlit y Plotly.

## Ejecución

Generar o actualizar los archivos del escáner:

```cmd
python src\scanner.py
```

Iniciar la aplicación:

```cmd
python -m streamlit run app.py
```

Abrir en el navegador la dirección local que indique Streamlit.
Mantener la terminal abierta mientras se utiliza la aplicación.
Para detenerla, presionar Ctrl + C.

## Flujo de datos

Existen dos rutas de procesamiento:

- **Escáner:** descarga seis meses de información mediante yfinance,
  calcula indicadores con parámetros predeterminados y guarda resultados
  en JSON y CSV.
- **Aplicación interactiva:** descarga el horizonte seleccionado,
  calcula indicadores con los parámetros de la barra lateral y genera
  posiciones y resultados del backtest.

Los indicadores superiores de la primera pestaña provienen del JSON
del escáner. No se recalculan al modificar los parámetros interactivos.

La lectura del JSON tiene una caché de una hora. La descarga interactiva
también utiliza caché, sin un tiempo de expiración explícito.

## Estrategias y metodología de backtesting

Las reglas generan señales de compra, venta o neutralidad.
Cuando corresponde, se utiliza propagación hacia adelante (`ffill`)
para mantener la posición hasta una nueva señal.

El sistema es Long-Only:

- `1`: exposición al activo.
- `0`: efectivo, sin exposición al activo.
- Las señales de venta `−1` se convierten en posición `0`.
  No se simulan posiciones cortas.

El rendimiento diario del mercado se calcula mediante la variación
porcentual del cierre. El rendimiento de cada estrategia utiliza
la posición del día anterior:

`rendimiento_estrategia[t] = posicion[t-1] × rendimiento_mercado[t]`

El desplazamiento `shift(1)` evita aplicar la señal del cierre actual
al rendimiento que ya ocurrió durante ese mismo día.

Las curvas de capital se construyen mediante capitalización compuesta,
con base inicial de 1.

Se calculan:

- Retorno total.
- Volatilidad anualizada.
- Máximo drawdown, expresado como porcentaje no positivo.
- Ratio de Sharpe.

La anualización utiliza 252 observaciones por año y el Sharpe supone
una tasa libre de riesgo igual a cero.

La interfaz compara una estrategia contra Buy & Hold por selección.
Para analizar dos estrategias, repetir la evaluación conservando
el mismo activo, horizonte y parámetros.

## Mandato global del escáner

El mandato global no es una votación entre todos los indicadores.

Si el ancho actual de las Bandas de Bollinger es inferior al percentil 20
de la muestra procesada, muestra `ALERTA: VOLATILIDAD`.
En otro caso, utiliza el diagnóstico de las EMA de 20 y 50 periodos.

Las estrategias conjuntas del backtesting constituyen reglas separadas
de este mandato.

## Automatización

El workflow está configurado para ejecutarse de lunes a viernes
a las 22:00 UTC. También permite ejecución manual mediante
`workflow_dispatch` desde GitHub Actions.

Instala las dependencias, ejecuta el escáner e intenta guardar
los cambios de JSON y CSV mediante un commit y un push.

Su funcionamiento debe verificarse en la pestaña Actions.
La escritura de resultados requiere permisos de escritura
sobre el contenido del repositorio.

## Limitaciones

- No se descuentan comisiones, spreads ni slippage.
- No se simulan restricciones de liquidez ni ejecución intradía.
- El efectivo tiene rendimiento cero.
- Se utiliza una anualización de 252 días incluso para BTC-USD.
- No se implementa una separación automática entre entrenamiento
  y validación fuera de muestra.
- La selección de estrategias y parámetros puede generar sobreajuste.
- Las filas incompletas se eliminan después de calcular los indicadores:
  el periodo efectivo del backtest puede ser menor al solicitado.
- No se descarga un periodo adicional exclusivo para calentamiento.
- Las estrategias basadas en cruces comienzan sin exposición hasta
  que aparece una señal en la muestra evaluada.
- Los resultados dependen de la disponibilidad y calidad de los datos
  obtenidos mediante yfinance.
- El campo `Cierre_USD` del JSON tiene un nombre heredado:
  no implica conversión a dólares y debe corregirse para activos en MXN.
- Los resultados históricos no garantizan resultados futuros.

## Autor

Carlos Salas — usuario de GitHub: carlossm23.