# Planning — Finalización del Kit de Despliegue (Registro de Visitas)

**Última actualización:** 2026-11-24  
**Fecha límite de entrega:** Jueves 3 de diciembre de 2026, 11:59 pm  
**Repositorio del proyecto (fork):** `terminales-equipos-cliente-ciclo-4/` (rama `main`, último commit observado: `eca0575`)  
**Guía de referencia:** `Guia_IA_Antigravity.md`

> **Cómo usar este archivo en cualquier chat:**  
> Al iniciar una nueva conversación con el agente, referencia este archivo (`@planning.md`) y dile en qué fase/paso vas. A medida que termines y pruebes cada paso en el **GitHub Codespace**, actualiza los checkboxes `[x]` y anota cualquier hallazgo.

---

## 1. Reglas de trabajo (para el agente y para ti)

1. **Un cambio a la vez:** Antes de editar cualquier archivo, el agente debe explicar en español sencillo **qué va a cambiar, por qué y qué conceptos técnicos están involucrados**.
2. **El Codespace nuevo es el juez:** Ansible no se corre en Windows. Todo cambio se prueba en un **GitHub Codespace (Ubuntu 24)** haciendo `git pull` después de tu commit y push.
3. **Cero secretos en archivos o en el chat:** Nunca pegues claves reales ni de prueba en archivos ni en el chat. Las claves viven en el entorno (`REGISTRO_CLAVE` para pruebas y `REGISTRO_CLAVE_PROD` para producción).
4. **Versiones fijadas (`==`) y verificadas:** Nunca inventar versiones. Si una versión en `requirements-infra.txt` o `requeriments.txt` no existe en PyPI al probar en el Codespace, se corrige con la versión real instalada.
5. **Sin `sudo` local ni `git push` automático:** El agente no ejecuta `sudo` en tu computador ni hace `git push` sin tu autorización.
6. **Evidencia real:** Todas las salidas (`PLAY RECAP`, `changed=0`, errores de `Permission denied`, `diff`, conteos SQLite) las copias **tú** directamente desde tu Codespace. Nunca se inventa evidencia.

---

## 2. Estado actual del repositorio (Diagnóstico inicial)

Resumen frente a los 8 requisitos de entrega (observado en `terminales-equipos-cliente-ciclo-4/` en el commit `eca0575`):

| # | Requisito | Estado | Qué falta o qué hay que corregir |
|---|---|---|---|
| 1 | `provisionar.yml` (pruebas) | **A medias** | Ya crea usuario `registro`, `/opt/registro`, aviso en `~/.bashrc`, instala `sqlite3` (falta `state: present` explícito) y copia `app.py`. **Falta:** copiar `crear_db.py` y requisitos, crear ambiente virtual (`venv`) e instalar dependencias, crear `/opt/registro/registro.db` idempotente (y visita de verificación sin duplicar), y corregir `registro.env` (`mode: '0600'`, `no_log: true`, leer `REGISTRO_CLAVE` con `lookup` + `assert`, usar `REGISTRO_DB` y `TZ=America/Bogota` en lugar de `DB_PATH`). |
| 2 | `produccion.yml` (segmentado) | **Falta** | No existe. Debe crear usuario `registro-prod`, `/opt/registro-prod` en `0750`, `registro.env` en `0600` con `no_log: true`, usar `REGISTRO_CLAVE_PROD` (validando con `assert` que existe y es distinta de `REGISTRO_CLAVE`), **sin** datos de prueba, e idempotente. Requiere definir cómo correr pruebas (`5000`) y producción (`5001`) a la vez sin chocar por el puerto. |
| 3 | `requirements-infra.txt` | **Listo (por validar en Codespace)** | Contiene `ansible-core==2.22.0`. Validar en el Codespace que instala limpio en Python de Ubuntu 24. |
| 4 | `inspeccionar.sh` | **A medias (riesgo)** | Hace `cat /opt/registro/registro.env`. Cuando `registro.env` tenga `REGISTRO_CLAVE` en `0600`, expondría la clave (si se corre con permisos) o daría `Permission denied`. Debe modificarse para verificar sin mostrar el valor de la clave. |
| 5 | `README.md` | **A medias (desactualizado)** | Sigue explicando el flujo viejo (`instalar.sh` / `iniciar.sh`). Debe explicar cómo crear claves propias, instalar Ansible (incluido `PATH`), montar pruebas y producción, verificar idempotencia, arrancar ambas apps (`5000` y `5001`) y probar aislamiento. |
| 6 | `PROVISION.md` | **A medias** | Solo tiene un `PLAY RECAP` inicial de 3 tareas y una nota pendiente. Faltan: punto de partida, `PLAY RECAP` reales finales de ambos playbooks (`changed=0`), tabla de alcance, tratamiento de datos sensibles y sección "Uso de IA". |
| 7 | `VERIFICACION_AMBIENTES.md` | **Falta** | No existe. Debe documentar intento de acceso antes/después de segmentar (con salidas reales), equivalencia entre ambientes, una diferencia no prevista con tu decisión, y el análisis de aislamiento para una tienda pequeña. |
| 8 | Sin claves reales en `HEAD` | **Listo** | No hay claves reales en `HEAD`. Nota en historial: en commit antiguo `feb0f67` hubo `REGISTRO_CLAVE=un_secreto_largo` en `provisionar.sh` (ya borrado en `eca0575`). |

