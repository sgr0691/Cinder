# Cinder

**Open-source local container environments that start fast, stay persistent, and just work with Docker projects.**

Cinder is a macOS-first local container workstation for developers who want the simplicity of modern environment tools without Docker Desktop’s bloat, licensing friction, or rough UX.

Cinder is designed to make local Docker-based development feel like:

- start working instantly
- keep environments persistent
- hide runtime complexity
- explain failures clearly
- stay open source at the core

---

## What Cinder Is

Cinder is **not** a new Docker daemon from scratch.

Cinder is a **local environment platform** for running Docker-compatible projects on your machine with a cleaner product experience.

It is built around the idea that developers should think in terms of:

- projects
- environments
- services
- logs
- ports
- diagnostics

Not:

- daemon internals
- socket plumbing
- VM management
- runtime setup friction

---

## Why Cinder Exists

Today, developers usually end up bouncing between tools like Docker Desktop and various OSS alternatives depending on what hurts least.

The common pain points are familiar:

- heavy or bloated desktop apps
- confusing runtime state
- poor error messages
- awkward macOS behavior
- inconsistent file mount performance
- licensing friction for basic workflows
- too much infrastructure exposed to the user

Cinder exists to offer a better default:

**containers without container pain**

---

## Product Principles

- **Environment-first**  
  Cinder treats the project environment as the main object, not the daemon.

- **Compatibility over reinvention**  
  Cinder aims to work with real Docker projects instead of forcing users into a new workflow.

- **Persistence by default**  
  Your environment should still be there when you come back.

- **Hide complexity, expose clarity**  
  Cinder can be complex internally without making users carry that complexity.

- **Diagnose before dumping logs**  
  Human-readable explanations should come before raw engine output.

- **OSS-first trust**  
  No forced account. No lock-in. No weird surprises.

---

## Core Experience

The intended experience is simple:

```bash
cinder up
cinder open
cinder logs
cinder shell
cinder doctor
cinder down
```

Cinder should feel like a local workstation for your containerized project, not a platform you need to babysit.

---

## v1 Scope

Cinder is currently planned as a:

- **macOS-first desktop app**
- **companion CLI**
- **Docker-compatible local environment tool**
- **persistent project environment manager**

Initial goals include:

- import a local project folder
- detect Dockerfile / Compose config
- start and stop environments
- support common Docker CLI workflows
- support Compose workflows
- surface logs and ports clearly
- provide shell access
- provide doctor mode for common failures
- preserve local environment state between sessions

---

## Architecture Direction

Cinder is planned with the following stack:

- **Tauri 2** for the desktop shell
- **Rust** for the systems core
- **TypeScript** for the UI
- **Moby-first** runtime strategy for Docker compatibility
- **macOS-first** product scope for v1

### High-level architecture

```text
UI
 -> Tauri shell
 -> Rust core
 -> Docker compatibility layer
 -> runtime / VM integration
 -> local project environment
```

The key idea is to keep the user experience simple while isolating the hard systems work into a Rust core.

---

## Example Workflow

### Start a project

```bash
cinder up
```

### Inspect logs

```bash
cinder logs
```

### Open a shell

```bash
cinder shell
```

### Open the app in the browser

```bash
cinder open
```

### Diagnose problems

```bash
cinder doctor
```

### Stop the environment

```bash
cinder down
```

---

## What Cinder Prioritizes

Cinder is optimized around a few things:

### 1. Existing Docker projects
You should be able to point Cinder at a real project and get moving without reworking everything.

### 2. Persistent local environments
Your environment should feel like something that lives with your project, not something disposable by default.

### 3. Better debugging
When a project fails to start, Cinder should help explain why.

Examples:

- port conflict
- missing image
- invalid Compose configuration
- mount permission issues
- insufficient resources

### 4. Minimal, calm UX
The app should stay focused on what matters:

- environment status
- services
- ports
- logs
- shell access
- doctor results

---

## Planned CLI Surface

Initial command direction:

```bash
cinder up
cinder down
cinder open
cinder logs
cinder shell
cinder doctor
cinder status
cinder reset
```

This may evolve, but the goal is to keep the interface obvious and human-readable.

---

## Planned Desktop App Surface

Initial app views:

- Home / recent environments
- Environment detail
- Logs
- Settings
- Doctor panel

The app is meant to be lightweight and operational, not a bloated dashboard.

---

## What Cinder Is Not

Cinder is not trying to be:

- a full Kubernetes platform
- an enterprise container control plane
- a replacement for every container runtime concept
- a giant infrastructure dashboard
- a cloud environment manager in v1

The goal is tighter:

**make local Docker-compatible development on macOS feel significantly better**

---

## Roadmap Direction

### v1
- macOS app
- CLI
- project import
- Docker compatibility
- Compose support
- logs / shell / ports
- persistence
- doctor mode

### v1.5
- stronger Dev Container support
- environment cloning
- support bundle export
- more compatibility polish

### v2
- Windows support
- Linux desktop support
- runtime backend expansion
- team environment templates
- AI-assisted explain/fix workflows

---

## Status

Cinder is currently in the product-definition / architecture phase.

Core docs:
- PRD
- technical spec
- architecture doc
- implementation plan

---

## Who Cinder Is For

Cinder is especially for:

- indie hackers
- open-source developers
- startup engineers
- product engineers working across the stack
- developers frustrated with Docker Desktop
- developers who want an OSS-friendly local environment tool

---

## Contributing

Contributions, ideas, feedback, and design/implementation discussion will be welcome as the repo evolves.

Planned areas of contribution include:

- runtime compatibility
- macOS UX
- diagnostics
- environment state modeling
- logs and observability
- onboarding and docs

---

## Philosophy

Cinder should feel like:

- a local container workstation
- a persistent environment manager
- a simple operational tool
- an OSS product with taste

The product promise is straightforward:

**open-source local container environments that just work**

---

## License

TBD
