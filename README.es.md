[English](README.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Français](README.fr.md)

# Sunshine OS — Desarrollo, pruebas y auditoría

Este repositorio contiene artefactos de pruebas de desarrollo de Sunshine OS: informes de auditoría,
resultados de pruebas en VM en vivo, registros, capturas de pantalla, ideas de pruebas y el prototipo del
**Sunshine Evolution Engine**.

Los cambios de código se publican en sus propios repositorios:
- `tak0dan/SunshineOS` — compilación del SO, herramientas y fuente de configuración
- `tak0dan/sunshineos-site` — sitio web (incluida la galería de versiones)

## Contenido

- `reports/source-audit.md` — auditoría de solo lectura del código fuente del repositorio del SO y del sitio (hallazgos con evidencia archivo:línea).
- `reports/live-test-plan.md` — plan de verificación paso a paso en una VM en vivo y resultados.
- `reports/update-hang-investigation.md` — por qué `sunshine-update` parece colgarse en «Apps you chose» y por qué no se entregó la nueva animación.
- `reports/evolution-engine-breakfix-cycle.md` — 11 ciclos reales de fallo y corrección encontrados por las pruebas y la VM en vivo, cada uno con una prueba de regresión.
- `evolution-engine/` — motor de migración de estado deseado que converge tanto el Sunshine OS antiguo como Arch puro al Sunshine OS actual con una sola implementación.
- `logs/download/` — registros de descarga de ISO (curl + aria2).
- `evidence/screenshots/` — capturas de GRUB, arranque, SDDM, la aplicación Welcome y el terminal de la VM de auditoría.

## ISO de pruebas de publicación continua

`iso-rolling/` compone una ISO de Sunshine OS en Docker a partir de las fuentes de desarrollo más recientes y prueba su arranque en QEMU. El canal de pruebas estable es
`docker/` en el repositorio de SunshineOS.

## Sunshine Evolution Engine

Se ejecuta desde `evolution-engine/`:

```
python3 -m unittest discover -s tests -v   # 317 tests
python3 src/engine.py --root fixtures/clean-arch --plan
python3 src/engine.py --root / --check
python3 src/engine.py --root / --apply --dry-run \
  --state-root /tmp/eve-state --decide desktop-profile=hyprland
```

Cinco principios, documentados en `evolution-engine/docs/ARCHITECTURE.md`:

1. **Convergencia al estado deseado** — la máquina se compara con un objetivo declarativo; solo se aplica la diferencia.
2. **Descubrimiento de capacidades** — los hechos se observan con una confianza explícita, y una confianza baja nunca autoriza trabajo destructivo.
3. **Componentes evolutivos** — cada componente declara su esquema, ciclo de vida y dependencias y se planifica de forma independiente.
4. **Planes de transformación declarativos** — operaciones tipadas forman un DAG de dependencias con puntos de control y marcadores de idempotencia.
5. **Preservación del Arch upstream** — los paquetes ajenos y la configuración del usuario nunca se sustituyen en silencio.

Documentación adicional: `docs/SECURITY.md` (modelo de confianza/privilegios/amenazas) y
`docs/TESTING.md` (fixtures y estrategia de pruebas).

Resultado actual: los tres fixtures y la VM en vivo completan una ejecución de prueba completa
con cero operaciones fallidas. Véase `reports/evolution-engine-breakfix-cycle.md`.

## VM de auditoría

- Nombre: `SunshineOS-Audit`, interfaz gráfica visible en VirtualBox.
- ISO: `SunshineOS_13.4.7.1.6_Release_2026-11-19.iso`, SHA-256 `fca813a623eada74a2f15ff5295082c87eae37fd014016c1c6f90bd01d453a97`.
- Control: NAT SSH `127.0.0.1:2222`, VNC `127.0.0.1:5901` (contraseña en el README en inglés), TCP serie `55123`, guest control de VirtualBox.
- Credenciales: usuario `sunshine`, contraseña en el README en inglés (también para sudo). Guest control debe ejecutarse como `sunshine`; el inicio de sesión de `root` en guest control no está disponible.
- Ejemplo de guest control:

```
VBoxManage guestcontrol SunshineOS-Audit run --username sunshine --password PASSWORD \
  --exe /bin/bash -- -c 'echo PASSWORD | sudo -S -p "" pacman -Q | wc -l'
```

- Las herramientas se entregan mediante una publicación firmada a través de `sunshine-toolsync`; enviar solo el código fuente no actualiza las herramientas instaladas. Versión de las herramientas instaladas al final de este ciclo: `2026.11.20.4`.
