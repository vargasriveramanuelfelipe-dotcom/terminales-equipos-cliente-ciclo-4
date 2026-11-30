# Registro de provisión — Fase 3
 


# Registro de Provisión — Registro de Visitas

## 1. Punto de partida
- Repositorio base del proyecto `terminales-equipos-cliente-ciclo-4` (pruebas iniciales del 3-nov y diagnóstico del 24-nov).
- [COMPLETAR: indica si partiste de tu propio `provisionar.yml` o de referencia y la fecha en que completaste `provisionar.yml` y `produccion.yml`].

---

## 2. Verificación de idempotencia

### Ambiente de pruebas (`ansible-playbook provisionar.yml`)
- **1.ª corrida:**
PLAY RECAP ***********************************************************************************************************
localhost                  : ok=14   changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0 
- **2.ª corrida (idempotencia):**
PLAY RECAP ***********************************************************************************************************
localhost                  : ok=13   changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

### Ambiente de producción (`ansible-playbook produccion.yml`)
- **1.ª corrida:**
PLAY RECAP ***********************************************************************************************************
localhost                  : ok=12   changed=8    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
- **2.ª corrida (idempotencia):**
PLAY RECAP ***********************************************************************************************************
localhost                  : ok=12   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

---

## 3. Tabla de alcance (supuestos del ambiente)

| Elemento | Qué se da por hecho antes de ejecutar los playbooks |
|---|---|
| Sistema operativo | Ubuntu 24.04 LTS (GitHub Codespace o servidor equivalente). |
| Python y `pip` | Python 3 y `pip` preinstalados para instalar `ansible-core` desde `requirements-infra.txt`. |
| Privilegios | Usuario con permisos `sudo` sin bloqueo (en Codespaces `codespace ALL=(root) NOPASSWD:ALL`). |
| Red | Acceso a repositorios `apt` (para `sqlite3`, `python3-venv`, `python3-pip`) y a PyPI (dependencias de Flask). |
| Secretos | Variables `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` (distintas entre sí) cargadas previamente en el entorno. |

---

## 4. Tratamiento de datos sensibles
- **Lectura en tiempo de ejecución:** `provisionar.yml` y `produccion.yml` leen `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` desde el entorno mediante `lookup('ansible.builtin.env', ...)` y validan con `ansible.builtin.assert` que existan y sean distintas entre ambientes.
- **Protección en servidor y logs:** Los archivos `registro.env` se crean con `mode: '0600'` (lectura/escritura exclusiva del usuario dueño) y `no_log: true` para que Ansible no imprima secretos en consola. El script `inspeccionar.sh` verifica configuración y permisos sin imprimir valores de claves.
- **Auditoría del repositorio (`git grep -n "REGISTRO_CLAVE=" HEAD`):** No existen claves reales en `HEAD`. En el historial antiguo (`feb0f67`) existió el valor de ejemplo `un_secreto_largo` en `provisionar.sh` (eliminado posteriormente). Se documenta que borrar una línea en un commit posterior no la elimina del historial de Git; ante una credencial real expuesta, el protocolo exige **rotar la clave inmediatamente**, revisar accesos, limpiar historial (`git filter-repo`) si corresponde y declarar el incidente.

---

## 5. Uso de IA
- **Qué le pedí a la IA (por archivo):**
  - `planning.md` / asesoría general: análisis de fases pendientes, explicación de conceptos (idempotencia, `0750`/`0600`, Factor X) y diagnóstico de errores en Codespace (`sudo runuser -u ...`).
  - `produccion.yml`:  agregar mode: 0750 en /opt/registro-prod
  - `VERIFICACION_AMBIENTES.md` y `README.md`: estructura base con base en mis salidas reales del Codespace.
  - `PROVISION.md`: estructura de secciones exigidas.
- **Qué cambié o rechacé de lo que propuso:**
  -  rechacé que el agente hiciera `git pull` o editara archivos localmente para mantener el control directo en el Codespace
- **Qué verifiqué yo en un Codespace nuevo:**
    ansible-playbook provisionar.yml, ansible-playbook produccion.yml, sudo runuser -u registro. 