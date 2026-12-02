---
title: "TecnoGuía – Plan de respaldo"
lang: es
---

**Proyecto:** TecnoGuía, plataforma web de alfabetización digital para adultos mayores\
**Documento:** Plan de respaldo y recuperación – 1 de diciembre de 2026\
**Base del análisis:** repositorio Tecnoguia_Final (commit 3790d54). La frecuencia y la retención son una propuesta; el repositorio no incluye ningún respaldo automático.

# 1. Propósito y alcance

Este plan explica qué datos de TecnoGuía hay que copiar, cada cuánto, dónde guardarlos y cómo recuperarlos. Cubre la base de datos, las claves y el código. No cubre el despliegue en Google Cloud (RNF-28), que sigue pendiente.

# 2. Qué se respalda

| Elemento | Dónde está | Contenido | Cómo se respalda |
|---|---|---|---|
| Base de datos SQLite | backend/tecnoguia.db | Usuarios, progreso, resultados de quiz, contactos de emergencia, actividades y códigos OTP, preferencias y lugares guardados (14 tablas) | Copia con el script de la sección 4 |
| Base MySQL (si se usa DB_URL) | Servidor MySQL, base tecnoguia_db | Las mismas 14 tablas | Volcado con mysqldump |
| Variables de entorno | backend/.env (no está en el repositorio) | SECRET_KEY, OPENAI_API_KEY, claves de Twilio, DB_URL | Copia manual a un lugar privado y cifrado |
| Catálogo inicial | backend/data/catalogo.json | 13 tutoriales y el quiz de redes sociales | Ya está en el repositorio; `python seed.py` lo vuelve a cargar |
| Código y recursos | Repositorio de GitHub (incluye frontend/public con imágenes y video) | Aplicación | Ya está en GitHub |

Lo que el administrador crea desde el panel (tutoriales nuevos y preguntas de quiz) solo existe en la base de datos, por eso el respaldo de la base es indispensable. No hace falta respaldar node_modules, frontend/dist ni backend/venv: se regeneran con `npm install`, `npm run build` y `pip install -r requirements.txt`. La tabla codigos_otp guarda códigos que vencen a los 5 minutos y no es necesaria al restaurar.

# 3. Estrategia

![Figura 1. Flujo del respaldo.](png/respaldo.png){width=6.3in}

| Aspecto | Propuesta |
|---|---|
| Copias | Tres: la base original, una copia local con fecha y una copia externa en otro lugar |
| Frecuencia | Una vez al día y siempre antes de actualizar la aplicación o cambiar la estructura de las tablas |
| Retención | Las últimas 7 copias diarias y 4 semanales |
| Dónde guardar | Disco o nube privada. No en el repositorio público de GitHub, porque la base contiene celulares y datos personales |
| Responsable | La persona que administra el servidor, definida por el equipo |

# 4. Procedimiento de respaldo

**Base SQLite.** Guarde el archivo `respaldo_bd.py` en la carpeta backend y ejecútelo con el entorno del proyecto activo. Usa la copia en caliente de SQLite, que es consistente aunque el servidor esté encendido, y revisa la copia al terminar. Debe imprimir `ok`.

```python
import sqlite3
from datetime import datetime
from pathlib import Path

origen = Path("tecnoguia.db")
destino = Path("respaldos") / f"tecnoguia_{datetime.now():%Y-%m-%d_%H%M}.db"
destino.parent.mkdir(exist_ok=True)

with sqlite3.connect(origen) as a, sqlite3.connect(destino) as b:
    a.backup(b)
estado = sqlite3.connect(destino).execute("PRAGMA integrity_check").fetchone()[0]
print(destino, "->", estado)
```

**Base MySQL.** Si se define DB_URL, use el volcado estándar de MySQL con los datos de la conexión:

```
mysqldump -u USUARIO -p tecnoguia_db > tecnoguia_AAAA-MM-DD.sql
```

**Claves.** Copie el archivo .env a un lugar privado y cifrado, fuera del repositorio. Sin él no se pueden recuperar SECRET_KEY ni las claves de OpenAI y Twilio.

**Copia externa.** Copie la carpeta respaldos a otro disco o a una nube privada y borre las que superen la retención.

# 5. Procedimiento de restauración

1. Detenga el servidor (uvicorn).
2. Guarde el archivo actual tecnoguia.db con otro nombre, por si hace falta revisarlo.
3. Copie la copia elegida a backend/tecnoguia.db. Con MySQL, cargue el volcado: `mysql -u USUARIO -p tecnoguia_db < tecnoguia_AAAA-MM-DD.sql`.
4. Restaure el archivo .env en la carpeta backend.
5. Si el catálogo de tutoriales quedó vacío, ejecute `python seed.py`; no borra datos existentes.
6. Inicie el servidor (al arrancar crea las tablas y agrega las columnas que falten) y abra `/api/health` para ver que responde.
7. Inicie sesión con un usuario conocido y abra un tutorial para confirmar que los datos están.

# 6. Prueba de restauración y resultado

La prueba de restauración debe hacerse sobre la base de datos MySQL tecnoguia_db, que es la que usa TecnoGuía. Consiste en crear un volcado, simular una pérdida de datos (por ejemplo, borrar registros de una tabla de prueba), restaurar el volcado y comprobar que los datos regresaron. Debe hacerse primero en un equipo de prueba, nunca directamente sobre la base de producción. Con SQLite, la copia se revisa con `PRAGMA integrity_check`, como se explica en la sección 4.

| Paso | Acción | Resultado observado |
|---|---|---|
| 1 | Crear el volcado con mysqldump de la base tecnoguia_db | |
| 2 | Simular pérdida de datos (borrar registros de una tabla de prueba) y anotar cuántos había antes | |
| 3 | Guardar la base actual con mysqldump y restaurar el volcado con mysql | |
| 4 | Contar los registros de todas las tablas y comparar con el conteo anterior | |
| 5 | Iniciar la aplicación e iniciar sesión con un usuario conocido | |

# 7. Puntos del repositorio que afectan el respaldo

- El archivo backend/tecnoguia.db ya no se sube al repositorio (está en .gitignore), así que la única copia de los datos vive en el equipo donde corre el servidor. Sin respaldo, un fallo del disco los pierde. El archivo sigue existiendo en el historial de commits anteriores con datos de usuarios; si el repositorio es público, conviene limpiar ese historial y cambiar las contraseñas de esas cuentas.
- SECRET_KEY tiene un valor por defecto en el código. Si se pierde el .env y se usa ese valor, los tokens quedan firmados con una clave conocida.
- No hay un script de respaldo en el repositorio; el de la sección 4 es una propuesta.
- seed.py carga los 13 tutoriales y el quiz, pero no crea la fila del quiz en la tabla quizzes; las preguntas creadas desde el panel solo están en la base de datos.
