# Latino Gang 2

Juega en tu PC con Windows la versión de Xbox Series del juego (`game_scarlett_master.exe`, versión **1.0.2.1**) desde **tu propia copia**. Aquí no hay archivos del juego.

## Descarga

**[Descargar Latino Gang 2 v1.0](https://github.com/cachoPRO25/latino-gang-2/releases/latest/download/Latino-Gang-2-v1.0.zip)** (126 MB)

También está en [Releases](https://github.com/cachoPRO25/latino-gang-2/releases), a la derecha de esta página.

## Lo que necesitas

- Windows 10 u 11 de 64 bits.
- Tarjeta NVIDIA RTX con el driver al día (recomendado 12 GB de memoria de vídeo o más).
- 16 GB de RAM (mejor 32).
- Tu copia del juego: la carpeta donde está `game_scarlett_master.exe`, versión 1.0.2.1.
- Mejor en un SSD NVMe.

## Paso a paso

1. **Descarga** el zip con el enlace de arriba.
2. **Extrae el zip:** clic derecho en `Latino-Gang-2-v1.0.zip` > **Extraer todo...** > **Extraer**. Sale la carpeta **Latino Gang 2**; déjala donde quieras.
   - Siempre en una **carpeta nueva**. No la extraigas encima de Latino Gang 1 ni de otro port.
   - No abras nada desde dentro del zip sin extraerlo.
3. **Abre `Latino Gang 2.exe`** (dentro de la carpeta).
   - Si Windows dice «Windows protegió tu PC», pulsa **Más información** > **Ejecutar de todas formas**.
4. **Elige tu juego:** en **JUEGO** pulsa **Cambiar...** y elige la carpeta donde está `game_scarlett_master.exe`.
5. **Aplica el perfil de NVIDIA:** en **TARJETA NVIDIA** pulsa **Aplicar**. Pide permiso de administrador una sola vez. Sin esto el juego suele cerrarse al terminar de cargar.
6. **Trae tus partidas (opcional):** en **PARTIDAS** pulsa **Importar...**. Las de Latino Gang 1 las encuentra solo.
7. **Ajustes:**
   - **Consola:** Series X con 12 GB de memoria de vídeo o más; Series S con menos.
   - **FPS objetivo:** 30, 40 o 60.
   - **Pantalla:** ventana o sin bordes.
   - **Gen. fotogramas:** 2x recomendado en RTX 40 y 50.
8. **Pulsa JUGAR.**
   - El **primer arranque** prepara todos los shaders: tarda **20-30 minutos** y el mando no responde hasta que la barra de arriba llega al final. Déjalo terminar.
   - Los siguientes arranques tardan alrededor de un minuto.

## En el juego

| Tecla | Qué hace |
| --- | --- |
| F10 | Ajustes (pestaña «Latino Gang 2»; el idioma está en Pantalla > Idioma) |
| F9 | Panel de rendimiento |
| F7 | Primera persona |

Teclado y ratón funcionan desde el principio; mando de Xbox y DualSense también. Para cambiar teclas, copia `controls.example.ini` como `controls.ini` y edítalo.

## Si algo falla

- **«Faltan archivos de Latino Gang 2»:** el zip no se extrajo completo, o se extrajo encima de otra carpeta. Descárgalo otra vez y extráelo en una carpeta nueva.
- **«El juego se cerró con un error»:** responde **Sí** para crear el zip de registros (no lleva tu nombre de usuario) y pásalo.
- **Se cierra al terminar de cargar:** aplica el perfil de NVIDIA (paso 5).
- **Poca memoria de vídeo o va lento:** elige Series S.

## Actualizar a una versión nueva

Las versiones nuevas salen en [Releases](https://github.com/cachoPRO25/latino-gang-2/releases). Extrae la nueva encima de tu carpeta **Latino Gang 2** y acepta reemplazar. Tus partidas (`data`) y tus shaders (`cache`) se quedan.

## Licencia

Software libre bajo la [GPL-3.0](LICENSE), sin ninguna garantía. El código fuente completo se da gratis a quien lo pida, oferta válida durante al menos tres años: abre un *issue* en este repositorio.
