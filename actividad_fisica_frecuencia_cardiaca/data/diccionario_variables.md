# Diccionario de variables

## Población y muestra
**Población:** adultos de 18 a 60 años.
**Muestra:** 120 participantes, generados mediante datos simulados.
**Origen de los datos:** simulación en R (semilla 2026), sin datos de pacientes reales.

## Variables

| Variable | Descripción | Tipo | Escala o unidad | Valores |
|---|---|---|---|---|
| id | Identificador del participante | Cualitativa | Código | 1 a 120 |
| edad | Edad del participante | Cuantitativa discreta | Años | 18 a 60 |
| sexo | Sexo del participante | Cualitativa nominal | Categorías | Femenino, Masculino |
| imc | Índice de masa corporal | Cuantitativa continua | kg/m² | Valor numérico |
| minutos_semana | Minutos de actividad física por semana | Cuantitativa continua | Minutos | 0 o más |
| nivel_actividad | Nivel de actividad física | Cualitativa ordinal | Categorías | Bajo (menos de 60 min), Moderado (60 a 149 min), Alto (150 min o más) |
| fc_reposo | Frecuencia cardiaca en reposo | Cuantitativa discreta | Latidos por minuto | Valor numérico |
| categoria_fc | Categoría de frecuencia cardiaca | Cualitativa ordinal | Categorías | Baja (menos de 65), Intermedia (65 a 79), Elevada (80 o más) |

Los puntos de corte de nivel_actividad y categoria_fc son operativos para este ejercicio.

## Bases complementarias
Todas se relacionan con `datos_simulados.csv` mediante la variable `id`.

### habitos_vida.csv
| Variable | Descripción | Tipo | Escala o unidad |
|---|---|---|---|
| id | Identificador del participante | Cualitativa | Código |
| tabaquismo | Condición de fumador | Cualitativa nominal | No fumador, Exfumador, Fumador |
| horas_sueno | Horas de sueño por noche | Cuantitativa continua | Horas |
| tipo_actividad | Tipo de actividad física | Cualitativa nominal | Ninguna, Aeróbica, Fuerza, Mixta |

### mediciones_clinicas.csv
| Variable | Descripción | Tipo | Escala o unidad |
|---|---|---|---|
| id | Identificador del participante | Cualitativa | Código |
| talla_m | Talla | Cuantitativa continua | Metros |
| peso_kg | Peso | Cuantitativa continua | Kilogramos |
| pas | Presión arterial sistólica | Cuantitativa discreta | mmHg |
| pad | Presión arterial diastólica | Cuantitativa discreta | mmHg |

### fc_esfuerzo.csv
| Variable | Descripción | Tipo | Escala o unidad |
|---|---|---|---|
| id | Identificador del participante | Cualitativa | Código |
| fc_maxima | FC máxima estimada (220 menos la edad) | Cuantitativa discreta | Latidos por minuto |
| fc_esfuerzo | FC durante el esfuerzo | Cuantitativa discreta | Latidos por minuto |
| fc_recuperacion_1min | FC al minuto de recuperación | Cuantitativa discreta | Latidos por minuto |
