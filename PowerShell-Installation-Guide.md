[@ChrisTaylorRocks](https://github.com/ChrisTaylorRocks) has made a PowerShell script for an automated method of getting the starter kit up and running. Go check it out [here](https://github.com/ChrisTaylorRocks/screeps-typescript-starter-setup)!

## Usage

PowerShell < 5.0:

```powershell
(new-object Net.WebClient).DownloadString('http://bit.ly/2z2QDJI') | iex; New-ScreepsTypeScriptSetup
```

PowerShell 5.0+:

```powershell
curl http://bit.ly/2z2QDJI | iex; New-ScreepsTypeScriptSetup
```