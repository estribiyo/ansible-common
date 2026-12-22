# MEMORY.md — ansible-common

## Rol
Colección de roles Ansible `common` para configuración base de sistemas Linux (Debian/Ubuntu).

## Alcance
- **Localization:** locale, timezone, keymap, console-setup, fontface.
- **Sistema:** hostname, aliases, mountpoints, paquetes básicos, console.
- **Contrato `meta/config.yml`:** `common_locale`, `common_timezone`, `common_keymap`, `common_fontface`, `common_disks`.
- **NO incluye:** networking, firewall, DNS, NTP, usuarios, hardening.

## SPECs
- **SPEC 001** — `verificada`: Corregir copia de keymaps con `with_fileglob` → migración a `copy` con `remote_src: true`. Criterios de aceptación cumplidos y validados por supervisor-agent.

## Repositorios
- **Forgejo canónico:** `ansible/common` (git.javierpais.es)
- **Remote local:** `estribiyo/ansible-common` — 404 (no accesible)
- **Remote origin:** `ansible-common` (configurar según corresponda)

## Pendientes
- Configurar remote origin correcto si `estribiyo/ansible-common` no es el destino.
- Revisar si hay issues abiertas en Forgejo sin SPEC asociada.
