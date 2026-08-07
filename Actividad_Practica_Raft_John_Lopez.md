<table style="width: 100%; border: none; border-collapse: collapse; background-color: transparent;">
  <tr style="border: none; background-color: transparent;">
    <td style="width: 120px; border: none; padding: 10px; vertical-align: middle; background-color: transparent;">
      <img src="logo-puce-manabi.png" alt="Logo PUCE Manabí" style="width: 100px; height: auto;" />
    </td>
    <td style="border: none; padding: 10px; vertical-align: middle; line-height: 1.5; background-color: transparent;">
      <h2 style="margin: 0;">Pontificia Universidad Católica del Ecuador Sede Manabí</h2>
      <h3 style="margin: 5px 0 0 0;">Carrera de Ingeniería de Software</h3>
    </td>
  </tr>
</table>

---

# Actividad Práctica: Simulación y Tolerancia a Fallos con Raft

- **Asignatura:** Sistemas Distribuidos
- **Modalidad:** Individual
- **Herramientas:** MongoDB Community Server 8.3.7, mongosh 2.9.2, Windows PowerShell y Visual Studio Code
- **Estudiante:** John Steven Lopez Velez
- **Replica Set:** `rsEmpresa`
- **Base de datos:** `empresaRaft`
- **Fecha de verificación final:** 06/08/2026

---

## 1. Objetivo

Comprender de forma práctica el comportamiento de un sistema distribuido con elección automática de líder, replicación por mayoría y tolerancia a fallos mediante un **Replica Set de MongoDB**, utilizando tres instancias locales para representar un líder y dos seguidores.

> MongoDB utiliza su propio protocolo de replicación y elecciones para Replica Sets. En esta práctica se emplea como simulación académica de los conceptos estudiados en Raft: líder, seguidores, quórum, elecciones, heartbeats y recuperación ante fallos.

---

## 2. Topología implementada

| Nodo | Puerto | Ruta de datos | Replica Set |
|---|---:|---|---|
| Nodo 1 | `27017` | `C:\prueba_raft\data1` | `rsEmpresa` |
| Nodo 2 | `27018` | `C:\prueba_raft\data2` | `rsEmpresa` |
| Nodo 3 | `27019` | `C:\prueba_raft\data3` | `rsEmpresa` |

Los nodos fueron iniciados en terminales independientes mediante:

```powershell
& "C:\Program Files\MongoDB\Server\8.3\bin\mongod.exe" --port 27017 --dbpath "C:\prueba_raft\data1" --replSet "rsEmpresa"
& "C:\Program Files\MongoDB\Server\8.3\bin\mongod.exe" --port 27018 --dbpath "C:\prueba_raft\data2" --replSet "rsEmpresa"
& "C:\Program Files\MongoDB\Server\8.3\bin\mongod.exe" --port 27019 --dbpath "C:\prueba_raft\data3" --replSet "rsEmpresa"
```

Antes de ejecutar el laboratorio se detuvo el servicio independiente de MongoDB de Windows para evitar que ocupara el puerto `27017`:

```powershell
Stop-Service MongoDB
```

---

## 3. Inicialización del Replica Set

La configuración inicial del clúster se realizó con:

```javascript
rs.initiate({
  _id: "rsEmpresa",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
})
```

La operación devolvió `ok: 1`, confirmando la creación del Replica Set.

### Evidencia 1 — Inicialización con `rs.initiate()`

![Inicialización del Replica Set rsEmpresa](evidencias/evidencia_01_inicializacion_replica_set.png)

---

## 4. Verificación de roles del clúster

Durante la demostración final, después de levantar nuevamente los tres nodos y recuperar el estado del Replica Set, se obtuvo:

- `localhost:27017` → **SECONDARY**
- `localhost:27018` → **PRIMARY**
- `localhost:27019` → **SECONDARY**
- Los tres miembros con `health/salud = 1`

El hecho de que `27018` fuese PRIMARY en esta ejecución es válido: el liderazgo no está asociado permanentemente a un puerto; depende de la elección vigente del Replica Set.

### Evidencia 2 — Estado del Replica Set antes del fallo

![Estado del Replica Set antes del fallo](evidencias/evidencia_02_estado_replica_set.png)

---

## 5. Escritura con quórum mayoritario

La escritura de prueba se realizó sobre el PRIMARY activo (`27018`) utilizando explícitamente `writeConcern: { w: "majority" }`:

```javascript
use empresaRaft

db.registros.insertOne(
  {
    estudiante: "John Steven Lopez Velez",
    actividad: "Demostración final del algoritmo Raft",
    mensaje: "Escritura confirmada mediante mayoría del Replica Set",
    fecha: new Date()
  },
  {
    writeConcern: {
      w: "majority",
      wtimeout: 5000
    }
  }
)
```

MongoDB respondió con `acknowledged: true`. Al consultar posteriormente la colección se observaron dos registros persistentes y `countDocuments()` devolvió `2`.

