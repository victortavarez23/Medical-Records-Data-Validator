# 🏥 Medical Records Data Validator

This project provides a robust solution for validating the format and content integrity of a list of medical records (dictionaries) in Python. **This validator was developed as part of a guided project**, focusing on defensive programming and data integrity checks using Python's core functionalities and the `re` module.

## Features

- **Structural Validation:** Ensures the main data container is a list or tuple, and all contained items are dictionaries.
- **Key Validation:** Verifies that every record contains the complete set of required keys (`patient_id`, `age`, `gender`, etc.).
- **Granular Data Type and Pattern Validation:** Checks individual fields for correct data type (`int`, `str`, `list`) and specific formats (e.g., age >= 18, `patient_id` matches the required regex pattern).

## How It Works

The validation logic is divided into two main functions:

1.  `validate(data)`: Manages the overall flow and structural checks.
2.  `find_invalid_records(...)`: Uses Python's `isinstance` and the `re` module to check specific data constraints.

## Requirements

- Python 3.x
- `re` module (Standard Python Library)

## Usage

Run the main script to validate the `medical_records` list:

```bash
python your_script_name.py

### 🇪🇸 Spanish Section (Sección en Español)

```markdown
# 🏥 Validador de Datos de Registros Médicos

Este proyecto ofrece una solución robusta para validar la integridad del formato y contenido de una lista de registros médicos (diccionarios) en Python. **Este validador fue desarrollado como parte de un proyecto guiado**, enfocado en la programación defensiva y la comprobación de la integridad de los datos utilizando funcionalidades esenciales de Python y el módulo `re`.

## Características

- **Validación Estructural:** Asegura que el contenedor principal de datos es una lista o tupla, y que todos los elementos contenidos son diccionarios.
- **Validación de Claves:** Verifica que cada registro contenga el conjunto completo de claves requeridas (`patient_id`, `age`, `gender`, etc.).
- **Validación Granular de Tipo y Patrón de Datos:** Comprueba campos individuales para verificar el tipo de dato correcto (`int`, `str`, `list`) y formatos específicos (ej., edad >= 18, `patient_id` coincide con el patrón de regex requerido).

## Cómo Funciona

La lógica de validación se divide en dos funciones principales:

1.  `validate(data)`: Gestiona el flujo general y las comprobaciones estructurales.
2.  `find_invalid_records(...)`: Utiliza `isinstance` de Python y el módulo `re` para comprobar restricciones específicas de datos.

## Requisitos

- Python 3.x
- Módulo `re` (Biblioteca Estándar de Python)

## Uso

Ejecute el script principal para validar la lista `medical_records`:

