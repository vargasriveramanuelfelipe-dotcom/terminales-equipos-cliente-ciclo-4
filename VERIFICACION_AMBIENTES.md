# Verificación de Ambientes — Registro de Visitas

**Fecha:** 2026-11-30  
**Entorno de pruebas:** GitHub Codespaces (Ubuntu 24.04 LTS)

---

## 1. Intento controlado de acceso (Aislamiento entre ambientes)

Para verificar que el usuario de pruebas (`registro`) no pueda acceder a los secretos ni alterar los datos de producción (`registro-prod`), se ejecutaron los siguientes comandos de intento de acceso controlado:

```bash
# 1. Insertar visitas de prueba en producción como administrador
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"

# 2. Intentar leer la clave de producción desde el usuario registro
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"

# 3. Intentar consultar las visitas de producción desde el usuario registro
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"

# 4. Intentar borrar las visitas de producción desde el usuario registro
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"

# 5. Verificar como administrador cuántas visitas permanecen en producción
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```

### Salida real obtenida en el Codespace:

```text
NO: acceso denegado
Error: unable to open database "/opt/registro-prod/registro.db": unable to open database file
Error: unable to open database "/opt/registro-prod/registro.db": unable to open database file
12
```

*(Nota sobre el conteo final: El conteo dio 12 debido a que el comando `INSERT` de 3 registros se ejecutó 4 veces durante las rondas de prueba previas; lo fundamental es que la base de datos no fue vaciada por la sentencia `DELETE`).*

### Análisis:
- La carpeta `/opt/registro-prod` configurada con permisos `0750` (`drwxr-x---`) y el archivo `registro.env` con permisos `0600` (`-rw-------`) impidieron que el usuario `registro` leyera las variables de entorno.
- El usuario `registro` no tiene permisos para acceder al archivo de base de datos ni al directorio de producción, por lo que las operaciones de consulta y eliminación fueron bloqueadas a nivel de sistema operativo (`unable to open database file`), manteniendo intacta la integridad de los datos de producción.

---

## 2. Equivalencia entre pruebas y producción (Factor X — The Twelve-Factor App)

Para asegurar la paridad de entornos (Dev/Prod Parity), se contrastaron las configuraciones principales entre ambos ambientes:

```bash
diff -u <(/opt/registro/venv/bin/pip freeze | sort) <(/opt/registro-prod/venv/bin/pip freeze | sort) || true
diff -u <(/opt/registro/venv/bin/python --version) <(/opt/registro-prod/venv/bin/python --version) || true
diff -u <(sudo sqlite3 /opt/registro/registro.db ".schema") <(sudo sqlite3 /opt/registro-prod/registro.db ".schema") || true
sudo grep '^TZ=' /opt/registro/registro.env; sudo grep '^TZ=' /opt/registro-prod/registro.env
```

### Resultados de la comparación:
- **Dependencias Python (`pip freeze`):** 0 diferencias (salida vacía de `diff`).
- **Versión de Python:** 0 diferencias (salida vacía de `diff`).
- **Esquema de base de datos (`.schema`):** 0 diferencias (salida vacía de `diff`).
- **Zona horaria:** Ambos ambientes contienen `TZ=America/Bogota`.

### Elementos que deben ser iguales:
- Dependencias exactas fijadas en el entorno virtual (`venv`).
- Versión del intérprete Python.
- Esquema de base de datos SQLite (tablas, tipos y restricciones).
- Zona horaria del sistema y de la aplicación (`America/Bogota`).

### Elementos que deben ser distintos:
- **Usuario del sistema:** `registro` en pruebas vs `registro-prod` en producción.
- **Directorio de despliegue:** `/opt/registro` vs `/opt/registro-prod` (este último con permisos restringidos `0750`).
- **Puertos de red:** `5000` (pruebas) vs `5001` (producción).
- **Secretos:** `REGISTRO_CLAVE` vs `REGISTRO_CLAVE_PROD` (garantizando separación criptográfica).
- **Datos de prueba:** Pruebas incluye una visita de verificación automática inicial; producción inicia vacía.