### Hallazgos técnicos extra a tener en cuenta antes de editar
- **Puerto fijo en `app.py`:** En `app.py` línea 90 dice `app.run(host="127.0.0.1", port=5000, debug=True)`. Si pruebas (puerto `5000`) y producción (puerto `5001`) van a correr al mismo tiempo en el mismo servidor, necesitaremos leer una variable de entorno opcional (ej. `REGISTRO_PORT`, por defecto `5000`) y opcionalmente controlar `debug` por entorno, o acordar la forma más limpia de arrancarlos.
- **Nombre de archivo `requeriments.txt`:** Está escrito `requeriments.txt` (en vez de `requirements.txt`). Además tiene `click==8.5.0` y `Werkzeug==3.1.9`; hay que verificar en el Codespace que todas esas versiones existen e instalan sin error.
- **`iniciar.sh`:** Tiene dos errores de sintaxis en bash (`if [ -z "${REGISTRO_CLAVE:-}"];` sin espacio antes de `]` y `exit1` pegado). Revisar si se corrige o se mantiene aparte del flujo Ansible.

---

## 3. Plan de ejecución paso a paso

### Fase 0 — Preparación y verificación de versiones en Codespace
**Objetivo:** Asegurar que tienes el ambiente de pruebas listo antes de modificar playbooks.

- [ ] **0.1. Configurar secretos en GitHub Codespaces:**
  - Crear en los secretos de tu Codespace (o en tu sesión) dos valores **distintos**: `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD`.
- [ ] **0.2. Validar versiones en Codespace nuevo:**
  Ejecuta en la terminal del Codespace (sin editar nada todavía):
  ```bash
  echo ${REGISTRO_CLAVE:+definida}
  echo ${REGISTRO_CLAVE_PROD:+definida}
  python3 --version
  pip install -r requirements-infra.txt
  export PATH="$HOME/.local/bin:$PATH"
  ansible --version
  python3 -m pip install --dry-run -r requeriments.txt
  ```
  **Qué debes ver:** Ambas variables dicen `definida`, `ansible --version` muestra Ansible instalado sin error y `pip install --dry-run` resuelve todas las versiones de Flask sin errores de versión inexistente. Si alguna versión falla, anota el error exacto para corregir el `.txt` antes de continuar.

---

### Fase 1 — Completar el servidor de pruebas (`provisionar.yml` y soporte de puerto)
**Objetivo:** Que `provisionar.yml` monte el servidor de pruebas completo, seguro e idempotente (`changed=0` en la 2.ª corrida).

