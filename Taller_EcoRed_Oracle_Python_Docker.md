# Taller. Integración de una aplicación web con Oracle Autonomous Database, Python y Docker DAVID SANTIAOG VARGAS MACANA

**Caso:** EcoRed Circular | **Nivel:** segundo semestre de Ingeniería de Software | **Duración estimada:** 2 horas, con herramientas instaladas.

<img width="596" height="335" alt="image" src="https://github.com/user-attachments/assets/81c05566-e194-4b17-85a2-442086d700bf" />

## Objetivo

Registrar y consultar empresas y materiales desde una aplicación web conectada a Oracle Autonomous Database, probarla desde VS Code y ejecutarla en Docker Desktop.

## Arquitectura

```mermaid
flowchart TD
    U[Navegador] --> F[Frontend HTML CSS JavaScript]
    subgraph Aplicación / contenedor Docker
        F --> B[Backend Python Flask]
    end
    B -->|TLS| O[(Oracle Autonomous Database)]
```

Frontend base: [EcoRed estática](https://github.com/adanbeltran/ecored-estatica). El frontend y backend se ejecutan juntos; la base de datos permanece en OCI. La pantalla de acceso es una simulación: usa datos ficticios.

## Requisitos

- Cuenta OCI con acceso a Autonomous Database.
- Windows, VS Code, Git, Python 3.12, Docker Desktop e Internet.
- Repositorio `ecored-oracle` publicado por el docente.

## Fase 1. Crear la base de datos en Oracle Cloud

### Paso 1.1. Crear la instancia Autonomous Database

1. Ingresa a https://cloud.oracle.com/ y busca **Autonomous Database** (también puede aparecer como Autonomous AI Database).
2. Selecciona **Create Autonomous Database** y el compartimento de trabajo.
3. Configura:

| Parámetro | Valor |
|---|---|
| Display name | EcoRed |
| Database name | ECORED |
| Workload type | Transaction Processing |
| Deployment | Serverless |
| Always Free | Activar si está disponible |
| Administrator | ADMIN |
| Password | Contraseña propia |

Si Always Free no está disponible en la región principal de la cuenta, utiliza una instancia proporcionada por el docente. No contrates recursos de pago sin autorización.
<img width="2350" height="1178" alt="image" src="https://github.com/user-attachments/assets/70ccb079-1da5-4158-a9ca-1333725f64cc" />
Acá se esta mostrando la creación exitosa de la base de datos

### Paso 1.2. Configurar el acceso a la base de datos

Durante la creación, o posteriormente desde **Network / Edit** o **More actions / Update network access**:

1. Selecciona **Secure access from allowed IPs and VCNs only**.
2. Desactiva **Require mutual TLS (mTLS) authentication**, o habilita TLS sin wallet.
4. Crea la instancia o guarda los cambios. Cuando el estado sea **Available**, verifica que el acceso por TLS esté habilitado y que la lista de acceso esté activa.

> 🎥 **Video de apoyo:** Creación Oracle Autonomous Database.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/aa692b26fb5541aa9f5384c66d478923)


### Paso 1.3. Crear el usuario de la aplicación

En la instancia selecciona **Database Actions > SQL**. Ingresa como ADMIN. Ejecuta las siguientes sentencias con **Run Script** (reemplaza la contraseña de ejemplo por una propia, robusta, sin espacios, comillas, # ni $ para facilitar la configuración del taller):

```sql
CREATE USER ecored IDENTIFIED BY "REEMPLAZAR_CONTRASENA";
GRANT CREATE SESSION, CREATE TABLE TO ecored;
ALTER USER ecored QUOTA 20M ON DATA;
```

ADMIN se utiliza solamente para preparar el usuario y sus permisos. ECORED será propietario de sus tablas y el usuario de conexión de Python.
<img width="2736" height="1446" alt="image" src="https://github.com/user-attachments/assets/8834f898-285e-424c-8ca5-1b354521fad7" />
Acá se creo el usuario exitosamente

### Paso 1.4. Habilitar el acceso web de ECORED

Sin cerrar la sesión de ADMIN, abre **Administration > Database Users** en Database Actions. Localiza ECORED, edita el usuario, activa **Web Access** y guarda. Verifica que aparezca **REST Enabled** y copia la URL de acceso que aparece en la tarjeta del usuario.
<img width="2766" height="1292" alt="image" src="https://github.com/user-attachments/assets/ccd200a2-deea-4644-86d6-dfc789c5cd73" />
Acá ya se ha dado el permiso al usuario para que se pueda conectar.

> 🎥 **Video de apoyo:** Creación Usuario Ecored y activar acceso web.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/c318aa37f94a4083a7c1ba9152fd332a)


