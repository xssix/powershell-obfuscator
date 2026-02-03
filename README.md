<div align="center">

# 🔐 PS1Fuscator

### Advanced PowerShell Obfuscator

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1+-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://docs.microsoft.com/en-us/powershell/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)

![Obfuscation](https://img.shields.io/badge/Obfuscation-Multi--Layer-red?style=flat-square)
![Encryption](https://img.shields.io/badge/Encryption-XOR-orange?style=flat-square)
![Compression](https://img.shields.io/badge/Compression-GZIP-blue?style=flat-square)
![AMSI](https://img.shields.io/badge/AMSI-Bypass-purple?style=flat-square)

---

</div>

## 📋 Features

<table>
<tr>
<td>

### 🔒 Security
- Multi-Layer XOR Encryption
- Dynamic Key Calculation
- AMSI Bypass (Reflection)
- Portable (No Environment Binding)

</td>
<td>

### ⚡ Obfuscation
- Variable Randomization
- String Chunking
- Fake Base64 Pool (15+)
- Dead Code Injection

</td>
</tr>
<tr>
<td>

### 🗜️ Compression
- GZIP Payload Compression
- Reduces Encrypted Size
- Optional (Can Disable)

</td>
<td>

### 🎯 Advanced
- Fake Key Functions (5-30)
- Command Obfuscation
- Unique Every Run
- CLI Interface

</td>
</tr>
</table>

---

## 🚀 Quick Start

```bash
# Basic obfuscation
python ps1fuscator.py -i input/script.ps1

# High security
python ps1fuscator.py -i input/script.ps1 -l 10 -k 15

# Maximum obfuscation
python ps1fuscator.py -i input/script.ps1 -l 15 -k 20

# Custom output
python ps1fuscator.py -i input/script.ps1 -o output/custom.ps1
```

---

## 📖 Usage

### Command Line Arguments

| Argument | Short | Description | Default |
|:---------|:------|:------------|:--------|
| `--input` | `-i` | Input PowerShell script **(required)** | - |
| `--output` | `-o` | Output file path | `output/input_fuscated.ps1` |
| `--layers` | `-l` | Number of XOR encryption layers | `3` |
| `--key-complexity` | `-k` | Number of fake key functions | `5` |
| `--no-compression` | - | Disable GZIP compression | `False` |
| `--no-reflection` | - | Disable AMSI bypass | `False` |

---

## 🎯 Security Recommendations

### 📊 Configuration Guide

| Use Case | Layers | Key Complexity | Command |
|:---------|:------:|:--------------:|:--------|
| **Standard** | 5 | 8 | `python ps1fuscator.py -i input/script.ps1 -l 5 -k 8` |
| **High Security** | 10 | 15 | `python ps1fuscator.py -i input/script.ps1 -l 10 -k 15` |
| **Maximum** | 15 | 20 | `python ps1fuscator.py -i input/script.ps1 -l 15 -k 20` |
| **Fast (Less Secure)** | 1 | 2 | `python ps1fuscator.py -i input/script.ps1 -l 1 -k 2 --no-compression` |

### 💡 Tips

- ✅ Higher layers = More encryption (but larger output)
- ✅ Higher key complexity = More fake functions
- ✅ Compression reduces payload size
- ✅ AMSI bypass may trigger heuristic detection
- ✅ Every obfuscation is unique
- ✅ Output scripts run on any Windows system

---

## 🔬 How It Works

```mermaid
graph LR
    A[Original Script] --> B[Variable Randomization]
    B --> C[UTF-16LE Encoding]
    C --> D[GZIP Compression]
    D --> E[Multi-Layer XOR]
    E --> F[Base64 Encoding]
    F --> G[String Chunking]
    G --> H[Fake Functions]
    H --> I[Fake Base64 Pool]
    I --> J[Dead Code Injection]
    J --> K[Obfuscated Script]
```

### 🛡️ Obfuscation Layers

1. **Variable Randomization** - All variables renamed to random strings
2. **UTF-16LE Encoding** - Convert to byte array
3. **GZIP Compression** - Optional payload compression
4. **Multi-Layer XOR** - Each layer uses SHA-256 derived keys
5. **Base64 Encoding** - Final payload encoding
6. **String Chunking** - Split into random-sized chunks (80-150 chars)
7. **Fake Functions** - Generate 5-30 fake key calculation functions
8. **Fake Base64 Pool** - Inject 15+ fake base64 strings
9. **Dead Code Injection** - Random junk code scattered throughout

---

## 📊 Performance

| Script Size | Obfuscation Time | Output Size Increase |
|:-----------:|:----------------:|:--------------------:|
| 1 KB | ~0.5s | ~15x |
| 10 KB | ~1.5s | ~12x |
| 100 KB | ~5s | ~10x |

---

## 🔍 Example

### Input (4 lines, 76 bytes)
```powershell
Write-Host "Testing PS1Fuscator" -ForegroundColor Cyan
$name = "70gd"
Write-Host "Hello $name!" -ForegroundColor Green
Write-Host "This is a test script for obfuscation"
```

### Output (140+ lines, 7000+ bytes)
```powershell
function WNlpbXzsE {
    param($x)
    $r = 0
    for($i=0; $i -lt $x.Length; $i++) {
        $r += [int][char]$x[$i] * 42
    }
    return ($r % 847)
}
# ... 11 more fake functions ...
# ... 15+ fake base64 strings ...
# ... multi-layer decryption logic ...
# ... AMSI bypass ...
# ... obfuscated IEX execution ...
```

---

## ⚠️ Disclaimer

<div align="center">
credit me for any forks plz

</div>



<div align="center">




</div>
