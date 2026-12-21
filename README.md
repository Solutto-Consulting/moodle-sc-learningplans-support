# Solutto Learning Plans for Moodle

## Upgrading Moodle 4.5 to 5.3

Solutto Learning Plans **1.3.1** for Moodle 5.3 includes manager and Dashboard block build `2026121801`. We tested Moodle 4.5.17 with manager 1.2.3 and block 1.2.1 upgrading to Moodle 5.3.2. The older 5.3 pair (1.2.2 and 1.2.0) cannot upgrade that 4.5 installation.

**If you use the Compliance Cycles connector**, install **Compliance Cycles 2.0.1** before or alongside Learning Plans 1.3.1. If Learning Plans 1.3.1 is already installed with Compliance Cycles 2.0.0, update only Compliance Cycles. After a manager version change, [review each linked programme](https://github.com/Solutto-Consulting/moodle-slcycles-support/blob/main/docs/en.md#linked-programme), check its requirements and roster, run the simulation and confirm the revision before restarting cron.

1. Get **both 1.3.1 installers** before starting. If either is missing, email info@soluttoconsulting.com with the product name and the email used at checkout. Keep purchase information out of public issues.
2. Rehearse on a copy. Follow [Moodle’s upgrade guide](https://docs.moodle.org/503/en/Upgrading). Pause cron, enable maintenance mode and back up the database, code and moodledata together.
3. Replace both plugin directories in the 5.3 code tree before running the upgrade. The manager goes in `public/local/sc_learningplans` and the block in `public/blocks/sc_learningplans`. Do not uninstall either plugin. For a fresh install, install the manager first.
4. Check plans, courses, roles and progress. Check the Dashboard as a learner after leaving maintenance mode. To roll back, restore the full backup.

## Actualizar Moodle de 4.5 a 5.3

Solutto Learning Plans **1.3.1** para Moodle 5.3 incluye el gestor y el bloque del Área personal, ambos con versión interna `2026121801`. Probamos el paso de Moodle 4.5.17 con gestor 1.2.3 y bloque 1.2.1 a Moodle 5.3.2. Los paquetes anteriores de 5.3 (1.2.2 y 1.2.0) no sirven para esa migración.

**Si usas el conector de Compliance Cycles**, instala **Compliance Cycles 2.0.1** antes de Learning Plans 1.3.1 o en la misma actualización. Si ya tienes Learning Plans 1.3.1 con Compliance Cycles 2.0.0, actualiza solo Compliance Cycles. Cuando cambie la versión del gestor, [revisa cada programa vinculado](https://github.com/Solutto-Consulting/moodle-slcycles-support/blob/main/docs/es.md#programa-vinculado), comprueba sus requisitos y participantes, simula los cambios y confirma la revisión antes de reanudar el cron.

1. Consigue **los dos instaladores 1.3.1** antes de comenzar. Si te falta alguno, escribe a info@soluttoconsulting.com con el nombre del producto y el correo de compra. Evita publicar datos del pedido en una incidencia.
2. Ensaya en una copia. Sigue la [guía de actualización de Moodle](https://docs.moodle.org/503/en/Upgrading). Pausa cron, activa el mantenimiento y respalda juntos la base de datos, el código y moodledata.
3. Sustituye los dos directorios en el código de Moodle 5.3 antes de ejecutar la actualización. El gestor va en `public/local/sc_learningplans` y el bloque en `public/blocks/sc_learningplans`. No desinstales los plugins. En un sitio nuevo, instala primero el gestor.
4. Comprueba planes, cursos, roles y avance. Al salir de mantenimiento, revisa el Área personal como alumno. Para volver atrás, restaura la copia completa.

## Report an issue

Use this tracker for the Learning Plans manager and the learner Dashboard block. Search existing issues first. To report a defect, include your Moodle and plugin versions, the component affected, steps to reproduce the problem, what you expected and what happened. Use a fictional learner and course in examples. You can also suggest improvements. [Browse or open an issue](https://github.com/Solutto-Consulting/moodle-sc-learningplans-support/issues) · [Watch the English introduction](https://www.youtube.com/watch?v=x7f8tWzDpkI)

Issues are public. Keep personal data, credentials, site backups and private logs out of reports and screenshots. For security concerns or a case involving private information, email info@soluttoconsulting.com with a brief description so we can arrange a suitable way to share details.

## Comunicar una incidencia

Este registro cubre el gestor de planes y el bloque del Área personal del alumno. Busca primero si alguien ya comunicó el problema. Para informar de un defecto, indica las versiones de Moodle y del plugin, el componente afectado, los pasos para reproducirlo, el resultado esperado y lo que ocurrió. Usa un alumno y un curso ficticios en los ejemplos. También puedes proponer mejoras. [Consultar o abrir una incidencia](https://github.com/Solutto-Consulting/moodle-sc-learningplans-support/issues) · [Ver la presentación en español](https://www.youtube.com/watch?v=FO9RmPd9yMY)

Las incidencias son públicas. Omite datos personales, credenciales, copias de seguridad y registros privados en los informes y las capturas. Si el problema es de seguridad o implica información privada, envía una breve descripción a info@soluttoconsulting.com para acordar cómo compartir los detalles.

Development, documentation and review / Desarrollo, documentación y revisión  
Solutto Consulting LLC · Gilson Rincón <gilson.rincon@soluttoconsulting.com>
