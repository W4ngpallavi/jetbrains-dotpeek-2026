<h1 align="center">Jetbrains Dotpeek 2026 - .NET Decompiler and Assembly Browser on Windows 10/11</h1>

<p align="center"><i>Jetbrains Dotpeek 2026 turns compiled .NET binaries back into readable C# source, so you can see exactly what an assembly does. It is used by developers debugging third-party libraries, recovering lost source, and inspecting what a nuget package actually ships.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-166534?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Jetbrains Dotpeek 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://w4ngpallavi.github.io/jetbrains-dotpeek-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Jetbrains Dotpeek 2026

Jetbrains Dotpeek 2026 is a .NET decompiler and assembly browser made by JetBrains, the same company behind ReSharper and Rider. Unlike command-line decompilers that dump text to a console, Dotpeek presents assemblies in a searchable tree with syntax-highlighted C#, IL disassembly, and navigation that behaves like a real IDE. It reads managed DLLs and EXEs directly, without needing the original source or a running process.

The program was built for the everyday work of understanding code you did not write. On Windows 10 and 11 it opens assemblies from NuGet packages, framework folders, and build outputs, resolves symbols through a public symbol server, and can export a whole assembly as a project you can load into Visual Studio. It sits comfortably next to a debugger and a disassembler, covering the gap where you have a binary but no source.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Not required for local assemblies | Broadband for symbol server lookups |
| Storage | 2 GB free | 5 GB free on an SSD |
| .NET runtime | .NET Framework 4.8 | .NET 8 SDK, for building exported projects |

## What It Does

* Decompiles managed DLL and EXE files into readable C# source with syntax highlighting.
* Shows IL disassembly side by side with the decompiled code for the same method.
* Resolves public symbols from a symbol server so framework and library names appear correctly.
* Exports an entire assembly as a .csproj project with source files you can open in an IDE.
* Searches across every loaded assembly for types, methods, strings, and resources.
* Browses assembly metadata, including references, attributes, and embedded resources.
* Navigates from a type to its usages inside the loaded set with go-to-declaration and find-usages.

## Why It's Useful

The most common situation is a library that throws an exception with a stack trace pointing into code you cannot see. With Dotpeek you open the DLL, jump to the method named in the trace, and read what it actually does. That turns a vague error into a concrete line of code in a couple of minutes instead of an afternoon of guessing.

Another case is recovering source for a project whose repository or build machine is gone. If the compiled assembly is still around, Dotpeek can export it as a project and give you something close to the original source, comments aside. It is not a perfect round trip, but it is far better than starting over.

It also helps when you want to check what a package really contains before shipping it. Opening a NuGet assembly and browsing the exported types and dependencies tells you whether a dependency brings in more than the documentation claims, which is useful during security review or when trimming a deployment.

## Getting Started

1. Download the installer from the JetBrains website and run it, then launch Dotpeek from the Start menu.
2. Drag a DLL or EXE from File Explorer onto the main window, or use File > Open to pick an assembly.
3. Open Tools > Options > Symbol Server and confirm the public symbol server entry is enabled so framework names resolve.
4. Expand the assembly in the Assembly Explorer, click a type, and read the decompiled C# in the right-hand pane.
5. Press Ctrl+Shift+F to search all loaded assemblies for a class or method name and confirm results appear.
6. Use File > Export to Project to save the assembly as a .csproj you can open in Visual Studio.

## Common Tasks

**Find the source behind an exception.** Paste the namespace and method from the stack trace into the search box, open the matching type, and read the decompiled method. Use the IL view if the C# looks odd, since the decompiler sometimes reshapes compiler-generated code.

**Export a library as an editable project.** Right-click the assembly in the Assembly Explorer, choose Export to Project, pick an output folder, and press Export. Dotpeek writes .cs files and a .csproj you can open directly in Visual Studio or Rider.

**Check what a NuGet package contains.** Open the package's DLL, expand the References node to see its dependencies, and browse the exported types. This shows whether the package pulls in more than its description suggests.

**Inspect a framework method's real behavior.** Load the relevant assembly from the .NET installation folder, enable the symbol server, and navigate to the method. The decompiled code with symbols is usually enough to understand what the framework does under the hood.

## FAQ

### Does Dotpeek 2026 work on assemblies built with .NET 8 or later?

Yes. Dotpeek 2026 handles assemblies targeting .NET Framework, .NET Core, and modern .NET releases, including trimmed and single-file outputs in most cases. Very new runtime features may decompile into slightly different but functionally equivalent C#.

### Can I decompile an executable that is currently running?

You can open the file on disk at any time, but changes and in-memory state are not visible. For live inspection, attach a debugger instead and use Dotpeek for the static source view alongside it.

### What happens to comments and local variable names in exported projects?

Comments are lost because they are not stored in the compiled assembly. Local variable names survive only when the assembly was built with a PDB file or is available from the symbol server, so exported projects are readable but rarely identical to the original.

### Does exporting a project modify the original DLL?

No. Export writes new files to the folder you choose and leaves the source assembly untouched. Keep the original DLL if you plan to compare decompiled output later.

## Notes

JetBrains, Dotpeek, ReSharper, and Rider are trademarks of JetBrains s.r.o. This page describes the 2026 release of the standalone decompiler and is not affiliated with or endorsed by JetBrains.