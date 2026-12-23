# MEMORY.md — ansible-common

## Rol
Colección de roles Ansible `common` para configuración base de sistemas Linux (Debian/Ubuntu).

## Alcance
- **Localization:** locale, timezone, keymap, console-setup, fontface.
- **Sistema:** hostname, aliases, mountpoints, paquetes básicos, console.
- **Contrato `meta/config.yml`:** `common_locale`, `common_timezone`, `common_keymap`, `common_fontface`, `common_disks`, `common_hostname`.
- **NO incluye:** networking, firewall, DNS, NTP, usuarios, hardening.

## SPECs
- **SPEC 001** — `verificada`: Corregir copia de keymaps con `with_fileglob` → migración a `copy` con `remote_src: true`. Criterios de aceptación cumplidos y validados por supervisor-agent.

## Repositorios
- **Forgejo canónico:** `ansible/common` (git.javierpais.es)
- **Remote local:** `estribiyo/ansible-common` — 404 (no accesible)
- **Remote origin:** `ansible-common` (configurar según corresponda)

## Pendientes
- **Sistema:** Issue #3 corregida — hostname usa `common_hostname` con fallback `inventory_hostname`, sincroniza `/etc/hosts` (127.0.1.1) y verifica hostname/resolución.
- Configurar remote origin correcto si `estribiyo/ansible-common` no es el destino.
- Revisar si hay issues abiertas en Forgejo sin SPEC asociada.
