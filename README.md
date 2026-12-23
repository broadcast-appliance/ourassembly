# Broadcast Appliance Asambleas

La ventana de una asamblea con quórum y votación: sindicatos, clubes, cooperativas y consorcios.

Es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance): el mismo motor,
con una ventana ordenada por pasos y solo lo que hace falta. Trae las plantillas de:

- Asamblea grande con votación y quórum
- Asamblea con integrantes remotos
- Asamblea de consorcio, cooperativa o club

## Este repositorio

No tiene el código del programa: dice cómo se arma esta versión. Lo genera `tools/derivados.py` del
repositorio base a partir de `versiones/asambleas/`, así que **los cambios se hacen allá**: lo que se
edite acá se pisa.

| Archivo | Qué es |
|---|---|
| `version.json` | el nombre, la ventana, qué módulos no trae y qué plantillas ofrece |
| `BASE` | con qué versión de la base se compila; se actualiza sola cuando sale una nueva y pasa las pruebas |
| `.github/workflows/compilar.yml` | compila y prueba para Windows y Linux; publicar es a mano |

Software libre, GPL-3.0, como la base.
