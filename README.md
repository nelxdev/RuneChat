# RuneChat

[![Last Commit](https://img.shields.io/github/last-commit/Papaya-Voldemort/Runechat)](https://github.com/Papaya-Voldemort/RuneChat/commits/main)
[![Verify](https://github.com/Papaya-Voldemort/RuneChat/actions/workflows/verify.yml/badge.svg)](https://github.com/Papaya-Voldemort/RuneChat/actions/workflows/verify.yml)
[![Release](https://github.com/Papaya-Voldemort/RuneChat/actions/workflows/release.yml/badge.svg)](https://github.com/Papaya-Voldemort/RuneChat/actions/workflows/release.yml)

A custom AI chatbot interface powered by Hack Club AI!
Made for Hackclub Horizons!

Live Demo: [https://runechat.nelx.dev](https://runechat.nelx.dev)

> AI Declaration: This project used AI for the following: Specific help on storage. See more in [`ai-declaration.md`](./ai-declaration.md).

> RuneChat is powered by [HCAI](https://ai.hackclub.com/). If Hackclub AI is down your API key will not work

## Table of Contents

- [Screenshots](#screenshots)
  - [Desktop Interface](#desktop-interface)
  - [Mobile Interface](#mobile-interface)
- [What?](#what)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Railway Deployment](#railway-deployment)
- [Docker](#docker)
- [Desktop App (Tauri v2)](#desktop-app-tauri-v2)
  - [Installing an Unsigned macOS Build](#installing-an-unsigned-macos-build)
- [GitHub Releases](#github-releases)
- [Future Updates](#future-updates)
- [Final Notes](#final-notes)

## Screenshots

### Desktop Interface

![Desktop Interface Layout](./public/screenshots/desktop.png)

### Mobile Interface

![Mobile Responsive UI](./public/screenshots/mobile.png)

## What?

RuneChat is one of my favorite projects I have ever worked on. It was the first I ever touched a JS framework or really used TS to its fullest.

I have always wanted to make a simple ChatBot UI and thought this was the perfect opportunity to make one!

So boom! RuneChat was born! A fun fact about the project is that its original name was RuneGPT, a combination of Runes from Svelte 5 and ChatGPT, but it was later renamed for brand consistency.

## Features

- Custom Material Icons
- BYOK Support
- Front and Backend
- Reasoning Model Support
- Model Personas

## Tech Stack

- Bun
- TS
- Svelte 5
- Railway
- HCAI

## Quick Start

Go to our web URL to try it out now: [Click Here](https://runechat-production-16f4.up.railway.app/)

Or for a deeper look:

```bash
git clone https://github.com/Papaya-Voldemort/RuneChat.git
cd RuneChat
bun install
bun run dev
```

## Railway deployment

When deploying on Railway, make sure to deploy the server route and not one of the folders. The root has the configurations necessary to ensure that it deploys correctly.

## Docker

Build and run the app (frontend + server) in a single container:

```bash
docker build -t runechat .
docker run -p 3000:3000 --env-file .env runechat
```

Then open [http://localhost:3000](http://localhost:3000). The server listens on `PORT` (default `3000`); configure it with environment variables as described in [`.env.example`](./.env.example).

## Desktop app (Tauri v2)

RuneChat can be packaged for macOS, Windows, and Linux with Tauri v2! I chose this framework because it allows us to do mobile desktop and web from one code base.

```bash
bun run tauri:dev
bun run tauri:build
```

### Installing an unsigned macOS build

Because Apple really wants me to pay them more money, MacOS will likely not let you run the GitHub build out of the box instead you're going to need to do the following:

Open **System Settings → Privacy & Security**
and select **Open Anyway** for RuneChat

If that still doesn't work, go ahead and run this command on the app!

```bash
xattr -dr com.apple.quarantine /Applications/RuneChat.app
```

## GitHub releases

The GitHub releases are updated on every single commit. They've all been pretty much tested, and the Android build will not run unless the other three have already succeeded.

## Future Updates

RuneChat is basically done, but I might add a canvas feature as well as a cloud sandbox in the feature.

## Final Notes

Thanks for checking out RuneChat hope you had fun :)
