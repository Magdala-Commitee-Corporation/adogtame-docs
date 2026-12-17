# Definición de Hecho

Una historia está **hecha** cuando cumple todo lo siguiente. Es la sección «Lista cuando» de la plantilla de historias de Linear (Probada, PR revisado y fusionado, Mostrada en la demo), con el detalle de cómo se trabaja hoy.

## Código y revisión

- [ ] El código está en el repositorio del servicio (o de la web, la infraestructura o la librería compartida) que corresponde, en una rama `ado-<n>-<slug>`.
- [ ] El PR apunta a `dev`, lo revisó el compañero y está fusionado. El PR enlaza la incidencia de Linear.
- [ ] La integración continua pasó en verde: comprobación de tipos y pruebas; en la web, además, lint y compilación (`build`). Los repositorios que ya adoptaron `adog_CICD.md` exigen el check `CI` (lint, tipos, pruebas unitarias y de integración).
- [ ] La integración continua desplegó el cambio a `dev` sin errores.

## Pruebas y calidad

- [ ] Las pruebas cubren los criterios de aceptación de la historia (Probada).
- [ ] Las pruebas del servicio incluyen sus «Pruebas clave» de `agent/instruments/adog_MS.md` que aplican al cambio.
- [ ] Los errores de la API siguen el contrato de `adog_MS.md` §2.3: código, mensaje en español y el estado HTTP que corresponde.
- [ ] Los textos de la interfaz y los mensajes están en español neutro (tú o forma impersonal, sin voseo).
- [ ] La interfaz se ve y funciona entre 360 y 1920 px de ancho.

## Documentación y cierre

- [ ] El README del repositorio y la lista de endpoints están al día con el cambio.
- [ ] Si el cambio altera una decisión o un contrato, se actualizó la especificación en `adogtame-docs`.
- [ ] La incidencia de Linear pasó a Done con el PR enlazado.
- [ ] La historia se mostró en la demo (Mostrada en la demo).
