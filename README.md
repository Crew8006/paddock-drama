# Paddock Drama

A Swofty addon for F1 25 (`crew8006.paddock-drama`). Version 1.11.1.

The career comes alive after every race: paddock events, race reports and transfer news in your career mail (other teams too), press interviews where each answer pays R&D points, contract offers, big-transfer mail, teammate tension (an angry teammate pushes harder), frequent team orders and reprimands.

## Files

- `swofty.json` - the addon manifest.
- `CHANGELOG.md` - what's fixed in 1.11.1.
- `source/paddock_drama.cpp.gz.part1..part3` - the full `paddock_drama.cpp` source, packed and split into three text parts (GitHub file size limit).

## Unpack the source

The source is one gzip file (Base64 text) cut into three parts. Join the parts, decode, then unzip.

PowerShell, from the repository folder:

```powershell
$b = (Get-Content source\paddock_drama.cpp.gz.part1, source\paddock_drama.cpp.gz.part2, source\paddock_drama.cpp.gz.part3 -Raw) -join ''
[IO.File]::WriteAllBytes("paddock_drama.cpp.gz", [Convert]::FromBase64String($b))
tar -xzf paddock_drama.cpp.gz
```

Or with Git Bash / Linux:

```sh
cat source/paddock_drama.cpp.gz.part1 source/paddock_drama.cpp.gz.part2 source/paddock_drama.cpp.gz.part3 | base64 -d | gunzip > paddock_drama.cpp
```

## Build

Needs the Swofty SDK headers in `native\include`. From the addon folder:

```
cl /nologo /LD /O2 /EHsc /std:c++latest /Zc:preprocessor /I"native\include" /Fe:"native\paddock_drama.dll" "paddock_drama.cpp"
```

## Licence

All rights reserved. Copyright (c) 2026 Crew8006.
