[English](README.md) · **Español**

<h1 align="center">OurAssembly</h1>

<p align="center">
  <strong>Quién vino, si hay quórum y cómo salió cada voto. Y al terminar, el acta para firmar.</strong><br>
  Para la asamblea de un consorcio, una cooperativa, un club o un sindicato, con gente en el salón y en su casa.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

Una asamblea se traba siempre en lo mismo: si alcanzan los presentes, cuántos poderes trajo cada uno, si puede
votar el que debe, cuántos votaron a favor. OurAssembly tiene esas respuestas a la vista, desde que llega el primero
hasta la firma del acta.

## Qué podés hacer

- **Pegar la lista y recibir en la puerta.** Copiás tu planilla una vez. Cuando llega alguien, lo buscás por
  apellido o unidad, lo marcás y le das su código para votar.
- **Contar como dice tu estatuto.** Por persona, por unidad o por coeficiente; primera y segunda convocatoria; tope
  de poderes; deudores que votan o no; mayoría simple, dos tercios o la que pida cada asunto.
- **Ver el quórum en vivo.** Sube con cada uno que llega y baja con cada uno que se va. Si se pierde, te avisa.
- **Usar los micrófonos Bosch de la mesa.** Si tu sala los tiene, al abrirse uno aparece el nombre y la cámara de quien
  habla, y siempre podés pasar a mano. Por ahora está probado con un equipo simulado.
- **Votar con el teléfono, una sola vez cada uno.** Un código QR y un código personal. Quien trae poderes vota por
  cada uno. Quien está lejos vota desde su casa, y el que no tiene teléfono, a mano alzada o en la mesa.
- **Guardar el secreto y poder probarlo.** En una votación secreta nadie ve qué votó otro, y la cuenta no aparece
  hasta cerrar. Cada votante recibe un comprobante y puede buscarlo después en la página o en el acta.
- **Terminar con el acta hecha.** Las horas, los presentes, los poderes, el quórum, cada votación y lo que alguien
  pidió que conste. La abrís para imprimir o en Word.
- **Una carpeta por si alguien la discute.** Junta el acta, la asistencia y las grabaciones con la huella de cada
  archivo, y una constancia para firmar. Meses después, cualquiera comprueba si algo cambió, sin internet.
- **Transmitirla solo para los miembros.** Por YouTube, con un enlace que no aparece en las búsquedas. La grabación
  queda en tu computadora.
- **Pedir lo que necesitás con tus palabras.** «Cargá el padrón de socios», «¿Quiénes no votaron todavía?». El
  asistente incluido contesta y lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con una asamblea armada, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Asamblea con votación** | Padrón, quórum y resultado |
| **Asamblea a distancia** | Los socios votan desde su casa |
| **Consorcio o club** | Propietarios o socios que deciden sobre lo común |

Siete pasos te llevan de la convocatoria al acta: preparar, miembros, reglas, asuntos, convocar, vivo y acta. Durante
la asamblea, un solo botón grande va diciendo lo que toca.

## Una página para los miembros

La convocatoria, los documentos, el quórum y cómo salió cada asunto, con una clave en el enlace. No muestra ningún
nombre.

Cuatro temas cambian todo el aspecto con un clic: Voto, Barrio, Cooperativa y Noche.

<p align="center">
  <img alt="La misma pantalla de inicio con otro tema" src="docs/screenshots/es/themes.jpg" width="860">
</p>

Antes de confiar en la asistencia y el voto a distancia, fijate qué piden tu estatuto y la ley de tu lugar.

## Probalo

> [!NOTE]
> Todavía no hay un instalador para bajar. El primero va a aparecer en **Releases**, en este repositorio.
> Mientras tanto se puede compilar.

Necesitás Windows 10 (1809) o posterior de 64 bits, o una Mac con Apple Silicon y macOS 13.3 o posterior.
Con los dos repositorios uno al lado del otro:

```bash
git clone https://github.com/broadcast-appliance/ourassembly.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourassembly/BASE)"
make deps
make app VERSION_ARCHIVO=../ourassembly/version.json BUILD_DIR=build/ourassembly
```

Estos comandos son para Mac. La
[guía para compilar](https://github.com/blairq/broadcast-appliance/blob/master/docs/es/compilar.md) dice qué
herramientas hacen falta antes y los pasos para Windows.

## Conviene saber

- **La ventana está en español y en inglés.** Al asistente le podés escribir en tu idioma.
- **El asistente usa una cuenta tuya:** Claude o Google Antigravity o, en «Avanzado», OpenCode o una clave de
  API. Todo lo demás anda sin él.
- **Es una beta.** Ensayá con tus equipos y tu conexión antes de algo importante.

## Cómo está hecho

OurAssembly es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
