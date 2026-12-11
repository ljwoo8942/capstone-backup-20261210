# capstone-backup-20261210

캡스톤 작업 폴더의 2026-12-10 암호화 백업입니다. 이 안내는 **파일을 새 폴더에 복원하는 방법**입니다.

## 에이전트에게 작업 인계

- [Windows용 인계 문서](AGENT-RESUME-WINDOWS.md)
- [macOS용 인계 문서](AGENT-RESUME-MACOS.md)

문서 전체와 이번에 진행할 일을 새 에이전트에게 전달하면 됩니다.

## 1. 받기 전에 확인

- [백업 릴리스](https://github.com/ljwoo8942/capstone-backup-20261210/releases/tag/snapshot-2026-12-10)의 **Assets → Show all 19 assets**에서 `capstone-20261210.tar.zst.age.part-aaa`부터 `…part-aap`까지 **16개 전부**와 `SHA256SUMS.txt`를 받으세요. GitHub가 자동 생성한 **Source code (zip/tar.gz)**는 전체 폴더 백업이 아닙니다.
- 원래 백업에 사용한 **age 복원 키 파일**이 필요합니다. 릴리스에는 포함되지 않았습니다. 새로 생성한 키로는 복원할 수 없습니다. 키나 복호화한 파일을 GitHub·채팅에 올리지 마세요.
- Windows에서는 동기화하지 않는 짧은 경로(예: `C:\cap-r`)에 파일 17개를 모으세요. 다운로드만 약 24GB이며, 아래 절차는 다운로드 조각·합친 파일·복호화된 압축 파일을 모두 보존하므로 **약 75GB에 압축을 푼 폴더 용량을 더한** 여유 공간을 준비하세요. FAT32에는 합친 파일을 저장할 수 없으므로 NTFS 드라이브를 권장합니다.

## 2. Windows PowerShell에서 조각 확인하고 합치기

아래 블록의 경로를 다운로드 폴더에 맞게 바꾸고 **통째로** 실행하세요. 조각이 없거나 SHA-256이 일치하지 않으면 중단합니다. 실패한 조각은 해당 파일만 다시 받으세요.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    Set-Location -LiteralPath 'C:\cap-r'
    $base = 'capstone-20261210.tar.zst.age'
    $sums = 'SHA256SUMS.txt'
    $expectedManifest = 'f5674bc0275f3b83f10de7cbb6ca6c1ca60bc9693e14610b62e288077e9cfb75'
    if ((Get-FileHash -LiteralPath $sums -Algorithm SHA256).Hash -ne $expectedManifest) {
        throw 'SHA256SUMS.txt does not match the release.'
    }

    $checksums = @{}
    foreach ($line in Get-Content -LiteralPath $sums) {
        if ($line -match '^([a-f0-9]{64})\s+\*?(?:\./)?(capstone-20261210\.tar\.zst\.age\.part-aa[a-p])\s*$') {
            $checksums[$Matches[2]] = $Matches[1]
        } elseif ($line -match '^SHA256\s*\((?:\./)?(capstone-20261210\.tar\.zst\.age\.part-aa[a-p])\)\s*=\s*([a-f0-9]{64})\s*$') {
            $checksums[$Matches[1]] = $Matches[2]
        }
    }
    $parts = foreach ($i in 97..112) { "$base.part-aa$([char]$i)" }
    foreach ($part in $parts) {
        if (-not $checksums.ContainsKey($part)) { throw "Missing checksum: $part" }
        if ((Get-FileHash -LiteralPath $part -Algorithm SHA256).Hash -ne $checksums[$part]) {
            throw "SHA-256 mismatch: $part"
        }
    }

    $tempName = "$base.partial"
    if ((Test-Path -LiteralPath $base) -or (Test-Path -LiteralPath $tempName)) {
        throw 'Output already exists. Move it aside before retrying.'
    }
    $output = [IO.File]::Open((Join-Path (Get-Location).Path $tempName), [IO.FileMode]::CreateNew)
    try {
        foreach ($part in $parts) {
            $inputFile = [IO.File]::OpenRead((Join-Path (Get-Location).Path $part))
            try { $inputFile.CopyTo($output) } finally { $inputFile.Dispose() }
        }
    } finally {
        $output.Dispose()
    }
    Rename-Item -LiteralPath $tempName -NewName $base
    Write-Host "Verified and joined $($parts.Count) parts."
}
```

조각은 바이너리 파일입니다. `Get-Content`나 PowerShell의 출력 리디렉션으로 조각을 합치지 마세요. 중간에 실패했다면 원본 조각은 그대로 두고, 재시도 전에 이전 `.partial` 출력만 다른 곳으로 옮기세요.

## 3. 복호화하고 새 폴더에 풀기

[공식 age](https://github.com/FiloSottile/age#installation)를 Windows에 설치하세요. WinGet이 있으면 `winget install --id FiloSottile.age -e`를 실행한 뒤 PowerShell을 다시 열면 됩니다. 앞 단계와 같은 폴더에서 실행하고, 물어보면 **키 내용이 아니라 키 파일 경로만** 입력하세요.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    Set-Location -LiteralPath 'C:\cap-r'
    $archive = '.\capstone-20261210.tar.zst'
    if (Test-Path -LiteralPath $archive) { throw 'Decrypted output already exists.' }
    $key = Read-Host 'Enter the age key file path without quotes'
    if (-not (Test-Path -LiteralPath $key -PathType Leaf)) { throw 'Key file not found.' }
    age.exe -d -i "$key" -o "$archive" '.\capstone-20261210.tar.zst.age'
    if ($LASTEXITCODE -ne 0) { throw "age failed (exit $LASTEXITCODE). Do not extract." }
}
```

