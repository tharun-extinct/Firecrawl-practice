



jadx --version

Decompile an APK:
   jadx -d output_folder path_to_app.apk

Notes
1. You also have jadx-gui available if you want the desktop UI.
2. Your Oracle JDK 21 install currently throws a VM boot class path error on this machine, so I configured JAVA_HOME to Zulu 11 for stability with JADX.



```pwsh
$apk = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\apk\Adobe Acrobat_26.8.3.49043.apk'; 
$out = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled'; 
if (Test-Path $out) { Remove-Item -Recurse -Force $out }; jadx -d $out $apk
```

Decompilation failed due low available virtual memory, Retrying with a constrained JVM heap and single-threaded mode to fit machine limits.



```pwsh
$apk = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\apk\Adobe Acrobat_26.8.3.49043.apk';
$out = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled';
if (Test-Path $out) { Remove-Item -Recurse -Force $out }; $env:JADX_OPTS='-Xms128m -Xmx768m'; 
jadx --threads-count 1 -d $out $apk
```

The APK is very large and is running out of heap during resource-table decoding, Switching to source-only decompilation with no resources to finish successfully.



```pwsh
$apk = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\apk\Adobe Acrobat_26.8.3.49043.apk'; 
$out = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-src-only'; 
if (Test-Path $out) { Remove-Item -Recurse -Force $out }; 
$env:JADX_OPTS='-Xms128m -Xmx1024m'; jadx --no-res --threads-count 1 -d $out $apk
```

It’s still hitting heap limits on the full APK, so I’m switching strategy: extract individual classes*.dex files and decompile them one-by-one, which is much more memory-friendly.



```pwsh
$ErrorActionPreference='Stop'
$apk = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\apk\adobe-acrobat.apk'
$work = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work'
$outRoot = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split'

$env:JADX_OPTS='-Xms128m -Xmx768m'

if (Test-Path $work) { Remove-Item -Recurse -Force $work }
if (Test-Path $outRoot) { Remove-Item -Recurse -Force $outRoot }

New-Item -ItemType Directory -Path $work | Out-Null
New-Item -ItemType Directory -Path $outRoot | Out-Null

Expand-Archive -Path $apk -DestinationPath $work -Force
$dexFiles = Get-ChildItem -Path $work -File -Filter 'classes*.dex' | Sort-Object Name
if (-not $dexFiles) { throw 'No classes*.dex files found in APK.' }

foreach ($dex in $dexFiles) {
	$name = [System.IO.Path]::GetFileNameWithoutExtension($dex.Name)
	$outDir = Join-Path $outRoot $name
	New-Item -ItemType Directory -Path $outDir -Force | Out-Null
	Write-Host "Decompiling $($dex.Name) ..."
	jadx --no-res --threads-count 1 -d $outDir $dex.FullName
	if ($LASTEXITCODE -ne 0) {
    	Write-Host "Failed on $($dex.Name)"
  	}
}
Write-Host "Done. Output root: $outRoot"
```


The split decompilation is actively progressing through multiple dex files; I’m continuing to monitor until it fully finishes and then I’ll report exactly what was produced.

I’m now verifying what output has already been generated on disk so you have usable decompiled code even while some dex units report errors.
 
```pwsh
Get-ChildItem .\references\acrobat\decompiled-split -Directory -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Name; Get-ChildItem .\references\acrobat\decompiled-split -Recurse -File -Filter *.java -ErrorAction SilentlyContinue | Measure-Object | Select-Object -ExpandProperty Count
```

The sequential dex strategy is working and has moved on to later dex files. I’ll keep it running and report completion plus output path as soon as all passes are done.



I’m stopping the long per-dex run and switching to a more direct full-APK pass with tuned heap, which should complete faster if memory allows.



I stopped that long run and am now checking exactly how much decompiled source was already produced, so I can give you a concrete output location and status.

```pwsh
Get-ChildItem .\references\acrobat\decompiled-split -Directory -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Name

Get-ChildItem .\references\acrobat\decompiled-split -Recurse -File -Filter *.java -ErrorAction SilentlyContinue | Measure-Object | Select-Object -ExpandProperty Count

Get-ChildItem .\references\acrobat\decompiled-split -Recurse -File -ErrorAction SilentlyContinue | Select-Object -First 5 -ExpandProperty FullName
```



A large usable output already exists; I’m now continuing from the missing dex files classes5 through classes9 to make the decompilation more complete.

