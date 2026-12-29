# Convenciones de desarrollo — AppCitasMedicas

## 1. Objetivo

Este documento establece las convenciones que deben seguirse al desarrollar nuevas funcionalidades, corregir errores o modificar código existente en AppCitasMedicas.

El objetivo es mantener un código consistente, legible y fácil de mantener, evitando complejidad innecesaria.

**Principio general:** preferir la solución más sencilla que resuelva correctamente el problema.

Estas convenciones están orientadas al MVP. No introducir arquitecturas, patrones o dependencias adicionales sin una necesidad concreta.

## 2. Nomenclatura

- Utilizar `PascalCase` para clases, métodos y propiedades.
- Utilizar `camelCase` para variables locales y parámetros.
- Utilizar el prefijo `I` para interfaces.
- Escribir los identificadores del código en inglés.
- Utilizar nombres descriptivos y evitar abreviaciones difíciles de entender.
- Mantener la nomenclatura existente cuando se trabaje sobre código ya implementado, salvo que exista una razón para modificarla.

## 3. Organización del proyecto

Organizar el código por módulos de negocio:

- `MedicalCatalog`: médicos y especialidades.
- `Scheduling`: horarios, disponibilidad y bloqueos.
- `Appointments`: reservaciones de citas.

Cada módulo puede contener las siguientes carpetas cuando sean necesarias:

- `Controllers`
- `Models`
- `Services`
- `ViewModels`
- `Views`

Reglas:

- Mantener juntas las funcionalidades relacionadas con un mismo módulo.
- Colocar los elementos compartidos fuera de los módulos únicamente cuando realmente sean compartidos.
- Evitar crear carpetas, clases o abstracciones sin una necesidad concreta.
- Respetar la estructura existente antes de proponer reorganizaciones.

## 4. Responsabilidades

Mantener separadas las responsabilidades principales:

### Controllers

- Recibir solicitudes HTTP.
- Validar las entradas recibidas.
- Invocar los servicios correspondientes.
- Devolver vistas o respuestas HTTP.
- Evitar implementar reglas de negocio.
- Evitar acceder directamente a `DbContext`.

### Services

- Contener las reglas y operaciones de negocio.
- Coordinar las operaciones necesarias para completar una funcionalidad.
- Validar las condiciones de negocio.
- Comunicarse con otros módulos mediante los servicios que estos expongan.

### Models

- Representar las entidades y relaciones del dominio.
- Mantener las propiedades y restricciones correspondientes a los datos que representan.

### ViewModels

- Representar los datos necesarios para las vistas.
- Evitar utilizar directamente entidades de persistencia como modelos de entrada de formularios cuando no sea apropiado.

## 5. Comunicación entre módulos

- Evitar que un módulo modifique directamente las entidades internas de otro módulo.
- Cuando un módulo necesite una operación de otro, utilizar el servicio correspondiente.
- Evitar dependencias entre controladores de distintos módulos.
- No crear capas de comunicación adicionales si una llamada directa a un servicio es suficiente.
- Mantener las reglas de negocio dentro del módulo responsable de ellas.

## 6. Servicios e inyección de dependencias

- Utilizar inyección de dependencias para administrar los servicios.
- Utilizar el sufijo `Async` en los métodos asíncronos.
- Preferir operaciones asíncronas para el acceso a base de datos y otras operaciones de entrada/salida.
- No crear interfaces para todos los servicios automáticamente.
- Crear interfaces cuando exista una necesidad real de desacoplamiento, múltiples implementaciones o un contrato entre módulos que lo justifique.
- Evitar servicios que únicamente deleguen llamadas sin aportar responsabilidad o comportamiento.

## 7. Base de datos y Entity Framework Core

- Utilizar nombres de entidades y propiedades en `PascalCase`.
- Utilizar `Id` como identificador principal.
- Utilizar `{Entity}Id` para las claves foráneas.
- Gestionar los cambios del esquema mediante migraciones de Entity Framework Core.
- Utilizar `AsNoTracking()` en consultas de solo lectura cuando corresponda.
- Definir relaciones, restricciones e índices mediante la configuración de Entity Framework Core.
- Evitar consultas innecesarias y problemas de rendimiento como N+1.
- No duplicar información que pueda calcularse de forma confiable a partir de los datos existentes, salvo que exista una justificación.

### Integridad de las reservaciones

La prevención de reservaciones duplicadas debe garantizarse tanto en la lógica de negocio como en la base de datos.

- Verificar la disponibilidad antes de confirmar una reservación.
- Volver a validar la disponibilidad durante la confirmación.
- Utilizar restricciones e índices únicos en la base de datos para evitar reservaciones duplicadas.
- Manejar los conflictos de concurrencia mostrando un mensaje claro al usuario.
- No confiar únicamente en la validación realizada antes de guardar los datos.

