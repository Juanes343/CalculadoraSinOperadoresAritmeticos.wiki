# # Documentación del Proyecto - Calculadora sin Operadores Aritméticos

## 1. Requerimientos Funcionales y No Funcionales

### 1.1 Requerimientos Funcionales

- El sistema debe permitir la ejecución de operaciones matemáticas básicas: suma, resta, multiplicación y división.
- El usuario debe poder ingresar dos números enteros como entrada.
- El sistema debe validar que las entradas sean números enteros.
- Se debe proporcionar un mensaje de error cuando la entrada no sea válida.
- La operación seleccionada debe ejecutarse y mostrar el resultado en pantalla.
- Debe permitir múltiples cálculos hasta que el usuario decida salir.
- El usuario puede escribir `"salir"` en cualquier momento para finalizar la ejecución del programa.

### 1.2 Requerimientos No Funcionales

- El sistema debe ejecutarse en un entorno de consola (CLI).
- Debe ser implementado en Python, cumpliendo con las buenas prácticas de programación.
- Se debe permitir la reutilización del código mediante su modularización.
- Debe ser versionado y documentado en GitHub para su control de cambios.
- Se deben realizar pruebas unitarias para validar el correcto funcionamiento de cada operación.

---

## 2. Priorización de Atributos de Calidad

Atributos priorizados:

- **Corrección**: La calculadora debe realizar las operaciones correctamente sin errores.
- **Usabilidad**: La interfaz de usuario debe ser clara y sencilla, permitiendo un uso intuitivo.
- **Mantenibilidad**: El código debe estar bien estructurado y documentado para facilitar su modificación.
- **Reutilización**: Debe ser posible importar los métodos en otros proyectos sin ejecutar automáticamente la calculadora.
- **Fiabilidad**: El sistema debe manejar adecuadamente los errores y evitar fallos críticos.

---

## 3. Definición de ASR’s

Los ASR (**Requerimientos Arquitectónicamente Significativos**) impactan directamente en la estructura del software. En este caso:

- **Modularización** → El código debe estar dividido en funciones independientes y reutilizables.
- **Validación de datos** → Se debe asegurar que las entradas sean válidas antes de procesarlas.
- **Gestión de errores** → La calculadora debe manejar errores como la división por cero o la entrada incorrecta.
- **Portabilidad** → El software debe poder ejecutarse en cualquier sistema con Python instalado.
- **Versionamiento** → Uso de GitHub para controlar los cambios y mejorar la trazabilidad.

---

## 4. Escenarios de Calidad

| Escenario | Descripción | Atributo de Calidad |
|-----------|------------|---------------------|
| **E1** | Un usuario ingresa un número no válido | Usabilidad |
| **E2** | Un usuario intenta dividir por cero | Fiabilidad |
| **E3** | Se realiza una operación y se obtiene el resultado correcto | Corrección |
| **E4** | Se ejecuta la calculadora desde otro archivo sin iniciarla automáticamente | Reutilización |
| **E5** | Se versiona correctamente el código en GitHub | Mantenibilidad |

---

## 5. Justificación de Decisiones Arquitectónicas

- ✅ Uso de funciones separadas para cada operación: Permite la modularidad y reutilización del código.
- ✅ Uso de `if __name__ == "__main__":` para evitar ejecución automática al importar el módulo.
- ✅ Uso de `exit()` en validaciones de entrada: Permite finalizar la calculadora si el usuario lo decide.
- ✅ Manejo de errores en la división: Se evita la división por cero retornando un mensaje de error.
- ✅ Uso de GitHub para versionamiento: Permite un control eficiente del código y facilita la colaboración.

### Uso de Algoritmos Alternativos para las Operaciones

- **Suma**: Se incrementa `a` y se decrementa `b` hasta que `b` sea cero.
- **Resta**: Se decrementa `a` y `b` simultáneamente hasta que `b` sea cero.
- **Multiplicación**: Se usa sumas sucesivas mientras se decrementa `b`.
- **División**: Se usa restas sucesivas mientras `a` sea mayor o igual a `b`, contando las iteraciones.

---

## 6. Uso de GitHub para Versionamiento

- 📌 Se creó un repositorio en GitHub para almacenar el código fuente.
- 📌 Se utilizan ramas (**branches**) para desarrollo y producción.
- 📌 Se documentan los cambios en commits con mensajes descriptivos.
- 📌 Se aplican **pull requests** para la integración de nuevas funcionalidades.

