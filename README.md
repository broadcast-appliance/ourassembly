**English** · [Español](README.es.md)

<h1 align="center">OurAssembly</h1>

<p align="center">
  <strong>Who came, whether there is a quorum and how each vote turned out. And at the end, the minutes to sign.</strong><br>
  For the assembly of a condominium, a cooperative, a club or a union, with people in the room and at home.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

An assembly always gets stuck on the same things: whether enough people came, how many proxies each one brought,
whether someone who owes can vote, how many voted in favor. OurAssembly keeps those answers in sight, from the first
arrival to the signature on the minutes.

## What you can do

- **Paste the list and receive people at the door.** Copy your spreadsheet once. When someone arrives, find them by
  surname or unit, mark them and give them their code to vote.
- **Count the way your bylaws say.** Per person, per unit or by coefficient; first and second call; a limit on
  proxies; debtors who vote or don't; simple majority, two thirds or whatever each item needs.
- **Watch the quorum live.** It goes up with each arrival and down with each departure. If it is lost, you are told.
- **Use the Bosch microphones on the table.** If your room has them, opening one brings up the name and the camera of
  whoever is speaking, and you can always switch to manual. So far it is tested with simulated equipment.
- **Vote on the phone, once each.** A QR code and a personal code. Whoever brings proxies votes for each one. Remote
  members vote from home, and those without a phone vote by show of hands or at the desk.
- **Keep it secret and still prove it.** In a secret vote nobody sees how someone else voted, and the count stays
  hidden until it closes. Each voter gets a receipt they can look up later on the page or in the minutes.
- **Finish with the minutes done.** The times, who was there, the proxies, the quorum, each vote and whatever someone
  asked to have recorded. Open them to print or in Word.
- **A folder in case someone disputes them.** It gathers the minutes, the attendance and the recordings with a fingerprint
  of each file, and a record to sign. Months later anyone can check whether something changed, without internet.
- **Stream it to members only.** On YouTube, with a link that doesn't come up in searches. The recording stays on
  your computer.
- **Ask for what you need in your own words.** "Load the member list", "Who hasn't voted yet?". The built-in
  assistant answers and does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start with an assembly already set up, not an empty screen

| Template | When |
|---|---|
| **Assembly with voting** | Member list, quorum and result |
| **Remote assembly** | Members vote from home |
| **Condominium or club** | Owners or members deciding on what they share |

Seven steps take you from the notice to the minutes: prepare, members, rules, items, call, live and minutes. During
the assembly, one big button says what comes next.

## A page for members

The notice, the documents, the quorum and how each item turned out, with a password in the link. It shows no names.

Four themes change the whole look with one click: Vote, Neighborhood, Cooperative and Night.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

Before relying on remote attendance and voting, check what your bylaws and your local law require.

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
