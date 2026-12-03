## Members

<dl>
<dt><a href="#mapaLogico">mapaLogico</a> : <code>Array.&lt;Array.&lt;number&gt;&gt;</code></dt>
<dd><p>Matriz lógica interna del tablero. <code>mapaLogico[x][y]</code> almacena <code>-1</code> si contiene
una mina, o un entero (<code>0</code>-<code>8</code>) indicando las minas vecinas. Se inicializa en <a href="#crearMapaMinas">crearMapaMinas</a>.</p>
</dd>
<dt><a href="#celdasDOM">celdasDOM</a> : <code>Array.&lt;Array.&lt;HTMLTableCellElement&gt;&gt;</code></dt>
<dd><p>Referencias a las celdas <code>td</code> del DOM, indexadas como <code>celdasDOM[x][y]</code>.</p>
</dd>
<dt><a href="#descubiertas">descubiertas</a> : <code>Array.&lt;Array.&lt;boolean&gt;&gt;</code></dt>
<dd><p>Registro de celdas ya descubiertas, indexadas como <code>descubiertas[x][y]</code>.</p>
</dd>
<dt><a href="#marcadas">marcadas</a> : <code>Array.&lt;Array.&lt;boolean&gt;&gt;</code></dt>
<dd><p>Registro de celdas señalizadas con bandera, indexadas como <code>marcadas[x][y]</code>.</p>
</dd>
<dt><a href="#esPrimerTurno">esPrimerTurno</a> : <code>boolean</code></dt>
<dd><p>Controla si aún no se ha efectuado la primera jugada de la partida.</p>
</dd>
<dt><a href="#estadoJuego">estadoJuego</a> : <code><a href="#EstadoJuego">EstadoJuego</a></code></dt>
<dd><p>Fase o estado actual en el que se encuentra la partida.</p>
</dd>
<dt><a href="#totalDescubiertas">totalDescubiertas</a> : <code>number</code></dt>
<dd><p>Contador de celdas seguras que ya han sido reveladas por el jugador.</p>
</dd>
<dt><a href="#totalBanderas">totalBanderas</a> : <code>number</code></dt>
<dd><p>Contador de banderas colocadas actualmente sobre el tablero.</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#TOTAL_FILAS">TOTAL_FILAS</a> : <code>number</code></dt>
<dd><p>Cantidad de filas de la cuadrícula.</p>
</dd>
<dt><a href="#TOTAL_COLUMNAS">TOTAL_COLUMNAS</a> : <code>number</code></dt>
<dd><p>Cantidad de columnas de la cuadrícula.</p>
</dd>
<dt><a href="#NUM_MINAS">NUM_MINAS</a> : <code>number</code></dt>
<dd><p>Cantidad total de minas ocultas en el tablero.</p>
</dd>
<dt><a href="#DIRECTORIO_IMG">DIRECTORIO_IMG</a> : <code>string</code></dt>
<dd><p>Directorio base que almacena los recursos gráficos de las celdas.</p>
</dd>
<dt><a href="#MODO_DEBUG">MODO_DEBUG</a> : <code>boolean</code></dt>
<dd><p>Activa el modo depuración para volcar el mapa de minas por consola al iniciar
(útil únicamente durante el desarrollo).</p>
</dd>
<dt><a href="#CODIGO_OCULTA">CODIGO_OCULTA</a> : <code>number</code></dt>
<dd><p>Identificador gráfico para una celda oculta sin pulsar.</p>
</dd>
<dt><a href="#CODIGO_BANDERA">CODIGO_BANDERA</a> : <code>number</code></dt>
<dd><p>Identificador gráfico para una celda marcada con bandera.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#mostrarMatrizConsola">mostrarMatrizConsola(matriz)</a> ⇒ <code>void</code></dt>
<dd><p>Imprime por consola el contenido de una matriz bidimensional formateado por filas
(herramienta auxiliar de depuración).</p>
</dd>
<dt><a href="#crearMapaMinas">crearMapaMinas(xInicial, yInicial)</a> ⇒ <code>void</code></dt>
<dd><p>Inicializa el mapa lógico colocando las minas de forma aleatoria y calculando
el número de explosivos adyacentes para cada celda segura.</p>
<p>Se ejecuta una única vez tras el primer clic en <a href="#gestionarClicIzquierdo">gestionarClicIzquierdo</a>,
excluyendo la coordenada <code>(xInicial, yInicial)</code> para garantizar un inicio seguro.</p>
</dd>
<dt><a href="#actualizarGraficoCelda">actualizarGraficoCelda(celda, codigo)</a> ⇒ <code>void</code></dt>
<dd><p>Actualiza el aspecto gráfico de una celda asignándole la imagen correspondiente
a su estado o valor numérico.</p>
</dd>
<dt><a href="#refrescarMarcador">refrescarMarcador(mensajeEstado)</a> ⇒ <code>void</code></dt>
<dd><p>Refresca el panel superior de información con el mensaje de estado actual
y el recuento de minas pendientes por marcar.</p>
</dd>
<dt><a href="#descubrirCelda">descubrirCelda(x, y)</a> ⇒ <code>void</code></dt>
<dd><p>Descubre una celda y, si no tiene minas colindantes (valor <code>0</code>), propaga
recursivamente el descubrimiento hacia sus 8 celdas vecinas.</p>
</dd>
<dt><a href="#finalizarDerrota">finalizarDerrota(xMina, yMina)</a> ⇒ <code>void</code></dt>
<dd><p>Finaliza la partida en derrota: revela la ubicación de todas las minas no
señalizadas y resalta en rojo la celda detonada.</p>
</dd>
<dt><a href="#finalizarVictoria">finalizarVictoria()</a> ⇒ <code>void</code></dt>
<dd><p>Finaliza la partida en victoria: marca automáticamente con bandera cualquier
mina restante y actualiza el estado visual.</p>
</dd>
<dt><a href="#gestionarClicIzquierdo">gestionarClicIzquierdo(x, y)</a> ⇒ <code>void</code></dt>
<dd><p>Procesa la pulsación con el botón izquierdo sobre una celda del tablero.</p>
</dd>
<dt><a href="#conmutarBandera">conmutarBandera(x, y)</a> ⇒ <code>void</code></dt>
<dd><p>Procesa el clic derecho sobre una celda para colocar o retirar una bandera.</p>
</dd>
<dt><a href="#inicializarJuego">inicializarJuego()</a> ⇒ <code>void</code></dt>
<dd><p>Genera la estructura DOM de la tabla <code>#tablero</code> y reinicia todas las
variables y matrices de estado para comenzar una nueva partida.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#EstadoJuego">EstadoJuego</a> : <code>&quot;jugando&quot;</code> | <code>&quot;ganado&quot;</code> | <code>&quot;perdido&quot;</code></dt>
<dd><p>Posibles estados del ciclo de vida de una partida.</p>
</dd>
</dl>