---

## 3. Diferencias no previstas y decisiones

Durante las pruebas en el Codespace se presentaron dos situaciones no previstas:

1. **Permisos iniciales en `/opt/registro-prod`:**
   - **Hallazgo:** Inicialmente la carpeta de producción tenía permisos `drwxr-sr-x`, permitiendo lectura y navegación a otros usuarios del sistema debido a la máscara heredada.
   - **Decisión:** Se corrigió en `produccion.yml` agregando explícitamente `mode: '0750'`. Aunque los archivos internos (`0600`/`0640`) ya protegían los datos, permitir listar el contenido violaba el principio de mínimo privilegio.

2. **Error al consultar la zona horaria sin privilegios:**
   - **Hallazgo:** Al ejecutar `grep '^TZ=' /opt/registro/registro.env` sin privilegios de superusuario (`sudo`), el sistema arrojó `grep: /opt/registro/registro.env: Permission denied`.
   - **Decisión:** Se aceptó el comportamiento como correcto. Es la confirmación de que la política de seguridad `mode: '0600'` en los archivos `.env` funciona adecuadamente, impidiendo la lectura por parte de usuarios externos al dueño del proceso.
   
3. **Falta de validacion**

-**Hallazgo:**los secretos están separados, pero eso no se comprobó: se presumió. Es justo lo que pide la Fase 4: la equivalencia (y la diferencia) se comprueba, no se presume.

-**Decisión:** se cambio 'REGISTRO_CLAVE' por 'REGISTRO_CLAVE_PROD' ademas de ejecutar sudo bash -c 'diff <(grep ^REGISTRO_CLAVE= /opt/registro/registro.env) <(grep ^REGISTRO_CLAVE= /opt/registro-prod/registro.env) > /dev/null && echo "MISMA CLAVE" || echo "CLAVES DISTINTAS"' para comprobar que las claves fueran distintas. 

4. **Producción corre en modo depuración**

-**Hallazgo:**Cuando arranqué la app en el 5001 salió Debug mode: on y Debugger is active!. python app.py usa debug=True, y el depurador de Flask deja ejecutar código desde el navegador. En pruebas se puede aceptar; en producción no.

-**Decisión:** arrancando producción con Flask con sudo runuser -u registro-prod -- bash -c 'set -a; . /opt/registro-prod/registro.env; set +a; cd /opt/registro-prod; exec venv/bin/flask --app app run --port 5001', que no activa la depuración. 

---

## 4. Decisión sobre el nivel de aislamiento (Caso tienda pequeña)

Para un comercio pequeño que implementa esta solución, se evalúan dos enfoques:

1. **Segmentación por usuarios Linux en el mismo host (Solución implementada):**
   - **Costo económico:** $0 adicionales (opera sobre el mismo servidor/VPS).
   - **Costo operativo:** Bajo. Todo el aprovisionamiento se gestiona con dos playbooks de Ansible en un único inventario.
   - **Nivel de protección:** Aísla completamente el sistema de archivos (`0750`/`0600`), procesos y credenciales.
   - **Riesgos residuales:** Comparten recursos del sistema (CPU, memoria, disco y kernel). Si una prueba intensiva satura la memoria o el almacenamiento, producción se verá afectada.

2. **Aislamiento por servidores/VPS separados:**
   - **Costo económico:** Duplica los costos recurrentes de infraestructura.
   - **Costo operativo:** Mayor complejidad en sincronización, monitoreo y mantenimiento de dos máquinas.
   - **Nivel de protección:** Aislamiento total de recursos y fallos de kernel.

### Conclusión:
Para una tienda pequeña con volumen moderado de visitas y presupuesto limitado, la **segmentación mediante usuarios de sistema Linux (`registro` y `registro-prod`) con permisos `0750`/`0600` en el mismo servidor es la opción técnica y económicamente adecuada**, complementada con una política de copias de seguridad externas periódicas de la base de datos `registro.db`.