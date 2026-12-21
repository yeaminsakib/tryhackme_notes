# Windows Analysis: LOLBins

**LOLBins** ("living off the land binaries") are legitimate tools that already exist on a system but can be abused by attackers. They look harmless, so they rarely raise alarms.

## Reference sites

| Site | Covers |
|------|--------|
| [LOLBAS](https://lolbas-project.github.io/) | Windows LOLBins |
| [GTFOBins](https://gtfobins.org/) | Linux binaries that can be abused |

## Example: downloading a second-stage payload

In this scenario the attackers' `update.ps1` script had one job: fetch the real second stage of the attack. It did this with `certutil.exe`, a normal Windows tool for working with certificates. Its `-urlcache` parameter can also download files.

## Other LOLBins that can download files

| Tool | Normal purpose | Abuse |
|------|----------------|-------|
| `bitsadmin.exe` | Manages background file transfers, such as Windows updates | Can be told to download a file from a web address |
| `curl.exe` | Built-in Windows download tool | Commonly used to grab files from websites |
| `mshta.exe` | Runs HTML application files | Can fetch and run content straight from a URL |
