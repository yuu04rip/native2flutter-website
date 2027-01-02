---
layout: ../layouts/LegalDocumentLayout.astro
title: Native2Flutter Third-Party Notices
description: Third-party dependency and host IDE notices for Native2Flutter version 1.0.0.
---

# Native2Flutter — Third-Party Notices

Dependency inventory for release 1.0.0  
Last audited: 2026-12-29

This inventory is based on the Gradle declarations and the resolved plugin `runtimeClasspath` and `testRuntimeClasspath`. It does not replace the notices provided by the host IDE.

The resolved plugin `runtimeClasspath` contains two external artifacts: **Kotlin Standard Library 2.5.0** and its transitive **JetBrains Annotations 13.0**. All other runtime entries belong to this project's own modules. Test-only and build-only external artifacts are listed separately below.

## Runtime Dependencies Used by the Plugin

- **Kotlin Standard Library 2.5.0** — Copyright (c) JetBrains s.r.o. and Kotlin Programming Language contributors. License: Apache License 2.0 (`https://www.apache.org/licenses/LICENSE-2.0`).
- **JetBrains Annotations 13.0** (transitive dependency of Kotlin Standard Library) — Copyright (c) JetBrains s.r.o. License: Apache License 2.0 (`https://www.apache.org/licenses/LICENSE-2.0`).

## Host IDE APIs

IntelliJ IDEA / IntelliJ Platform 2025.3 APIs and the bundled Kotlin plugin are declared as host-platform requirements. They are supplied by the installed JetBrains IDE and are not copied as third-party libraries into Native2Flutter's runtime classpath. They remain subject to their own JetBrains licenses, notices, and applicable JetBrains Marketplace distribution and trademark terms.

## Test-Only Dependencies (Not Included in the Release Runtime)

- **JUnit 4.13.2** — Eclipse Public License 1.0 (`https://junit.org/junit4/`).
- **JUnit Jupiter (API, Engine, Params), JUnit Platform (Engine, Commons, Launcher), and Vintage 5.12.2 / 1.12.2** — Eclipse Public License 2.0 (`https://junit.org/junit5/`).
- **OpenTest4J 1.3.0** (transitive from JUnit 5) — Apache License 2.0 (`https://www.apache.org/licenses/LICENSE-2.0`).
- **Hamcrest Core 1.3** (transitive from JUnit 4) — BSD 3-Clause License (`https://hamcrest.org/`).
- **Kotlin Test and Kotlin JUnit 5 integration 2.5.0** — Apache License 2.0 (`https://www.apache.org/licenses/LICENSE-2.0`).

## Build-Only Tools (Not Included in the Release Runtime)

The build uses Gradle 9.9.2, Kotlin Gradle Plugin 2.5.0, Gradle Changelog Plugin 2.5.0, IntelliJ Platform Gradle Plugin 2.20.1, and Foojay Toolchains Resolver Convention Plugin 1.0.0. These are build-time tools and are not bundled in the distributed plugin archive.

## Third-Party Licenses and Notices

Native2Flutter is proprietary commercial software. Its license terms do not override or limit the separate license terms of third-party components. Whenever a third-party component is redistributed, its required copyright and license notices remain intact. This inventory is updated whenever Gradle dependencies or host IDE targets change.