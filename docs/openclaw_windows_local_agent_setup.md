# OpenClaw + Ollama Local Agent Setup (Windows PowerShell)

This guide sets up a **fully local AI agent stack** on Windows using:

- OpenClaw
- Ollama
- GPT-OSS 20B (`gpt-oss:20b`)
- Node.js tools
- A local OpenClaw workspace

> Recommended: run PowerShell **as Administrator** for installs.

## 0) What you will get

After following this guide, you will be able to:

1. Run a local LLM via Ollama on `http://localhost:11434`.
2. Connect OpenClaw to that local model.
3. Enable core tools (`filesystem`, `shell`, `web_fetch`) and disable web search.
4. Create an agent workspace folder layout.
5. Launch OpenClaw and run a test agent prompt.

---

## 1) Check dependencies

Run this in PowerShell:

```powershell
$checks = @(
  @{ Name = 'Node.js';   Cmd = 'node --version' },
  @{ Name = 'npm';       Cmd = 'npm --version' },
  @{ Name = 'Git';       Cmd = 'git --version' },
  @{ Name = 'Python';    Cmd = 'python --version' },
  @{ Name = 'PowerShell';Cmd = '$PSVersionTable.PSVersion.ToString()' },
  @{ Name = 'Ollama';    Cmd = 'ollama --version' }
)

foreach ($c in $checks) {
  try {
    $out = Invoke-Expression $c.Cmd 2>$null
    if ($LASTEXITCODE -eq 0 -or $out) {
      Write-Host "[OK] $($c.Name): $out"
    } else {
      Write-Host "[MISSING] $($c.Name)"
    }
  } catch {
    Write-Host "[MISSING] $($c.Name)"
  }
}
```

If anything is missing, install with:

```powershell
# Requires winget on Windows 10/11
winget install OpenJS.NodeJS.LTS --accept-package-agreements --accept-source-agreements
winget install Git.Git --accept-package-agreements --accept-source-agreements
winget install Python.Python.3.12 --accept-package-agreements --accept-source-agreements
winget install Ollama.Ollama --accept-package-agreements --accept-source-agreements
```

Then restart PowerShell and re-run the dependency check.

---

## 1.5) Find a location with enough storage (before model download)

`gpt-oss:20b` is large, so pick a drive with plenty of free space first.

Check free space on all local drives:

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
  Select-Object DeviceID,
                @{Name='FreeGB';Expression={[math]::Round($_.FreeSpace/1GB,2)}},
                @{Name='SizeGB';Expression={[math]::Round($_.Size/1GB,2)}} |
  Sort-Object FreeGB -Descending |
  Format-Table -AutoSize
```

Quickly find the best drive:

```powershell
$best = Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
  Sort-Object FreeSpace -Descending |
  Select-Object -First 1