### Paso 1.5. Conectarse como ECORED
<img width="2758" height="1272" alt="image" src="https://github.com/user-attachments/assets/6281f59e-16cf-410e-96f7-25abbb2158ab" />
Acá ya se ha ingresado con el usuario ECORED

Cierra la sesión de ADMIN. Abre la URL copiada e ingresa con el usuario ECORED y su contraseña. Selecciona **SQL** y ejecuta:

```sql
SELECT USER FROM DUAL;
```

El resultado debe ser `ECORED`. No continúes si aparece `ADMIN`.

### Paso 1.6. Crear las tablas del modelo relacional

Una empresa puede publicar varios materiales. Cada publicación pertenece a una empresa.

```mermaid
erDiagram
    EMPRESAS ||--o{ MATERIALES : publica
    EMPRESAS {
        NUMBER id_empresa PK
        VARCHAR2 nombre
        VARCHAR2 nit UK
        VARCHAR2 ciudad
        VARCHAR2 sector
    }
    MATERIALES {
        NUMBER id_material PK
        NUMBER id_empresa FK
        VARCHAR2 tipo_material
        NUMBER cantidad
        VARCHAR2 unidad
        VARCHAR2 ubicacion
    }
```
<img width="2758" height="1266" alt="image" src="https://github.com/user-attachments/assets/6aa5e794-98c5-4934-9374-017dbcdd60e5" />
Acá ya se hace la creación de las tablas, antes de que se pruebe que se han creado correctamente

En la hoja SQL de ECORED, ejecuta el siguiente script con **Run Script**. Las tablas se crearán en su propio esquema.

```sql
CREATE TABLE empresas (
    id_empresa NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR2(120 CHAR) NOT NULL,
    nit VARCHAR2(30 CHAR) NOT NULL UNIQUE,
    ciudad VARCHAR2(80 CHAR) NOT NULL,
    sector VARCHAR2(80 CHAR) NOT NULL
);

CREATE TABLE materiales (
    id_material NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_empresa NUMBER NOT NULL,
    tipo_material VARCHAR2(80 CHAR) NOT NULL,
    cantidad NUMBER NOT NULL CHECK (cantidad > 0),
    unidad VARCHAR2(30 CHAR) NOT NULL,
    ubicacion VARCHAR2(120 CHAR) NOT NULL,
    CONSTRAINT fk_material_empresa FOREIGN KEY (id_empresa)
        REFERENCES empresas (id_empresa)
);
```

Las claves primarias identifican los registros. La clave foránea garantiza que cada material pertenezca a una empresa existente. Oracle genera los identificadores automáticamente.

### Paso 1.7. Verificar las tablas

```sql
SELECT * FROM empresas;
SELECT * FROM materiales;
```

Al principio estarán vacías. Comprueba también que pertenecen al usuario conectado:
<img width="2780" height="1270" alt="image" src="https://github.com/user-attachments/assets/c7448c06-d564-4ead-af5c-a1261105b3bb" />
Acá se ha comprobado que se han creado pero estan vacias

```sql
SELECT table_name FROM user_tables
WHERE table_name IN ('EMPRESAS', 'MATERIALES');
```
<img width="2768" height="1186" alt="image" src="https://github.com/user-attachments/assets/a45c494b-dea5-47eb-a752-9a6987a42042" />
Acá se comprueba a que usuario esta conectado


> 🎥 **Video de apoyo:** Login con usuario ECORED y Creación de tablas.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/4d4c8fd35ecb4fa19491d29dca44240f)

## Fase 2. Clonar el código fuente

### Paso 2.1. Clonar el repositorio

En PowerShell (terminal de VS Code), una vez publicado por el docente:

```powershell
git clone https://github.com/adanbeltran/ecored-oracle.git
cd ecored-oracle
code .
```
<img width="2868" height="1534" alt="image" src="https://github.com/user-attachments/assets/134c4e89-0cea-4953-ae57-aebc36f3b141" />
Se duplica el git del profesor

### Paso 2.2. Identificar los archivos

```text
ecored-oracle/
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── .dockerignore
```

`frontend/` contiene la interfaz; `app.py` contiene el backend; `requirements.txt` contiene las dependencias. No se requiere programar el frontend ni el backend.
<img width="2854" height="1512" alt="image" src="https://github.com/user-attachments/assets/ba40c2f7-c9d7-4d45-a8c6-08988d56da8d" />
Se le agrega el. al archivo para que funcione

## Fase 3. Configurar la conexión a Oracle

### Paso 3.1. Obtener la cadena de conexión

Verifique que tiene activado Acces Control List

<img width="905" height="417" alt="image" src="https://github.com/user-attachments/assets/7130156f-86ec-4c01-a7df-0f3e15c568e9" />


