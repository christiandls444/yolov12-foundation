# Folder guide

Your own project will need places for these things. The names and design are yours to decide.

| Content | Question to answer | In git? |
|---|---|---|
| Settings | Can I change a run without editing code? | Yes |
| Source modules | Does each part have one responsibility? | Yes |
| Notebook | Does it use my modules instead of repeating them? | Yes |
| Dataset | Can someone else obtain and arrange it? | No, link to it |
| Training output | Can I tell which settings produced it? | No, submit it separately |
| Test results | Are they apart from training results? | Your choice |
| Paper | Can every number be traced to a result? | Your choice |

`.gitignore` already excludes `/data/`, `/runs/`, model weights, PDFs, and ZIP files. If the submission needs any of them, add them to the ZIP yourself.
