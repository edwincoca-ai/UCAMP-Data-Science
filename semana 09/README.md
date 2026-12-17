
# Semana 09 — Business Intelligence

**Alumno:** Edwin Antonio Coca Navarro
**Institución:** UCAMP
**Módulo:** Business Intelligence
**Actividad:** Reto semanal 09

---

## 1. Objetivo

Comprender los fundamentos de Business Intelligence y su aplicación en la toma de decisiones empresariales, relacionando los conocimientos adquiridos con la industria aeronáutica.

## 2. ¿Qué entiendes por Inteligencia de Negocios o BI?

Business Intelligence (BI) es el conjunto de herramientas, procesos y metodologías que permiten transformar datos en información útil para la toma de decisiones.

Permite conocer el rendimiento de una organización, detectar tendencias, identificar problemas y comunicar resultados mediante reportes, indicadores y dashboards.

Entre sus herramientas se encuentran Power BI, SQL, Excel y Python.

## 3. Beneficios de Business Intelligence en la industria

- Mejorar la toma de decisiones.
- Optimizar recursos y procesos.
- Reducir costos operativos.
- Automatizar reportes.
- Identificar tendencias y riesgos.
- Evaluar indicadores de rendimiento (KPI).
- Mejorar la productividad y competitividad.

En la industria aeronáutica, BI puede utilizarse para analizar la puntualidad de vuelos, ocupación de aeronaves, tiempos de abordaje, manejo de equipaje y asignación de personal.

## 4. Caso de éxito: Etihad Airways

Etihad Airways implementó Microsoft Power BI con apoyo de IBM para centralizar información financiera y operativa.

La implementación permitió consultar indicadores empresariales, analizar la rentabilidad de rutas y mejorar el acceso a la información.

IBM reportó que el acceso a información pasó de días a minutos y que la elaboración del panel mensual pasó de más de dos semanas a unas horas.

## 5. Aplicación práctica: Aviation Business Intelligence

Como complemento del reto, se desarrolló un ejemplo de dashboard operativo aplicado a la industria aeronáutica.

Los datos utilizados son simulados.

### Indicadores clave de rendimiento (KPI)

| Indicador                | Resultado |
| ------------------------ | --------: |
| Capacidad de la aeronave |       184 |
| Pasajeros a bordo        |       160 |
| Asientos disponibles     |        24 |
| Factor de ocupación     |    86.96% |
| Vuelos analizados        |       100 |
| Vuelos puntuales         |        92 |
| Puntualidad OTP          |       92% |

### Cálculo del factor de ocupación

$$
LF = \frac{160}{184}\times100 = 86.96\%
$$

### Cálculo de puntualidad

$$
OTP = \frac{92}{100}\times100 = 92\%
$$

### Asientos disponibles

$$
184-160=24
$$

## 6. Análisis de ocupación semanal

| Día       | Ocupación |
| ---------- | ---------: |
| Lunes      |        82% |
| Martes     |        75% |
| Miércoles |        79% |
| Jueves     |        86% |
| Viernes    |        94% |
| Sábado    |        96% |
| Domingo    |        91% |

### Visualización de resultados

```mermaid
xychart-beta
    title "Ocupación semanal simulada"
    x-axis [Lun, Mar, Mie, Jue, Vie, Sab, Dom]
    y-axis "Ocupación (%)" 0 --> 100
    bar [82, 75, 79, 86, 94, 96, 91]
```

## 7. Tipos de analítica

| Tipo         | Pregunta                | Aplicación aeronáutica      |
| ------------ | ----------------------- | ----------------------------- |
| Descriptiva  | ¿Qué sucedió?        | Analizar vuelos retrasados    |
| Diagnóstica | ¿Por qué sucedió?    | Investigar causas de retrasos |
| Predictiva   | ¿Qué podría suceder? | Estimar demanda de pasajeros  |
| Prescriptiva | ¿Qué debemos hacer?   | Optimizar recursos y personal |

## 8. Interpretación de resultados

El sábado presenta la mayor ocupación, con un 96%, mientras que el martes registra la menor, con un 75%.

Estos indicadores permitirían investigar el comportamiento de la demanda y evaluar posibles ajustes de capacidad y asignación de personal.

La puntualidad del 92% indica que ocho de cada cien vuelos no cumplieron el criterio de puntualidad establecido para este ejemplo.

## 9. Conclusión

Business Intelligence permite transformar datos operativos en información estratégica para mejorar la toma de decisiones.

Su aplicación en la industria aeronáutica puede contribuir a optimizar recursos, mejorar la eficiencia operativa y evaluar el rendimiento empresarial.

Este ejercicio relaciona los conocimientos adquiridos durante el curso con mi experiencia profesional en aviación.

## 10. Documento del proyecto

[Consultar reto completo en PDF](./Reto_Semana_09_Business_Intelligence.pdf)

## 11. Referencia bibliográfica

IBM. Etihad: Vuelo a la nube para transformar la eficiencia operativa.

https://www.ibm.com/mx-es/case-studies/etihad-airways
