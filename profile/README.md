NAV-Solutions 🛰️
================

NAV-Solutions (NAV-SLS) is a framework providing GNSS libraries and applications, mostly written in Rust.  

## Community

Join us on [Discord](https://discord.gg/EqhEBXBmJh) where we discuss the latest developments, publish demos, provides FAQ and answer questions.

## Parsers

We provide support for a few file formats, broadly used in GNSS and Geodesy applications. Some of them are
now well integrated in the Rust community. We want our parsers to go beyond reading data and truly be 
the first stage of complex processing pipelines. Most of them also work both ways and allow data production as well.

- [RINEX (Receiver Independent EXchange) File parser](https://github.com/nav-solutions/rinex) supports almost all types of RINEX files,
and comes with full CRINEX support, thanks to a modern rewrite of this algorithm.

- [IONEX (Ionosphere Maps) parser](https://github.com/nav-solutions/ionex), a snapshot of the ionosphere state, in 2D or 3D.
The library offers several post-processing features, such as spatial interpolation.

- [DORIS (special Observation) RINEX parser](https://github.com/nav-solutions/doris), the DORIS measurement network is operated
and maintained by CNES.

- [SP3 File parser](https://github/com/nav-solutions/sp3) for precise navigation, typically required by PPP solutions.  
We support SP3 formatting as well and new features are being developed to provide Orbital Determination (OD).

- [CGGTTS File parser](https://github.com/nav-solutions/cggtts) for Timing solutions and remote clock comparison.
This comes with a solution solver and a sky tracker to deploy the so called common-view tracking.

- [SINEX File parser](https://github.com/rtk-rs/sinex): for daily GNSS bias files.
Currently under development.

## `GNSS-RTK`: abstract & powerful navigation solver 🌏 

[GNSS-RTK](https://github.com/nav-solutions/gnss-rtk) is a complete PVT solution solver,
it supports both absolute and differential techniques (so called Real Time Kinematics), with simple
configuration and a lot of flexibility. It is abstract and can apply to either real-time or post-processing.

- [GNSS-Qc](https://github.com/nav-solutions/gnss-qc) takes advantage of that to support both real-time
or post-processed navigation and provide advanced operations, such as PPP solutions solving or CGGTTS track post fitting,
from all support input streams
- [rinex-cli](https://github.com/nav-solutions/rinex-cli) applies it to post-processed workflow
- [rt-navi](https://github.com/nav-solutions/rt-navi) applies `GNSS-RTK` to an U-Blox receiver operated
in "manual" mode
- [gnss-rcv](https://github.com/mx4/gnss-rcv) applies `GNSS-RTK` to symbols sampled by a RTL-SDR

## `GNSS-Qc`: an abstract and powerful processor 🌍 📈

[`GNSS-Qc`](https://github.com/nav-solutions/gnss-qc) is an abstract and complex library which regroups the core processing algorithms (or geo "pipelines) required by
GNSS navigation, timing applications and much more. It works is Multi Input Single Output (`MISO`) engine that deploys complex
algorithms and streams solutions into a single output. 

## RINEX Command Line 📈

[`rinex-cli`](https://github.com/nav-solutions/rinex-cli) is our post-processing command line application.
It deploys the `GNSS-Qc` processor dedicated to post-processing workflows, so remains mostly limited to input text/gzip files.
It can perform Qc analysis similar to `TEQc`.
It integrates `GNSS-RTK` (latest) for accurate post-processed navigation, using all supported methods:
- SPP, CPP, PPP
- SPP+RTK, CPP+RTK, PPP+RTK

<div align="center">
  <img src="https://github.com/nav-solutions/rinex-cli/blob/main/plots/front-page/static.png" width="460">
  <img src="https://github.com/nav-solutions/rinex-cli/blob/main/plots/front-page/roaming-ppp1.png" width="470">
</div>

It can post-fit the navigation solution into timing solutions by running the CGGTTS fit algorithm, this is used to compare
two remote clocks by observing the same GNSS:

<div align="center">
  <img src="https://github.com/nav-solutions/rinex-cli/blob/main/plots/front-page/refsys.png" width="660">
</div>

It offers several Ionosphere analysis, including `obs2tec` for post-processed ionosphere reconstruction,
IONEX files temporal, spatial streching, and projection:

<div align="center">
  <img src="https://github.com/nav-solutions/rinex-cli/blob/main/plots/front-page/tec.png" width="500">
</div>


## `tec-cli`: Ionosphere + RTK network command line 🌎

[`tec-cli`](https://github.com/nav-solutions/tec-cli) is a small command-line tool to connect `GNSS-Qc` to an RTK network
and reconstruct the ionosphere as standardized IONEX files.

<div align="center">
  <img src="https://github.com/nav-solutions/tec-cli/blob/main/plots/centipede_tec1.png" width="305">
  <img src="https://github.com/nav-solutions/tec-cli/blob/main/plots/centipede_tec2.png" width="310">
  <img src="https://github.com/nav-solutions/tec-cli/blob/main/plots/centipede_tec3.png" width="315">
</div>


## `rt-navi`: Real Time Navigation Command Line

[`rt-navi`](https://github.com/nav-solutions/rt-navi) is a proof-of-contept that applies  `GNSS-RTK` to real-time
measurements. Currently limited to Ublox receivers (M8, F9 or X10 devices), and absolute navigation techniques: no RTK.
Currently the only solution to deploy RTK techniques is to use the [`RINEX Command line`](https://github.com/nav-solutions/rinex-cli)

## `NTRIP` Client 💻

I created a small [NTRIP client](https://github.com/nav-solutions/ntrip-client) wrapped as a minimalistic library that anyone could import into their application.
The client conntects to any server and supports secure connections. Helpers for Centipede network exist. The client deploys the `rtcm-rs` parser and forwards them
to the external application. The client relies on `tokio` to handle the socket.

## GNSS Radio protocols 🔭

This framework offers a few options to deal with the GNSS radio protocols, mostly navigation messages,
which are the binary mesasges sent by satellites enabling real-time navigation.

- [`GNSS-protos`](https://github.com/nav-solutions/gnss-protos) provides encoder and decoders for some of the most
common navigation messages. It currently suppports (both ways)
  - GPS L1 C/A navigation messages
  - QZSS L1 C/A navigation messages (same protocol)
  - Galileo I-NAV navigation messages

## `BINEX` 

BINEX is the binary equivalent of the (ASCII) RINEX format, mostly in the sense that it is fully open-source.
This framework proposes three options to dealing with that format:

- The [BINEX parser](https://github.com/nav-solutions/binex) to encode and parse BINEX streams
- [UBX2RINEX](https://github.com/nav-solutions/ubx2rinex) a command-line tool to collect RINEX files from U-Blox receivers (or UBX captures).
- [RINEX2BIN](https://github.com/nav-solutions/ubx2rinex) a command-line tool to serialize RINEX to all protocols we support

## Ecosystem

This framework relies on the great libraries integrated to the Rust community, in particular:

- [Nyx-Space](https://github.com/nyx-space/)
  - `Hifitime` is our timing core and allows duration and timescales definition
  - `ANISE` is our navigation backbone
  - `Nyx` provides orbital determination (OD) and prediction anytime we need it
- [GeoRust](https://github.com/georust)
- [Nalgebra](https://github.com/dimforge/nalgebra) is used in particular in our P.V.T solver
