[English](README.md) · **Español**

<h1 align="center">OurAssembly</h1>

<p align="center">
  <strong>Quién vino, si hay quórum y cómo salió cada voto.</strong><br>
  Llevá la asamblea de un club, una cooperativa, un sindicato o un consorcio, con gente en el salón y en su casa.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

Una asamblea se traba siempre en lo mismo: si alcanzan los presentes, a quién le toca hablar, cuántos votaron a
favor. OurAssembly tiene esas respuestas a la vista, desde que llega el primero hasta el informe para el acta.

## Qué podés hacer

- **Ver el quórum mientras la gente llega.** Cargás el padrón, acreditás en la puerta o a distancia, y el contador
  dice cuántos faltan.
- **Sumar a los que están en su casa.** Abren un enlace en el navegador. Pueden pedir la palabra, hablar y votar.
- **Avanzar con el orden del día.** Todos los puntos están a la vista, con el que se trata marcado. La lista de
  oradores ordena la palabra.
- **Abrir y cerrar cada votación con un clic.** El resultado aparece en pantalla apenas la cerrás.
- **Terminar con el informe hecho.** Generás un PDF con los resultados, listo para acompañar el acta. La grabación
  queda en tu computadora.
- **Pedir lo que necesitás con tus palabras.** «Cargá el padrón de socios», «¿Quiénes no votaron todavía?». El
  asistente incluido contesta y lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

## Arrancá con una asamblea armada, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Asamblea con votación** | Padrón, quórum y resultado |
| **Asamblea a distancia** | Los socios votan desde su casa |
| **Consorcio o club** | Propietarios o socios que deciden sobre lo común |

Seis pasos te llevan desde la convocatoria hasta el informe: preparar, convocar, acreditar, tratar, votar y
terminar.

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