<img width="497" height="228" alt="image" src="https://github.com/user-attachments/assets/84d76dbe-0b47-4f46-bd4d-ad0cbb8a6bc2" />

<img width="899" height="353" alt="image" src="https://github.com/user-attachments/assets/dceb6274-618c-49fb-bddb-c9d18f739a64" />


<img width="390" height="128" alt="image" src="https://github.com/user-attachments/assets/e347cb58-a22a-4443-acd3-b39ca0545f4c" />


<img width="2740" height="874" alt="image" src="https://github.com/user-attachments/assets/4699497b-7699-4d4f-a9ce-f5ec3b2f979d" />
Acá se hace los pasos anteriores 

En la instancia de OCI, selecciona **Database connection**. En **TLS authentication**, selecciona **TLS** (no Mutual TLS). Copia la cadena completa del servicio `ecored_low` (o el servicio LOW mostrado por OCI), sin el nombre del alias ni el signo igual que lo separa del descriptor. Debe ser el descriptor que empieza por `(description=`. No necesitas descargar un wallet.


<img width="801" height="347" alt="image" src="https://github.com/user-attachments/assets/f6558ae3-8510-43de-91c8-29b267a0b45c" />



### Paso 3.2. Crear el archivo de variables de entorno

```powershell
Copy-Item .env.example .env
```

Abre `.env` y reemplaza los valores de ejemplo:

```dotenv
DB_USER=ECORED
DB_PASSWORD=REEMPLAZAR
DB_DSN=REEMPLAZAR_CON_CADENA_TLS
```

Pega el descriptor TLS completo en una sola línea y sin comillas externas. Usa la contraseña del usuario ECORED, no la de ADMIN. No publiques `.env` ni lo muestres en el video.

<img width="2744" height="1428" alt="image" src="https://github.com/user-attachments/assets/68188fa2-a66f-4964-ba1d-7710accecd3f" />
Se cambian los datos, por los que son

## Fase 4. Ejecutar y probar desde VS Code

### Paso 4.1. Instalar las dependencias

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```
<img width="2136" height="1388" alt="image" src="https://github.com/user-attachments/assets/70bda0de-e217-42bf-81b9-9d33bd27095e" />
Se crea el entorno virtual y se intalan las dependencias

### Paso 4.2. Ejecutar el backend

```powershell
.\.venv\Scripts\python.exe app.py
```
<img width="910" height="206" alt="image" src="https://github.com/user-attachments/assets/e8f8bfed-b9d2-4d6b-a49f-2b91dc7d88bb" />
Acá se comprueba que se tiene el JSON, lo que quiere decir que ya se esta conectado a Oracle y se puede abrir

Abre http://localhost:5000/api/estado. El resultado esperado es:

```json
{"esquema":"ECORED","estado":"ok"}
```

Si falla, verifica la IP autorizada, el estado Available, la cadena TLS y las credenciales.

### Paso 4.3. Registrar una empresa

Abre http://localhost:5000, utiliza el acceso simulado y registra:
<img width="878" height="694" alt="image" src="https://github.com/user-attachments/assets/a5c873c0-6050-458e-a3d4-929f6f8f3ae6" />
Se ingresa antes de hacer lo siguiente:


| Campo | Valor |
|---|---|
| Nombre | Reciclar Bogotá |
| NIT | 900123456-1 |
| Ciudad | Bogotá |
| Sector | Reciclaje |

Pulsa **Guardar empresa**.
<img width="906" height="822" alt="image" src="https://github.com/user-attachments/assets/e0733914-06a3-4731-8d0d-437723f186fe" />
Acá se crea la empresa y queda guardada exitosamente

### Paso 4.4. Registrar un material

En Materiales registra:

| Campo | Valor |
|---|---|
| Empresa | Reciclar Bogotá |
| Tipo de material | Cartón |
| Cantidad | 80 |
| Unidad | kg |
| Ubicación | Bodega principal |

Pulsa **Guardar publicación**.

<img width="884" height="756" alt="image" src="https://github.com/user-attachments/assets/34f15ee9-76c3-49af-9ae9-81b924ff1523" />
Se agrega en materiales la publicación


### Paso 4.5. Verificar la información en Oracle

En Database Actions, ingresa con ECORED y ejecuta:

```sql
SELECT * FROM empresas;
SELECT * FROM materiales;
```
<img width="2750" height="1296" alt="image" src="https://github.com/user-attachments/assets/571cf702-e760-42ac-baf2-2798ddb63ad0" />
Se comprueba que se guardo la información de materiales

Comprueba la relación entre ambas tablas:

```sql
SELECT e.nombre, m.tipo_material, m.cantidad, m.unidad
FROM empresas e
JOIN materiales m ON e.id_empresa = m.id_empresa;
```
<img width="2762" height="1280" alt="image" src="https://github.com/user-attachments/assets/0a22cae2-ca7d-448f-881d-7fe62ef876fb" />
Se comprueba la relación entre ambas tablas


Detén el backend con `Ctrl+C`.
<img width="2842" height="1522" alt="image" src="https://github.com/user-attachments/assets/2911d3e1-8358-42c7-8321-97e1b1a59e54" />
Se finaliza el servidor local

## Fase 5. Construir y ejecutar el contenedor Docker

### Paso 5.1. Crear el Dockerfile

En la carpeta principal crea un archivo `Dockerfile` sin extensión:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
COPY frontend/ frontend/
EXPOSE 5000
CMD ["python", "app.py"]
```
<img width="2766" height="1508" alt="image" src="https://github.com/user-attachments/assets/e3fff0de-f5c1-4f5a-9ea0-123e693e3ff3" />
Se crea el archivo dockerfile


