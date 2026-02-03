# PS1Fuscator

Advanced PowerShell obfuscator with multi-layer XOR encryption, GZIP compression, and AMSI bypass.

## Usage

```bash
python ps1fuscator.py -i input/script.ps1
python ps1fuscator.py -i input/script.ps1 -l 10 -k 15
python ps1fuscator.py -i input/script.ps1 -o output/custom.ps1
```

## Arguments

| Flag | Description | Default |
|------|-------------|---------|
| `-i, --input` | Input PowerShell script (required) | - |
| `-o, --output` | Output file path | `output/input_fuscated.ps1` |
| `-l, --layers` | Number of XOR encryption layers | 3 |
| `-k, --key-complexity` | Number of fake key functions | 5 |
| `--no-compression` | Disable GZIP compression | False |
| `--no-reflection` | Disable AMSI bypass | False |

## Features

- **Multi-Layer XOR Encryption**: Configurable layers (1-20+)
- **Dynamic Key Calculation**: Keys generated through fake functions
- **GZIP Compression**: Optional payload compression
- **AMSI Bypass**: Reflection-based Windows Defender bypass
- **Variable Randomization**: All variables renamed
- **String Chunking**: Payloads split into random chunks
- **Fake Base64 Pool**: 15+ fake strings injected
- **Dead Code Injection**: Random junk code scattered throughout
- **Portable**: Runs on any system (no environment binding)

## Security Recommendations

### Recommended Settings

**Standard Obfuscation:**
```bash
python ps1fuscator.py -i input/script.ps1 -l 5 -k 8
```

**High Security:**
```bash
python ps1fuscator.py -i input/script.ps1 -l 10 -k 15
```

**Maximum Obfuscation:**
```bash
python ps1fuscator.py -i input/script.ps1 -l 15 -k 20
```

### Notes

- Higher layers = more encryption but larger output
- Higher key complexity = more fake functions
- Compression reduces payload size but adds decompression overhead
- AMSI bypass may trigger heuristic detection
- Every obfuscation is unique (random keys/variables/functions)
- Output scripts are portable and run on any Windows system

## Disclaimer

For authorized security testing and educational purposes only. Use responsibly.