El uso de `w: "majority"` obliga a que la escritura sea confirmada por la mayoría de los miembros con derecho a voto antes de considerarla exitosa. En un clúster de tres miembros, el quórum requerido es de dos.

### Evidencia 3 — Escritura con `writeConcern: "majority"`

![Escritura con Write Concern majority](evidencias/evidencia_03_escritura_majority.png)

---

## 6. Simulación de caída del líder (Failover)

En la demostración final el PRIMARY activo era `localhost:27018`. Para simular una falla física se identificó el proceso que escuchaba en dicho puerto y se detuvo:

```powershell
$pid27018 = (Get-NetTCPConnection -LocalPort 27018 -State Listen).OwningProcess
Stop-Process -Id $pid27018 -Force
```

La comprobación posterior devolvió:

```text
TcpTestSucceeded : False
```

Después de unos segundos, los dos miembros sobrevivientes realizaron una nueva elección. El nodo `localhost:27019` pasó automáticamente a ser **PRIMARY**.

La verificación con `db.hello()` mostró:

```text
nodoActual: 'localhost:27019'
rol: 'PRIMARY'
primaryActual: 'localhost:27019'
esPrimary: true
esSecondary: false
```

Al consultar `db.registros.find().pretty()` y `db.registros.countDocuments()`, los dos registros continuaron disponibles. Esto demuestra que la escritura confirmada por mayoría sobrevivió a la pérdida del líder anterior.

### Evidencia 4 — Nuevo PRIMARY y persistencia de los datos

![Failover y nuevo PRIMARY](evidencias/evidencia_04_failover_nuevo_primary.png)

---

## 7. Estado final de los nodos sobrevivientes

Después del failover se verificó el nodo `27017` mediante `db.hello()`. El resultado indicó:

- `27017` → **SECONDARY**
- `27019` → **PRIMARY**

También se comprobaron los tres puertos:

| Puerto | Estado final |
|---:|---|
| `27017` | Encendido (`True`) |
| `27018` | Apagado (`False`) |
| `27019` | Encendido (`True`) |

De esta manera, el clúster conserva dos de sus tres miembros y mantiene el quórum necesario para continuar funcionando.

### Evidencia 5 — PRIMARY/SECONDARY sobrevivientes y líder anterior apagado

![Nodos sobrevivientes y puerto 27018 apagado](evidencias/evidencia_05_nodo_caido_supervivientes.png)

---

# 8. Cuestionario de Comprensión

## Pregunta 1

**¿Por qué son necesarios un mínimo de 3 nodos para tolerar la caída de 1 nodo en el algoritmo Raft? Explique matemáticamente usando el concepto de Quórum (Mayoría).**

### Respuesta

Para tomar decisiones seguras, el sistema necesita la mayoría absoluta de los miembros. El tamaño del quórum se obtiene mediante:

```text
Quórum = floor(N / 2) + 1
```

Para `N = 3`:

```text
Quórum = floor(3 / 2) + 1
Quórum = 1 + 1
Quórum = 2 nodos
```

Por lo tanto, un clúster de tres nodos puede perder un miembro y todavía conservar dos nodos disponibles, es decir, la mayoría necesaria para elegir un líder y confirmar operaciones. En la demostración, al caer `27018`, continuaron activos `27017` y `27019`; esos dos miembros formaron el quórum y `27019` fue elegido nuevo PRIMARY.

Con únicamente dos nodos, el quórum también sería dos. Si uno fallara, quedaría un solo nodo y ya no existiría mayoría. En general, para tolerar `f` fallos se requieren al menos `2f + 1` miembros; para tolerar un fallo se necesitan tres.

---

## Pregunta 2

**Describa qué ocurre paso a paso en los nodos seguidores desde el momento en que se apaga el Líder hasta que se elige al nuevo Líder. Utilice los conceptos de Election Timeout y Heartbeats.**

### Respuesta

1. El PRIMARY envía periódicamente **heartbeats** a los SECONDARY para indicar que continúa disponible.
2. Cuando el PRIMARY deja de responder, los seguidores dejan de recibir esos heartbeats.
3. Cada seguidor posee un **Election Timeout**. Si vence el tiempo de espera sin recibir señales válidas del líder, se inicia un proceso de elección.
4. Un miembro elegible se presenta como candidato y solicita votos a los demás miembros disponibles.
5. Para convertirse en líder debe obtener la mayoría de votos del Replica Set. En un grupo de tres miembros se requieren dos votos.
6. En la demostración final, después de apagar el PRIMARY `27018`, permanecieron activos `27017` y `27019`. Se alcanzó la mayoría y `27019` fue elegido como nuevo PRIMARY.
7. `27017` permaneció como SECONDARY y reconoció a `27019` como líder vigente.
8. Una vez completada la elección, el nuevo PRIMARY vuelve a emitir heartbeats y el clúster recupera un estado estable con los miembros disponibles.

---

## Pregunta 3

