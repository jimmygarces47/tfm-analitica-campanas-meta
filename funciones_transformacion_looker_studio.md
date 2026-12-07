# Funciones de transformación del dashboard (Looker Studio)

Las transformaciones del proyecto se realizan en Looker Studio mediante **campos calculados**. No hay scripts de extracción ni de limpieza: los datos llegan ya estructurados a Google Sheets mediante una conexión API.

## Fuentes de datos (Google Sheets)
| Fuente | Hoja | Contenido |
|---|---|---|
| Tableros de control - Hoja 1 | `Hoja 1` | Una fila por día, plataforma y campaña |
| Tableros de control - Demografia_Pauta | `Demografia_Pauta` | Una fila por día, campaña, rango de edad y sexo |

## Configuración de campos de la fuente
| Campo | Tipo | Agregación predeterminada |
|---|---|---|
| Fecha | Fecha | Ninguna |
| Plataforma, ID_Campaña, Nombre_Campaña, Estado_Campaña, Edad, Sexo | Texto | Ninguna |
| Impresiones, Alcance, Clics, Clientes_Potenciales, Conversiones, Leads | Número | Total (suma) |
| Gasto | Moneda (COP) | Total (suma) |

## Campos calculados

### Fuente Hoja 1
**CTR** (tipo Porcentaje): proporción de impresiones que generan un clic.
```
SUM(Clics) / SUM(Impresiones)
```

**CPC** (tipo Moneda COP): coste medio por clic.
```
SUM(Gasto) / SUM(Clics)
```

**CPL** (tipo Moneda COP): coste por cliente potencial. Devuelve vacío si no hay clientes potenciales.
```
CASE WHEN SUM(Clientes_Potenciales)=0 THEN NULL ELSE SUM(Gasto)/SUM(Clientes_Potenciales) END
```

**Proyecto** (tipo Texto): proyecto inmobiliario deducido del nombre de la campaña.
```
REGEXP_EXTRACT(Nombre_Campaña, "^[A-Z]+_(.+?)(?:_|$)")
```

### Fuente Demografia_Pauta
**CPL_edad** (tipo Moneda COP): coste por cliente potencial por rango de edad y sexo.
```
CASE WHEN SUM(Leads)=0 THEN NULL ELSE SUM(Gasto)/SUM(Leads) END
```

## Criterios de cálculo
- Las razones (CTR, CPC, CPL) se calculan sobre sumas y no como promedio de razones diarias.
- El alcance se suma entre días y campañas aunque no es aditivo: se presenta como suma de valores diarios.
- El CPL queda vacío cuando el denominador es cero para evitar divisiones entre cero.

## Dónde se usa cada campo
| Campo | Páginas y gráficos |
|---|---|
| CTR | Página 1 (tarjeta); Página 2 (tabla y tendencia por plataforma) |
| CPC | Disponible para tablas y análisis |
| CPL | Página 1 (tarjeta); Página 2 (tabla con escala de color y barras por campaña) |
| Proyecto | Página 1 (barras de inversión por proyecto) |
| CPL_edad | Página 3 (CPL por rango de edad) |

## Controles
Intervalo de fechas (campo Fecha), Plataforma, Estado_Campaña y Nombre_Campaña en las páginas 1 y 2; intervalo de fechas, Nombre_Campaña, Edad y Sexo en la página 3.
