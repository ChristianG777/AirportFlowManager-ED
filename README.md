# Gestión de Flujo Aeroportuario

Materia: Estructura de Datos | Periodo: 2026-2 | Estado: Completado (entrega académica)

## Equipo de trabajo

Confirma los nombres y perfiles de los participantes en el informe del curso antes de publicar créditos adicionales.

## Capturas / Demo

![Vista principal](docs/screenshots/simulacion-aeropuerto.png)

[Ver todas las capturas](docs/screenshots/)

## Funcionalidad

- [x] Distribución de pasajeros entre mostradores. [Commit](https://github.com/ChristianG777/AirportFlowManager-ED/commit/57f531f3ab30d211324c91b5e28ec8a156f73878)
- [x] Registro y procesamiento de equipaje. [Commit](https://github.com/ChristianG777/AirportFlowManager-ED/commit/57f531f3ab30d211324c91b5e28ec8a156f73878)
- [x] Consulta del estado y cierre de mostradores. [Commit](https://github.com/ChristianG777/AirportFlowManager-ED/commit/57f531f3ab30d211324c91b5e28ec8a156f73878)

## Tecnologías

Java

## Ejecución

Con un JDK instalado, compila y ejecuta desde la raíz en PowerShell. Los archivos de entrada y casos de prueba se describen en el PDF del repositorio.

Clona el repositorio antes de ejecutar los pasos anteriores.

```powershell
git clone https://github.com/ChristianG777/AirportFlowManager-ED.git
Set-Location "AirportFlowManager-ED"
```

```powershell
javac -d "$env:TEMP\airportflow-clases" "Proyecto/src/MyClass2.java"
java -cp "$env:TEMP\airportflow-clases" MyClass2
```

## Métricas de Progreso

| Indicador | Valor |
| --- | --- |
| Commits totales en la rama de trabajo | 3, con esta actualización |
| Issues cerrados / PR fusionados | 0 / 0 |
| Cobertura de pruebas | Sin medir |
| Última actualización | 2026-12-09 |

El conteo parte del [historial de main](https://github.com/ChristianG777/AirportFlowManager-ED/commits/71fc79dcec2b85ffd85a5f1f09fdc7f6114b6986).

## Reflexión y Aprendizajes

Las listas basadas en arreglos y las listas enlazadas permiten comparar cómo se recorren y administran pasajeros y equipajes. Un caso de regresión útil sería cerrar un mostrador con elementos pendientes.
