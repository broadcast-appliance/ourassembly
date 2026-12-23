**English** · [Español](README.es.md)

<h1 align="center">OurAssembly</h1>

<p align="center">
  <strong>Who came, whether there is a quorum, and how each vote went.</strong><br>
  Run the assembly of a club, a cooperative, a union or a building, with members in the room and at home.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

An assembly gets stuck on the same questions: are we enough, whose turn is it, how many voted in favour.
OurAssembly keeps the answers in view from the first arrival to the report for the minutes.

## What you can do

- **See the quorum as people arrive.** Load the member roll, check people in at the door or online, and the
  counter tells you how many are missing.
- **Let members take part from home.** They open a link in their browser. They can ask for the floor, speak and
  vote.
- **Keep the agenda moving.** Every item is in view, with the one being discussed marked. The speakers' list
  keeps the turns in order.
- **Open and close each vote with one click.** The result appears on screen as soon as you close it.
- **Finish with the report done.** Create a PDF with the results, ready to go with the minutes. The recording
  stays on your computer.
- **Ask for what you need in plain words.** "Load the member roll", "Who has not voted yet?". The built-in
  assistant answers and does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

## Start from an assembly, not from a blank screen

| Template | When to use it |
|---|---|
| **Assembly with voting** | Roll, quorum and result |
| **Remote assembly** | Members vote from home |
| **Condo or club** | Owners or members deciding on common matters |

Six steps take you from the notice of meeting to the report: prepare, call, check in, discuss, vote, finish.

Four themes change the whole look with one click: Vote, Neighborhood, Cooperative and Night.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

Check what your bylaws and local law require for remote attendance and voting before you rely on them.

## Try it

> [!NOTE]
> There is no installer to download yet. The first one will appear under **Releases** in this repository.
> Until then, you can build it from source.

You need Windows 10 (1809) or later, 64-bit, or a Mac with Apple Silicon and macOS 13.3 or later.
With both repositories side by side:

```bash
git clone https://github.com/broadcast-appliance/ourassembly.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourassembly/BASE)"
make deps
make app VERSION_ARCHIVO=../ourassembly/version.json BUILD_DIR=build/ourassembly
```

These commands are for a Mac. The
[build guide](https://github.com/blairq/broadcast-appliance/blob/master/docs/en/building.md) lists the tools you
need first and the steps for Windows.

## Good to know

- **The interface comes in English and Spanish.** You can write to the assistant in your own language.
- **The assistant uses an account of yours:** Claude or Google Antigravity, or, under "Advanced", OpenCode or
  an API key. Everything else works without it.
- **This is a beta.** Rehearse with your own equipment and connection before anything important.

## How it is made

OurAssembly is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).
