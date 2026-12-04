# 🔥 Bot de chollos de eBay → Telegram

Vigila los anuncios nuevos de **eBay España** (electrónica de segunda mano y cartas coleccionables
selladas), estima a cuánto podrías **revender** cada artículo, calcula el **margen neto** y te avisa
por **Telegram** solo cuando el margen supera tu mínimo.

> **No compra nada.** Solo avisa. La decisión y la compra son tuyas, a mano.

```
🔥 Chollo: PS5 Slim con lector (usada)
Sony PlayStation 5 Slim 1TB con lector + mando
💶 285,00 € + 4,50 € envío = 289,50 €
📈 Reventa estimada: 420,00 € (auto, p40 de 37 anuncios)
✅ Margen neto: +70,90 € (+24 %)
📦 Usado · ES · Vendedor 99,2 % (532)
Ver en eBay
[ 🛒 Ver en eBay ]  [ 📊 Vendidos en eBay ]
```

El botón **📊 Vendidos en eBay** abre los anuncios *ya vendidos* de ese producto. Así compruebas en
un segundo si la reventa estimada es realista.

- Funciona **gratis en GitHub Actions**: no necesitas ordenador, se configura todo desde el iPhone.
- Usa la **API oficial de eBay** (Browse API). No hace *scraping*.
- Está escrito en Python 3.10+ con **solo la biblioteca estándar**: no hay que instalar nada.

---

## Índice

