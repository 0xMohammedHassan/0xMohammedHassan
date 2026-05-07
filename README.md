<!-- Typing animation header (hosted at demolab.com - same as streak stats, confirmed working) -->
<p align="center">
  <a href="https://github.com/0xMohammedHassan"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=70A5FD&center=true&vCenter=true&width=450&height=70&lines=Mohammed+Abuhassan" alt="Typing SVG"></a>
  <br>
  <a href="https://github.com/0xMohammedHassan"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=400&size=16&duration=3000&pause=1000&color=70A5FD&center=true&vCenter=true&width=600&height=40&lines=Security+Researcher;Windows+Internals;Reverse+Engineering;Detection+Engineering" alt="Typing SVG"></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohammed-abuhassan"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://medium.com/@0xMohammedAbuhassan"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://github.com/0xMohammedHassan"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <img src="https://komarev.com/ghpvc/?username=0xMohammedHassan&style=for-the-badge&color=blue" alt="Profile views">
</p>

---

### About

I build low-level security tools from scratch in C/C++ - the kind that sit between the OS kernel and user-mode defenses, where most interesting things happen.

My work spans both sides of the detection game: writing tools that break signatures and tools that understand why they broke. I reverse-engineer AV/EDR internals, build emulators and binary rewriters at the instruction level, and explore undermonitored OS surfaces that defenders haven't caught up to yet.

If it touches PE internals, x86-64 machine code, Win32/WinRT undocumented behavior, or the gap between what EDR hooks and what actually runs - I'm probably building something around it.

---

### Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/0xMohammedHassan/morphkatz">MorphKatz</a></h3>
      <p>Polymorphic PE rewriter for Windows x64. Rewrites machine code into semantically identical but byte-different variants using YAML-defined equivalence rules, EFLAGS liveness analysis, and Unicorn-backed semantic verification. Includes data-section morphing with an anti-emulation gate that defeats Defender's mpengine emulator.</p>
      <p>
        <img src="https://img.shields.io/github/stars/0xMohammedHassan/morphkatz?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/github/forks/0xMohammedHassan/morphkatz?style=flat-square&color=blue" alt="Forks">
        <img src="https://img.shields.io/badge/C++20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/0xMohammedHassan/MalEmu">MalEmu</a></h3>
      <p>Windows malware analysis toolkit with a Unicorn-powered PE emulator. 90+ hooked Win32 APIs, runtime IOC extraction, and one-shot reports auto-mapped to MITRE ATT&CK (59 techniques) and capa (803 rules). Analyze malware behavior without executing it on a real system.</p>
      <p>
        <img src="https://img.shields.io/github/stars/0xMohammedHassan/MalEmu?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/0xMohammedHassan/SilentLens">SilentLens</a></h3>
      <p>WinRT-only screen capture + OCR research tool. Captures any window (including hidden/minimized) using <code>Windows.Graphics.Capture</code>, extracts text via <code>Windows.Media.Ocr</code>. Zero GDI, zero Tesseract, zero external dependencies. Explores EDR telemetry gaps around the WinRT activation surface.</p>
      <p>
        <img src="https://img.shields.io/github/stars/0xMohammedHassan/SilentLens?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
        <img src="https://img.shields.io/badge/WinRT-0078D6?style=flat-square&logo=windows&logoColor=white" alt="WinRT">
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>Other Work</h3>
      <ul>
        <li><a href="https://github.com/0xMohammedHassan/Hook-LoadLibrary">Hook-LoadLibrary</a> - DLL injection via LoadLibrary hooking</li>
        <li><a href="https://github.com/0xMohammedHassan/Self-Modifying-Code">Self-Modifying-Code</a> - Runtime string obfuscation via XOR self-modification</li>
        <li><a href="https://github.com/0xMohammedHassan/CPU-Stack-Emulation">CPU-Stack-Emulation</a> - Educational CPU stack emulator</li>
      </ul>
    </td>
  </tr>
</table>

---

### Technical Focus

| Area | Details |
|------|---------|
| **Binary Analysis** | PE format, x86-64 disassembly, control-flow recovery, instruction-level semantics |
| **Detection Engineering** | YARA rules, Defender internals , signature durability, ETW |
| **Windows Internals** | Win32 API, WinRT activation surface, DWM, DXGI, Direct3D interop |
| **Offensive Research** | Polymorphic code generation, anti-emulation, API surface evasion |
| **Emulation** | Unicorn Engine for semantic verification and malware behavior analysis |

---

### Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,c,python,cmake,git,visualstudio,vscode,github,githubactions,linux,bash&theme=dark&perline=11" alt="Tech stack">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/x86--64_Assembly-525252?style=for-the-badge" alt="Assembly">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/WinRT-00BCF2?style=for-the-badge&logo=windows&logoColor=white" alt="WinRT">
  <img src="https://img.shields.io/badge/Win32_API-5C2D91?style=for-the-badge&logo=windows&logoColor=white" alt="Win32">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Zydis-Disassembler-2E86C1?style=for-the-badge" alt="Zydis">
  <img src="https://img.shields.io/badge/LIEF-PE_Parser-27AE60?style=for-the-badge" alt="LIEF">
  <img src="https://img.shields.io/badge/Unicorn-Emulation-8E44AD?style=for-the-badge" alt="Unicorn">
  <img src="https://img.shields.io/badge/YARA-Rules-E74C3C?style=for-the-badge" alt="YARA">
  <img src="https://img.shields.io/badge/Direct3D_11-GPU-1ABC9C?style=for-the-badge" alt="D3D11">
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,19,24,30&height=100&section=footer" alt="Footer wave">
</p>