```pwsh
$ErrorActionPreference='Stop'
$work = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work'
$outRoot = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split'

$env:JADX_OPTS='-Xms128m -Xmx768m'
$targets = 5..9 | ForEach-Object { "classes$_.dex" }
foreach ($name in $targets) {
  $dexPath = Join-Path $work $name
  if (-not (Test-Path $dexPath)) { Write-Host "Missing $name"; continue }
  $outDir = Join-Path $outRoot ([System.IO.Path]::GetFileNameWithoutExtension($name))
  if (Test-Path $outDir) { Remove-Item -Recurse -Force $outDir }
  New-Item -ItemType Directory -Path $outDir -Force | Out-Null
  Write-Host "Decompiling $name ..."
  jadx --no-res --threads-count 1 -d $outDir $dexPath
  if ($LASTEXITCODE -ne 0) { Write-Host "Failed on $name" }
}
Write-Host 'Finished classes5-classes9 pass.'

```



```pwsh
Get-ChildItem .\references\acrobat\decompiled-split\classes6 -Recurse -File -Filter *.java -ErrorAction SilentlyContinue | Measure-Object | Select-Object -ExpandProperty Count; 
```

## I verified only classes5 was attempted and it produced no files; I’ll now run classes5 individually and capture a clear success/failure result before proceeding further.

```pwsh
$dex='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work\classes5.dex'; $out='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split\classes5'; if (Test-Path $out) { Remove-Item -Recurse -Force $out }; New-Item -ItemType Directory -Path $out | Out-Null; $env:JADX_OPTS='-Xms128m -Xmx1024m'; jadx --no-res --threads-count 1 -d $out $dex; Write-Host "ExitCode=$LASTEXITCODE"
```

$jadx = Join-Path $env:LOCALAPPDATA 'Programs\jadx-cli\bin\jadx.bat'; $dex='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work\classes5.dex'; $out='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split\classes5'; if (Test-Path $out) { Remove-Item -Recurse -Force $out }; New-Item -ItemType Directory -Path $out | Out-Null; $env:JADX_OPTS='-Xms128m -Xmx1024m'; & $jadx --no-res --threads-count 1 -d $out $dex; Write-Host "ExitCode=$LASTEXITCODE"


I fixed the Java runtime issue for this shell; I’m now decompiling classes6 to classes9 with that same stable setup so you get the remaining chunks too.

Ran terminal command: $jadx = Join-Path $env:LOCALAPPDATA 'Programs\jadx-cli\bin\jadx.bat'; $work='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work'; $outRoot='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split'; $env:JAVA_HOME='C:\Program Files\Zulu\zulu-11-jre'; $env:JADX_OPTS='-Xms128m -Xmx1024m'; foreach ($i in 6..9) { $name="classes$i.dex"; $dex=Join-Path $work $name; if (-not (Test-Path $dex)) { Write-Host "Missing $name"; continue }; $out=Join-Path $outRoot "classes$i"; if (Test-Path $out) { Remove-Item -Recurse -Force $out }; New-Item -ItemType Directory -Path $out | Out-Null; Write-Host "Decompiling $name ..."; & $jadx --no-res --threads-count 1 -d $out $dex; Write-Host "ExitCode($name)=$LASTEXITCODE" };

