# La Producción Agrícola en el Desarrollo Productivo del Departamento de La Paz (1998 – 2023)

Repositorio oficial de replicabilidad computacional correspondiente al **Anexo A** de la Tesis de Grado (Mención: Desarrollo Productivo), Carrera de Economía — Universidad Mayor de San Andrés (UMSA).

**Autor:** Kevin Cristhian Barrientos Carrasco  
**Tutor:** Mg. David Sánchez Heredia  
**Relatora:** M.Sc. Karina Susana Apaza Coca  

---

## Ejecutar directamente en Google Colab
Para reproducir los gráficos, pruebas estadísticas y estimaciones sin instalar Python en su equipo, abra el cuaderno interactivo en el siguiente enlace:

👉 `[https://colab.research.google.com/github/TU_USUARIO/tesis-produccion-agricola-lapaz/blob/main/NOMBRE_DE_TU_ARCHIVO.ipynb](https://colab.research.google.com/drive/1WRznfbIvkQEhGrIvRtjOPkA-gu0uFEGB?usp=sharing)`

---

## Contenido del Repositorio
* `MODELO_TESIS.ipynb`: Cuaderno de Google Colab con el protocolo econométrico completo.
* `modelo_tesis.py`: Script maestro en lenguaje Python 3.
* `datos.csv`: Serie histórica consolidada (1998–2024; $N = 27$ observaciones) con las variables `PIB_NO_AGR`, `REND_TOTAL`, `SUP_TOTAL` e `INV_PUBLICA` (Fuentes: INE, MDRyT y UDAPE).

## Protocolo Econométrico Ejecutado
1. **Análisis de Estacionariedad:** Visualización en niveles y Test de Raíz Unitaria Dickey-Fuller Aumentada (ADF) en niveles y primeras diferencias logarítmicas ($\Delta \ln$).
2. **Diagnóstico Pre-Estimación:** Contraste de Causalidad en el sentido de Granger (rezagos 1 y 2) y matriz de correlación lineal cruzada.
3. **Estimación y Diagnóstico Post-Estimación:** Regresión lineal múltiple doble logarítmica en primeras diferencias mediante MCO con errores estándar robustos HAC (Newey-West), pruebas de especificación (Ramsey RESET), multicolinealidad (VIF), heterocedasticidad (Breusch-Pagan y White), autocorrelación (Durbin-Watson, Breusch-Godfrey y Ljung-Box), normalidad (Jarque-Bera y Shapiro-Wilk) y estabilidad estructural (CUSUM).
