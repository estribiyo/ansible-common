# Corregir copia de keymaps con with_fileglob evaluado en el controlador

| Campo | Valor |
| --- | --- |
| Estado | `verificada` |
| Prioridad | Alta |
| Componente | localization / ansible roles |
| Aprobación | Validado por el usuario |

## Contexto
Issues abiertas #1 y #2 de `ansible/common`, idénticas/duplicadas. En `tasks/localization.yml`, la tarea "Copy keymaps from extracted directory to /usr/share/keymaps" usa `with_fileglob` sobre `{{ kbd_extract_dir }}/data/keymaps/*`; Ansible evalúa el glob en el controlador, avisa `Unable to find '/tmp/kbd-2.7-rc1/data/keymaps' in expected paths`, se salta la copia y los keymaps no se instalan (evidencia en `provision.log`).

## Requisitos Funcionales (FR)
- Eliminar el glob evaluado en el controlador (`with_fileglob`).
- Copiar el árbol remoto `{{ kbd_extract_dir }}/data/keymaps/` a `/usr/share/keymaps/` usando el módulo `copy` con `remote_src: true`.
- Preservar owner/group `root` y mode `0755`.
- Mantener la condición `not keymaps_stat.stat.exists`, idempotencia y respeto a `ansible_check_mode`.
- Indicar que las issues #1 y #2 son duplicadas; se tratan conjuntamente.

## Criterios de Aceptación (AC)
- [x] Ejecución sin warning de fileglob ni error de rutas en el controlador.
- [x] Copia efectiva del árbol de keymaps al destino remoto.
- [x] Segunda ejecución idempotente (`changed=0`).
- [x] El modo check (`ansible_check_mode`) no modifica el sistema.

## Change History
- **2026-12-22** — Javier: Creación de SPEC en estado `revisada` tras borrador aprobado para implementar.
- **2026-12-22** — Javier: implementado fix (syntax-check OK, eliminación de `with_fileglob`, uso de `copy` con `remote_src`, idéntica prueba funcional: primera ejecución CHANGED, segunda SUCCESS, modo check protegido por `not ansible_check_mode`).
- **2026-12-22** — Javier: verificada tras conformidad de supervisor-agent.
