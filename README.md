# Registro de Visitas — Kit de Despliegue Reproducible

Aplicación web en Flask para registrar visitas con hora local de Colombia (`America/Bogota`) y almacenamiento en SQLite, aprovisionada de forma reproducible e idempotente con Ansible en dos ambientes segmentados sobre el mismo servidor:

- **Pruebas:** usuario `registro`, directorio `/opt/registro`, puerto `5000`.
- **Producción:** usuario `registro-prod`, directorio `/opt/registro-prod` (`0750`), puerto `5001`.

---

## Cómo reconstruir los dos ambientes desde cero

### 1. Requisitos previos
- Entorno Linux Ubuntu 24.04 (por ejemplo, un **GitHub Codespace** nuevo) con Python 3, `pip` y acceso `sudo`.
- Estar ubicado en la raíz del repositorio clonado.

---

### 2. Definir tus propias claves (sin guardarlas en archivos)
La aplicación exige dos claves **distintas** leídas desde variables de entorno: `REGISTRO_CLAVE` (pruebas) y `REGISTRO_CLAVE_PROD` (producción). Nunca las escribas en archivos del repositorio.

**Opción A — Secretos de GitHub Codespaces (recomendada):**
1. En GitHub ve a **Settings → Codespaces → Secrets → New secret**.
2. Crea `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` con valores diferentes y dales acceso a este repositorio.
3. Reinicia o crea el Codespace para que carguen.

**Opción B — Temporal en la terminal actual (usando `read -s` para no dejarlas en el historial):**
```bash
read -s -p "REGISTRO_CLAVE (pruebas): " REGISTRO_CLAVE; echo
export REGISTRO_CLAVE
read -s -p "REGISTRO_CLAVE_PROD (producción): " REGISTRO_CLAVE_PROD; echo
export REGISTRO_CLAVE_PROD
```

Verifica que ambas quedaron cargadas (sin imprimir sus valores):
```bash
echo "REGISTRO_CLAVE=${REGISTRO_CLAVE:+definida}"
echo "REGISTRO_CLAVE_PROD=${REGISTRO_CLAVE_PROD:+definida}"
```

---

### 3. Instalar Ansible
Instala la versión fijada de Ansible y agrégala al `PATH` de tu sesión:
```bash
pip install -r requirements-infra.txt
export PATH="$HOME/.local/bin:$PATH"
ansible --version
```

---

### 4. Montar el servidor de pruebas y verificar idempotencia
Ejecuta el playbook de pruebas dos veces seguidas:
```bash
ansible-playbook provisionar.yml
ansible-playbook provisionar.yml
```
- **Qué debes ver:** la 1.ª corrida crea usuario `registro`, `/opt/registro`, entorno virtual, base de datos y visita inicial (`failed=0`). La **2.ª corrida** debe terminar con **`changed=0`** y `failed=0`.

---

### 5. Montar el servidor de producción y verificar idempotencia
Ejecuta el playbook de producción dos veces seguidas:
```bash
ansible-playbook produccion.yml
ansible-playbook produccion.yml
```
- **Qué debes ver:** la 1.ª corrida crea usuario `registro-prod`, `/opt/registro-prod` con permisos `0750`, `registro.env` con `0600` y base de datos vacía sin datos de prueba (`failed=0`). La **2.ª corrida** debe terminar con **`changed=0`** y `failed=0`.

---

### 6. Arrancar ambas aplicaciones al mismo tiempo
Abre **dos terminales** en el Codespace:

- **Terminal 1 — Pruebas (puerto `5000`):**
  ```bash
  sudo runuser -u registro -- bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec venv/bin/python app.py'
  ```

- **Terminal 2 — Producción (puerto `5001`):**
  ```bash
  sudo runuser -u registro-prod -- bash -c 'set -a; . /opt/registro-prod/registro.env; set +a; cd /opt/registro-prod; exec venv/bin/flask --app app run --port 5001'
  ```

En la pestaña **PORTS** del Codespace abre ambos puertos (`5000` y `5001`) en el navegador. Lo que registres en uno no debe aparecer en el otro.

---

### 7. Comprobar el aislamiento e inspeccionar el servidor
Para comprobar que pruebas (`registro`) no puede leer secretos ni tocar datos de producción (`/opt/registro-prod`):
```bash
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: acceso permitido" || echo "NO: acceso denegado"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```
- **Qué debes ver:** `NO: acceso denegado` y `Error: unable to open database "/opt/registro-prod/registro.db": unable to open database file`.

Para revisar el estado general del servidor sin exponer claves:
```bash
bash inspeccionar.sh
```