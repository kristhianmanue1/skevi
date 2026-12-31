# ADR-054: comandos y opciones nuevos en inglés, y ayuda en todo programa

Estado: aceptado por instrucción humana, 2026-12-31. Implementado en el
estándar §3.1 y §7 y en la guía `04` §2 y §4 (corpus/v14). Precisa
[ADR-015](ADR-015-convencion-idioma.md) y
[ADR-029](ADR-029-eleccion-de-idioma-humano.md); no los sustituye.

## Contexto

ADR-015 enumera variables, funciones, clases, ramas y claves. No nombra los
comandos ni las opciones de un programa de terminal, y cada proyecto lo
resolvía por su cuenta. El corpus tampoco pedía que un programa trajera
ayuda.

Además, la guía `04` §2 pedía «mismos idiomas del proyecto» sin remitir al
estándar: quien leía sólo esa línea podía copiar nombres en español del
código vecino en código nuevo. Se informó de un caso en un proyecto que
adopta Skevi. La guía `04` §4 ya pedía revisar los identificadores nuevos,
pero la lista del estándar §7, previa al PR, no preguntaba por ellos.

## Decisión

1. Los comandos, subcomandos y opciones nuevos se escriben en inglés, como
   los demás identificadores y con las mismas excepciones (ADR-029). Los
   existentes no se renombran ni reciben alias por esta regla.
2. Todo programa de línea de comandos ofrece `--help` en el idioma de su
   interfaz (el que el proyecto declaró, ADR-029), con los comandos y opciones
   que tenga y un ejemplo. Ante un comando desconocido, el error enseña los
   válidos o cómo pedir la ayuda.
3. Un programa existente sin ayuda es deuda, no excepción: se le añade en
   tarea propia, sin romper el diff mínimo de otra. Quien toca ese programa
   por otro motivo anota la deuda y puede cerrar su tarea.
4. Se comprueba al revisar: la guía `04` §4 manda probar `--help` y, si
   tiene comandos, uno inexistente en cada programa creado o cambiado; el §7
   del estándar lo pregunta antes del PR.

«Programa de línea de comandos» es el que una persona o un agente invoca por
su nombre con comandos u opciones. Un hook que otra herramienta lanza y que no
define opciones propias no lo es. Un script desechable no queda exento.

## Evidencia y sus límites

Una prueba corta con un programa inventado comparó las mismas funciones con
nombres en español y en inglés: 39 corridas válidas, dos modelos, seis
encargos por corrida. La tabla cuenta encargos resueltos.

| Caso | Español | Inglés |
|---|---|---|
| Con ayuda | 60 de 60 | 60 de 60 |
| Sin ayuda | 37 de 54 | 18 de 60 |

- **El inglés es convención y decisión humana, no una mejora de
  rendimiento.** Con ayuda empataron; sin ella salió mejor el español.
  ADR-029 ya prohíbe inferir esa mejora.
- **La ayuda tiene un indicio a favor**, no una demostración: un solo
  programa inventado, unas diez corridas por caso y un «sin ayuda» extremo.
- **El entorno estaba en español**, lo que pudo favorecer a ese idioma en la
  comparación sin ayuda.
- **El error que enseña los comandos no se midió.** Es una idea a partir de
  los fallos observados.
- Los datos de la prueba no se publican aquí: desde este repositorio las
  cifras no se pueden reproducir.

## Alternativas descartadas

- Alias en los dos idiomas: más código y pruebas; su efecto no se midió.
- Comandos en el idioma del proyecto: la prueba no lo descarta, pero separa
  los comandos del resto de los identificadores; la decisión humana fue
  mantener una sola convención.
- Un gate que detecte idioma o ayuda: ADR-029 descartó el detector de idioma,
  y la ayuda la comprueba quien revisa ejecutando `--help`.

## Consecuencias

- La ruta de lectura no crece: lo añadido se compensa condensando el estándar
  §3.1 y §3.4 y la guía `04` §2, sin retirar reglas.
- **Deuda propia declarada**, los cuatro scripts del gate: `check_sizes.py`
  ignora `--help` y ejecuta el chequeo; `check_plans.py` lo toma por una ruta;
  `check_reports.py` lo rechaza mostrando su uso, sin ayuda; y
  `check_templates.py` ofrece ayuda sin ejemplo. Corregirlos cambia scripts que
  otros proyectos copian (`gate/vN`): es tarea aparte, todavía sin issue.
- Un adoptante no migra nombres. Sus programas sin ayuda quedan como deuda, y
  decide cuándo saldarla.

Procedencia y razón: instrucción humana del 2026-12-31 de mantener la
convención de comandos en inglés y añadir la ayuda del programa; razón: una
sola convención de nombres y programas que no obliguen a adivinar.