```bash
python nombre_de_tu_script.py

_________________________________________________________________________________________________________________________

🔬 Desglose Paso a Paso del Validador MédicoEste código define un sistema de validación de dos niveles:validate(data): Verifica la estructura externa (¿Es una lista de diccionarios con las claves correctas?).find_invalid_records(...): Verifica el contenido interno de cada diccionario (¿Los valores son del tipo y formato correctos?).1. Módulo y Datos InicialesPythonimport re
# ...
medical_records = [ ... ]
import re: Importa el módulo de expresiones regulares (Regular Expressions). Este módulo es esencial para buscar y verificar patrones específicos en cadenas de texto, como el formato de un ID.medical_records: Esta es la lista de datos que se va a validar. Es una lista ([]) que contiene diccionarios ({}), donde cada diccionario representa un registro de paciente.2. Función de Validación Granular (find_invalid_records)Esta función se enfoca en verificar que los valores individuales dentro de un registro de paciente cumplan con las reglas de negocio.Pythondef find_invalid_records(
    patient_id, age, gender, diagnosis, medications, last_visit_id
):
# ... (cuerpo de la función)
Definición: La función está diseñada para recibir los valores de un diccionario como argumentos nombrados. Esto es clave para el uso de **dictionary más adelante.constraints Dictionary (Reglas de Validación)Python    constraints = {
        'patient_id': isinstance(patient_id, str) and re.fullmatch(r'p\d+', patient_id, re.IGNORECASE),
        'age': isinstance(age, int) and age >= 18,
        # ... (otras claves) ...
    }
Este diccionario mapea el nombre del campo con el resultado booleano (True/False) de su validación:ClaveLógica de ValidaciónExplicación'patient_id'isinstance(str) and re.fullmatch(...)Debe ser una cadena (str) y coincidir completamente (fullmatch) con el patrón p seguido de uno o más dígitos (\d+). re.IGNORECASE permite la 'P' o 'p'.'age'isinstance(int) and age >= 18Debe ser un entero (int) y tener un valor igual o mayor a 18.'gender'isinstance(str) and gender.lower() in ('male', 'female')Debe ser una cadena cuya versión en minúsculas (.lower()) sea 'male' o 'female'.'diagnosis'isinstance(str) or diagnosis is NoneDebe ser una cadena o puede ser el valor especial de Python None (lo que permite un diagnóstico faltante).'medications'isinstance(list) and all([isinstance(i, str) for i in medications])Debe ser una lista y todos los elementos (all([...])) dentro de esa lista deben ser cadenas.'last_visit_id'isinstance(str) and re.fullmatch(r'v\d+', last_visit_id, re.IGNORECASE)Debe ser una cadena y coincidir completamente con 'v' seguido de uno o más dígitos. re.IGNORECASE permite la 'V' o 'v'.r'' (Raw String)En patrones regex (r'...')El prefijo r (por ejemplo, r'p\d+') crea una cadena cruda, lo cual es una buena práctica para asegurar que el \d se interpreta como un dígito por el módulo re y no por Python.Retorno de la FunciónPython    return [key for key, value in constraints.items() if not value]
Esta es una comprensión de lista muy eficiente.Crea una lista que contiene solo las claves (key) para las cuales el valor de validación (value) fue False (if not value).Si la lista está vacía ([]), el registro es válido. Si contiene claves (ej., ['age', 'gender']), significa que esos campos fallaron la validación.3. Función de Validación Principal (validate)Esta función orquesta todo el proceso, verificando la estructura externa e iterando sobre los datos.3.1. Validación de ContenedorPython    is_sequence = isinstance(data, (list, tuple))

    if not is_sequence:
        print('Invalid format: expected a list or tuple.')
        return False
Verifica si el argumento data es una lista o una tupla.Si no lo es, imprime un error de formato y termina inmediatamente (return False).3.2. Preparación del BuclePython    is_invalid = False
    key_set = set(
        ['patient_id', 'age', 'gender', 'diagnosis', 'medications', 'last_visit_id']
    )
is_invalid: Bandera booleana (inicialmente False) que se activa si se encuentra cualquier error durante el bucle.key_set: Un conjunto (set) de las claves esperadas. Usar conjuntos para esta verificación es mucho más rápido y limpio que usar listas.3.3. Bucle y Comprobaciones EstructuralesPython    for index, dictionary in enumerate(data):
        # 3.3.1. ¿Es un diccionario?
        if not isinstance(dictionary, dict):
            # ... imprimir error ...
            is_invalid = True
            continue 
            
        # 3.3.2. ¿Tiene las claves correctas?
        if set(dictionary.keys()) != key_set:
            # ... imprimir error ...
            is_invalid = True
            continue 
enumerate(data): Permite recorrer los datos obteniendo tanto la posición (index) como el elemento (dictionary).continue: Es esencial. Si el elemento falla la primera o segunda comprobación estructural, continue salta a la siguiente iteración del bucle, previniendo que Python intente procesar datos mal formados, lo que causaría un error.3.4. Llamada a la Validación Granular y ReportePython        invalid_records = find_invalid_records(**dictionary)
        
        for key in invalid_records:
            val = dictionary[key]
            print(f"Unexpected format '{key}: {val}' at position {index}.")
            is_invalid = True
find_invalid_records(**dictionary): Esta es la magia. El operador ** desempaqueta el diccionario del paciente y lo pasa como argumentos a la función granular.Bucle de Reporte: Si invalid_records no está vacío, itera sobre las claves fallidas, obtiene su valor (val = dictionary[key]), imprime un mensaje de error específico y establece is_invalid = True.3.5. Retorno FinalPython    if is_invalid:
        return False
        
    print('Valid format.')
    return True
Si la bandera is_invalid se activó en algún momento del proceso, la función devuelve False.Si el código llega hasta el final sin activar la bandera, se imprime el mensaje de éxito y la función devuelve True.

