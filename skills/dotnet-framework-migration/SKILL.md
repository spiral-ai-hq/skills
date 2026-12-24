---
name: dotnet-framework-migration
description: Ports a .NET Framework 4.x application or library to modern .NET step by step - inventories projects and dependencies, converts to SDK-style project files and PackageReference, multi-targets during the move, finds unsupported APIs (System.Web, AppDomains, Remoting, WCF server, BinaryFormatter), picks replacements, and proves behavior with tests at each step. Use when the user mentions upgrading or migrating from .NET Framework to .NET 8 or later, .NET Upgrade Assistant, try-convert, packages.config, web.config to appsettings.json, ASP.NET to ASP.NET Core, or porting WinForms, WPF or WCF apps.
---

# .NET Framework to Modern .NET Migration

Move a .NET Framework 4.x codebase to a current .NET release in small, testable steps instead of one big rewrite.

## When to use

- Libraries, console apps, services, WinForms, WPF or ASP.NET apps on .NET Framework that need to run on current .NET.
- Planning the order of a multi-project migration.

## When not to use

- ASP.NET Web Forms: there is no port; it is a rewrite (Blazor, Razor Pages or MVC). Plan it as a separate project.
- Apps that will be retired soon: staying on .NET Framework 4.8.x is supported as part of Windows; check Microsoft's lifecycle page.

## Before you start

- Target version: pick a current long-term support release. Check the .NET support policy page on Microsoft Learn for which versions are supported now.
- Solution layout, project types and how they reference each other.
- A test suite, or at least a set of behavior checks you can run before and after.
- Third-party packages and whether each has a version for modern .NET (check NuGet for supported target frameworks).
- Tooling: the .NET Upgrade Assistant and Microsoft's newer migration tooling change often; check the "Upgrade .NET apps" docs on Microsoft Learn for what is current before relying on a tool.

## Workflow

1. **Inventory.** For each project: type, target framework, package list, P/Invoke and COM usage, config sections used, and Windows-only APIs. Draw the project dependency graph.
2. **Order the work bottom-up.** Migrate leaf libraries first, then the projects that use them, and the app host last.
3. **Convert project files to SDK style** while still on .NET Framework:
   ```xml
   <Project Sdk="Microsoft.NET.Sdk">
     <PropertyGroup>
       <TargetFramework>net48</TargetFramework>
       <LangVersion>latest</LangVersion>
     </PropertyGroup>
     <ItemGroup>
       <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
     </ItemGroup>
   </Project>
   ```
   Move `packages.config` to `PackageReference` (Visual Studio can do this per project). Build and run tests: behavior should not change yet.
4. **Multi-target libraries** so both old and new consumers work during the move:
   ```xml
   <TargetFrameworks>net48;net8.0</TargetFrameworks>
   ```
   Use `#if NETFRAMEWORK` only for small differences; prefer shared code. For new shared libraries, `netstandard2.0` is the common target both can consume.
5. **Find unsupported APIs.** Build for the new target and read the errors. Typical replacements:
   - `System.Web` (HttpContext, modules, handlers): ASP.NET Core middleware and controllers.
   - `web.config` / `app.config` appSettings: `Microsoft.Extensions.Configuration` with `appsettings.json`; the `System.Configuration.ConfigurationManager` package exists as a bridge.
   - AppDomain creation and .NET Remoting: separate processes with gRPC or another IPC.
   - WCF server: CoreWCF (community supported) or gRPC; WCF clients have `System.ServiceModel.*` client packages.
   - `BinaryFormatter`: removed from recent .NET versions for security reasons; switch to `System.Text.Json` or another safe serializer and plan for reading old data.
   - Code Access Security: not supported; remove.
   - Windows-only APIs (registry, event log, WMI): the `Microsoft.Windows.Compatibility` package, and mark code with `[SupportedOSPlatform("windows")]`.
6. **Desktop apps:** WinForms and WPF run on modern .NET on Windows with `<TargetFramework>net8.0-windows</TargetFramework>` and `<UseWPF>true</UseWPF>` or `<UseWindowsForms>true</UseWindowsForms>`. Check third-party control vendors for supported versions.
7. **ASP.NET MVC / Web API to ASP.NET Core:** for large apps, consider an incremental approach where the new app proxies unmigrated routes to the old one (Microsoft documents this as incremental migration with YARP and System.Web adapters). Move controllers, filters, auth, and DI one area at a time.
8. **Test at every step.** Run the same tests on both targets. Compare outputs for date, culture, string comparison and floating-point formatting, which can differ between runtimes (for example ICU-based globalization on modern .NET).
9. **Deploy.** Decide framework-dependent vs self-contained, and update CI images and hosting (IIS needs the ASP.NET Core Hosting Bundle).

## Checks / Common mistakes

- Converting everything at once: impossible to bisect when something breaks.
- Ignoring warnings about platform-specific APIs (CA1416) on cross-platform targets.
- Packages that "install" but only ship .NET Framework assemblies: check the package's target frameworks.
- Assuming `Assembly.Location`, working directory or config file paths are the same.
- Old data serialized with BinaryFormatter or NetDataContractSerializer that new code can no longer read.
- Do not copy production connection strings or customer data into test projects.

## Output

A migration plan (project order, blockers, replacements per blocker), the changed project files and code, test results on both targets for each migrated project, and a list of remaining blockers with options.