## 8. Manejo de errores

- Validar siempre los datos recibidos en el servidor.
- Utilizar mensajes claros para errores de validación y reglas de negocio.
- No utilizar excepciones para controlar situaciones normales.
- Registrar errores inesperados mediante `ILogger`.
- Evitar mostrar detalles técnicos de excepciones al usuario.
- Manejar explícitamente los conflictos de negocio que puedan ocurrir durante una operación.

Ejemplo: si un horario deja de estar disponible mientras el paciente confirma su reservación, informar que debe seleccionar otro horario.

## 9. Pruebas

Utilizar xUnit para las pruebas automatizadas.

Priorizar las pruebas de las reglas de negocio importantes:

- Cálculo de disponibilidad.
- Confirmación de reservaciones.
- Prevención de reservaciones duplicadas.
- Validación de datos.
- Control de acceso administrativo.

Reglas:

- Crear pruebas unitarias para la lógica de negocio que lo amerite.
- Crear pruebas de integración para operaciones que dependan de la base de datos o de la configuración de seguridad.
- Probar las restricciones de concurrencia utilizando SQL Server o una alternativa que reproduzca su comportamiento real.
- No considerar EF Core InMemory como sustituto de una prueba real de restricciones e índices de SQL Server.

## 10. Git y GitHub

Utilizar mensajes de commit descriptivos. Preferentemente, seguir Conventional Commits.

Ejemplos:

- `feat: add doctor catalog`
- `feat: implement appointment booking`
- `fix: prevent duplicate appointments`
- `test: add availability service tests`
- `refactor: simplify scheduling logic`
- `docs: update development conventions`

Reglas:

- Utilizar ramas para funcionalidades o correcciones cuando el trabajo lo requiera.
- Los Pull Requests deben describir el cambio realizado.
- Relacionar los Pull Requests con su Issue correspondiente cuando exista.
- Antes de integrar cambios, verificar que el proyecto compile y que las pruebas relevantes pasen.

No es obligatorio utilizar un flujo de ramas específico.

## 11. Configuración y seguridad

- No guardar contraseñas, cadenas de conexión sensibles ni secretos en el repositorio.
- Utilizar configuración externa para los valores sensibles.
- Utilizar inyección de dependencias para administrar los servicios.
- Proteger las operaciones administrativas mediante autenticación y autorización.
- No confiar únicamente en las validaciones del navegador.
- Validar los permisos del usuario en el servidor antes de ejecutar operaciones protegidas.

## 12. Criterios generales de implementación

Al desarrollar nuevas funcionalidades:

- Revisar primero el código existente y reutilizar las soluciones que ya funcionan.
- Evitar duplicar lógica.
- No introducir abstracciones anticipándose a necesidades futuras.
- No agregar dependencias o tecnologías sin una justificación clara.
- Evitar modificar código ajeno a la funcionalidad solicitada.
- Mantener los cambios acotados al objetivo de la tarea.
- Considerar los posibles efectos sobre las funcionalidades existentes.
- Mantener el código legible y fácil de modificar.

### Evitar introducir sin justificación

- Microservicios.
- CQRS.
- MediatR.
- Repository Pattern personalizado.
- Unit of Work personalizado.
- Capas adicionales de arquitectura.
- Interfaces para todas las clases.
- Sistemas de eventos complejos.
- Tecnologías de infraestructura que no sean necesarias para el MVP.

## 13. Instrucciones para herramientas de IA (Codex)

Al generar o modificar código para AppCitasMedicas:

1. Leer este documento antes de implementar una funcionalidad.
2. Revisar la estructura y los patrones existentes en el proyecto.
3. Respetar las convenciones y decisiones arquitectónicas existentes.
4. No introducir patrones, dependencias o tecnologías adicionales sin justificación.
5. Mantener los cambios enfocados en el Issue o requerimiento solicitado.
6. Implementar las validaciones necesarias tanto en el servidor como en la lógica de negocio.
7. Considerar la integridad de los datos y los posibles escenarios de concurrencia.
8. Agregar o modificar pruebas cuando se afecten reglas de negocio importantes.
9. No modificar funcionalidades existentes que no estén relacionadas con el requerimiento.
10. Informar cualquier supuesto, limitación o decisión técnica relevante.

Si una instrucción del requerimiento contradice una convención de este documento, señalar la contradicción antes de tomar una decisión que afecte la arquitectura o el comportamiento del sistema.

## 14. Principio rector

La prioridad del proyecto es entregar un MVP funcional, confiable y fácil de mantener.

No implementar complejidad por anticipado. Introducir mejoras arquitectónicas únicamente cuando una necesidad real del proyecto las justifique.