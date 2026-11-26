# Playbook `11_montar_nas_nfs.yml`: NAS del departamento por NFS, solo lectura, en `/mnt/nasDepInfo/PruebaRapidosX3`

**Fecha:** 2026-11-26. Versión final revisada.
**Estado:** sin probar todavía en IF01–IF04. Sintaxis validada y lógica
probada en un entorno de pruebas (ver "Pruebas hechas").

## Objetivo

Que todos los equipos de IF01–IF04 (alumnos y profesor) tengan el NAS
del departamento montado en `/mnt/nasDepInfo/PruebaRapidosX3`, **en solo
lectura**, sin tener que entrar cada vez desde el explorador de archivos.
Para escribir en el NAS se sigue usando
`smb://10.0.X.253/pruebarapidosx3/` desde Nemo, como hasta ahora.

## Alcance y límites

- **Solo los equipos cliente de IF01–IF04.**
- **El NAS no se toca:** es un TrueNAS (2 tarjetas de fibra de 10 Gbps)
  que gestiona otro profesor. El playbook se adapta a como esté
  exportado.
- **El aula de distancia queda fuera** (`10.0.32.x`, Ubuntu 26, la
  gestiona otro profesor). Solo se usó como referencia.

## Datos de partida

**IP del NAS en cada aula:** el NAS tiene una pata en cada red, siempre
en la `.253`. Subredes según `macs.csv` del repositorio:

| Aula | Red | IP del NAS |
|---|---|---|
| IF01 | `10.0.16.x` | `10.0.16.253` |
| IF02 | `10.0.13.x` | `10.0.13.253` |
| IF03 | `10.0.10.x` | `10.0.10.253` |
| IF04 | `10.0.22.x` | `10.0.22.253` |

El playbook no usa esta tabla: cada equipo saca la X del tercer número
de su propia IP. Así no hay que mantener otra copia del mapeo aula →
subred (que ya está repetido en tres sitios del repositorio).

**Exportaciones del NAS** (`showmount -e 10.0.32.253`, 26/11):
```
/mnt/DiscosRapidos/PruebaRapidosX3 *
/mnt/DiscosRapidos/LiveCDs         (everyone)
```
- La ruta NFS **distingue mayúsculas** y no coincide con el nombre del
  recurso SMB (`pruebarapidosx3`).
- `*` / `(everyone)`: cualquier equipo puede montarlas.

**Montaje del aula de distancia** (`SMRD-15`), del que se copia el
esquema de carpetas:
```
# /etc/fstab
10.0.32.253:/mnt/DiscosRapidos/PruebaRapidosX3 /mnt/nasDepInfo/PruebaRapidosX3 nfs ro,defaults,_netdev 0 0
# findmnt
nfs4  ro,relatime,vers=4.2,rsize=1048576,wsize=1048576
```
`/mnt/nasDepInfo` es una carpeta local y cada exportación se monta en
una subcarpeta con su nombre. El NAS acepta NFS 4.2 sin configurar nada.

**Código que ya existe en el repositorio** (revisado para no
contradecirlo):
- `Ubuntu/ansible/roles/clienteNAS`: rol del aula de distancia (Ubuntu).
  Descubre solo todas las exportaciones con `showmount -e` y las monta en
  solo lectura bajo `/mnt/nasDepInfo/<nombre>`. Está comentado en
  `roles.yaml` y apunta por defecto a `10.0.1.100`.
- `Mint/ansible/pruebas/2-NFSdeNAS/MapeaNFSnas.yaml`: prueba antigua que
  montaba la misma exportación en `/mnt/nasFast`.
- Se mantiene la misma carpeta (`/mnt/nasDepInfo/PruebaRapidosX3`) que
  `clienteNAS`, y se aplica el arreglo que ese rol necesitó el 05/06 (ver
  paso 4 abajo).

## Qué hace el playbook, por equipo

1. **Comprobaciones previas.** Que `nas_export` sea una ruta absoluta y
   que el equipo esté en una red `10.0.X`. Si no, se para con un mensaje
   claro.
2. **Instala `nfs-common`.** Espera hasta 3 min si las actualizaciones
   automáticas tienen ocupado `apt`.
3. **Comprueba que el NAS responde** en el puerto 2049 (NFS).
4. **Crea `/mnt/nasDepInfo` y el punto de montaje**, pero el punto de
   montaje solo si no hay ya algo montado. Al relanzar el playbook, la
   carpeta ya tiene el NAS montado en solo lectura, y cambiarle permisos
   fallaría con `Read-only file system`.
5. **Escribe la línea en `/etc/fstab`** y activa
   `mnt-nasDepInfo-PruebaRapidosX3.automount`:
   ```
   10.0.X.253:/mnt/DiscosRapidos/PruebaRapidosX3 /mnt/nasDepInfo/PruebaRapidosX3 nfs ro,soft,timeo=50,retrans=2,_netdev,nofail,x-systemd.automount,x-systemd.idle-timeout=600,x-systemd.mount-timeout=15,x-gvfs-show,x-gvfs-name=NAS 0 0
   ```