**Si se realiza una escritura utilizando un Write Concern de `{ w: 1 }` y el líder cae inmediatamente antes de replicar el dato a los seguidores, ¿qué sucederá con ese dato cuando un seguidor sea elegido nuevo líder? Explique cómo se resuelve esta inconsistencia.**

### Respuesta

Con `{ w: 1 }`, el cliente puede recibir confirmación cuando solamente el PRIMARY ha aceptado localmente la operación. Esa confirmación no garantiza que el dato ya se encuentre replicado en una mayoría.

Si el PRIMARY cae antes de enviar la operación a los seguidores, el nuevo líder puede no tener ese dato. En ese escenario, la escritura puede perderse o ser revertida cuando el miembro antiguo vuelva al conjunto, porque el historial aceptado por la mayoría se convierte en la referencia válida del Replica Set.

Por esta razón, en la práctica se utilizó `writeConcern: { w: "majority" }`. La operación no fue confirmada hasta alcanzar la mayoría del clúster, lo que permitió que los registros continuaran disponibles después de apagar el PRIMARY `27018` y elegir a `27019` como nuevo líder.

---

## Pregunta 4

**¿Qué papel cumple el “Término” (Term) o época de elecciones en Raft? ¿Cómo ayuda a detectar y resolver conflictos entre líderes antiguos y nuevos?**

### Respuesta

El término funciona como un contador lógico que separa las diferentes épocas de liderazgo. Cada nueva elección pertenece a un término posterior. Los mensajes entre miembros incluyen información de la época vigente, lo que permite distinguir líderes actuales de información obsoleta.

Su importancia radica en que:

- permite identificar cuál elección es más reciente;
- evita aceptar instrucciones pertenecientes a un líder antiguo;
- obliga a un nodo a abandonar el liderazgo cuando descubre una época posterior;
- evita que dos líderes antiguos sean considerados válidos simultáneamente;
- contribuye a que el historial confirmado por mayoría permanezca consistente.

En la práctica se observó un cambio real de liderazgo: `27018` era PRIMARY antes del fallo y, después de la elección, `27019` pasó a ser PRIMARY. Conceptualmente, este cambio representa una nueva época de liderazgo del clúster.

---

## Pregunta 5

**Al volver a encender el nodo que falló, ¿recupera automáticamente el puesto de Líder? ¿En qué estado se incorpora y cómo actualiza su historial de datos?**

### Respuesta

No. El nodo que regresa no recupera automáticamente el puesto de PRIMARY únicamente por haber sido líder anteriormente. El liderazgo válido pertenece al miembro elegido por la mayoría en la elección vigente.

Cuando el nodo caído vuelve a incorporarse, normalmente entra como **SECONDARY**. A continuación compara su estado con el PRIMARY actual y replica desde el *oplog* las operaciones que le falten hasta sincronizarse con el historial vigente del conjunto.

Si tuviera operaciones locales que nunca alcanzaron una mayoría y que entran en conflicto con el historial actual, esas operaciones no pueden imponerse al resto del clúster y deben ser revertidas durante el proceso de sincronización/rollback.

En la demostración final el miembro que se detuvo fue `27018` y el nuevo PRIMARY elegido fue `27019`. Por tanto, al volver a iniciar `27018`, el comportamiento esperado es que se reincorpore como SECONDARY y sincronice los cambios desde el PRIMARY `27019`, salvo que ocurra posteriormente una nueva elección.

---

## 9. Resumen del resultado experimental

| Momento | 27017 | 27018 | 27019 |
|---|---|---|---|
| Antes del fallo | SECONDARY | **PRIMARY** | SECONDARY |
| Fallo provocado | SECONDARY | **APAGADO** | En elección |
| Después del failover | SECONDARY | **APAGADO** | **PRIMARY** |

- Escritura con `w: "majority"`: **confirmada** (`acknowledged: true`).
- Registros disponibles después del fallo: **2**.
- Miembros activos después del fallo: **2 de 3**.
- Quórum conservado: **sí**.
- Servicio de lectura/escritura desde el nuevo PRIMARY: **disponible**.

---

## 10. Conclusión

La práctica permitió comprobar experimentalmente los conceptos principales asociados al consenso y la tolerancia a fallos estudiados con Raft. Se desplegaron tres instancias independientes de MongoDB dentro del Replica Set `rsEmpresa`, se verificó la existencia de un único PRIMARY y dos SECONDARY y se realizó una escritura protegida con `writeConcern: "majority"`.

Durante la demostración final, `27018` era el PRIMARY activo. Al detener ese proceso, los miembros `27017` y `27019` conservaron la mayoría del clúster y efectuaron una nueva elección. `27019` fue promovido automáticamente a PRIMARY, mientras `27017` permaneció como SECONDARY. Los dos registros almacenados antes del fallo continuaron disponibles, demostrando que la caída de un nodo no produjo pérdida de las operaciones confirmadas por mayoría.

El experimento evidencia la importancia del quórum, los heartbeats, la elección automática de líder y la replicación de datos para mantener disponibilidad y consistencia frente a la falla de un miembro del sistema distribuido.
