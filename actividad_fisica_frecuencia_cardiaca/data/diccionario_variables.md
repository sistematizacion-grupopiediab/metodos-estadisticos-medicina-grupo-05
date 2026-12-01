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
