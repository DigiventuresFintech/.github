<!-- Si tenes dudas sobre como armar un PR o Commits, acá podes revisar los guidelines 

https://github.com/DigiventuresFintech/engineering-guidelines

-->




<!-- Reemplaza XXXX con el link correspondiente -->

## Ticket: [Link de Jira](https://digiventures.atlassian.net/browse/XXX-XXXX)

<!-- Proporciona una descripción clara y concisa de los cambios introducidos en este PR.
     Inclui el contexto necesario para que los reviewers entiendan el problema y la solución. -->

## 📋 Descripción

Este ticket tiene como objetivo:

<!--
## 🎯 Convención para el título del PR

El título del PR debe seguir el formato: [emoji] [Tipo] | Descripción breve

Tipos disponibles:
- 🐛 FIX | Corrección que soluciona un issue
- ✨ FEAT | Nueva funcionalidad
- 💥 BREAKING CHANGE | Cambio que puede romper funcionalidad existente
- 🔥 HOTFIX | Corrección urgente en producción
- 📝 DOCS | Solo cambios en documentación
- 🎨 STYLE | Formateo, punto y coma, etc; sin cambios en la lógica
- ♻️ REFACTOR | Mejora del código sin cambiar funcionalidad
- ⚡ PERF | Mejora de rendimiento
- ✅ TEST | Agregar o corregir tests
- 🔧 CHORE | Cambios en build, herramientas o dependencias

Ejemplos:
- ✨ FEAT | Agregar autenticación con OAuth2
- 🐛 FIX | Corregir cálculo de intereses en préstamos
- 🚑️ HOTFIX |  Solucionar error crítico en procesamiento de pagos
-->

## 📸 Evidencia

<!-- Agrega screenshots o videos que demuestren visualmente los cambios.
     Para cambios no visuales, incluí logs, métricas o cualquier otra evidencia relevante. -->

### 📖 Declaro fervientemente que:

- [ ] Probé mi código (test manual)
- [ ] Corrí la build del proyecto y compiló correctamente
- [ ] Revisé todos los archivos modificados

### 🚀 Despliegue:

<!-- Agrega chequeos adicionales que consideres necesarios según el tipo de cambio -->

- [ ] Requiere actualizar la Base de Datos
- [ ] Requiere actualizar variables de entorno
- [ ] Requiere coordinación con otros equipos

## 🔄 Estrategia de Merge

<!-- Instrucciones sobre cómo hacer el merge de este PR -->

- [ ] Es desarrollo hacia QA o Hotfix -> **Squash and Merge**
- [ ] Es deploy o backport -> **Merge commit**
