# Nimbo

Macros, reasignación de teclas, perfiles e iluminación en Windows 10 y 11, con cualquier teclado, ratón, mando o cascos.
Un solo `.exe`, sin instalación, sin cuenta, sin telemetría y sin conexión a internet.

> Proyecto independiente, sin relación con Razer, Sony ni Microsoft ni respaldo suyo. Sus marcas se
> mencionan solo para indicar compatibilidad.

## Qué hace

- **Macros:** grabación con tiempos, editor paso a paso y reproducción una vez, N veces, mientras se
  mantiene o con interruptor, con velocidad ajustable hasta 500 repeticiones por segundo (autoclic). Pueden ejecutarse varias a la vez.
- **Importar de Synapse:** trae tus macros exportadas de Synapse 3 y 4 (`.xml`, `.synapse3`, `.synapse4`).
- **Teclado y ratón en pantalla:** haz clic en la tecla o el botón que quieras cambiar.
- **Ratón y Teclado:** cualquier tecla, botón o giro de rueda puede enviar una combinación, lanzar una macro,
  escribir texto, abrir un programa, cambiar el DPI o el perfil, o quedar desactivado.
- **Mando:** detecta mandos Xbox, PS3, PS4 y PS5, y en pruebas los de otras marcas. Los dibuja en pantalla y responde en directo. Botones,
  gatillos y direcciones de los sticks lanzan macros o pulsan teclas. Muestra la conexión y la batería.
- **Macros del mando:** su propia sección, para montarlas haciendo clic en el dibujo o grabarlas con el mando, crear botones rápidos y elegir qué botones no hacen nada.
  Que pulsen botones del mando, o cambiar y anular los originales, requiere [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases/latest).
- **Cascos:** volumen, micrófono y silencio de cualquier marca, salidas Game y Chat por separado, cambio de salida y un botón o tecla para silenciar el micrófono.
  Muestra la batería de los modelos compatibles.
- **Segunda capa:** mantén una tecla y el resto cambia de función.
- **Perfiles:** se activan solos al poner delante el juego o programa vinculado.
- **Dispositivos Razer:** botones extra del ratón (lado derecho, DPI…), DPI por niveles, sondeo (125/500/1000 Hz), efectos de luz, brillo y batería.

Las macros y asignaciones funcionan con teclados y ratones de cualquier marca.

Hasta la versión 0.4 se llamaba Fulgor; la configuración se traspasa sola.

## Descargar