복호화가 성공한 뒤 다음 블록을 실행하세요. Windows의 `tar.exe`가 Zstandard 형식을 읽을 수 있는지 **목록 검사부터** 하고, 새 폴더에만 풉니다.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    Set-Location -LiteralPath 'C:\cap-r'
    $archive = '.\capstone-20261210.tar.zst'
    $dest = Join-Path (Get-Location).Path 'restored'
    if (Test-Path -LiteralPath $dest) { throw 'Restore folder already exists.' }
    tar.exe -tf "$archive" | Out-Null
    if ($LASTEXITCODE -ne 0) { throw 'Archive check failed. If Zstandard is unsupported, use WSL.' }
    New-Item -ItemType Directory -Path $dest | Out-Null
    tar.exe -xf "$archive" -C "$dest"
    if ($LASTEXITCODE -ne 0) { throw 'Extraction failed. The output may be incomplete.' }
}
```

### Windows에서 오류가 나면

- Zstandard를 지원하지 않거나 macOS의 파일명·대소문자·심볼릭 링크 때문에 막히면, [WSL의 Linux 홈 폴더](https://learn.microsoft.com/windows/wsl/filesystems)에 푸세요. **`/mnt/c`가 아니라 `$HOME` 아래**에 풉니다. WSL에 `zstd`가 설치되어 있어야 합니다. 아래는 다운로드 위치가 `C:\cap-r`인 경우의 WSL 명령입니다.
  ```bash
  src=/mnt/c/cap-r/capstone-20261210.tar.zst
  dest="$HOME/capstone-restore-20261210"
  tar --zstd -tf "$src" >/dev/null && mkdir "$dest" &&
    tar --zstd -xf "$src" -C "$dest"
  ```
- 오류가 나온 폴더를 완전한 복원본으로 취급하지 마세요. 성공 후 필요한 문서와 폴더를 열어 확인하고, 확인이 끝날 때까지 기존 작업 폴더와 암호화 백업을 그대로 보관하세요.

확인 범위: GitHub 릴리스의 조각 16개와 체크섬 에셋을 확인했습니다. 실제 복원 키로 Windows에서 전체 압축을 푸는 테스트는 하지 않았습니다.
