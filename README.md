# Playbook Lynis — Auditoría de seguridad y hardening de Linux

Guía práctica para entender, instalar y probar Lynis en una máquina virtual Debian 13 sobre Proxmox: auditar el sistema, interpretar los resultados, aplicar mejoras y medir el progreso.

## Índice

1. [Qué es Lynis](#qué-es-lynis)
2. [Ejemplo sencillo: la inspección de seguridad de una casa](#ejemplo-sencillo-la-inspección-de-seguridad-de-una-casa)
3. [Requisitos del laboratorio](#requisitos-del-laboratorio)
4. [Instalación](#instalación)
5. [Pruebas](#pruebas)
6. [Comandos favoritos](#comandos-favoritos)
7. [Buenas prácticas](#buenas-prácticas)
8. [Fuentes](#fuentes)

---

## Qué es Lynis

Lynis es una herramienta de código abierto, mantenida por CISOfy, que audita la seguridad de un sistema Linux desde dentro. Revisa cientos de puntos de configuración (SSH, contraseñas, cortafuegos, permisos, kernel, servicios, actualizaciones, logs…) y entrega:

| Resultado | Qué es |
| --- | --- |
| **Warnings** | Problemas importantes que conviene corregir |
| **Suggestions** | Mejoras recomendadas, cada una con un código (por ejemplo `SSH-7408`) |
| **Hardening index** | Nota de 0 a 100 que resume lo endurecido que está el sistema |

Lynis **no cambia nada**: solo revisa y recomienda. No necesita agente ni servidor: es un script que se ejecuta y termina.

### Cómo encaja con otras herramientas

| Herramienta | Pregunta que responde |
| --- | --- |
| Trivy | ¿Tengo software con vulnerabilidades conocidas? |
| Gitleaks | ¿Hay secretos en mi código o en su historial? |
| CrowdSec | ¿Me están atacando ahora y cómo los bloqueo? |
| **Lynis** | ¿Está mi sistema bien configurado? |

## Ejemplo sencillo: la inspección de seguridad de una casa

Lynis es como un técnico que inspecciona la seguridad de una casa. No dice si las cerraduras tienen un defecto de fábrica (eso es Trivy). Dice: "la ventana del baño no cierra con llave, la alarma no tiene código, la llave de repuesto está debajo del felpudo". Entrega una lista de mejoras y una nota general, y el propietario decide qué arreglar.

## Requisitos del laboratorio

Basta una VM Debian 13 en Proxmox con salida a internet y un usuario con sudo. Lynis es muy ligero: 1 vCPU y 1 GB de RAM son suficientes.

### Snapshot antes de empezar (en el host Proxmox)

```bash
qm snapshot <VMID> antes-lynis
```

- Crea un punto de restauración. En las pruebas se cambia la configuración de SSH y se instalan paquetes, así que es importante poder volver atrás.
- Para volver a él: `qm rollback <VMID> antes-lynis`.

## Instalación

Debian incluye su propio paquete `lynis`, pero puede ir por detrás de la última versión. El propio proyecto recomienda el repositorio oficial de CISOfy. La versión más reciente es la 3.1.7 (junio de 2026).

### 1. Herramientas previas y clave del repositorio

```bash
sudo apt-get update
sudo apt-get install -y curl gnupg
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://packages.cisofy.com/keys/cisofy-software-public.key | gpg --dearmor | sudo tee /etc/apt/keyrings/cisofy-software-public.gpg > /dev/null
```

- Descarga la clave pública de CISOfy para que `apt` verifique la firma de los paquetes.
- Se guarda en `/etc/apt/keyrings` (y no en `/etc/apt/trusted.gpg.d`) para que la clave solo valga para este repositorio.

### 2. Añadir el repositorio

```bash
echo "deb [arch=amd64,arm64 signed-by=/etc/apt/keyrings/cisofy-software-public.gpg] https://packages.cisofy.com/community/lynis/deb/ stable main" | sudo tee /etc/apt/sources.list.d/cisofy-lynis.list
sudo apt-get update
apt policy lynis
```

- Añade el repositorio oficial y muestra de dónde vendrá el paquete. La versión **Candidate** debe venir de `packages.cisofy.com`.

### 3. Instalar y verificar

```bash
sudo apt-get install -y lynis
lynis show version
```

- Instala Lynis y muestra la versión instalada.

## Pruebas

### 1. Primera auditoría

```bash
sudo lynis audit system
```

- `audit system` revisa el sistema completo. Necesita `sudo` para leer ficheros de configuración protegidos.
- Tarda uno o dos minutos y se detiene al final de cada bloque esperando Enter. Para evitar las pausas, añade `--quick`.

Cómo leer la pantalla:

| Marca | Color | Significado |
| --- | --- | --- |
| `[ OK ]` / `[ FOUND ]` | Verde | Comprobación correcta |
| `[ SUGGESTION ]` | Amarillo | Mejora recomendada |
| `[ WARNING ]` | Rojo | Problema importante |

Al final aparecen las secciones **Warnings**, **Suggestions** y el **Hardening index**. Apunta la nota para compararla después: en una Debian recién instalada suele estar entre 55 y 65.

### 2. Leer los resultados

| Fichero | Contenido |
| --- | --- |
| `/var/log/lynis.log` | Registro detallado de cada comprobación (para depurar) |
| `/var/log/lynis-report.dat` | Resultados en formato `clave=valor` (para filtrar o automatizar) |

```bash
sudo grep "^warning\[\]" /var/log/lynis-report.dat
```

- Muestra solo los avisos, con la forma `warning[]=CÓDIGO|descripción|...`.

```bash
sudo grep "^suggestion\[\]" /var/log/lynis-report.dat | cut -d'|' -f1,2
```

- Muestra las sugerencias. `cut -d'|' -f1,2` corta cada línea por `|` y conserva el código y la descripción.

```bash
sudo grep "^hardening_index" /var/log/lynis-report.dat
```

- Muestra solo la nota.

```bash
sudo lynis show details SSH-7408
```

- Explica qué revisó una comprobación concreta y qué encontró. Sirve para entender por qué sugiere algo antes de aplicarlo.

### 3. Aplicar mejoras

> [!WARNING]
> No apliques todas las sugerencias a ciegas: algunas pueden romper servicios o dejarte sin acceso. La nota no es un fin en sí misma; lo importante es entender cada cambio.

#### a) Paquetes de seguridad recomendados

```bash
sudo apt-get install -y libpam-tmpdir apt-listchanges debsums
```

| Paquete | Para qué sirve |
| --- | --- |
| `libpam-tmpdir` | Carpeta temporal privada para cada usuario, en vez de compartir `/tmp` |
| `apt-listchanges` | Muestra los cambios importantes de cada paquete al actualizar |
| `debsums` | Comprueba que los ficheros instalados no se han modificado |

#### b) Endurecer SSH

```bash
sudo tee /etc/ssh/sshd_config.d/hardening.conf > /dev/null <<'EOF'
MaxAuthTries 3
X11Forwarding no
AllowTcpForwarding no
ClientAliveCountMax 2
LogLevel VERBOSE
EOF
sudo sshd -t && sudo systemctl reload ssh
```

| Directiva | Efecto |
| --- | --- |
| `MaxAuthTries 3` | Corta la conexión al tercer intento fallido |
| `X11Forwarding no` | Desactiva el reenvío de ventanas gráficas |
| `AllowTcpForwarding no` | Impide usar SSH como túnel hacia otros equipos |
| `ClientAliveCountMax 2` | Cierra antes las sesiones inactivas o colgadas |
| `LogLevel VERBOSE` | Registra más detalle, útil para CrowdSec o un SIEM |

- `sshd -t` valida la configuración y solo si es correcta (`&&`) se recarga SSH.

> [!IMPORTANT]
> No cierres la sesión SSH actual hasta comprobar desde otra terminal que puedes volver a entrar.

#### c) Aviso legal al conectar

```bash
echo "Acceso restringido a personal autorizado. Toda actividad queda registrada." | sudo tee /etc/issue /etc/issue.net
echo "Banner /etc/issue.net" | sudo tee -a /etc/ssh/sshd_config.d/hardening.conf
sudo sshd -t && sudo systemctl reload ssh
```

- `/etc/issue` se muestra en la consola local y `/etc/issue.net` en las conexiones remotas.
- `Banner` hace que SSH muestre el aviso antes de pedir la contraseña.
- `tee -a` añade la línea al final del fichero sin borrar su contenido.

### 4. Volver a auditar y comparar

```bash
sudo lynis audit system --quick
sudo grep "^hardening_index" /var/log/lynis-report.dat
```

- La nota debe subir y las sugerencias corregidas ya no deben aparecer.

```bash
sudo lynis audit system --tests-from-group ssh
```

- Repite solo las comprobaciones de SSH. Es más rápido cuando se ajusta un área concreta.

### 5. Auditoría sin privilegios (opcional)

```bash
lynis audit system --pentest
```

- Sin `sudo`, audita con los permisos de un usuario normal. Muestra qué información podría reunir un atacante que solo tenga una cuenta sin privilegios.

## Comandos favoritos

| Para qué | Comando |
| --- | --- |
| Auditoría completa | `sudo lynis audit system` |
| Auditoría sin pausas | `sudo lynis audit system --quick` |
| Auditar solo un área | `sudo lynis audit system --tests-from-group ssh` |
| Ver los avisos | `sudo grep "^warning\[\]" /var/log/lynis-report.dat` |
| Ver las sugerencias | `sudo grep "^suggestion\[\]" /var/log/lynis-report.dat \| cut -d'\|' -f1,2` |
| Ver la nota | `sudo grep "^hardening_index" /var/log/lynis-report.dat` |
| Detalle de una comprobación | `sudo lynis show details <CÓDIGO>` |
| Ver la versión | `lynis show version` |

## Buenas prácticas

- **Audita antes y después de cada cambio** para medir el efecto real.
- **Prioriza los warnings** sobre las suggestions.
- **Entiende cada sugerencia** con `lynis show details` antes de aplicarla.
- **Guarda los informes** (`lynis-report.dat`) con fecha para ver la evolución del sistema en el tiempo.
- **Combínalo con otras herramientas**: Lynis revisa la configuración, pero no sustituye a un escáner de vulnerabilidades como Trivy ni a una defensa activa como CrowdSec.

## Fuentes

- [Repositorio oficial de Lynis](https://github.com/CISOfy/lynis)
- [Repositorio de paquetes de CISOfy](https://packages.cisofy.com/community/)
