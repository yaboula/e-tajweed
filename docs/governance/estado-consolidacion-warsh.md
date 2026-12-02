# Estado de consolidación de e-tajweed

Actualizado el 2 de diciembre de 2026. Alcance: tajwīd de Warsh ʿan Nāfiʿ por ṭarīq al-Azraq.

Las ocho familias tienen una especificación documental, una entrada de regla versionada y un detector. La preparación documental, el cierre técnico, la validación del propietario, la aprobación especializada y la autorización de coloración se registran por separado.

## Estado por familia

| Familia | Versión local | Especificación y entrada | Revisión pendiente |
| --- | --- | --- | --- |
| Qalqalah | 1.0.1 | Preparada. Detector cerrado para avanzar y muestra cotejada por el propietario. | Aprobación especializada final y selección visual. |
| Mīm sākinah | 1.0.1 | Preparada. Revisión técnica independiente y cero indeterminaciones en los dos planes probados. | Cotejo manual del propietario y aprobación especializada. |
| Nūn sākinah y tanwīn | 1.1.1 | Preparada. El expediente registra 141 y 103 salidas indeterminadas para los planes de waṣl y waqf, respectivamente. | Identidad editorial de alif inicial, variante de 68:1 y seguimiento independiente y manual. |
| Idghām general | 1.3.1 | Preparada. La corrección de 65:4 consta en la versión local. | Casos 14:7 y 68:6, preguntas de interacción y revisión manual e independiente de la versión. |
| Hamz | 1.2.3 | Preparada. Cierre técnico en los dos planes completos probados. | Casos fuera del alcance de esos planes y aprobación especializada. |
| Mudūd | 1.1.1 | Preparada. Cero decisiones primarias indeterminadas y cero atributos pendientes en los dos planes probados. | Matriz compuesta para una pausa personalizada y aprobación especializada. |
| Fatḥ/Imālah | 1.1.0 | Preparada tras reauditoría. Cero decisiones primarias indeterminadas en ambos planes. | 15 registros de atributos pendientes, validación manual y aprobación especializada. |
| Tafkhīm/Tarqīq | 1.1.1 | Preparada como punto de control local. Un caso primario en ambos planes. | Evidencia para la lām de 7:176, 125 atributos de extensión visual por plan, cobertura y validación del propietario. |

Los planes completos son lectura continua dentro de cada sura y parada al final de cada aleya. Los recuentos están acotados a esos planes. Las alternativas de lectura documentadas se conservan con sus condiciones.

## Historial local integrado

- `aaf5bc4` conserva el estado de `main` local con Nūn/Tanwīn 1.1.1 y la corrección de Mīm sākinah.
- `922b666` guarda Idghām 1.3.1. `6da03d6` guarda Hamz 1.2.3 y Mudūd 1.1.1. `f97c0d5` guarda Fatḥ/Imālah 1.1.0.
- `a009191` es el punto de control de Tafkhīm/Tarqīq 1.1.0 del 28 de septiembre de 2026.
- `098a19b` reúne las dos líneas de desarrollo. `d95d4fa` conserva exactamente los quince cambios de trabajo de Tafkhīm/Tarqīq 1.1.1. `9e51d85` registra la regeneración reproducible de sus inventarios.

Los identificadores anteriores corresponden a la rama local `codex/consolidacion-warsh-local`. El repositorio público contiene este registro para revisión. El corpus canónico, sus derivados detallados y los materiales privados de referencia permanecen en custodia local mientras se documenta la redistribución.

## Verificación de la integración

- Pasaron la comprobación de TypeScript, la compilación y las 544 pruebas de 50 archivos en el árbol integrado.
- El comando de cobertura salió con error por el umbral global de 100 %. Resultado: 99,58 % de sentencias, 99,62 % de ramas, 100 % de funciones y 99,81 % de líneas.
- El corpus local coincidió con el SHA-256 del manifiesto. El comparador de Tafkhīm/Tarqīq recorrió las 6.214 aleyas por plan y dos ejecuciones produjeron seis artefactos idénticos entre sí. Tres artefactos guardados antes de la interrupción difirieron de la nueva ejecución en campos o anotaciones. Los totales de decisiones se conservaron y el punto de control anterior sigue disponible en Git.

## Condiciones para avanzar a la coloración

Cada revisión debe poder seguirse desde la fuente y la página hasta la regla versionada, su prueba y el resultado sobre el corpus. Las dudas permanecen explícitas. El cierre global requiere comprobar las interacciones, cotejar las muestras pendientes, validar qué letras o signos reciben las marcas y registrar la aprobación del especialista antes de publicar.

El [alcance del producto](product-scope.md) fija las nueve entradas de la paleta. La verificación de la fase actual se registra en este expediente.
