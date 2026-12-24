---
name: ghidra-headless
description: Analyzes binaries with Ghidra's headless analyzer (analyzeHeadless) and Ghidra scripts in Java or Python to extract imports, exports, strings, function lists, call references and decompiled C output in batch. Use when someone asks to run Ghidra without the GUI, batch analyze executables, firmware or libraries, write a GhidraScript, decompile all functions to text, list imports or strings with Ghidra, or automate reverse engineering for authorized security research, malware analysis or CTF challenges.
---

# Ghidra Headless Analysis

Runs Ghidra from the command line with scripts that dump what an analyst needs, so many binaries can be processed the same way.

## When to use / When not to use

- Use for: binaries the user owns, has permission to analyze, or that come from a CTF, malware analysis in an isolated lab, interoperability and vulnerability research where allowed.
- Do not use to break license checks or DRM, or on software whose license or local law forbids reverse engineering. If in doubt, the user should check with a lawyer.
- Not for: interactive deep reversing (use the GUI), or dynamic analysis and debugging.

## Before you start

- Confirm the user's authorization and the source of the binary.
- Malware: analyze only in an isolated VM with no shared folders or network. Ghidra does not run the binary, but files still move around; keep samples zipped with a password when stored.
- Check the Ghidra version and Java (JDK) version it needs (see the Ghidra release notes). Ghidra lives in an install directory with `support/analyzeHeadless` (`analyzeHeadless.bat` on Windows).
- Python scripting depends on the version: older releases use Jython (Python 2.7); recent releases add PyGhidra for Python 3. Check the release notes and `docs` folder of the installed version before writing a Python script. Java GhidraScripts work on all versions.

## Workflow

1. **Basic import and analysis.**
   ```bash
   GH=/opt/ghidra
   $GH/support/analyzeHeadless /tmp/ghproj MyProj \
     -import ./sample.bin \
     -scriptPath ./scripts \
     -postScript DumpInfo.java ./out \
     -deleteProject -log ./out/ghidra.log -scriptlog ./out/script.log
   ```
   - `<project_location> <project_name>` come first.
   - `-import` adds files (a directory imports its contents; add `-recursive` for subfolders).
   - `-process` runs on files already in the project instead of importing.
   - `-preScript` / `-postScript <name> [args]` run before or after analysis.
   - `-noanalysis` skips auto-analysis; `-analysisTimeoutPerFile <seconds>` caps it.
   - `-overwrite` replaces an existing program of the same name; `-readOnly` saves nothing.
   - For raw firmware, set `-processor <languageID>` (for example `ARM:LE:32:v8`) and `-loader BinaryLoader` with a base address option; check `support/analyzeHeadlessREADME.html` for the exact loader arguments.
   The README in `support/` is the authority on flags for the installed version.
2. **Write the dump script** (`scripts/DumpInfo.java`):
   ```java
   import ghidra.app.script.GhidraScript;
   import ghidra.app.decompiler.*;
   import ghidra.program.model.listing.*;
   import ghidra.program.model.symbol.*;
   import ghidra.program.model.data.StringDataInstance;
   import ghidra.program.util.DefinedDataIterator;
   import java.io.*;

   public class DumpInfo extends GhidraScript {
     @Override
     public void run() throws Exception {
       File out = new File(getScriptArgs()[0]);
       out.mkdirs();
       String base = currentProgram.getName();
       try (PrintWriter w = new PrintWriter(new File(out, base + ".imports.txt"))) {
         for (Symbol s : currentProgram.getSymbolTable().getExternalSymbols())
           w.println(s.getParentNamespace().getName() + "!" + s.getName());
       }
       try (PrintWriter w = new PrintWriter(new File(out, base + ".strings.txt"))) {
         for (Data d : DefinedDataIterator.definedStrings(currentProgram)) {
           StringDataInstance sdi = StringDataInstance.getStringDataInstance(d);
           w.println(d.getAddress() + "\t" + sdi.getStringValue());
         }
       }
       DecompInterface ifc = new DecompInterface();
       ifc.openProgram(currentProgram);
       try (PrintWriter f = new PrintWriter(new File(out, base + ".functions.tsv"));
            PrintWriter c = new PrintWriter(new File(out, base + ".decomp.c"))) {
         for (Function fn : currentProgram.getFunctionManager().getFunctions(true)) {
           if (monitor.isCancelled()) break;
           f.println(fn.getEntryPoint() + "\t" + fn.getName() + "\t" + fn.getBody().getNumAddresses()
               + "\t" + (fn.isExternal() || fn.isThunk() ? "thunk/ext" : ""));
           if (fn.isExternal() || fn.isThunk()) continue;
           DecompileResults r = ifc.decompileFunction(fn, 60, monitor);
           if (r.decompileCompleted())
             c.println("// " + fn.getName() + " @ " + fn.getEntryPoint() + "\n" + r.getDecompiledFunction().getC());
           else
             c.println("// FAILED " + fn.getName() + ": " + r.getErrorMessage());
         }
       } finally {
         ifc.dispose();
       }
     }
   }
   ```
   If a class or method does not compile on the installed version, look it up in the Ghidra API docs (Help, Ghidra API Help, or `docs/GhidraAPI_javadoc.zip`) rather than guessing.
3. **Batch many files.** Import a directory with `-import ./samples -recursive`, or loop in the shell with one project per file. Run with `-max-cpu <n>` if the machine is shared.
4. **Read the results.** Start with imports (capabilities such as networking, crypto, process injection), then strings (URLs, paths, keys, error messages), then the largest and most-referenced functions in the decompiled output.
5. **Report.** Summarize by question asked: what the binary does, notable functions with addresses, indicators found.

## Checks / Common mistakes

- Running the script but saving nothing because `-readOnly` or `-deleteProject` was set when the project was needed later.
- Analysis timeouts on large binaries; raise `-analysisTimeoutPerFile` or narrow analyzers.
- Decompiler output is an approximation; confirm important logic in the listing.
- Stripped binaries have generic names (`FUN_00401000`); refer to addresses.
- Treating extracted indicators from malware as safe to click or fetch.
- Keep outputs from client or proprietary binaries private; do not upload them to public services.

## Output

- The exact command line and script used, with Ghidra version.
- Output files: imports, strings, function list, decompiled C.
- A short analysis summary with addresses for every claim.