- [ ] **1.1. Definir el manejo del puerto en `app.py` (y nombre de `requirements.txt` si aplica):**
  - *Concepto:* Variables de configuración por entorno (Factor III de Twelve-Factor App): la misma app corre en pruebas (`5000`) y producción (`5001`) cambiando solo la configuración del entorno, sin duplicar código.
  - *Cambio:* Evaluar agregar lectura de `REGISTRO_PORT` (con valor por defecto `5000`) en `app.py` y confirmar si dejamos `requeriments.txt` o estandarizamos a `requirements.txt`.
- [ ] **1.2. Completar `provisionar.yml` tarea por tarea:**
  - *Conceptos:*
    - **Idempotencia:** Describir el estado deseado (módulos) en vez de comandos que se repiten (`creates:` o `register` + `when`).
    - **Secretos en tiempo de ejecución:** `lookup('ansible.builtin.env', 'REGISTRO_CLAVE')` lee la clave del entorno sin guardarla en el repo; `ansible.builtin.assert` frena el playbook si falta.
    - **Protección de secretos:** `mode: '0600'` en `registro.env` (solo el dueño `registro` lee/escribe) y `no_log: true` para que Ansible no imprima la clave en la consola.
  - *Estado que debe dejar `provisionar.yml`:*
    1. Validar con `assert` que `REGISTRO_CLAVE` existe y no está vacía.
    2. Usuario de sistema `registro` (`system: true`, `create_home: false`).
    3. Carpeta `/opt/registro` propiedad de `registro:registro`.
    4. Paquetes del sistema necesarios (`sqlite3`, `python3-venv`, `python3-pip`) con `state: present`.
    5. Copiar `app.py`, `crear_db.py` y archivo de dependencias a `/opt/registro/`.
    6. Crear entorno virtual `/opt/registro/venv` e instalar dependencias de Python con `ansible.builtin.pip` (dueño `registro:registro`).
    7. Crear `/opt/registro/registro.env` con `mode: '0600'`, dueño `registro:registro`, `no_log: true`, incluyendo `REGISTRO_DB=/opt/registro/registro.db`, `REGISTRO_CLAVE=...`, `TZ=America/Bogota` (y `REGISTRO_PORT=5000` si se agrega).
    8. Inicializar `/opt/registro/registro.db` ejecutando `crear_db.py` solo si no existe la BD (`creates: /opt/registro/registro.db`), con dueño `registro:registro`.
    9. Insertar la visita de verificación inicial **solo si la tabla está vacía** (consultando antes con `register` y usando `when`, para que en la 2.ª corrida dé `ok` y no `changed`).
    10. Aviso de terminal en `~/.bashrc` con `lineinfile`.
- [ ] **1.3. Probar `provisionar.yml` en Codespace nuevo:**
  Luego de tu `commit` + `push` y `git pull` en el Codespace:
  ```bash
  export PATH="$HOME/.local/bin:$PATH"
  ansible-playbook provisionar.yml
  ansible-playbook provisionar.yml
  env -u REGISTRO_CLAVE ansible-playbook provisionar.yml
  cat /opt/registro/registro.env
  ```
  **Qué debes ver:**
  - 1.ª corrida: `failed=0`.
  - 2.ª corrida: **`changed=0`**, `failed=0`. (Copia el `PLAY RECAP` para `PROVISION.md`).
  - 3.ª corrida (sin clave): se detiene en el `assert` con mensaje claro.
  - `cat /opt/registro/registro.env`: **`Permission denied`**.
- [ ] **1.4. Probar la app de pruebas levantada:**
  ```bash
  sudo -u registro bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec venv/bin/python app.py'
  ```
  Abrir puerto `5000` en el navegador, registrar una visita y confirmar que muestra la fecha/hora de Colombia (`America/Bogota`).

---

### Fase 2 — Proteger `inspeccionar.sh` para no mostrar claves
**Objetivo:** Que `inspeccionar.sh` siga sirviendo para diagnosticar el servidor sin exponer `REGISTRO_CLAVE` ni fallar feo por permisos.