[**Descargar nimbo.exe**](https://github.com/suazindev/nimbo/raw/main/descargas/nimbo.exe) (versión 0.11.0, Windows 10 y 11 de 64 bits). Ábrelo y listo: no hay que instalar nada.

También en [.zip](https://github.com/suazindev/nimbo/raw/main/descargas/nimbo-0.11.0-windows-x64.zip), con las licencias.

Windows puede mostrar «Windows protegió su PC», porque el programa no está firmado. Comprueba que lo descargaste de
aquí y pulsa **Más información > Ejecutar de todas formas**. Las sumas SHA-256 están en [SHA256.txt](descargas/SHA256.txt).

![Mando](imagenes/mando.png)

| | |
|---|---|
| ![Ratón](imagenes/raton.png) | ![Teclado](imagenes/teclado.png) |
| ![Macros del mando](imagenes/macros-mando.png) | ![Cascos](imagenes/cascos.png) |
| ![Macros](imagenes/macros.png) | ![Perfiles](imagenes/perfiles.png) |

## Uso

Abre `nimbo.exe`. El motor queda en la bandeja del sistema y la ventana se puede cerrar.
**Ctrl + Alt + F11** pausa o reanuda todo. La configuración está en `%APPDATA%\Nimbo\config.json`.

### Traer macros de Synapse

1. En Synapse, abre **Macro**, pulsa los tres puntos junto a la macro y elige **Exportar**.
2. En Nimbo, abre **Macros** y pulsa **Importar de Synapse**, o suelta los archivos sobre la ventana.

Se importan teclas, clics, rueda, esperas, texto, bucles y macros anidadas. Los movimientos del ratón y otras
acciones propias de Synapse se omiten, y Nimbo avisa cuando ocurre. El formato no está documentado por Razer:
si un archivo no se importa bien, abre una incidencia y adjúntalo.

### Botones extra del ratón

Windows solo reconoce cinco botones y la rueda. En los ratones Razer que lo permiten, Nimbo pregunta al propio
ratón qué otros botones tiene, los dibuja y deja asignarlos. Para saber cuál es cuál, pulsa **Detectar tecla o
botón** y después el botón. El cambio es temporal: no se escribe en la memoria del ratón y se deshace al salir.

Con otras marcas, asigna a esos botones una tecla de F13 a F24 en su programa y usa **Detectar tecla o botón**.

### Cascos y batería

| Aparato | Batería |
|---|---|
| SteelSeries Arctis 1, 7, 7+ y 9; Nova 3P, 5, 7 y Pro Wireless | Sí |
| HyperX Cloud II Wireless, III S, Alpha y Alpha 2 Wireless | Sí |
| Corsair Void y HS70 | Sí |
| Logitech con receptor o cable (ratones, teclados y cascos con HID++ 2.0) | Sí |
| Cualquiera por Bluetooth | Si Windows la muestra en Configuración |
| Ratones y teclados Razer | Sí |
| Cascos Razer con receptor USB | Todavía no |

El volumen y el micrófono funcionan con todos. El ecualizador depende del programa de cada marca.

**THX Spatial (Razer).** Nimbo lo enciende y lo apaga si Synapse ha instalado su salida THX o su componente THX y este reconoce los cascos. Está en pruebas: no se ha comprobado con cascos reales. Si el THX va dentro del mando USB, como parece en los Kraken Tournament Edition, aún no puede; la página Cascos permite guardar un informe para ayudar a añadirlos.
Esta lectura sigue protocolos documentados por la comunidad y no se ha probado con cada modelo: si el tuyo falla, abre una incidencia.

### Mandos

| Mando | Botones | Batería |
|---|---|---|
| PS4 y PS5 | Cable y Bluetooth | Porcentaje, de 10 en 10 |
| Xbox | Cable, Bluetooth y adaptador | Porcentaje por Bluetooth si hay uno solo; si no, cuatro niveles |
| PS3 | Solo con un controlador como DsHidMini | Si el controlador la transmite |
| Otras marcas | En pruebas; el orden de los botones puede variar | No |

- Sin instalar nada, los botones del mando pueden pulsar teclas y lanzar macros de teclado y ratón. El juego recibe también el botón original.
- Para que las macros pulsen botones del mando, instala [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases/latest), un controlador gratuito
  que su autor ya no actualiza, y activa **Mando virtual** en la página **Mando**. El juego verá un mando Xbox manejado por Nimbo, sin vibración.
  Aún no se ha comprobado con el controlador real.
- El juego sigue viendo también tu mando. Si duplica pulsaciones o ignora el virtual, ocúltalo con
  [HidHide](https://github.com/nefarius/HidHide/releases/latest); la página **Mando** explica cómo.
- Con DS4Windows o Steam, el mando puede aparecer como Xbox o quedar reservado para ese programa.
- Para leer la batería por Bluetooth, los mandos de PlayStation pasan a su modo completo al abrir la página **Mando**.
  Algún juego antiguo deja de reconocerlos hasta apagarlos y encenderlos; se puede desactivar ahí mismo.

### Si una macro no hace nada

1. En **Macros**, comprueba que tiene una tecla asignada y que está en el perfil en uso (barra inferior).
2. Pulsa **Probar en 4 segundos** y cambia al Bloc de notas: ahí debe escribir.
3. Pulsa su tecla y mira **Macros ejecutadas** en la barra inferior. Si sube, Nimbo la envía y es el juego el
   que la ignora o la bloquea. Si no sube solo en ese juego, prueba **Ajustes > Reiniciar como administrador**.

## Por qué es ligero

- El motor y la ventana son procesos distintos: al cerrar la ventana se libera toda su memoria.
- Sin sondeos ni temporizadores: el motor duerme hasta que Windows le avisa de algo. La excepción es el mando:
  si el perfil usa sus botones o el mando virtual está activado, el motor lo lee continuamente.
- Cada pulsación se resuelve con una consulta directa a una tabla.
- El gancho del ratón solo se instala si el perfil usa el ratón, para no despertar con cada movimiento.
- La precisión de 1 ms solo se pide mientras se reproduce una macro.

## Limitaciones

- **Antitrampas:** las pulsaciones simuladas son detectables, y Nimbo no intenta ocultarlas. Muchos juegos
  competitivos prohíben las macros. Consulta sus normas y usa «Sin macros ni reasignaciones» en ese perfil.
- **Programas como administrador:** Windows solo deja actuar sobre ellos si Nimbo también se ejecuta así.
- Las asignaciones no distinguen entre dos teclados o ratones conectados a la vez.
- Cada perfil puede usar hasta 12 botones extra del ratón. Los ratones Razer antiguos pueden no admitirlos.
- No hay efectos por tecla, sondeo de más de 1000 Hz ni escritura en la memoria de macros del ratón.
- Conviene no tener Synapse abierto a la vez: ambos controlarían el mismo dispositivo.

Creado y diseñado por SuazinDEV.

## Licencia

Gratis para uso personal y profesional: consulta [LICENSE](LICENSE). El código fuente no es público.
Los componentes de terceros conservan sus licencias, recogidas en [LICENCIAS-DE-TERCEROS.txt](LICENCIAS-DE-TERCEROS.txt).
