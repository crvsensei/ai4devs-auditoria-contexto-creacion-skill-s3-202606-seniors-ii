# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario: Cristian Rogelio Velasco Gutiérrez**
- **Fecha de entrega: 21/06/2026**
- **Repo auditado en la Parte A** El repo de ejemplo (FULL-STACK-ADONISJS-MASTER)

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**
Como estoy trabajando en el repositorio del Master (y no conozco el repo) me fue imposible determinar por mi mismo qué es lo que no comprendió bien.

Sin embargo, contrasté las respuestas entre distintos agentes. Luego pedí explícitamente que abriera el método register porque en sus convenciones no mencionó nada sobre el registro de usuarios, y encontré tres convenciones faltantes. A continuación presento los hallazgos de la IA y la explicación en mis propias palabras

1.IA: Semántica HTTP estricta- Yo: por ejemplo, si se quisiera agregar una funcionalidad para borrar usuarios debería generarse usando el método HTTP delete.
2.IA: Registro = login automático - Yo: Supongo que si queremos agregar el envío de un correo para verificar la cuenta tendríamos que eliminar esta convención. Aunque creo que no es grave que no se haya encontrado en un inicio.
3. IA: Controllers por recurso, no por entidad
  No hay un AuthController que lo agrupe todo. En cambio:
  - NewAccountsController → crea cuentas
  - AccessTokensController → crea/revoca tokens
  - ProfilesController → lee el perfil
  - UsersController → lista usuarios
Yo: Lo que entiendo en sentido práctico es que al agregar una nueva funcionalidad, claude va a verificar si esa se puede cubrir utilizando un endpoint existente, o si conviene crear uno nuevo. 

---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).
Entregaré la skill en el repositorio sandbox porque incluye scripts adicionales y un readme

```markdown
---
name:
description:
---

<!-- cuerpo de tu skill -->
```

---

## 3. Diario de decisiones

*Skill creada:* fusion-import-pipeline: permite importar archivos csv a una instancia fusion para procesar datos de forma masiva

*Decisiones de diseño tomadas:*
 - Decisión 1 No tenía los scripts de python creados, así que tomé como punto de partida una especificación en Excel que ya había construido para entregar a un proveedor.
 - Decisión 2 Primero pedí a Chat GPT que me ayudara a construir un spec a partir del excel y fue un fracaso en el que me llevé un par de horas
 - Decisión 3 Luego recordé que este es un curso de SDD con openspec y decidí cambiar de enfoque. 
 - Decisión 4 Construí un repo nuevo, distinto al del ejercicio para generar el skill.
 - Decisión 5 Pedí a cursor que transformara el excel en archivos .md.
 - Decisión 6 Con ayuda de cursor generé dos archivos .md: Uno que especificaba cómo cargar al gestor de contenido de oracle cloud, otro para tomar el archivo y ejecutar la importación.
 - Decisión 7 Usando openspec propose, pedí que generara los artefactos para planificar el desarrollo de la primera integración (Cargar a UCM en fusion)
 - Decisión 8 Allí hice algunas correcciones menores a los archivos generados para indicar que quería que el output se guardara como un archivo latest. El latest contiene una referencia al archivo que contiene el resultado real.  También le pregunté algunas dudas que tenía con sus decisiones tomadas, pero no encontré elementos de acción
 - Decisión 9 Después de guardar las variables de entorno dentro de .env pedí a openspec que ejecutara el plan. Tuvo errores, pero la culpa fue de que escribí mal una variable de entorno. Una vez completado, archivé el anterior.
 - Decisión 10 Después usé openspec propose para trabajar el segundo archivo .md que detalla como ejecutar la importación
 - Decisión 11 Revisé los artefactos generados y no detecté nada digno de cambios. Ejecuté y archivé.
 - Decisión 12 En la tercera iteración de openspec, pedí que crear una orquestación que pudiera convertirse en un skill. inspeccioné los artefactos, y noté que las rutas hacia los pythons seguían fuera de la carpeta de skills, pero decidí dejar el empaquetamiento para una cuarta iteración. Pedí que ejecutara, y archivé los cambios.
 - Decisión 13 Pregunté a la IA si el estándar de skills permitía que los scripts de python se instalaran por separado en /src. Me dijo que si, cuando el skill es para un proyecto. 
 - Decisión 14 Decidí ejecutar una  última iteración de openspec. Pedí que convirtiera el skill generado en uno autocontenido que pudiera instalarse con un simple copy paste.
 - Decisión 15 Al leer los artefactos, noté que ni el design ni el readme mencionaban nada sobre los archivos de salida que genera cada integración. Pedí a cursor que los modificara.
 - Decisión 16 Finalmente, pedí que pusiera una lista explícita de folders y archivos que hay que incruir en el gitignore, y pedí que el skill revisara y ejecutara el gitignore en caso necesario, al llamar el skill por primera vez


*Qué me resultó fácil:*
- Nada. Mi skill era demasiado ambicioso

*Qué me resultó ambiguo o difícil de decidir:*
- Me costó mucho elegir un skill para implementar. Quería que me fuera útil, y llevaba queriendo construir esta orquestación durante meses. También me costó trabajo decidir la mejor manera de implementar el skill; por eso perdí tiempo con chat GPT.


*Tiempo real invertido:*
 - Lectura previa: 15 minutos
 - Iteración en chatgpt: 2 horas
 - Implementación de integración hacia fusion: 6 horas
 - Empaquetamiento y prueba del skill: 1 hora
 Total: 7 horas
*Qué probarías si tuvieras más tiempo:*
- El skill es un MVP, pero falta implementar varias cosas: Monitoreo de trabajo de importación, políticas de reintento en caso de fallo. Ahorita sólo puedo saber si los archivos iniciaron su importación con éxito, pero no se si terminaron exitosamente o en error.

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
- Usé prácticas openspec para revisar las propuestas e iterar sobre el spec, pero la IA hizo el código.

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? Si! Considerando que probé exhaustivamente la integración, y arreglé los problemas de empaquetamiento, no me sorprende que haya funcionado a la primera.
- ¿El resultado fue el que querías?
Si!
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento)