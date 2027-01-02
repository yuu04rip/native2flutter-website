---
layout: ../layouts/LegalDocumentLayout.astro
title: Native2Flutter Privacy Notice
description: The Native2Flutter plugin privacy notice, effective 2026-12-29.
---

# Native2Flutter Privacy Notice

Effective date: 2026-12-29  
Controller / Publisher: Giovanni De Luca  
Privacy contact: delgiova04@gmail.com  
Website: https://yuu04rip.github.io/native2flutter-website/

## 1. Scope and Local Processing

Native2Flutter is an IntelliJ IDEA / Android Studio plugin. Project scanning, Kotlin analysis, dependency detection, diagnostics, preview generation, structural validation, and file writing run locally inside the IDE. When you run `dart analyze`, the plugin invokes the Dart executable configured on your computer. Project source code, generated output, and analysis results are not transmitted to Native2Flutter during these local operations.

The plugin may write generated files, backups, reports, and an integrity manifest (`.n2f_manifest.json`) into the output directory you select. When explicitly enabled, an optional local baseline export may also write a Markdown report under the project's build reports directory. These files remain local and under your control; the plugin does not upload them.

## 2. License Information

**Community** use requires no license key and works offline. If you activate **Pro**, the signed license token (`N2F1`) is stored using the IDE's `PasswordSafe` integration (which relies on the host OS or IDE credential storage where available). License signatures are verified locally using the embedded Ed25519 public key (no manual JVM flags are required). License check timestamps and status are kept in IDE-level settings, outside the analyzed project. The plugin does not intentionally write license tokens to project files or logs.

The 1.0.0 licensing foundation includes an injectable online verifier, but no production verification endpoint is configured in this build. The default verifier reports that online verification is unavailable; when the online verifier is unavailable, the first local license check establishes the starting point for the 14-day offline grace period. This does not mean that the license has been successfully verified by a remote server. Therefore, **this build does not transmit license data to any Native2Flutter server**. Before enabling a production verifier in a future release, this notice will be updated with the live service URL and exact request/response and retention details.

- **Verification endpoint:** Not configured in version 1.0.0. No network requests are sent by the plugin's licensing component.
- **Data sent:** None in version 1.0.0. Before enabling online verification in a future release, this notice will be updated with the exact fields transmitted (expected to be limited to the signed token or license identifier, plugin version, and a request nonce).
- **Purpose, retention, recipients, and hosting region:** Not applicable in version 1.0.0, as no Native2Flutter verification server is operated. Details on legal basis, hosting provider, data retention, and any international transfers will be published before launching online verification or commercial checkout.
- **User rights and request process:** Because Native2Flutter 1.0.0 processes project and license data locally, Native2Flutter does not hold your source code or license tokens on its servers. If you contact the publisher by email (for example, for support or future licensing inquiries), you may request access, correction, or deletion of your correspondence—or exercise any applicable rights under data protection laws such as the GDPR (including lodging a complaint with your competent supervisory authority)—by emailing `delgiova04@gmail.com`.

Any future verification service must not transmit project paths, source files, generated code, dependency inventories, diagnostics, or other project content.

## 3. Diagnostics, Logs, AI Providers, and Third Parties

This release does not include product analytics or telemetry. Your IDE may collect its own diagnostics according to your IDE settings and JetBrains' policies. Native2Flutter runs on the IntelliJ Platform and may rely on the IDE's `PasswordSafe` implementation.

The companion website (`https://yuu04rip.github.io/native2flutter-website/`) is hosted on GitHub Pages, which may process basic technical access logs (such as IP address) under GitHub's Privacy Statement. If optional AI integrations or providers are enabled in future releases, any outbound prompts or metadata will be documented here before release. Please also review <a href="/native2flutter-website/third-party-notices/"><code>THIRD_PARTY_NOTICES</code></a> and the privacy policies of your host IDE and any configured SDKs.

## 4. Security and Retention

License credentials are stored outside the project via `PasswordSafe`. The plugin retains only check metadata (timestamps and status) in IDE settings. You control all local project and output files and may deactivate Pro at any time to remove the stored token and clear the local license check metadata (`lastVerifiedAt`, `lastCheckedAt`, and `lastCheckStatus`).

No server-side license logs are collected in version 1.0.0. For security reports or privacy questions, contact `delgiova04@gmail.com`. Before activating a production verification service, server log retention periods and incident/breach notification procedures will be documented here.

## 5. Changes and Contact

This notice may be updated when the verification service, AI integrations, or data practices change. Material updates will be communicated via the official website (`https://yuu04rip.github.io/native2flutter-website/`) or release notes.  
Questions and privacy requests: `delgiova04@gmail.com`.