Read [](file:///c%3A/Users/tharu/AppData/Roaming/Code/User/workspaceStorage/fe6db684ba696dee04f260de0d424f4e/GitHub.copilot-chat/chat-session-resources/7f172b97-bbba-4be4-9a1d-9e642e00f7e9/call_nhLdADAASPHkHonPr5AvKexp__vscode-1795195374877/content.txt)

Ran terminal command: $root='.\references\acrobat\decompiled-split'; Get-ChildItem $root -Directory | Sort-Object Name | ForEach-Object { $count=(Get-ChildItem $_.FullName -Recurse -File -Filter *.java -ErrorAction SilentlyContinue | Measure-Object).Count; "$($_.Name): $count" }


## memory-safe split-dex approach


What was produced:
- Decompiled Java sources from classes.dex through classes14.dex.
- Total output is large (tens of thousands of files across dex chunks).
- I used source-only mode (no resource decode) because full APK/resource decode was running out of memory on this machine.


If you want, I can next combine these into a cleaner single folder layout (for easier browsing/searching in VS Code).

User: why the decompiled code is in like classes? did you do that? on which basis you categorized like this ?

GitHub Copilot: Yes, that layout was created intentionally by me.

Why you see folders like classes, classes2, classes3:
1. Inside the APK, bytecode is split into multiple DEX files named classes.dex, classes2.dex, classes3.dex, etc.
2. Your APK was too large to decompile in one pass on current memory/pagefile limits.
3. I switched to decompiling each DEX separately, and wrote each result into a matching folder:
- classes <- from classes.dex
- classes2 <- from classes2.dex
- classes3 <- from classes3.dex
- and so on

So the categorization basis was:
1. Source DEX filename
2. One output folder per DEX
3. Kept 1:1 mapping for traceability and to avoid memory crashes

Output root is here:
- decompiled-split

If you want, I can now reorganize it into a cleaner merged layout (single sources tree) for easier browsing/search.

User: /compact 

GitHub Copilot: Compacted conversation.

User: decompile apk in this folder references\moonreader

GitHub Copilot: Decompiling the APK in references\moonreader now; I’ll first locate the APK and confirm JADX is available, then run a memory-safe split decompile if needed.

I’m gathering the exact APK filename and checking the decompiler runtime so the first decompile run can succeed without extra retries.

Ran terminal command: Get-ChildItem -Path .\references\moonreader -File | Select-Object Name,Length | Format-Table -AutoSize | Out-String

Ran terminal command: $env:JAVA_HOME='C:\Program Files\Zulu\zulu-11-jre'; $env:Path = "$env:JAVA_HOME\bin;$env:Path"; jadx --version
Completed with input: $env:JAVA_HOME='C:\Program Files\Zulu\zulu-11-jre'; $env:Path = "$env:JAVA_HOME\bin;$env:Path"; jadx --version

I found a package file named Moon+ Reader_10.8.apks in that folder; next I’ll locate the local JADX executable and then decompile the APKs inside this bundle.

Ran terminal command: $candidates = @(
  "$env:LOCALAPPDATA\Programs\jadx\bin\jadx.bat",
  "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\Skylot.jadx_*\jadx\bin\jadx.bat",
  "$env:USERPROFILE\scoop\apps\jadx\current\bin\jadx.bat"
)
$found = @()
foreach ($c in $candidates) {
  $found += Get-Item -Path $c -ErrorAction SilentlyContinue
}
if (-not $found) {
  Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Directory -Filter "Skylot.jadx_*" -ErrorAction SilentlyContinue |
    ForEach-Object {
      Get-ChildItem -Path $_.FullName -Recurse -File -Filter "jadx.bat" -ErrorAction SilentlyContinue
    } | Select-Object -First 5 -ExpandProperty FullName
} else {
  $found | Select-Object -ExpandProperty FullName
}

Ran terminal command: Add-Type -AssemblyName System.IO.Compression.FileSystem; $p = Resolve-Path .\references\moonreader"Moon+ Reader_10.8.apks"; [IO.Compression.ZipFile]::OpenRead($p).Entries | Select-Object -ExpandProperty FullName | Select-Object -First 30 | Out-String

I confirmed the bundle contains base.apk plus split APKs; now I’m locating JADX reliably and running decompilation per APK into a structured output folder.

Ran terminal command: 

$jadx = Get-ChildItem -Path "$env:LOCALAPPDATA" -Recurse -File -Filter "jadx.bat" -ErrorAction SilentlyContinue | Where-Object { $_.FullName -match "jadx\\bin\\jadx\.bat$" } | Select-Object -First 1 -ExpandProperty FullName; if ($jadx) { $jadx } else { 'NOT_FOUND' }



Ran terminal command: 

$paths = @(
  "$env:USERPROFILE\\AppData\\Local\\Programs",
  "$env:USERPROFILE\\AppData\\Local\\Microsoft\\WinGet\\Packages",
  "$env:ProgramFiles",
  "$env:ProgramFiles(x86)"
)
$found = foreach ($p in $paths) {
  if (Test-Path $p) {
    Get-ChildItem -Path $p -Recurse -File -Filter "jadx*.bat" -ErrorAction SilentlyContinue
  }
}
$found | Select-Object -ExpandProperty FullName | Select-Object -First 20 | Out-String

The broad filesystem search is too noisy in this shell, so I’m switching to a focused lookup in known package paths and then executing decompilation.

Ran terminal command: 
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Directory -Filter "Skylot.jadx_*" -ErrorAction SilentlyContinue | Select-Object -ExpandProperty FullName | Out-String

Ran terminal command: 
Get-Command jadx,jadx-gui -ErrorAction SilentlyContinue | Select-Object Name,Source | Format-Table -AutoSize | Out-String

$ErrorActionPreference='Stop'
$work = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work'
$outRoot = 'X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split'

$env:JADX_OPTS='-Xms128m -Xmx768m'

$targets = 5..9 | ForEach-Object { "classes$_.dex" }
foreach ($name in $targets) {
  $dexPath = Join-Path $work $name
  if (-not (Test-Path $dexPath)) { Write-Host "Missing $name"; continue }
  $outDir = Join-Path $outRoot ([System.IO.Path]::GetFileNameWithoutExtension($name))
  if (Test-Path $outDir) { Remove-Item -Recurse -Force $outDir }
  New-Item -ItemType Directory -Path $outDir -Force | Out-Null
  Write-Host "Decompiling $name ..."
  jadx --no-res --threads-count 1 -d $outDir $dexPath
  if ($LASTEXITCODE -ne 0) { Write-Host "Failed on $name" }
}


PS X:\AI_and_Automation\Firecrawl-practice> Refer line 135                  
                                                     
```pwsh
$dex='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work\classes5.dex'; $out='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split\classes5'; 

$env:JADX_OPTS='-Xms128m -Xmx1024m'; 

if (Test-Path $out) { Remove-Item -Recurse -Force $out }; New-Item -ItemType Directory -Path $out | Out-Null; 
& $jadx --no-res --threads-count 1 -d $out $dex; Write-Host "ExitCode=$LASTEXITCODE"
```                                               
ExitCode=1



```pwsh
# $env:JAVA_HOME
$env:JADX_OPTS='-Xms128m -Xmx1024m'; 

if (Test-Path $out) { Remove-Item -Recurse -Force $out }; New-Item -ItemType Directory -Path $out | Out-Null; 
& $jadx --no-res --threads-count 1 -d $out $dex; Write-Host "ExitCode=$LASTEXITCODE"
```
ExitCode=3                                                                    



### Attempt 3
```pwsh
# $jadx = Join-Path $env:LOCALAPPDATA 'Programs\jadx-cli\bin\jadx.bat'
# $env:JAVA_HOME='C:\Program Files\Zulu\zulu-11-jre'; 

$jadx = 'C:\tools\jadx\bin\jadx.bat'
$work='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work'; $outRoot='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split'; 

$env:JADX_OPTS='-Xms128m -Xmx1024m'; 

foreach ($i in 1..9) {
	$name="classes$i.dex"; $dex=Join-Path $work $name; 
	if (-not (Test-Path $dex)) { Write-Host "Missing $name"; continue }; $out=Join-Path $outRoot "classes$i"; 
	if (Test-Path $out) { Remove-Item -Recurse -Force $out }; 
	New-Item -ItemType Directory -Path $out | Out-Null; Write-Host "Decompiling $name ..."; 
	& $jadx --no-res --threads-count 1 -d $out $dex; 
	Write-Host "ExitCode($name)=$LASTEXITCODE" 
};
```
ExitCode=0



$dexFiles = Get-ChildItem $work -File -Filter 'classes*.dex' | Sort-Object Name
$dexFiles | Select-Object Name

---
#### 1

$apk='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\Adobe Acrobat_26.8.3.49043.apk'; $out='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled'; 
"apk_exists=$(Test-Path $apk)"; "out_exists_before=$(Test-Path $out)"; 

where.exe jadx; "where_jadx_exit=$LASTEXITCODE"; 
where.exe java; "where_java_exit=$LASTEXITCODE"; 

"JAVA_HOME=$env:JAVA_HOME"; if(Test-Path $out){Remove-Item -Recurse -Force $out; 'removed_out=True'} else {'removed_out=False'}; jadx -d $out $apk; "jadx_exit=$LASTEXITCODE"



`$LASTEXITCODE` is not a variable you declare.
PowerShell creates it automatically after an external command (like JADX or `where.exe`) runs.

```powershell
jadx --version
Write-Host "ExitCode=$LASTEXITCODE"
```

Common values:

- `0` — Success
- `1` — Failure or invalid arguments
- `3` — JADX completed but reported decompilation errors

Use it immediately after JADX; running another command first will replace it:

```powershell
jadx --no-res -d $out $dex
$code = $LASTEXITCODE
Write-Host "ExitCode=$code"
```

If you try to access `$LASTEXITCODE` before any external command has run, PowerShell will return an empty/unset value rather than 0.


---



```pwsh
$root='.\references\acrobat\decompiled-split'; Get-ChildItem $root -Directory | Sort-Object Name | ForEach-Object { $count=(Get-ChildItem $_.FullName -Recurse -File -Filter *.java -ErrorAction SilentlyContinue | Measure-Object).Count; "$($_.Name): $count" }
```



PS X:\AI_and_Automation\Firecrawl-practice> $env:JAVA_HOME='C:\Program Files\Zulu\zulu-11-jre'; $env:Path = "$env:JAVA_HOME\bin;$env:Path"; jadx --version
jadx: The term 'jadx' is not recognized as a name of a cmdlet, function, script file, or executable program.
Check the spelling of the name, or if a path was included, verify that the path is correct and try again.

$candidates = @(  
  "$env:LOCALAPPDATA\Programs\jadx\bin\jadx.bat",
  "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\Skylot.jadx_*\jadx\bin\jadx.bat",
  "$env:USERPROFILE\scoop\apps\jadx\current\bin\jadx.bat"
)
PS X:\AI_and_Automation\Firecrawl-practice> $found = @()
PS X:\AI_and_Automation\Firecrawl-practice> 
foreach ($c in $candidates) {
  $found += Get-Item -Path $c -ErrorAction SilentlyContinue
}


if (-not $found) {
  Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Directory -Filter "Skylot.jadx_*" -ErrorAction SilentlyContinue |
    ForEach-Object {
      Get-ChildItem -Path $_.FullName -Recurse -File -Filter "jadx.bat" -ErrorAction SilentlyContinue
    } | Select-Object -First 5 -ExpandProperty FullName
} else {
  $found | Select-Object -ExpandProperty FullName
}


PS X:\AI_and_Automation\Firecrawl-practice> Add-Type -AssemblyName System.IO.Compression.FileSystem; $p = Resolve-Path .\references\moonreader\"Moon+ Reader_10.8.apks"; [IO.Compression.ZipFile]::OpenRead($p).Entries | Select-Object -ExpandProperty FullName | Select-Object -First 30 | Out-String
base.apk
split_config.arm64_v8a.apk
split_config.en.apk
split_config.gu.apk
split_config.kn.apk
split_config.mr.apk
split_config.ta.apk
split_config.te.apk
split_config.xxhdpi.apk



$jadx = Get-ChildItem -Path "$env:LOCALAPPDATA" -Recurse -File -Filter "jadx.bat" -ErrorAction SilentlyContinue | Where-Object { $_.FullName -match "jadx\\bin\\jadx\.bat$" } | Select-Object -First 1 -ExpandProperty FullName; if ($jadx) { $jadx } else { 'NOT_FOUND' }



$paths = @(       
  "$env:USERPROFILE\\AppData\\Local\\Programs",
  "$env:USERPROFILE\\AppData\\Local\\Microsoft\\WinGet\\Packages",
  "$env:ProgramFiles",
  "$env:ProgramFiles(x86)"
)


$found = foreach ($p in $paths) {
  if (Test-Path $p) {
    Get-ChildItem -Path $p -Recurse -File -Filter "jadx*.bat" -ErrorAction SilentlyContinue
  }
}



PS X:\AI_and_Automation\Firecrawl-practice> $found | Select-Object -ExpandProperty FullName | Select-Object -First 20 | Out-String
C:\Users\tharu\AppData\Local\Programs\jadx-cli\bin\jadx-gui.bat
C:\Users\tharu\AppData\Local\Programs\jadx-cli\bin\jadx.bat

PS X:\AI_and_Automation\Firecrawl-practice> Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Directory -Filter "Skylot.jadx_*" -ErrorAction SilentlyContinue | Select-Object -ExpandProperty FullName | Out-String
C:\Users\tharu\AppData\Local\Microsoft\WinGet\Packages\Skylot.jadx_Microsoft.Winget.Source_8wekyb3d8bbwe

PS X:\AI_and_Automation\Firecrawl-practice> Get-Command jadx,jadx-gui -ErrorAction SilentlyContinue | Select-Object Name,Source | Format-Table -AutoSize | Out-String

PS X:\AI_and_Automation\Firecrawl-practice> Get-ChildItem "C:\Users\tharu\AppData\Local\Microsoft\WinGet\Packages\Skylot.jadx_Microsoft.Winget.Source_8wekyb3d8bbwe" -Recurse -File -Filter "jadx.bat" -ErrorAction SilentlyContinue | Select-Object -ExpandProperty FullName | Out-String

PS X:\AI_and_Automation\Firecrawl-practice> Get-ChildItem "C:\Users\tharu\AppData\Local\Microsoft\WinGet\Packages\Skylot.jadx_Microsoft.Winget.Source_8wekyb3d8bbwe" -Recurse -File -ErrorAction SilentlyContinue | Select-Object -First 80 FullName | Out-String



$ErrorActionPreference='Stop'
$dest = "$env:LOCALAPPDATA\Programs\jadx-cli"
$zip = "$env:TEMP\jadx-1.5.7.zip"
$url = "https://github.com/skylot/jadx/releases/download/v1.5.7/jadx-1.5.7.zip"
if (!(Test-Path $dest)) { New-Item -ItemType Directory -Path $dest | Out-Null }
Invoke-WebRequest -Uri $url -OutFile $zip

$ErrorActionPreference='Stop'



# MoonReader decompile

```pwsh
$ErrorActionPreference='Stop'
$jadx = 'C:\tools\jadx\bin\jadx.bat'
if (-not (Test-Path $jadx)) { throw "jadx not found at $jadx" }

$env:JAVA_HOME='C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot\'
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
$env:JADX_OPTS='-Xms128m -Xmx1024m'

$bundle = Resolve-Path '.\references\moonreader\Moon+ Reader_10.8.apks'
$work = '.\references\moonreader\apks-work'
$outRoot = '.\references\moonreader\decompiled-split'

if (Test-Path $work) { Remove-Item -Recurse -Force $work }
New-Item -ItemType Directory -Path $work | Out-Null

if (Test-Path $outRoot) { Remove-Item -Recurse -Force $outRoot }
New-Item -ItemType Directory -Path $outRoot | Out-Null

Expand-Archive -Path $bundle -DestinationPath $work -Force

$apks = Get-ChildItem $work -File -Filter '*.apk' | Sort-Object Name
if (-not $apks) { throw 'No APK files found inside .apks bundle' }

foreach ($apk in $apks) {
  $name = [System.IO.Path]::GetFileNameWithoutExtension($apk.Name)
  $dest = Join-Path $outRoot $name
  New-Item -ItemType Directory -Path $dest -Force | Out-Null
  Write-Host "Decompiling $($apk.Name) ..."
  & $jadx --no-res --threads-count 1 -d $dest $apk.FullName
  Write-Host "ExitCode($($apk.Name))=$LASTEXITCODE"
}

Write-Host '--- Java file counts per output folder ---'
Get-ChildItem $outRoot -Directory | Sort-Object Name | ForEach-Object {
  $count = (Get-ChildItem $_.FullName -Recurse -File -Filter '*.java' -ErrorAction SilentlyContinue | Measure-Object).Count
  "$($_.Name): $count"
}
```


### Decompilation finished for all split APKs, and I’m now collecting a clean summary of generated folders and Java file counts.

```pwsh
$root = '.\references\moonreader\decompiled-split'
Test-Path $root
Get-ChildItem $root -Directory | Sort-Object Name | Select-Object -ExpandProperty Name
'--- counts ---'
Get-ChildItem $root -Directory | Sort-Object Name | ForEach-Object {
  $count = (Get-ChildItem $_.FullName -Recurse -File -Filter '*.java' -ErrorAction SilentlyContinue | Measure-Object).Count
  "$($_.Name): $count"
}
```



```pwsh
$root = '.\references\moonreader\decompiled-split';
$r1 = Test-Path $root;
$dirs = (Get-ChildItem $root -Directory | Sort-Object Name | Select-Object -ExpandProperty Name) -join ", ";
$counts = Get-ChildItem $root -Directory | Sort-Object Name | ForEach-Object { $count=(Get-ChildItem $_.FullName -Recurse -File -Filter '*.java' -ErrorAction SilentlyContinue | Measure-Object).Count; "$($_.Name): $count" };
"exists=$r1"; "dirs=$dirs"; $counts | Out-String
```



```pwsh
Get-ChildItem .\references\moonreader\decompiled-split -Directory -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Name | Out-String
```



```pwsh
$root='.\references\moonreader\decompiled-split'; Get-ChildItem $root -Directory | Sort-Object Name | ForEach-Object { $count=(Get-ChildItem $_.FullName -Recurse -File -Filter *.java -ErrorAction SilentlyContinue | Measure-Object).Count; "$($_.Name): $count" } | Out-String
```
Decompilation is done for references\moonreader.



I found that path already listed in .gitignore, so I’ll quickly verify whether Git is currently ignoring it or if it was already tracked earlier.

Ran terminal command: git check-ignore -v -- "references/Moonreader/Moon+ Reader_10.8.apks"
Completed with input: git check-ignore -v -- "references/Moonreader/Moon+ Reader_10.8.apks"

Ran terminal command: git ls-files -- "references/Moonreader/Moon+ Reader_10.8.apks"

Ran terminal command: Test-Path "references/Moonreader/Moon+ Reader_10.8.apks"; Test-Path "references\Moonreader\Moon+ Reader_10.8.apks"; Get-ChildItem "references/Moonreader" -File | Select-Object -ExpandProperty Name | Out-String

I confirmed the file exists; I’m now adding a Git-safe forward-slash ignore rule so Git reliably matches it on Windows and other environments.

Read [](file:///x%3A/AI_and_Automation/Firecrawl-practice/.gitignore)

Generating patch (8 lines) in [](file:///x%3A/AI_and_Automation/Firecrawl-practice/.gitignore)


```

```


Ran terminal command: git check-ignore -v -- "references/Moonreader/Moon+ Reader_10.8.apks" | Out-String

Added and verified.

I updated ​.gitignore to ignore:
- references/Moonreader/Moon+ Reader_10.8.apks

Verification:
- Git now matches this ignore rule (`git check-ignore -v` confirms line 3 in ​.gitignore).

Made changes.

User: won't you do any thing clear? why do I have apks-works folder? I just want the decompiled code?

GitHub Copilot: I’ll remove only the intermediate `apks-work` extraction folder and leave the generated decompiled source folders untouched.

Ran terminal command: $work = '.\references\moonreader\apks-work'; if (Test-Path $work) { Remove-Item -Recurse -Force $work; Write-Host 'Removed: references\moonreader\apks-work' } else { Write-Host 'Already absent: references\moonreader\apks-work' }; if (Test-Path '.\references\moonreader\decompiled-split') { Write-Host 'Preserved: references\moonreader\decompiled-split' }

Removed `references\moonreader\apks-work`.

Kept only the decompiled code in decompiled-split.

User: if I were to decompile very large apk , how do I do that?

GitHub Copilot: For very large APKs, use a split-and-low-memory workflow instead of one big decompile run.

1. Use enough memory for Java, but keep it controlled.
2. Decompile code first, skip resources initially.
3. If full APK fails, extract and decompile each classes*.dex separately.
4. Keep output split by dex so failures in one dex do not kill everything.
5. Only decompile resources after code is done.

Recommended workflow on Windows (PowerShell):

```powershell
# 1) Stable Java runtime for JADX
$env:JAVA_HOME='C:\Program Files\Zulu\zulu-11-jre'
$env:Path="$env:JAVA_HOME\bin;$env:Path"

# 2) JVM heap for JADX (adjust 768m/1024m/1536m based on machine)
$env:JADX_OPTS='-Xms128m -Xmx1024m'

# 3) Fast first pass: source only, single thread
$jadx="$env:LOCALAPPDATA\Programs\jadx-cli\bin\jadx.bat"
& $jadx --no-res --threads-count 1 -d .\out-src-only .\app.apk
```

If that fails, do per-dex decompile (best for huge apps):

```powershell
# Extract APK (zip format)
Expand-Archive .\app.apk .\apk-work -Force

# Decompile each dex independently
$env:JADX_OPTS='-Xms128m -Xmx1024m'
Get-ChildItem .\apk-work -Filter "classes*.dex" | Sort-Object Name | ForEach-Object {
  $name=[System.IO.Path]::GetFileNameWithoutExtension($_.Name)   # classes, classes2, ...
  $out=Join-Path .\decompiled-split $name
  New-Item -ItemType Directory -Path $out -Force | Out-Null
  & $jadx --no-res --threads-count 1 -d $out $_.FullName
  "ExitCode($($_.Name))=$LASTEXITCODE"
}
```

For .apks bundles (split installs):
- First unzip the .apks file.
- Run JADX per contained .apk.
- Focus on base.apk for core logic; language/density splits are mostly resources.

Why this works:
- Huge APKs are usually multi-dex and memory-heavy.
- Single-thread + per-dex isolates failures and reduces RAM spikes.
- You still recover most code even if one dex has parse errors.

If you want, I can give you a reusable PowerShell script that takes any apk/apks path and automatically does the safe large-app flow.





out_exists=True
java_count=44757
smali_count=0
resources
sources



Ran terminal command: 
```
$ErrorActionPreference='Continue';
$apk='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\Adobe Acrobat_26.8.3.49043.apk';
$out='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled';
"apk_exists=$(Test-Path $apk)";
"out_exists_before=$(Test-Path $out)";
where.exe jadx; "where_jadx_exit=$LASTEXITCODE";
where.exe java; "where_java_exit=$LASTEXITCODE";
"JAVA_HOME=$env:JAVA_HOME";
if (Test-Path $out) { Remove-Item -Recurse -Force $out; "removed_out=True" } else { "removed_out=False" };
$jadxPath=(Get-Command jadx -ErrorAction SilentlyContinue).Source;
"jadx_cmd=$jadxPath";
jadx -d $out $apk;
"jadx_exit=$LASTEXITCODE"
```


I’m switching to a strict one-liner diagnostic because this terminal appears to have residual multiline state that truncated the previous run.




## DEX file

A `.dex` file is **Dalvik Executable** bytecode used by Android apps.

- Android apps compile Java/Kotlin code into `.dex`, not directly into normal Java `.class` files.
- Android runtime environments execute it; modern Android uses an evolved runtime called ART.
- One DEX file has limits and can usually hold a finite number of methods/classes, so large apps use multiple DEX files: `classes.dex`, `classes2.dex`, `classes3.dex`, and so on.
- Decompilers such as JADX convert DEX bytecode back into readable Java source.

“DEX” stands for **Dalvik Executable**, named after Dalvik, the original Android runtime. It is not named after a Java class or a category.

An APK is essentially a ZIP file containing the app’s DEX files, resources, manifest, native libraries, and other assets.




## ART

ART stands for **Android Runtime**.

ART is the system that executes Android apps on modern Android devices. It replaced the older Dalvik runtime.

- Android apps are packaged with `.dex` bytecode.
- ART loads and executes that bytecode.
- ART uses ahead-of-time (AOT) and just-in-time (JIT) compilation to convert DEX instructions into efficient device-native code.
- Apps run faster and generally use less battery compared with the old Dalvik model.

The `.dex` format name still says **Dalvik Executable**, even though modern Android primarily runs it with ART for backward compatibility.





## JADX_OPTS
`JADX_OPTS` passes extra JVM startup options to JADX.

- `-Xms128m`: initial Java heap size = 128 MB.
- `-Xmx1024m`: maximum Java heap size = 1024 MB (1 GB).
- `-Xmx768m`: allows 768 MB maximum heap.

## Why `128`?
It is just a starting heap size chosen to avoid immediately reserving 1 GB. Starting small can reduce memory pressure, though JADX may gradually grow toward `-Xmx`.

## Why `JADX_OPTS`?
JADX launches Java internally. It reads the environment variable and adds these options to the Java command:

```text
java -Xms128m -Xmx1024m ... jadx.jar
```

It lets you control memory without modifying JADX’s scripts.

## Which values to use?
- `768m` for a restrictive 8 GB system or unreliable low-memory host.
- `1024m` as a balanced starting point.
- `1536m` or `2048m` if JADX has sufficient free memory and the APK is large.

Use `-Xmx` only as much as the machine can spare. For example, if available RAM is 2 GB, 1024 MB may be reasonable. If Windows reports low available memory or page-file usage, lower the value.

In contrast, `--threads-count 1` limits JADX processing to one thread and can also reduce memory spikes.





# System specific JADX_OPTS configuration

For a 16 GB Windows system, a safe starting point is:

```powershell
$env:JADX_OPTS='-Xms256m -Xmx4096m'
```

- `-Xms256m`: starts with 256 MB heap.
- `-Xmx4096m`: allows up to 4 GB heap.

For very large APK/resource decoding:

```powershell
$env:JADX_OPTS='-Xms512m -Xmx6144m'
```

Best practice:
- Reserve at least 4–6 GB for Windows and other applications.
- 4 GB is sufficient for most large APKs.
- 6 GB is a good upper limit for this machine.
- Avoid setting `-Xmx12g` or higher unless you stop heavy applications.





---


$jadx = 'C:\tools\jadx\bin\jadx.bat'
$work='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\dex-work'; $outRoot='X:\AI_and_Automation\Firecrawl-practice\references\acrobat\decompiled-split'; 

$env:JADX_OPTS='-Xms256m -Xmx4096m'; 

foreach ($i in 1..14) {
	$name="classes$i.dex"; 
	$dex=Join-Path $work $name; 

	if (-not (Test-Path $dex)) { Write-Host "Missing $name"; continue }; 
	$out=Join-Path $outRoot "classes$i"; 

	if (Test-Path $out) { Remove-Item -Recurse -Force $out }; 
	
	New-Item -ItemType Directory -Path $out | Out-Null; Write-Host "Decompiling $name ..."; 
	& $jadx --no-res --threads-count 1 -d $out $dex; 
	Write-Host "ExitCode($name)=$LASTEXITCODE" 
};






Ran terminal command: git status --short; git log -1 --oneline

Ran terminal command: git reset --soft HEAD~1; git status --short

Undid the latest commit and kept its changes staged. The staged changes are .gitattributes and decompiled-split.zip.