"Best drive for large model downloads: $($best.DeviceID) ($([math]::Round($best.FreeSpace/1GB,2)) GB free)"
```

If you have multiple drives, place your workspace on the drive with the most free space (example: `D:/openclaw-workspace`) and update `workspace` in `~/.openclaw/openclaw.json` accordingly.

---

## 2) Install and validate Ollama

Install (if not already installed):

```powershell
winget install Ollama.Ollama --accept-package-agreements --accept-source-agreements
```

Start/verify Ollama server:

```powershell
ollama serve
```

In a new PowerShell window, pull and run the model:

```powershell
ollama run gpt-oss:20b
```

Verify the local endpoint:

```powershell
Invoke-RestMethod http://localhost:11434/api/tags | ConvertTo-Json -Depth 6
```

You should see `gpt-oss:20b` listed.

---

## 3) Install OpenClaw

Install OpenClaw:

```powershell
curl -fsSL https://openclaw.ai/install.sh | bash
```

Initialize:

```powershell
openclaw onboard
```

Choose:

- `QuickStart setup`

---

## 4) Create OpenClaw config

Create `~/.openclaw/openclaw.json` with this exact content:

```json
{
  "models": {
    "providers": {
      "ollama": {
        "baseUrl": "http://localhost:11434/v1",
        "apiKey": "ollama-local",
        "api": "openai-completions",
        "models": [
          {
            "id": "gpt-oss:20b",
            "name": "gpt-oss:20b",
            "reasoning": false,
            "input": ["text"],
            "cost": {
              "input": 0,
              "output": 0,
              "cacheRead": 0,
              "cacheWrite": 0
            },
            "contextWindow": 131072,
            "maxTokens": 8192
          }
        ]
      }
    }
  },

  "agents": {
    "defaults": {
      "model": { "primary": "ollama/gpt-oss:20b" },
      "workspace": "C:/openclaw-workspace",
      "maxConcurrent": 4,
      "subagents": { "maxConcurrent": 8 }
    }
  },

  "tools": {
    "web": {
      "search": { "enabled": false },
      "fetch": { "enabled": true }
    },

    "filesystem": {
      "read": true,
      "write": true
    },

    "shell": {
      "exec": true
    }
  }
}
```

PowerShell commands to create it:

```powershell
New-Item -Path "$HOME/.openclaw" -ItemType Directory -Force | Out-Null
@'
{
  "models": {
    "providers": {
      "ollama": {
        "baseUrl": "http://localhost:11434/v1",
        "apiKey": "ollama-local",
        "api": "openai-completions",
        "models": [
          {
            "id": "gpt-oss:20b",
            "name": "gpt-oss:20b",
            "reasoning": false,
            "input": ["text"],
            "cost": {
              "input": 0,
              "output": 0,
              "cacheRead": 0,
              "cacheWrite": 0
            },
            "contextWindow": 131072,
            "maxTokens": 8192
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": { "primary": "ollama/gpt-oss:20b" },
      "workspace": "C:/openclaw-workspace",
      "maxConcurrent": 4,
      "subagents": { "maxConcurrent": 8 }
    }
  },
  "tools": {
    "web": {
      "search": { "enabled": false },
      "fetch": { "enabled": true }
    },
    "filesystem": {
      "read": true,
      "write": true
    },
    "shell": {
      "exec": true
    }
  }
}
'@ | Set-Content -Path "$HOME/.openclaw/openclaw.json" -Encoding UTF8
```

---

## 5) Create workspace folders

Create the requested workspace structure:

```powershell
New-Item -Path "C:/openclaw-workspace" -ItemType Directory -Force | Out-Null
New-Item -Path "C:/openclaw-workspace/projects" -ItemType Directory -Force | Out-Null
New-Item -Path "C:/openclaw-workspace/logs" -ItemType Directory -Force | Out-Null
New-Item -Path "C:/openclaw-workspace/memory" -ItemType Directory -Force | Out-Null
New-Item -Path "C:/openclaw-workspace/tools" -ItemType Directory -Force | Out-Null
```

Validate:

```powershell
Get-ChildItem C:/openclaw-workspace
```

---

## 6) Core tool enable/disable state

Already set in `openclaw.json`:

- Enabled: `filesystem` (read/write), `shell.exec`, `web.fetch`
- Disabled: `web.search`

---

## 7) Start OpenClaw

Run one of:

```powershell
openclaw hatch
```

or

```powershell
openclaw start
```

If startup is successful, OpenClaw should report agent runtime ready and model provider loaded.

---

## 8) Create and test `dev_agent`

Example workflow:

```powershell
openclaw agent create dev_agent
```

Set capabilities (if prompted, or in agent config):

- read files
- write code
- run shell commands
- generate documentation
- debug projects

Run the test prompt:

```text
Create a Node.js hello world server.
```

Expected output includes something similar to:

- `server.js` or `index.js`
- HTTP server listening on `3000`
- run command: `node server.js`

Possible generated sample:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello, World!\n');
});

server.listen(3000, () => {
  console.log('Server running at http://localhost:3000/');
});
```

---

## 9) Troubleshooting

### Ollama not reachable (`localhost:11434` fails)

- Make sure `ollama serve` is running.
- Check Windows Defender Firewall prompts.
- Test:

```powershell
Invoke-RestMethod http://localhost:11434/api/version
```

### Model not found in OpenClaw

- Ensure model exists:

```powershell
ollama list
```

- Confirm `id` is exactly `gpt-oss:20b` in `openclaw.json`.
- Confirm provider string is `ollama/gpt-oss:20b`.

### `curl ... | bash` fails in PowerShell

- Install Git Bash and run the install command from **Git Bash**.
- Or run PowerShell with proper script execution settings.

### `openclaw` command not found

- Restart terminal after install.
- Verify PATH updated.
- Locate binary:

```powershell
Get-Command openclaw -All
```

### Slow responses / OOM

- `gpt-oss:20b` is heavy. Ensure enough RAM/VRAM.
- Close other memory-heavy apps.
- Use a smaller local model temporarily for validation.

### Disk space issues while pulling `gpt-oss:20b`

- Check available space:

```powershell
Get-PSDrive -PSProvider FileSystem | Select-Object Name,Free,Used,@{N='FreeGB';E={[math]::Round($_.Free/1GB,2)}}
```

- Move your OpenClaw workspace to a larger drive (for example `D:/openclaw-workspace`) and update the `workspace` path in `openclaw.json`.
- Keep at least tens of GB free before downloading and running large models.

---

## One-shot command checklist (copy/paste)

```powershell
# 1) Install dependencies
winget install OpenJS.NodeJS.LTS --accept-package-agreements --accept-source-agreements
winget install Git.Git --accept-package-agreements --accept-source-agreements
winget install Python.Python.3.12 --accept-package-agreements --accept-source-agreements
winget install Ollama.Ollama --accept-package-agreements --accept-source-agreements

# 2) Start Ollama + pull model
ollama serve
# new terminal:
ollama run gpt-oss:20b
Invoke-RestMethod http://localhost:11434/api/tags

# 3) Install OpenClaw
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard

# 4) Create workspace
New-Item -Path "C:/openclaw-workspace/projects" -ItemType Directory -Force | Out-Null
New-Item -Path "C:/openclaw-workspace/logs" -ItemType Directory -Force | Out-Null
New-Item -Path "C:/openclaw-workspace/memory" -ItemType Directory -Force | Out-Null
New-Item -Path "C:/openclaw-workspace/tools" -ItemType Directory -Force | Out-Null

# 5) Start
openclaw hatch
```