- [ ] **2.1. Modificar `inspeccionar.sh`:**
  - *Concepto:* Principio de mínimo privilegio y sanitización de logs/diagnósticos (comprobar existencia de variables y permisos del `.env` sin hacer `cat` de su contenido completo).
  - Reemplazar `cat /opt/registro/registro.env` por una verificación segura (ej. mostrar permisos `ls -l`, contar líneas o listar solo los nombres de variables sin valores, ocultando cualquier línea con `CLAVE`).
  - Opcionalmente permitir revisar el estado básico de `/opt/registro-prod` sin revelar secretos.
- [ ] **2.2. Probar `inspeccionar.sh` en Codespace:**
  ```bash
  git pull
  bash inspeccionar.sh
  sudo bash inspeccionar.sh
  ```
  **Qué debes ver:** Información del servidor (`sqlite3`, usuario `registro`, archivos, visitas, número de líneas o variables presentes) y **ni una sola letra de tu clave** en pantalla en ninguno de los dos casos.

---

### Fase 3 — Ambiente de producción segmentado (`produccion.yml`)
**Objetivo:** Montar producción en el mismo servidor, aislada de pruebas y sin datos de prueba.

- [ ] **3.1. Crear `produccion.yml` (sin tocar `provisionar.yml`):**
  - *Conceptos:* Segmentación de ambientes en un mismo host (usuarios sin privilegios separados, permisos de directorio `0750`, rotación/separación de secretos entre ambientes, ausencia de datos de prueba en producción).
  - *Diferencias obligatorias respecto a `provisionar.yml`:*
    1. Usuario de sistema propio: `registro-prod` (`system: true`, `create_home: false`).
    2. Carpeta `/opt/registro-prod` con `mode: '0750'` (el dueño `registro-prod` tiene todo, el grupo entra/lee, **otros usuarios como `registro` no pueden ni entrar**).
    3. `registro.env` con `mode: '0600'`, `no_log: true`, leyendo `REGISTRO_CLAVE_PROD` con `assert` que compruebe:
       - que `REGISTRO_CLAVE_PROD` existe y no está vacía, y
       - que `REGISTRO_CLAVE_PROD != REGISTRO_CLAVE`.
    4. Puerto distinto para producción (`REGISTRO_PORT=5001`) y sin visita de verificación (tabla `visitas` vacía al inicio).
    5. Totalmente idempotente (`changed=0` en la 2.ª corrida).
- [ ] **3.2. Probar `produccion.yml` en Codespace:**
  ```bash
  git pull
  ansible-playbook produccion.yml
  ansible-playbook produccion.yml
  REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE" ansible-playbook produccion.yml
  ```
  **Qué debes ver:**
  - 1.ª corrida: `failed=0`.
  - 2.ª corrida: **`changed=0`**, `failed=0`. (Copia el `PLAY RECAP` para `PROVISION.md`).
  - 3.ª corrida (claves iguales): se detiene en el `assert` indicando que la clave de producción no puede ser igual a la de pruebas.
- [ ] **3.3. Probar ambas apps corriendo al mismo tiempo:**
  - Terminal 1 (pruebas, puerto `5000`):
    ```bash
    sudo -u registro bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec venv/bin/python app.py'
    ```
  - Terminal 2 (producción, puerto `5001`):
    ```bash
    sudo -u registro-prod bash -c 'set -a; . /opt/registro-prod/registro.env; set +a; cd /opt/registro-prod; exec venv/bin/python app.py'
    ```
  **Qué debes ver:** Ambas responden en el navegador (`5000` y `5001`) con bases de datos independientes (lo que registras en una no aparece en la otra).

---

### Fase 4 — Pruebas de aislamiento, equivalencia y `VERIFICACION_AMBIENTES.md`
**Objetivo:** Comprobar con evidencia real la segmentación y la equivalencia (Prompts 4 y 5 de la guía).