`FROM` selecciona Python, `WORKDIR` establece la carpeta de trabajo, `COPY` copia archivos, `RUN` instala dependencias, `EXPOSE` documenta el puerto y `CMD` inicia el backend.

### Paso 5.2. Construir la imagen

Abre Docker Desktop y ejecuta en la terminal:

```powershell
docker build -t ecored-oracle:v1 .
docker images
```
<img width="2302" height="1460" alt="image" src="https://github.com/user-attachments/assets/40ed4661-6300-4ef8-82c8-f32b278d9d69" />
Se construye la imagen

En **Images** comprueba que aparezca `ecored-oracle:v1`.
<img width="1918" height="786" alt="image" src="https://github.com/user-attachments/assets/00618bed-c7d7-4c4b-bb60-3c18c4b1e48b" />
Se verifica que se crearon exaitosamente


### Paso 5.3. Ejecutar el contenedor

```powershell
docker run -d --name ecored-container -p 127.0.0.1:8080:5000 --env-file .env ecored-oracle:v1
```
<img width="2840" height="1468" alt="image" src="https://github.com/user-attachments/assets/f85c0c1f-0a26-40e6-b52b-cbd4c0d0eda8" />
Se comprueba en la app que si esta corriendo

`-p` conecta el puerto 8080 local con el 5000 del contenedor. `--env-file` proporciona las variables de conexión sin incorporarlas a la imagen. En Docker Desktop selecciona **Containers** y comprueba el estado del contenedor.

### Paso 5.4. Probar la aplicación

Abre http://localhost:8080. Ingresa con el acceso simulado, comprueba los registros existentes y registra otra empresa y otro material. Verifica los nuevos datos en Oracle con las consultas del paso 4.5.

### Paso 5.5. Comprobar la persistencia de los datos

```powershell
docker stop ecored-container
docker start ecored-container
```
<img width="884" height="900" alt="image" src="https://github.com/user-attachments/assets/9e2337fc-0d5c-4cbb-a066-cd6960ce2a02" />
Se crea la empresa para comprobar el funcionamiento{
<img width="950" height="1024" alt="image" src="https://github.com/user-attachments/assets/1df5643d-9145-4079-b928-865dcf684f39" />
Se crea el material y funciona exitosamente

Vuelve a abrir http://localhost:8080 y comprueba que los registros continúan disponibles.
<img width="2426" height="1388" alt="image" src="https://github.com/user-attachments/assets/0fba2a56-632b-4f05-9a64-d3fe66f7b561" />
<img width="2878" height="1620" alt="image" src="https://github.com/user-attachments/assets/22db4e18-57d7-410c-b5e4-2bfda0e70fb7" />
Se reinicia el contenedor

<img width="942" height="1026" alt="image" src="https://github.com/user-attachments/assets/1518bb20-051b-4cc5-815b-38f320ec74d5" />
Se atualiza la pagina y siguen los datos registrados correctamente



## Reto y entregable

Graba un video de máximo cinco minutos mostrando las tablas, la prueba desde VS Code, el Dockerfile, la imagen y el contenedor en Docker Desktop, y el registro de una nueva empresa y un material con su verificación en Oracle. Explica por qué los registros permanecen al reiniciar el contenedor y cómo se relacionan las tablas. No muestres credenciales.

## Referencias

- [Crear una instancia Autonomous Database](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-provision.html)
- [Configurar acceso TLS](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/support-tls-mtls-authentication.html)
- [Conectar Python sin wallet](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/connecting-python-tls.html)
- [Crear usuarios de base de datos](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/manage-users-create.html)
- [Habilitar Database Actions para usuarios de base de datos](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/connect-database-actions.html)
