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
código vecino en código nuevo. Se informó de un caso en un proyecto que adopta
Skevi. La guía `04` §4 ya pedía revisar los identificadores nuevos, pero la lista del
estándar §7, previa al PR, no preguntaba por ellos.

## Decisión

1. Los comandos y las opciones nuevos se escriben en inglés, como los demás
   identificadores. Los existentes no se renombran ni reciben alias por esta
   regla.
2. Todo programa de línea de comandos ofrece `--help` en el idioma del
   proyecto (el de su interfaz, si se declararon varios: ADR-029), con las
   órdenes y opciones que tenga y un ejemplo. Ante una orden desconocida, el
   error enseña las válidas o cómo pedir la ayuda.
3. La guía `04` §2 y §4 y la lista del estándar §7 lo recuerdan al escribir
   y al revisar.

## Evidencia y sus límites

Una prueba corta con un programa inventado comparó las mismas funciones con
nombres en español y en inglés: 39 corridas válidas, dos modelos, seis
encargos por corrida.

| Caso | Español | Inglés |
|---|---|---|
| Con ayuda | 60 de 60 | 60 de 60 |
| Sin ayuda | 37 de 54 | 18 de 60 |

- **El inglés es convención y decisión humana, no una mejora de
  rendimiento.** Con ayuda empataron; sin ella salió mejor el español.
  ADR-029 ya prohíbe inferir esa mejora.
- **La ayuda tiene un indicio a favor**, no una demostración: todo el entorno
  de la prueba estaba en español y «sin ayuda» era un caso extremo.
- **El error que enseña las órdenes no se midió.** Es una idea a partir de
  los fallos observados.
- Los datos de la prueba no se publican aquí: desde este repositorio las
  cifras no se pueden reproducir.

## Alternativas descartadas

- Alias en los dos idiomas: más código y pruebas, sin mejora medida.
- Comandos en el idioma del proyecto: la prueba no lo descarta, pero separa
  los comandos del resto de los identificadores; la decisión humana fue
  mantener una sola convención.
- Un gate que detecte idioma o ayuda: ADR-029 descartó el detector de idioma,
  y la ayuda la comprueba quien revisa ejecutando `--help`.

## Consecuencias

- La ruta de lectura no crece: lo añadido se compensa condensando el estándar
  §3.1 y §3.4, sin retirar reglas.
- **Deuda propia declarada:** `check_sizes.py`, `check_plans.py` y
  `check_reports.py` aún no ofrecen `--help`. Añadirla cambia scripts que
  otros proyectos copian (`gate/vN`): es una tarea aparte, no incluida aquí.
- Un adoptante no tiene que migrar nada en cuanto a nombres; la ayuda se
  añade a los programas que ya tenga cuando el proyecto lo decida.

Procedencia y razón: instrucción humana del 2026-12-31 de mantener la
convención de comandos en inglés y añadir la ayuda del programa; razón: una
sola convención de nombres y programas que no obliguen a adivinar.
