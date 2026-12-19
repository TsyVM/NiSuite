<p align="center">
<a href="https://teamvanilla.dev/nitools/app/"><img src="banner.png" alt="NiSuite: static analysis of any file, in your browser" width="100%"></a>
</p>

<p align="center">
<a href="https://teamvanilla.dev/nitools/app/"><img src="https://img.shields.io/badge/Open_NiTools-12382B?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNERTM5QSIgZmlsbC1ydWxlPSJldmVub2RkIj48cGF0aCBkPSJNOC42IDUuNEwyIDEybDYuNiA2LjYgMS45LTEuOUw1LjggMTJsNC43LTQuN3pNMTUuNCA1LjRMMjIgMTJsLTYuNiA2LjYtMS45LTEuOSA0LjctNC43LTQuNy00Ljd6Ii8%2BPC9zdmc%2B" alt="Open NiTools"></a>
<a href="https://teamvanilla.dev/nitools/guide/"><img src="https://img.shields.io/badge/Guide-12382B?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNERTM5QSIgZmlsbC1ydWxlPSJldmVub2RkIj48cGF0aCBkPSJNNiAxLjhoOC4yTDIwIDcuNnYxMy4xYTEuNSAxLjUgMCAwIDEtMS41IDEuNUg2YTEuNSAxLjUgMCAwIDEtMS41LTEuNVYzLjNBMS41IDEuNSAwIDAgMSA2IDEuOHpNMTMuMiAzLjZ2NWg1ek03LjggMTEuNXYxLjhoOC44di0xLjh6bTAgNHYxLjhoOC44di0xLjh6Ii8%2BPC9zdmc%2B" alt="Guide"></a>
<a href="https://teamvanilla.dev/nitools/about/"><img src="https://img.shields.io/badge/What_it_records-12382B?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNERTM5QSIgZmlsbC1ydWxlPSJldmVub2RkIj48cGF0aCBkPSJNMTIgMS44bDguNSAzLjJ2Ni42YzAgNS4yLTMuNSA4LjktOC41IDEwLjctNS0xLjgtOC41LTUuNS04LjUtMTAuN1Y1ek0xMC45IDE2bDYtNi0xLjctMS43LTQuMyA0LjMtMi4xLTIuMUw3LjEgMTIuMnoiLz48L3N2Zz4%3D" alt="What it records"></a>
<a href="https://discord.gg/SjUA2rJz4c"><img src="https://img.shields.io/badge/Discord-12382B?style=for-the-badge&amp;logo=discord&amp;logoColor=3DE39A" alt="Discord"></a>
</p>

# NiSuite

NiSuite is the home of **NiTools**, TeamVanilla's static analyser for binaries. Drop a file on the page and it shows how the file was built, what it imports, whether it is signed or packed, and where the interesting code is.

It opens any file up to 1 GB, reads it inside your browser tab and never uploads it. There is nothing to install.

## What it looks like

<table>
<tr>
<td width="50%"><img src="img/overview.png" alt="The overview: a score of 0 for Windows Notepad, the main facts about the file and its hashes"><br><b>Overview.</b> The score, the main facts and the hashes.</td>
<td width="50%"><img src="img/disassembly.png" alt="The disassembly of one function, with its callers, the functions it calls and the list of every known function"><br><b>Disassembly.</b> One function at a time, with its callers and calls.</td>
</tr>
<tr>
<td><img src="img/control-flow-graph.png" alt="A control flow graph: blocks of code joined by the branches between them"><br><b>Control flow graph.</b> A function as blocks, branches and loops.</td>
<td><img src="img/hilbert-map.png" alt="A Hilbert map: the whole file as one square picture, coloured by what each part holds"><br><b>Hilbert map.</b> The whole file as one picture. Click a patch to open it in hex.</td>
</tr>
</table>

The file in these pictures is Windows Notepad: 352 KB, analysed in under a fifth of a second. NiTools found 458 functions, 47,004 instructions and 315 imports in it, and scored it 0 out of 100.

## What it reads