- [ ] **4.1. Crear datos de prueba como administrador en producción y ejecutar intento controlado de acceso:**
  (Si quieres hacer también la prueba "Antes de segmentar" para documentarla, usa la nota opcional de la guía antes o en un paso controlado).
  En producción ya segmentada, corre en el Codespace:
  ```bash
  sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"
  sudo -u registro test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
  sudo -u registro sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
  sudo -u registro sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
  sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
  ```
  **Qué debes ver:** `NO: acceso denegado`, dos errores de `sqlite3` (`unable to open database file`) y conteo final `3`. **Guarda la salida literal.**
- [ ] **4.2. Comprobar equivalencia entre pruebas y producción (Factor X — Twelve-Factor App):**
  Corre en el Codespace:
  ```bash
  diff -u <(/opt/registro/venv/bin/pip freeze | sort) <(/opt/registro-prod/venv/bin/pip freeze | sort) || true
  diff -u <(/opt/registro/venv/bin/python --version) <(/opt/registro-prod/venv/bin/python --version) || true
  diff -u <(sudo sqlite3 /opt/registro/registro.db ".schema") <(sudo sqlite3 /opt/registro-prod/registro.db ".schema") || true
  grep '^TZ=' /opt/registro/registro.env; sudo grep '^TZ=' /opt/registro-prod/registro.env
  ```
  **Qué debes ver:** Si hay alguna diferencia (por ejemplo, si `grep` en `registro.env` de pruebas da `Permission denied` sin `sudo`, o alguna variación real en el servidor), **no la ocultes**: es tu material para documentar equivalencia y la diferencia no prevista.
- [ ] **4.3. Redactar `VERIFICACION_AMBIENTES.md`:**
  - Sección *Antes y después de segmentar* (con tus salidas reales del Codespace).
  - Sección *Equivalencia entre pruebas y producción* (qué debe ser igual y qué sí debe ser distinto: usuarios, carpetas, puertos, claves, datos).
  - Sección *Diferencia no prevista* (la que encontraste y tu decisión de corregirla o aceptarla, con argumentos).
  - Sección *Decisión sobre el aislamiento*: análisis realista de cuánto aislamiento puede pagar una tienda pequeña (usuarios Linux en un solo servidor vs VPS/servidores separados, costo operativo y económico vs riesgo).

---

### Fase 5 — Actualizar `README.md` y prueba desde cero (Prompt 6)
**Objetivo:** Que un tercero reconstruya todo leyendo **únicamente** el `README.md`.

- [ ] **5.1. Reescribir `README.md`:**
  Incluir en orden:
  1. Requisitos previos y qué hace el proyecto.
  2. Cómo definir sus propias claves (`REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD`, usando secretos de Codespaces o `read -s`, nunca las tuyas).
  3. Cómo instalar Ansible con `requirements-infra.txt` + `export PATH="$HOME/.local/bin:$PATH"`.
  4. Cómo montar el servidor de pruebas (`ansible-playbook provisionar.yml`) y verificar idempotencia (`changed=0` en la 2.ª corrida).
  5. Cómo montar el servidor de producción (`ansible-playbook produccion.yml`) y verificar idempotencia.
  6. Cómo arrancar ambas aplicaciones a la vez (pruebas en `5000`, producción en `5001`).
  7. Cómo comprobar el aislamiento y ejecutar `inspeccionar.sh`.
- [ ] **5.2. Prueba "como compañero nuevo":**
  - El agente revisará el `README.md` buscando cualquier paso ambiguo donde alguien tendría que adivinar algo.
  - **Prueba final obligatoria tuya:** abrir un **Codespace completamente nuevo**, leer **solo** tu `README.md`, y ejecutar paso a paso desde el principio hasta ver las dos apps arriba y aisladas.

---

### Fase 6 — Auditoría de secretos y documentación en `PROVISION.md` (Prompts 7 y 8)
**Objetivo:** Cerrar trazabilidad, seguridad y declaración de uso de IA.