1. [Puesta en marcha desde el iPhone](#1-puesta-en-marcha-desde-el-iphone)
2. [Cambiar las búsquedas desde el móvil](#2-cambiar-las-búsquedas-desde-el-móvil)
3. [Cómo decide si algo es un chollo](#3-cómo-decide-si-algo-es-un-chollo)
4. [Configuración (`config.json`)](#4-configuración-configjson)
5. [Márgenes y comisiones según dónde revendas](#5-márgenes-y-comisiones-según-dónde-revendas)
6. [Repositorio público: qué se ve y límites](#6-repositorio-público-qué-se-ve-y-límites)
7. [Opcional: en un ordenador, una Raspberry Pi o un VPS](#7-opcional-en-un-ordenador-una-raspberry-pi-o-un-vps)
8. [Comandos, archivos y tests](#8-comandos-archivos-y-tests)
9. [Avisos importantes](#9-avisos-importantes)

---

## 1. Puesta en marcha desde el iPhone

Todo se hace desde **Safari**. Si alguna página se ve rara en el móvil, pulsa **aA** en la barra de
direcciones y elige **Solicitar sitio web de escritorio**.

### Paso 1 · Claves de eBay

1. Entra en <https://developer.ebay.com> y crea una cuenta gratuita (*Register*). La activación puede
   tardar un poco.
2. Ve a **Application Keys** (menú de tu usuario → *Application Keys*) y crea un keyset de
   **Production**. No uses Sandbox, que solo tiene datos de prueba. Ponle cualquier nombre, por
   ejemplo «chollos-bot».
3. Verás dos claves que necesitarás en el paso 3:
   - **App ID (Client ID)**
   - **Cert ID (Client Secret)**

   El *Dev ID* no hace falta.
4. **Notificaciones de borrado de cuentas (Marketplace Account Deletion).** eBay no activa las claves
   de Production hasta que eliges una de estas dos opciones:
   - configurar un *endpoint* HTTPS que reciba esos avisos, o
   - **solicitar la exención** porque no guardas datos personales de usuarios de eBay. Elige esta: el
     bot solo guarda IDs de anuncios y precios estimados, nunca nombres de vendedores ni de
     compradores.

   Está en la página *Alerts & Notifications* / *Marketplace Account Deletion* de tu cuenta de
   desarrollador.

### Paso 2 · Bot de Telegram

1. En Telegram, abre **@BotFather**, envía `/newbot`, elige un nombre y un usuario acabado en `bot`.
   Te dará un **token** como `123456789:AAH...`. Mantén pulsado para copiarlo.
2. Abre el chat con tu bot nuevo y **envíale cualquier mensaje**. Es necesario: un bot no puede
   escribirte si tú no le has hablado antes.
3. En Safari, abre `https://api.telegram.org/bot<TU_TOKEN>/getUpdates` (pon tu token en lugar de
   `<TU_TOKEN>`). Busca `"chat":{"id":123456789` : ese número es tu **chat_id**.

### Paso 3 · Guardar las claves en GitHub

Las claves **no** van en ningún archivo del repositorio. Van en los *Secrets* de GitHub, que están
cifrados y nadie puede ver, ni siquiera tú una vez guardados.

Abre en Safari este enlace (la app de GitHub no permite gestionar *Secrets*):

👉 <https://github.com/sthh4b9cb2-dot/ebay-chollos-bot/settings/secrets/actions/new>

Para cada fila, escribe el **Name** y pega el valor en **Secret**. Luego pulsa **Add secret** y
vuelve al enlace para el siguiente:

| Name | Valor |
|---|---|
| `EBAY_CLIENT_ID` | App ID (Client ID) de eBay |
| `EBAY_CLIENT_SECRET` | Cert ID (Client Secret) de eBay |
| `TELEGRAM_TOKEN` | Token de @BotFather |
| `TELEGRAM_CHAT_ID` | Tu chat_id |

Mientras falte alguna, las revisiones automáticas no buscan nada: terminan con un aviso amarillo
en vez de fallar cada 10 minutos. Así no te llenan el correo mientras esperas a que eBay active tus
claves.

### Paso 4 · Probarlo

Abre 👉 <https://github.com/sthh4b9cb2-dot/ebay-chollos-bot/actions/workflows/chollos.yml>

1. Pulsa **Run workflow**, elige la acción **`prueba-telegram`** y pulsa el botón verde
   **Run workflow**. En un minuto te debería llegar un mensaje a Telegram.
2. Repite con la acción **`simular`**. Busca en eBay de verdad, pero **no envía nada a Telegram**.
   Cuando termine (círculo verde), entra en la ejecución: el **Summary** muestra una tabla por
   búsqueda (anuncios revisados, reventa estimada, mejor margen visto, motivos de descarte) y los
   chollos que habría avisado. Es la forma de ajustar los filtros desde el móvil. Como el
   repositorio es público, ese resumen lo puede ver cualquiera
   ([sección 6](#6-repositorio-público-qué-se-ve-y-límites)).
   - Si además marcas **«Explicar en el registro…»**, el registro del paso *Ejecutar el bot* dice
     por qué se descartó cada anuncio.

Si una ejecución sale en **rojo**, entra en ella y abre el paso *Ejecutar el bot*: el error explica
qué falta. Por ejemplo, `falta telegram.token: crea el secreto TELEGRAM_TOKEN…` o `eBay rechaza las
credenciales…`.

### Paso 5 · Ya está

A partir de ahora el bot revisa eBay **cada 10 minutos** él solo y te escribe por Telegram cuando
encuentra algo. Si una ejecución falla (todas las búsquedas fallan o una alerta no llega), sale en
rojo y GitHub suele avisarte por email. Puedes revisar esas notificaciones en
<https://github.com/settings/notifications>, en el apartado *Actions*.

Para **pausarlo**: en la página del paso 4 pulsa **⋯ → Disable workflow**. Para reanudarlo,
**Enable workflow**.

---

## 2. Cambiar las búsquedas desde el móvil

Las búsquedas, márgenes y comisiones están en `config.json`. Para editarlo:

👉 <https://github.com/sthh4b9cb2-dot/ebay-chollos-bot/edit/main/config.json>

Cambia lo que quieras y pulsa **Commit changes…** → **Commit changes**. Al guardarlo, GitHub
**comprueba automáticamente** que el archivo es correcto y pasa los tests:

- ✅ en verde: todo bien; la siguiente revisión ya usa los cambios.
- ❌ en rojo: hay un error. Ábrelo en la pestaña *Actions*: el paso *Comprobar config.json* dice
  exactamente qué y dónde, por ejemplo `línea 57, columna 5` o `falta «consulta»`.

Errores típicos al editar JSON en el móvil:

- Una **coma** de más al final de una lista, o una de menos entre dos elementos.
- **Comillas «inteligentes»**. El teclado del iPhone puede cambiar `"` por `“ ”`. Desactívalo en
  *Ajustes → General → Teclado → Puntuación inteligente*.
- Los números van sin comillas (`"precio_max": 300`) y los textos con comillas (`"estado": "usado"`).

También puedes pedirle a Claude que te cambie las búsquedas.

---

## 3. Cómo decide si algo es un chollo

En cada revisión y para cada búsqueda:

1. **Pide a eBay los anuncios más recientes** (`sort=newlyListed`) de precio fijo
   (`buyingOptions:{FIXED_PRICE}`), en tu rango de precio (`price:[min..max]`, en EUR) y en el estado
   indicado (`conditions:{NEW}` o `{USED}`). Opcionalmente, solo los ubicados en un país.
2. **Normaliza cada anuncio**: precio, envío más barato (si no viene, lo marca como
   «⚠️ envío no incluido» y usa solo el precio), total, estado, país y valoraciones del vendedor.
3. **Filtra**:
   - **palabras excluidas** (globales y de la búsqueda) y **palabras obligatorias**. Se comparan sin
     tildes, sin mayúsculas y como palabras completas: «bloqueado» no descarta «desbloqueado».
   - **vendedores** con pocas valoraciones o con bajo porcentaje de valoraciones positivas.
   - anuncios con el estado «para piezas o no funciona».
4. **Estima el precio de reventa**:
   - si la búsqueda tiene `precio_reventa`, usa ese valor;
   - si no, pide hasta 200 anuncios activos de la misma búsqueda, con los mismos filtros pero sin
     precio máximo, les aplica los mismos filtros de palabras y toma el **percentil 40** del precio
     total. Queda un poco por debajo de la mediana, para ser prudente. Si hay menos de 8 muestras
     válidas, **no avisa**. Este valor se guarda 6 horas para no gastar llamadas.
5. **Calcula el margen**:

   ```
   venta_neta = precio_reventa × (1 − comision_venta_pct / 100) − envio_venta_eur
   margen     = venta_neta − total_compra
   margen %   = margen / total_compra × 100
   ```

   Avisa solo si `margen ≥ margen_min_eur` **y** `margen % ≥ margen_min_pct`.
6. **No repite avisos**: recuerda los anuncios ya avisados durante 14 días. Envía como mucho 10
   alertas por revisión, empezando por las de mayor margen. Las que no caben se envían en la
   siguiente. Si Telegram falla, la alerta se reintenta en la siguiente revisión.

Si una búsqueda falla (eBay caído, un 429, un error de red…), el bot lo registra, reintenta con
esperas crecientes y sigue con las demás búsquedas.

---

## 4. Configuración (`config.json`)

JSON no admite comentarios: las claves que empiezan por `_` se ignoran y sirven de notas. Si
escribes mal una clave, el bot avisa: `clave desconocida «margen_min_euros»… ¿Querías decir
«margen_min_eur»?`.

### `ebay` (sin claves: esas van en los *Secrets*)

| Clave | Ejemplo | Qué hace |
|---|---|---|
| `marketplace` | `"EBAY_ES"` | Mercado de eBay |
| `pais_entrega` | `"ES"` | Solo anuncios que envían a ese país |
| `codigo_postal` | `"28001"` | Pon el tuyo: eBay lo usa para calcular los envíos con tarifa calculada. `""` para no indicarlo |

### `general`

| Clave | Por defecto | Qué hace |
|---|---|---|
| `max_alertas_por_ciclo` | 10 | Tope de alertas por revisión (primero las de mayor margen) |
| `anuncios_por_busqueda` | 50 | Anuncios recientes que se revisan por búsqueda (máx. 200) |
| `anuncios_estimacion` | 200 | Anuncios activos para estimar la reventa |
| `cache_reventa_horas` | 6 | Cuánto dura la estimación automática antes de recalcularla |
| `dias_recordar_vistos` | 14 | Días que se recuerda un anuncio ya avisado |
| `intervalo_minutos` | 5 | Solo cuenta en un ordenador ([sección 7](#7-opcional-en-un-ordenador-una-raspberry-pi-o-un-vps)). En GitHub manda el `cron` del workflow |

### `por_defecto` (y se pueden cambiar en cada búsqueda)

| Clave | Ejemplo | Qué hace |
|---|---|---|
| `margen_min_eur` | 25 | Margen neto mínimo en euros |
| `margen_min_pct` | 15 | Margen mínimo en % sobre el total de compra |
| `comision_venta_pct` | 13 | Comisión de la plataforma donde revendes |
| `envio_venta_eur` | 5 | Lo que te cuesta a ti enviar al revender (y el embalaje) |
| `min_valoraciones` | 10 | Valoraciones mínimas del vendedor |
| `min_positivo_pct` | 97 | % positivo mínimo del vendedor |
| `percentil` | 40 | Percentil de los anuncios activos que se toma como precio de reventa |
| `min_muestras` | 8 | Anuncios válidos mínimos para fiarse de la estimación |
| `pais_articulo` | `"ES"` | Solo artículos ubicados en ese país; `""` para no filtrar (cuidado con aduanas e IVA de importación) |

### `palabras_excluidas` (globales)

Se aplican a todas las búsquedas: `roto`, `para piezas`, `no enciende`, `icloud`, `caja vacia`,
`replica`, `proxy`, `fake`… Puedes escribirlas con o sin tildes. Cada entrada es una palabra o frase
completa: «roto» no descarta «rota», así que añade también las variantes que quieras.

- `abierto`, `abierta` y `opened` están en las búsquedas de **cartas selladas**, no en la lista
  global, porque en la electrónica usada «abierto a ofertas» es muy habitual.
- `icloud` descarta también los anuncios que dicen «libre de iCloud». Es lo prudente, pero puedes
  quitarlo de la lista global y dejar solo `bloqueado`.

### `busquedas`

```json
{
  "nombre": "PS5 Slim con lector (usada)",
  "consulta": "ps5 slim",
  "estado": "usado",
  "precio_min": 250,
  "precio_max": 550,
  "palabras_obligatorias": ["ps5|playstation 5", "slim"],
  "palabras_excluidas": ["digital", "pro", "solo lector"],
  "margen_min_eur": 40
}
```

| Clave | Qué hace |
|---|---|
| `nombre` | Cómo aparece en la alerta (único) |
| `consulta` | Lo que se busca en eBay |
| `estado` | `"nuevo"` o `"usado"` (también vale `NEW`/`USED`) |
| `precio_min`, `precio_max` | Rango de precio del artículo (sin envío) |
| `palabras_obligatorias` | Todas deben aparecer en el título. Las alternativas se separan con `\|`: `"ps5\|playstation 5"` |
| `palabras_excluidas` | Se suman a las globales |
| `precio_reventa` | Precio de reventa manual. Si lo pones, no se estima automáticamente |
| `categoria` | (Opcional) id de categoría de eBay (`category_ids`) |
| `activa` | `false` para pausarla sin borrarla |
| cualquier clave de `por_defecto` | Cambia ese valor solo en esta búsqueda |

**Consejos para que la estimación tenga sentido:**

- **Una búsqueda por producto, edición y estado.** «PS5 Slim con lector usada» y «PS5 Slim digital
  usada» valen distinto. Si las mezclas, el percentil no significa nada.
- **Ajusta el rango de precio** para quitar accesorios (fundas, mandos sueltos, cajas vacías) y
  anuncios absurdos. `precio_min` también se aplica a la estimación; `precio_max`, no.
- Para las cartas, el idioma importa. Las búsquedas de ejemplo excluyen las ediciones japonesa,
  coreana y china, y las versiones *Pokémon Center*. La edición en español se llama distinto
  («Caja de Entrenador Élite»): si te interesa, créale su propia búsqueda.
- Los rangos de precio de ejemplo son **orientativos**: revísalos con la acción `simular`.
- ¿Te sale «⚠️ pocas muestras» en el resumen? Hay pocos anuncios comparables. Amplía el rango de
  precio, pon `"pais_articulo": ""` en esa búsqueda o usa un `precio_reventa` manual.
- Para ver cómo quedan las alertas aunque hoy no haya chollos, pon **temporalmente**
  `"margen_min_eur": -9999` y `"margen_min_pct": -9999` en `por_defecto` y lanza `simular`.

---

## 5. Márgenes y comisiones según dónde revendas

`comision_venta_pct` y `envio_venta_eur` dependen de dónde revendas. Puedes ponerlos en `por_defecto`
o en cada búsqueda (por ejemplo, la electrónica en eBay y las cartas en Wallapop). **Las tarifas
cambian a menudo: comprueba las vigentes en cada plataforma.** Estos son puntos de partida
razonables:

| Revendes en… | `comision_venta_pct` | `envio_venta_eur` | Notas |
|---|---|---|---|
| **eBay** | El % que te cobre eBay en tu categoría y tipo de cuenta (particular o profesional). El ejemplo usa 13 como valor prudente | Lo que pagas tú por enviar si ofreces envío gratis, y si no, solo el embalaje | Es la misma fuente de la estimación, así que el precio estimado es el más realista |
| **Wallapop** | Si la comisión del envío protegido la paga el comprador, 0 | 0 si el envío lo paga el comprador (+1–2 € de embalaje) | Los precios suelen ser más bajos que en eBay: baja `percentil` (p. ej. 30) o usa `precio_reventa` manual |
| **Vinted** | 0 para particulares si la protección la paga el comprador | 0 si el envío lo paga el comprador | Comprueba que la categoría está permitida. Mejor para cartas que para electrónica |

Sobre los márgenes mínimos:

- **Electrónica usada**: deja colchón para lo que pueda salir mal (batería gastada, un píxel muerto,
  una devolución). Pide más margen a lo caro, como en el ejemplo del iPhone (`margen_min_eur: 40`).
- **Cartas selladas**: los productos reprecintados son un fraude habitual. Revisa fotos, precinto y
  vendedor antes de comprar. En productos baratos (booster bundle) un margen en euros más bajo puede
  tener sentido, pero no bajes el %.
- Con `percentil` más bajo (30–35) la estimación es más conservadora y avisa menos; más alto (50) es
  más optimista y avisa más.

---

## 6. Repositorio público: qué se ve y límites

El repositorio es **público** para que GitHub Actions sea ilimitado y pueda revisar cada 10 minutos.

**Qué puede ver cualquiera:**

- El código y `config.json`, es decir, qué productos vigilas y con qué márgenes.
- Los registros y resúmenes de cada ejecución (pestaña *Actions*). Por eso, en las revisiones
  automáticas el bot **no escribe títulos ni enlaces de los chollos**: solo cuántos ha encontrado y
  con qué margen. El detalle te llega únicamente por Telegram.
  - Las ejecuciones de **`simular`** sí muestran los chollos con su enlace, porque sirven para
    ajustar filtros. Tenlo en cuenta: también son públicas.

**Qué no puede ver nadie:** tus claves. Los *Secrets* están cifrados y GitHub los tapa con `***` si
apareciesen en un registro.

**Límites:**

- **GitHub puede retrasar** las ejecuciones programadas varios minutos cuando está saturado. Lo mínimo
  que admite es cada 5 minutos, pero a esa frecuencia se salta muchas; cada 10 es más fiable.
- **Cada 60 días sin cambios**, GitHub desactiva las tareas programadas de los repositorios públicos.
  Te avisa por email antes y se reactivan con un clic (*Actions → Chollos eBay → Enable workflow*).
  Cualquier cambio en `config.json` también reinicia la cuenta.
- **GitHub Actions está pensado para proyectos de software.** Mucha gente lo usa para bots como este,
  pero GitHub podría limitarlo. Si pasara, la alternativa es la [sección 7](#7-opcional-en-un-ordenador-una-raspberry-pi-o-un-vps).
- **Llamadas a eBay**: la Browse API permite unas 5.000 al día. Cada 10 minutos con 9 búsquedas son
  unas 1.350, así que vas sobrado. Si añades muchas búsquedas, revisa esa cuenta.
- **Para volver a hacerlo privado**: *Settings → General → Danger Zone → Change visibility*, y cambia
  en `.github/workflows/chollos.yml` la línea del `cron` por `- cron: "7,37 * * * *"` (cada 30
  minutos). Así no gastas más de los 2.000 minutos gratis al mes de los repositorios privados.

---

## 7. Opcional: en un ordenador, una Raspberry Pi o un VPS

Si algún día tienes un ordenador encendido 24/7, el bot puede revisar cada 5 minutos. Para no recibir
avisos duplicados, **desactiva antes el workflow de GitHub** (*⋯ → Disable workflow*).

```bash
git clone https://github.com/sthh4b9cb2-dot/ebay-chollos-bot.git
cd ebay-chollos-bot
cp secretos.env.example secretos.env && nano secretos.env   # tus 4 claves (no se sube al repo)
chmod 600 secretos.env
python3 bot.py --prueba-telegram
python3 bot.py --simular --una-vez --debug                  # ajustar filtros
python3 bot.py                                              # bucle continuo (Ctrl+C para salir)
```

Para que arranque solo, crea el servicio `/etc/systemd/system/chollos-ebay.service` (cambia `pi` y
las rutas por las tuyas):

```ini
[Unit]
Description=Bot de chollos de eBay a Telegram
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/ebay-chollos-bot
ExecStart=/usr/bin/python3 /home/pi/ebay-chollos-bot/bot.py
Restart=on-failure
RestartSec=60
# Código 2 = error en config.json o claves de eBay rechazadas: no tiene sentido reintentar
RestartPreventExitStatus=2
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now chollos-ebay     # arranca ahora y en cada reinicio
journalctl -u chollos-ebay -f                # ver el registro en directo
```

Desde el iPhone puedes administrarlo por SSH con apps como Termius o Blink.

---

## 8. Comandos, archivos y tests

| Comando | Qué hace |
|---|---|
| `python3 bot.py` | Bucle continuo |
| `python3 bot.py --una-vez` | Una sola revisión (es lo que hace GitHub Actions) |
| `python3 bot.py --simular` | No envía nada a Telegram: imprime las alertas |
| `python3 bot.py --prueba-telegram` | Envía un mensaje de prueba y sale |
| `python3 bot.py --comprobar` | Valida `config.json` sin conectarse a nada |
| `--debug` | Explica por qué se descarta cada anuncio |
| `--config ruta/config.json` | Usa otro archivo de configuración |

**De dónde salen las claves**, por orden de prioridad: variables de entorno (los *Secrets* de
GitHub), después el archivo `secretos.env` y, por último, `config.json`. No pongas claves en
`config.json`: está en el repositorio, y el bot avisa si las encuentra ahí.

**Archivos que crea el bot** (en `.gitignore`; en GitHub se guardan en la caché de Actions):

- `vistos.json`: anuncios ya avisados.
- `cache_reventa.json`: estimaciones automáticas de reventa.

**Tests** (sin red: simulan las respuestas de eBay y Telegram). Se ejecutan solos en GitHub cada vez
que cambias el código o `config.json`. En un ordenador:

```bash
python3 -m unittest discover -s tests -v
```

---

## 9. Avisos importantes

- **No lo uses para comprar automáticamente** ni para saltarte límites de compra (unidades por
  cliente, colas, reservas…). Está hecho para avisarte, y compras tú a mano, como cualquier otro
  comprador. Respeta también las condiciones de uso de la API de eBay.
- **La estimación sale de anuncios activos, no de ventas reales.** Lo que alguien *pide* no es lo
  que se *paga*. Antes de comprar, pulsa **📊 Vendidos en eBay** para ver precios de venta reales, y
  mira Wallapop o Vinted si vas a revender allí. Un anuncio que parece chollo puede ser una estafa,
  un error del vendedor o un producto distinto al que crees: lee la descripción y mira las fotos.
- **Fiscalidad.** Si revendes de forma habitual y con ánimo de lucro, Hacienda puede considerarlo una
  **actividad económica** (alta censal, IRPF, IVA…). Además, por la normativa DAC7, plataformas como
  eBay, Wallapop o Vinted informan a Hacienda de los vendedores que superan 30 ventas o 2.000 € al
  año. Consulta a un asesor si vas en serio.
