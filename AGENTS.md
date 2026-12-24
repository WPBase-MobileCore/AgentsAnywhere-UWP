# Agent guide for AgentsAnywhere-UWP

Read this file, README.md and CONTRIBUTING.md before changing code.

## Project structure

- `AgentsAnywhere.Mobile/`: C#/XAML UWP client; `App.xaml.cs` and `MainPage.xaml.cs` are entry points.
- `AgentsAnywhere.Mobile/Services/`: API, authentication, realtime socket, diagnostics and terminal services.
- `AgentsAnywhere.Mobile/Models/`: protocol models and client-side timeline projection.
- `tests/ProtocolTests/`: .NET 10 console protocol tests using a Python fixture server.
- `scripts/`: desktop/phone deployment, launch and diagnostic helpers.
- `design/`: design history; do not treat it as the runtime application.

## Build and test

Use Visual Studio 2017 UWP tools and Windows SDK 19041. The documented direct build
and protocol-test commands are in README.md. CI builds unsigned ARM, x86 and x64
packages and runs the protocol tests before each build.

Required validation: run the protocol tests; run the unsigned package build for
affected architectures; use the documented desktop self-test when relevant. Record
phone/device checks separately. Green CI is not a substitute for device validation.

## Technical constraints

- Declared support: Windows 10 Mobile 14393 and Windows desktop; ARM, x86, x64.
- Preserve package identity, Publisher, protocol names, API `/api/v2`, data paths and
  the 14393 minimum. Do not raise requirements to fix a build.
- UAP 19041, Microsoft.NETCore.UniversalWindowsPlatform 5.4.7, Newtonsoft.Json 13.0.3;
  protocol tests target net10.0.
- Original project code/docs are MIT; retain THIRD-PARTY-NOTICES.txt and dependency terms.

## Do not

- Do not commit secrets, certificates, tokens, user data or generated packages.
- Do not log credentials, tokens, HTTP bodies, headers or exception messages.
- Do not force-push, reset shared branches, deploy to production or submit store releases.
- Do not connect governance tests to real accounts or execute real agents/shell commands.

## Rollback boundary

This repository does not run production migrations. Revert the focused governance or
client commit after checking for concurrent work; retain package identity and user data
compatibility when rolling back application changes.