- [ ] **6.1. Auditoría de secretos (Prompt 7):**
  Correr en el Codespace:
  ```bash
  git grep -n "REGISTRO_CLAVE=" HEAD
  ```
  Revisar el historial (`feb0f67` donde estuvo `un_secreto_largo`) y documentar por qué borrar una línea en un commit nuevo no la elimina del historial de Git y qué protocolo aplica si fuera una clave real (rotar inmediatamente, revisar accesos, limpiar historial si aplica, declarar).
- [ ] **6.2. Completar `PROVISION.md` (Prompt 6 de entrega + Prompt 8):**
  Asegurar que contiene las 5 secciones exigidas:
  1. **Punto de partida** (qué partes vienen de referencia/propio y fecha).
  2. **Verificación de idempotencia** (con tus `PLAY RECAP` reales pegados de `provisionar.yml` y `produccion.yml` mostrando `changed=0` en 2.ª corrida).
  3. **Tabla de alcance** (qué se da por hecho del ambiente: Ubuntu 24, Python 3, `sudo`, acceso a apt/PyPI, secretos en el entorno).
  4. **Tratamiento de datos sensibles** (manejo por entorno, `0600`, `no_log`, hallazgo de `git log` y rotación).
  5. **Uso de IA** (qué pediste por archivo, qué cambiaste o rechazaste, qué verificaste tú en un Codespace nuevo con tus salidas — dejando `[COMPLETAR]` solo en lo que tú debes llenar).

---

### Fase 7 — Checklist final antes de entregar (Jueves 3 de diciembre, 11:59 pm)

Verifica en tu fork después del último `git push`:
- [ ] `provisionar.yml` y `produccion.yml` probados en Codespace nuevo y con `changed=0` anotado.
- [ ] `requirements-infra.txt` (y dependencias Python) con versiones fijadas (`==`) y probadas.
- [ ] `inspeccionar.sh` sin mostrar claves.
- [ ] `README.md` validado de principio a fin en un Codespace nuevo.
- [ ] `PROVISION.md` completo (incluyendo tabla de alcance, datos sensibles y Uso de IA completado por ti).
- [ ] `VERIFICACION_AMBIENTES.md` completo con salidas reales pegadas y tus decisiones escritas.
- [ ] `git grep -n "REGISTRO_CLAVE=" HEAD` sin claves reales.
- [ ] Todo en tu fork con `git status` limpio y `git push` realizado.

---

## 4. Registro de avance entre chats

> Actualiza esta tabla cada vez que termines una fase para retomarla rápido en otro chat:

| Fecha | Fase / Paso completado | Resultado en Codespace | Siguiente paso |
|---|---|---|---|
| 2026-11-24 | Diagnóstico inicial y creación de `planning.md` | Pendiente de pruebas iniciales | Fase 0 (probar versiones en Codespace) y Fase 1 |

HEAD:Guia_IA_Antigravity.md:285:que parezca secreto (por ejemplo líneas REGISTRO_CLAVE= con un valor real).
HEAD:Guia_IA_Antigravity.md:291:**Compruébalo tú también** en el Codespace: `git grep -n "REGISTRO_CLAVE=" HEAD`. Solo pueden salir ejemplos (`tu_clave`) y la línea con `{{ registro_clave }}`.
HEAD:Guia_IA_Antigravity.md:335:- [ ] `git grep -n "REGISTRO_CLAVE=" HEAD` sin claves reales.
HEAD:README.md:36:echo "REGISTRO_CLAVE=${REGISTRO_CLAVE:+definida}"
HEAD:iniciar.sh:5:    echo "Falta REGISTRO_CLAVE. se define asi : export REGISTRO_CLAVE=tu_clave">&2
HEAD:planning.md:37:| 8 | Sin claves reales en `HEAD` | **Listo** | No hay claves reales en `HEAD`. Nota en historial: en commit antiguo `feb0f67` hubo `REGISTRO_CLAVE=un_secreto_largo` en `provisionar.sh` (ya borrado en `eca0575`). |
HEAD:planning.md:86:    7. Crear `/opt/registro/registro.env` con `mode: '0600'`, dueño `registro:registro`, `no_log: