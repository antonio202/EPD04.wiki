# Casos de Prueba con TestNG para Verificar si un Valor es un Número Entero

En este repositorio, hemos implementado pruebas unitarias utilizando TestNG para verificar si un valor es un número entero (integer) correctamente. Los siguientes casos de prueba describen los escenarios que evaluamos y los resultados esperados.

## Caso de Prueba 1: Valor Entero Válido

### Descripción
Este caso de prueba verifica si un valor válido se considera un número entero.

#### Pasos
1. Proporcionar un valor válido que sea un número entero, por ejemplo, "42".
2. Ejecutar la prueba.

#### Resultado Esperado
- La prueba debe pasar exitosamente, indicando que el valor proporcionado es un número entero válido.

## Caso de Prueba 2: Valor No Entero

### Descripción
Este caso de prueba verifica si un valor que no es un número entero se reconoce correctamente.

#### Pasos
1. Proporcionar un valor que no sea un número entero, como "3.14" (número decimal).
2. Ejecutar la prueba.

#### Resultado Esperado
- La prueba debe fallar, indicando que el valor proporcionado no es un número entero.

Estos casos de prueba ayudan a asegurar que la función "isInteger" (o similar) se comporte según lo esperado, identificando adecuadamente si un valor es un número entero o no. Si deseas ver más detalles sobre la implementación de estas pruebas en el código fuente, consulta los archivos relacionados en el repositorio.
