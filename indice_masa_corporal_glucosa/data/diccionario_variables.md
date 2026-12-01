# Diccionario de variables

## Población y muestra
**Población:** adultos de 18 a 60 años.
**Muestra:** 200 participantes, generados mediante datos simulados.
**Origen de los datos:** simulación en R (semillas 2028 y 2029), sin datos de pacientes reales.
Todas las bases se relacionan mediante la variable `id`.

## datos_simulados.csv

| Variable | Descripción | Tipo | Escala o unidad |
|---|---|---|---|
| id | Identificador del participante | Cualitativa | Código |
| edad | Edad | Cuantitativa discreta | Años |
| sexo | Sexo | Cualitativa nominal | Femenino, Masculino |
| talla_m | Talla | Cuantitativa continua | Metros |
| imc | Índice de masa corporal | Cuantitativa continua | kg/m² |
| peso_kg | Peso | Cuantitativa continua | Kilogramos |
| glucosa_ayunas | Glucosa en ayunas | Cuantitativa discreta | mg/dL |
| categoria_imc | Clasificación del IMC | Cualitativa ordinal | Bajo peso (menos de 18,5), Normal (18,5 a 24,9), Sobrepeso (25 a 29,9), Obesidad (30 o más) |
| categoria_glucemia | Clasificación de la glucemia en ayunas | Cualitativa ordinal | Normal (menos de 100), Prediabetes (100 a 125), Diabetes (126 o más) |

## habitos_vida.csv

| Variable | Descripción | Tipo | Escala o unidad |
|---|---|---|---|
| id | Identificador del participante | Cualitativa | Código |
| actividad_fisica_min | Actividad física semanal | Cuantitativa continua | Minutos |
| tabaquismo | Condición de fumador | Cualitativa nominal | No fumador, Exfumador, Fumador |
| horas_sueno | Horas de sueño por noche | Cuantitativa continua | Horas |

## laboratorio.csv

| Variable | Descripción | Tipo | Escala o unidad |
|---|---|---|---|
| id | Identificador del participante | Cualitativa | Código |
| hba1c | Hemoglobina glicosilada | Cuantitativa continua | Porcentaje |
| colesterol_total | Colesterol total | Cuantitativa discreta | mg/dL |
| trigliceridos | Triglicéridos | Cuantitativa discreta | mg/dL |

## antecedentes.csv

| Variable | Descripción | Tipo | Escala o unidad |
|---|---|---|---|
| id | Identificador del participante | Cualitativa | Código |
| antecedente_familiar_dm | Antecedente familiar de diabetes mellitus | Cualitativa nominal | No, Sí |
| hipertension | Diagnóstico de hipertensión arterial | Cualitativa nominal | No, Sí |