| File | What you get |
| --- | --- |
| Windows programs and libraries | Every header field with its offset, sections, imports, exports, resources, the Authenticode signature checked against the file, the Rich header, debug data, TLS callbacks, relocations and unwind data. Disassembly, graphs, cross-references, and C++ classes from RTTI |
| Linux and Android native code (ELF) | Sections, program headers, symbols, needed libraries and hardening, with x86 and x64 disassembly |
| macOS and iOS (Mach-O) | Load commands, libraries, segments and hardening, with x86-64 disassembly |
| Android packages | The manifest, permissions, components other apps can start, signing schemes, DEX files and native libraries |
| ZIP archives | Every entry, each one saveable |
| Anything else | Hashes, strings, indicators, embedded files and keys, crypto constants, entropy, a Hilbert map, byte pairs and a hex viewer |

## The 58 views

A file gets the views that have something to show for it.

| Group | Views | What is in it |
| --- | :---: | --- |
| Summary | 2 | The score, its findings, the main facts and the hashes |
| Structure | 19 | Headers, sections, imports, exports, resources, strings, indicators, components, embedded files, the signature, overlay, debug data, the Rich header, relocations and timestamps |
| Code | 9 | Disassembly, the control flow graph, functions, the call graph, cross-references, thunks, stack frames, TLS callbacks and unwind data |
| Reconstruction | 6 | C++ classes, their hierarchy and field layouts, stack strings, imports looked up at run time, and a demangler for Microsoft and GCC/Clang names |
| Security | 11 | Capabilities and their MITRE ATT&CK techniques, anti-analysis, packing, system calls, crypto, network use, rule matches, a YARA rule for the file, anomalies and mitigations |
| Visualisation | 3 | Entropy across the file, a Hilbert map and byte pairs |
| Tools | 8 | Hex, search, struct templates, XOR, comparing two files, matching the functions of two builds, notes and exports |

## Taking the results with you

- **Reports:** one HTML page that prints cleanly, the same in Markdown, or everything as JSON.
- **Other tools:** function names, class tables and your notes as an IDA script, a Ghidra script or an x64dbg database.
- **Between builds:** match the functions of an old and a new build, see what moved or changed, and carry the names over.

## The score

Every file gets a score from 0 to 100 for how much of what NiTools can see points at packed, evasive or hostile code. Each finding is explained and links to the view it came from.

The weights were set against 1,570 known-good programs and libraries from Windows and Program Files. NiTools scores 1,549 of them low, 21 in the middle band and none high.

A score is not a verdict. Static analysis cannot tell what a program will do, only what it contains and how it was built.

## What leaves your browser

None of the file. When an analysis finishes, NiTools records the file's name, size and SHA-256, a short summary and your IP address. That is how the free analyses are counted, and how signed-in users get a history they can delete from. [About NiTools](https://teamvanilla.dev/nitools/about/) lists exactly what is sent.

You get three free analyses without an account and five in total with a Discord sign-in. Premium accounts have no limit. NiTools asks Discord for your user name and avatar, never your email address.

## How it works

The page starts a worker in your browser tab for each file you open, so a large file never freezes the page. Parsers for PE, ELF, Mach-O, Android XML and ZIP read the structure, detectors look at imports, strings, entropy and layout, and the score weighs what they found.

For x86 and x64 files the disassembler then loads into the same worker and reads the code once, which fills in the functions, graphs and cross-references. Signatures are checked with the browser's own WebCrypto.

## About this repository

NiTools is a hosted app, so its source is not in this repository. Questions, false positives and files it reads wrongly are welcome on [our Discord](https://discord.gg/SjUA2rJz4c).

Built on [iced-x86](https://github.com/icedland/iced) (MIT licence), which decodes the x86 and x64 instructions. ATT&CK is a trademark of The MITRE Corporation.

<p align="center">Made by <a href="https://github.com/TeamVanillaRND"><b>TeamVanilla</b></a><br><i>Reverse the Binary. Reconstruct the Architecture.</i></p>
