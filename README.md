<img src="header.svg" alt="Roshan Oommen Reji. AI agents that think, and wait for a person before they act." width="100%">

I build operations and release agents on Kubernetes, AWS and Azure. Most of them follow one rule: the part that thinks has no power, and nothing changes until a person approves it. The names are Malayalam.

## Agents and release safety

| Project | What it does | Built with |
|:--|:--|:--|
| **[Kaval](https://github.com/roshanoommenreji/kaval)** · *the watch* | Watches a Kubernetes cluster and an AWS bill, works out what went wrong, and proposes a fix for approval in Slack | Python, k3s, Terraform, Flux, Postgres, Ollama |
| **[Thalam](https://github.com/roshanoommenreji/thalam)** · *the beat* | Coordinates releases across teams and checks each one against the whole dependency graph. In active development | Python, LangGraph, Azure, Terraform, React |
| **[Oppu](https://github.com/roshanoommenreji/oppu)** | Sign-off for AI-written code: a person signs one exact commit in Jira, and only that commit can merge. [Watch the demo](https://www.youtube.com/watch?v=uclQoGelmr4) | TypeScript, Atlassian Forge, MCP |

## Experiments and tools

| Project | What it does | Built with |
|:--|:--|:--|
| **[Koottam](https://github.com/roshanoommenreji/koottam)** · *a gathering* | Tests whether a council of AI models beats its best member. It didn't: 93.5% against 94.3%. [See the results](https://roshanoommenreji.github.io/koottam/) | Python, LoRA, Ollama |
| **[Melam](https://github.com/roshanoommenreji/melam)** | Turns one approved architecture into a parallel build plan for Claude Code | Python |
| **[Pulari](https://github.com/roshanoommenreji/pulari)** · *dawn* | A morning-exercise game you play with your webcam. [Play it in the browser](https://roshanoommenreji.github.io/pulari/) | TypeScript, MediaPipe |

## Toolbox

**Platform** &nbsp; Kubernetes · Terraform · Helm · Flux · GitHub Actions · AWS · Azure  
**AI** &nbsp; LangGraph · Ollama · pgvector · LoRA fine-tuning · MCP  
**Code** &nbsp; Python · TypeScript · PostgreSQL
