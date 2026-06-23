#Bitacora de depuracion

## Datos del estudiante

- Nombre: Ana
- Grupo: jornada noche 
- Fecha: 22/06/2026
- Trabajo individual o pareja: Individual
- Integrante 2, si aplica: —

## Tabla de errores encontrados

| No. | Error encontrado | Tipo de error | Archivo y linea aproximada | Como lo detecte | Correccion aplicada | Prueba realizada | Estado final |
|---:|---|---|---|---|---|---|---|
| 1 | Variable `responsable` no definida | Referencia | js/app.js línea ~15 | Consola mostró ReferenceError | Declaré la variable con `let responsable = ...` | Registré un responsable válido | Corregido |
| 2 | Condición `if (cantidad = 0)` | Lógico / sintaxis | js/app.js línea ~32 | Consola y lectura de código | Cambié a `if (cantidad === 0)` | Ingresé cantidad 0 y mostró error | Corregido |
| 3 | Función `resetTable()` inexistente | Evento | js/app.js línea ~60 | Botón limpiar no respondía | Creé función `limpiarTabla()` y la llamé | Probé botón limpiar y funcionó | Corregido |
| 4 | Clasificación incorrecta de cantidades | Lógico / flujo | js/app.js línea ~45 | Tabla mostraba clasificación errónea | Ajusté condiciones `if` para rangos correctos | Registré cantidades bajas, medias y altas | Corregido |
| 5 | Promedio no calculado | Flujo | js/app.js línea ~80 | Resumen mostraba NaN | Inicialicé acumuladores y sumas correctamente | Registré varios productos y promedio correcto | Corregido |
| 6 | Botón de datos de ejemplo no cargaba | Evento | js/app.js línea ~95 | Botón no hacía nada | Vinculé función `cargarEjemplo()` al botón | Probé botón y cargó datos | Corregido |

## Reflexion tecnica

1. Cual fue el error mas dificil de identificar y por que?  
Respuesta: El cálculo del promedio, porque no era un error de sintaxis sino de lógica. La consola no mostraba fallo, pero el resultado era NaN.

2. Que utilidad tuvo la consola del navegador?  
Respuesta: Fue clave para detectar errores de referencia y sintaxis. Me mostró exactamente qué variable o función estaba fallando.

3. Que aprendiste sobre el control de flujos en JavaScript?  
Respuesta: Que las condiciones deben estar bien escritas y probadas paso a paso. Un `=` en lugar de `===` cambia totalmente el resultado.

4. Que buenas practicas aplicarias en tu proximo proyecto?  
Respuesta: Probar cada función por separado, usar nombres claros para variables, revisar la consola siempre y documentar cada corrección.