<a name="mapaLogico"></a>

## mapaLogico : <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
Matriz lógica interna del tablero. `mapaLogico[x][y]` almacena `-1` si contiene
una mina, o un entero (`0`-`8`) indicando las minas vecinas. Se inicializa en [crearMapaMinas](#crearMapaMinas).

**Kind**: global variable  
<a name="celdasDOM"></a>

## celdasDOM : <code>Array.&lt;Array.&lt;HTMLTableCellElement&gt;&gt;</code>
Referencias a las celdas `td` del DOM, indexadas como `celdasDOM[x][y]`.

**Kind**: global variable  
<a name="descubiertas"></a>

## descubiertas : <code>Array.&lt;Array.&lt;boolean&gt;&gt;</code>
Registro de celdas ya descubiertas, indexadas como `descubiertas[x][y]`.

**Kind**: global variable  
<a name="marcadas"></a>

## marcadas : <code>Array.&lt;Array.&lt;boolean&gt;&gt;</code>
Registro de celdas señalizadas con bandera, indexadas como `marcadas[x][y]`.

**Kind**: global variable  
<a name="esPrimerTurno"></a>

## esPrimerTurno : <code>boolean</code>
Controla si aún no se ha efectuado la primera jugada de la partida.

**Kind**: global variable  
<a name="estadoJuego"></a>

## estadoJuego : [<code>EstadoJuego</code>](#EstadoJuego)
Fase o estado actual en el que se encuentra la partida.

**Kind**: global variable  
<a name="totalDescubiertas"></a>

## totalDescubiertas : <code>number</code>
Contador de celdas seguras que ya han sido reveladas por el jugador.

**Kind**: global variable  
<a name="totalBanderas"></a>

## totalBanderas : <code>number</code>
Contador de banderas colocadas actualmente sobre el tablero.

**Kind**: global variable  
<a name="TOTAL_FILAS"></a>

## TOTAL\_FILAS : <code>number</code>
Cantidad de filas de la cuadrícula.

**Kind**: global constant  
**Default**: <code>8</code>  
<a name="TOTAL_COLUMNAS"></a>

## TOTAL\_COLUMNAS : <code>number</code>
Cantidad de columnas de la cuadrícula.

**Kind**: global constant  
**Default**: <code>10</code>  
<a name="NUM_MINAS"></a>

## NUM\_MINAS : <code>number</code>
Cantidad total de minas ocultas en el tablero.

**Kind**: global constant  
**Default**: <code>10</code>  
<a name="DIRECTORIO_IMG"></a>

## DIRECTORIO\_IMG : <code>string</code>
Directorio base que almacena los recursos gráficos de las celdas.

**Kind**: global constant  
**Default**: <code>&quot;\&quot;./buscaminas_imagenes/\&quot;&quot;</code>  
<a name="MODO_DEBUG"></a>

## MODO\_DEBUG : <code>boolean</code>
Activa el modo depuración para volcar el mapa de minas por consola al iniciar
(útil únicamente durante el desarrollo).

**Kind**: global constant  
**Default**: <code>false</code>  
<a name="CODIGO_OCULTA"></a>

## CODIGO\_OCULTA : <code>number</code>
Identificador gráfico para una celda oculta sin pulsar.

**Kind**: global constant  
**Default**: <code>-2</code>  
<a name="CODIGO_BANDERA"></a>

## CODIGO\_BANDERA : <code>number</code>
Identificador gráfico para una celda marcada con bandera.

**Kind**: global constant  
**Default**: <code>-3</code>  
<a name="mostrarMatrizConsola"></a>

## mostrarMatrizConsola(matriz) ⇒ <code>void</code>
Imprime por consola el contenido de una matriz bidimensional formateado por filas
(herramienta auxiliar de depuración).

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| matriz | <code>Array.&lt;Array.&lt;number&gt;&gt;</code> | Matriz indexada como `matriz[x][y]`. |

<a name="crearMapaMinas"></a>

## crearMapaMinas(xInicial, yInicial) ⇒ <code>void</code>
Inicializa el mapa lógico colocando las minas de forma aleatoria y calculando
el número de explosivos adyacentes para cada celda segura.

Se ejecuta una única vez tras el primer clic en [gestionarClicIzquierdo](#gestionarClicIzquierdo),
excluyendo la coordenada `(xInicial, yInicial)` para garantizar un inicio seguro.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| xInicial | <code>number</code> | Columna de la primera celda pulsada. |
| yInicial | <code>number</code> | Fila de la primera celda pulsada. |

<a name="actualizarGraficoCelda"></a>

## actualizarGraficoCelda(celda, codigo) ⇒ <code>void</code>
Actualiza el aspecto gráfico de una celda asignándole la imagen correspondiente
a su estado o valor numérico.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| celda | <code>HTMLTableCellElement</code> | Elemento `td` del tablero a actualizar. |
| codigo | <code>number</code> | Valor de la celda (`0`-`8` pistas, `-1` mina, [CODIGO_BANDERA](#CODIGO_BANDERA) o [CODIGO_OCULTA](#CODIGO_OCULTA)). |

