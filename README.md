# LOWPOLY ARENA

FPS multijugador LAN. Lowpoly. Movimiento Quake-style con strafe-jumping, 3 armas (pistol, shotgun, AWP con scope), modo deathmatch.

## Descargar

Última versión: [**Releases**](https://github.com/lujangrego99/lowpoly-arena-public/releases/latest)

Descargás el `.exe` y listo. Solo Windows.

## Cómo jugar

1. Doble click en `lowpoly-arena.exe`.
2. Si Windows pide permiso de firewall, marcá **"Redes privadas"** y aceptá.
3. Ponés tu nombre.
4. **Para crear partida**: click en **HOST**.
5. **Para unirte**: la lista de partidas en la red aparece sola si ambos están en el mismo WiFi. Doble click en una para entrar. Si no aparece, escribí la IP del host a mano (en Windows: `cmd` → `ipconfig` → "Dirección IPv4").

## ⚠ Windows va a decir que el archivo es "sospechoso"

Es normal — pasa con cualquier programa hecho por un dev independiente que no pagó un certificado de firma digital ($120/año). **El juego no tiene virus**, podés verificar el código fuente en el repo privado.

### Al descargar
Edge / Chrome muestra: *"lowpoly-arena.exe no se descarga habitualmente"* con botones Cancelar / Eliminar.
- Click en la flechita ↓ junto a **"Eliminar"** → **"Mantener"** → **"Mantener de todos modos"**.

### Al abrir
Windows Defender muestra una pantalla azul: *"Windows protegió tu PC"*.
- Click en **"Más información"** (texto chico abajo).
- Aparece un botón nuevo: **"Ejecutar de todos modos"**. Click ahí.

Solo lo hacés la primera vez. La próxima ya no pregunta.

### Si Windows directamente borra el .exe
Tu antivirus (Windows Defender u otro) puede haberlo puesto en cuarentena.
- Defender: abrí "Seguridad de Windows" → "Protección contra virus y amenazas" → "Historial de protección" → encontrar "lowpoly-arena.exe" y restaurarlo.
- Otro antivirus: agregalo a la lista de exclusiones / archivos confiables.

## Controles

| Tecla | Acción |
|---|---|
| **WASD** | Mover |
| **Espacio** | Saltar (con strafe-jumping) |
| **Shift** | Caminar |
| **Mouse** | Mirar |
| **Click izq** | Disparar |
| **Click der** | Scope (AWP) |
| **R** | Recargar |
| **1 / 2 / 3** | Cambiar arma |
| **Tab** | Scoreboard |
| **Esc** | Pausa / salir al menú |

## Update automático

Cuando abrís el juego, te avisa si hay versión nueva y te tira un botón para descargarla. La instalación es manual: bajás el `.exe` nuevo y reemplazás el viejo.

---

Código fuente: privado.
