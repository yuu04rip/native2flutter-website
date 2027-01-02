---
layout: ../layouts/LegalDocumentLayout.astro
title: Native2Flutter End-User License Agreement
description: The Native2Flutter End-User License Agreement, effective 2026-12-29.
---

# Native2Flutter End-User License Agreement

Effective date: 2026-12-29  
Licensor / Publisher: Giovanni De Luca  
Contact: delgiova04@gmail.com  
Website: https://yuu04rip.github.io/native2flutter-website/

This End-User License Agreement (“Agreement”) governs the installation and use of Native2Flutter (“Software”). By installing or using the Software, you agree to this Agreement. If you do not agree, do not install or use it. If you use the Software on behalf of an organization, you represent that you are authorized to accept this Agreement for that organization.

## 1. Plans and Permitted Features

The Software uses a single proprietary codebase and provides the following 1.0.0 plans:

- **Community (free):** Project analysis, Dependency Intelligence, Migration Quality, dashboard and charts, limited single-class preview and basic diff, structural validation, and limited safe inspection of output files. Community analysis and diagnostics work without a license key or network connection.
- **Pro (licensed):** All Community capabilities plus full/batch diff, Flutter code generation, full file writing, advanced conflict management, and advanced validation. A valid signed Pro token (`N2F1`) is required to enable these features. Purchase, renewal, term, seat counts, and payment terms are set only by the applicable order or written offer.
- **TEAM:** Reserved for a future release; TEAM licenses cannot be activated in version 1.0.0.

The Software does not include a built-in payment service. The Licensor may adjust plan features in later releases subject to applicable orders and law.

## 2. License Grant and Restrictions

Subject to this Agreement and any applicable order, the Licensor grants you a limited, non-exclusive, non-transferable, revocable right to use the Software under the selected plan. You may not resell, sublicense, rent, distribute, or otherwise make the Software available to third parties; bypass licensing or entitlement controls; remove proprietary notices; or reverse engineer, decompile, or disassemble the Software, except where applicable law prohibits such restrictions.

The Software is a migration assistant. You remain responsible for reviewing, testing, backing up, and deciding whether to rely on its analysis, diagnostics, and generated output. The Software does not guarantee that generated code is complete, secure, or fit for a particular purpose.

## 3. Pro Activation, Verification, Offline Use, and Deactivation

Pro activation verifies a signed license token (`N2F1`) locally using the embedded Ed25519 production public key (no manual JVM flags are required). Online license verification is not yet available in version 1.0.0. If periodic online verification is enabled in a future release, the Software may contact that service to confirm license status, without needing to upload project source code.

When the online verifier is unavailable, the first local license check establishes the starting point for the 14-day offline grace period. This does not mean that the license has been successfully verified by a remote server. An otherwise valid Pro license continues to enable Pro features during that grace period of up to 14 days from the last successful verification (or from the first local check if no online verification has succeeded yet), and never past the signed token's expiration date. Once the license expires or the grace period ends, Pro features are disabled and the Software falls back to Community. Revoked or invalid licenses also disable Pro features. Community remains available offline.

You can deactivate a license in the **License / Account** section, which removes the stored token from local credentials and clears local license check metadata. Automated commercial checkout is not active in version 1.0.0; specific rules on license transfer, seat limits, refunds, cancellations, and renewals will be set out in the applicable order or offer terms before commercial sales begin.

## 4. User Content and Privacy

Project analysis, structural checks, and file operations run locally inside the IDE or through local tools you configure (such as the Dart SDK). Generated files are written only after your action and confirmation. License tokens are stored via the IDE's `PasswordSafe` integration; check timestamps and status are kept in IDE-level settings rather than inside project files. See <a href="/native2flutter-website/plugin-privacy/"><code>PRIVACY.md</code></a> for the current privacy notice and verification-service status.

You retain all rights in your projects and generated output. You grant no license to your project content to the Licensor by using the Software.

## 5. Updates, Suspension, and Termination

The Licensor may release updates and may suspend Pro verification in response to fraud, revocation, or material security concerns. You may stop using the Software at any time. Upon termination, cease using Pro features and remove the Software; Community use remains governed by this Agreement while installed.

## 6. Warranty Disclaimer and Liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, THE SOFTWARE IS PROVIDED “AS IS” AND “AS AVAILABLE,” WITHOUT EXPRESS OR IMPLIED WARRANTIES, INCLUDING WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT. Nothing in this Agreement excludes rights or remedies that cannot be excluded under applicable law.

To the maximum extent permitted by law, neither party is liable for indirect, incidental, special, consequential, exemplary, or punitive damages. Nothing in this Agreement limits or excludes liability that cannot be limited or excluded under mandatory applicable law, including mandatory consumer-protection rules where applicable. Specific aggregate liability caps, governing law, venue, and dispute-resolution terms applicable to commercial purchases will be specified before commercial sales begin; until then, mandatory applicable law governs.

## 7. General

If any provision is held unenforceable, the remaining provisions continue in effect to the extent permitted by law. Together with any applicable order and the root <a href="/native2flutter-website/license/"><code>LICENSE</code></a>, this Agreement governs your use of the Software, subject to mandatory local law. Notices to the Licensor: `delgiova04@gmail.com`.