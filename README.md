<h1 align="center">Sidefx Mantra 20 - Physically Based Renderer for Houdini Geometry and Volumes on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2b8a3e?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Sidefx Mantra 20, Houdini rendering, PBR renderer, volume shading, Windows render farm</i></p>

<p align="center"><img src="./assets/cover.png" alt="Sidefx Mantra 20 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://eastgit2005.github.io/sidefx-mantra-20/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A lighting and lookdev artist who has used Sidefx Mantra 20 for about six years, mostly on commercial work: product shots built from Houdini geometry, smoke and pyro sims rendered as volumes, and the occasional short film sequence that has to match a live action plate.

## Opening question

> Q: What does a normal day with Sidefx Mantra 20 actually look like for you?

Most days start in the IPR viewport, tuning lights against a rough proxy and watching the shader updates come back in a few seconds. The rest is batch: I kick off the final frames with hython or the Render menu and let the farm chew on them overnight. It is a renderer that rewards patience at the start of a shot.

## On the workflow

> Q: How do you start a new project in Sidefx Mantra 20?
​
I set the render output and camera first, then drop a Mantra ROP at the scene level and point it at the right take. Before anything looks good I check the Sampling tab, set the pixel samples and noise threshold, and make sure the ray variance antialiasing is doing the work instead of brute force.

> Q: What do you spend the middle of a session on?

Usually volume shading and light mixing. The Volume Shader and the Volume Quality setting in the ROP are where most of my time goes, plus iterating on the light mixer and portals for interiors. I keep a low res preview going in IPR while I adjust density and scattering, because guessing volume look from the viewport is a bad habit.

> Q: How do you finish and deliver from Sidefx Mantra 20?

I do a final pass with the noise threshold tightened and the indirect and reflection depth raised only where the shot needs it, then render to EXR with cryptomatte enabled so comp can pull holds. After that it is a quick AOV check in the Composite view before the frames go out.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Pixel samples | worth raising before touching depth |
| Volume Quality | best kept at defaults until it looks grainy |
| IPR | worth learning early |
| Cryptomatte | non negotiable on every delivery |
| Render farm | overrated for lookdev, fine for finals |

## Closing question

> Q: What would you tell someone starting with Sidefx Mantra 20 today?
​
Set your noise threshold low on day one and get comfortable reading the render stats. People chase detail sliders when the image is just under sampled, and a single habit of checking pixel samples against the noise threshold will save you more render hours than any other setting in the ROP.

## Notes

Sidefx Mantra 20 is a product of Side Effects Software. Houdini and Mantra are trademarks of their respective owner. This page is an independent write up and is not affiliated with or endorsed by the vendor.

<!-- m:aeb35ea803 -->