6. **Verifica el resultado** y se para con un error si:
   - el NAS no ha llegado a montarse;
   - el montaje no tiene `ro`;
   - se consigue crear un archivo de prueba.

### Las opciones de montaje, explicadas

| Opción | Para qué |
|---|---|
| `ro` | Solo lectura |
| `soft,timeo=50,retrans=2` | Si el NAS deja de responder, error en unos 30 s (5 + 10 + 15) en vez de dejar Nemo colgado. Es seguro porque no se escribe |
| `_netdev,nofail` | El arranque no espera al NAS ni falla si no responde |
| `x-systemd.automount` | Monta al primer acceso, no al arrancar |
| `x-systemd.idle-timeout=600` | Desmonta tras 10 min sin uso |
| `x-systemd.mount-timeout=15` | Plazo máximo para cada intento de montaje |
| `x-gvfs-show,x-gvfs-name=NAS` | Aparece "NAS" en la barra lateral de Nemo para todos los usuarios (sin probar con automount) |

Diferencias con el aula de distancia, a propósito: allí se monta al
arrancar y sin `nofail` ni `soft`, así que si el NAS falla el arranque o
Nemo pueden quedarse esperando.

## Variables (todas opcionales)

| Variable | Por defecto | Para qué |
|---|---|---|
| `nas_export` | `/mnt/DiscosRapidos/PruebaRapidosX3` | Ruta exportada (sin `/` final) |
| `nas_subred` | se deduce de la IP | Forzar la X (p. ej. `10`) |
| `nas_nfs_vers` | vacío (negocia; el NAS da 4.2) | Fijar versión, p. ej. `4.2` o `3` |
| `nas_nombre_nemo` | `NAS` | Etiqueta en la barra lateral de Nemo |
| `nas_desmontar` | `false` | `true`: desmonta, quita la línea de fstab y borra el punto de montaje (conserva `/mnt/nasDepInfo`) |

## Seguridad: qué garantiza el solo lectura

NFS normal no pide usuario ni contraseña: reconoce equipos (IP) y
números de usuario, no personas. Una analogía: es un conserje que deja
entrar a quien lleve la tarjeta del color correcto, sin mirar la cara.

- Como la exportación está abierta (`*`) y no la controlamos, **el solo
  lectura depende de la opción `ro` del montaje**. Un usuario sin sudo no
  puede quitarla, y el playbook comprueba que está.
- Riesgo fuera de nuestro alcance: un portátil conectado a la red de un
  aula podría montar la carpeta por su cuenta y, si la exportación no es
  de solo lectura en TrueNAS, escribir. Si se considera importante, se le
  comenta al responsable del NAS (marcar la exportación como *Read Only*
  o limitarla a las redes de las aulas, incluida `10.0.32.0/24`).

## Cómo lanzarlo

Desde el equipo del profesor, como siempre. **Ajustar el nombre del
inventario a la copia local:** los inventarios de IF01–IF04 no están en
el repositorio, y en los documentos anteriores aparece unas veces
`inventarios/IF03.ini` y otras `inventarios/if03.ini`. Si el número `11`
ya está usado en tu carpeta de playbooks, renombra el fichero.

```bash
# 1. Piloto en un equipo de IF03
ansible-playbook -i inventarios/if03.ini playbooks/11_montar_nas_nfs.yml \
    -u ansible-admin --limit IF03-21

# 2. Aula completa (repetir con cada inventario: if01, if02, if03, if04)
ansible-playbook -i inventarios/if03.ini playbooks/11_montar_nas_nfs.yml -u ansible-admin

# Simulación sin cambiar nada (la verificación final no se ejecuta)
...  --check

# Quitarlo
...  -e nas_desmontar=true
```

## Comprobación a mano en un equipo

```bash
systemctl status mnt-nasDepInfo-PruebaRapidosX3.automount
ls /mnt/nasDepInfo/PruebaRapidosX3
findmnt /mnt/nasDepInfo/PruebaRapidosX3     # debe salir nfs4 con "ro"
touch /mnt/nasDepInfo/PruebaRapidosX3/x     # debe dar "Sistema de archivos de solo lectura"
journalctl -u mnt-nasDepInfo-PruebaRapidosX3.mount   # si no monta
```

## Pruebas hechas (26/11, entorno de pruebas sin NAS ni systemd)

- Sintaxis: correcta.
- Equipo fuera de una red `10.0.X`, `nas_subred` inválida o `nas_export`
  con `/` final: se para con el mensaje previsto.
- NAS que no responde: se para con "no responde en el puerto 2049".
- La línea de `/etc/fstab` sale exactamente como arriba. Al relanzar, no
  cambia (idempotente).
- `--check` completo y `nas_desmontar=true`: sin errores.
- **Sin probar:** el montaje real, la activación con systemd y la
  verificación final. Se verá en el piloto.

## Pendiente

- Piloto en `IF03-21`. Comprobar además: reinicio (el montaje vuelve
  solo), arranque con el NAS apagado (no debe colgarse) y que aparece
  "NAS" en Nemo.
- Lanzarlo al resto de IF03 y a IF01, IF02 e IF04.
