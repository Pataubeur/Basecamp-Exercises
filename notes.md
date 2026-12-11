### Building arround the model

Should we build 12 MCPs Servers ? (Jiran + Notion + ...)

CLI and API -> Not enought to solve diferent tickets every day

Send a list of tools instead of forcing a tool, the model can choose

3 ways agents break : too much tools (and model calls a tool that does not exist), one API for a system so eveything breaks separatly, ... (voir image Alexandre)

MCP :

Without MCP : Each AI connect to each service directly N x M

With MCP : Standardized protocol in the middle N + M

Skills : MCP is how to access, Skills are what to do with it

Plugins : Bundle skills, MCPs and tools into a single installable unit for Claude Users

### Prompt Rescue (Prompt engineering)

Accorind to Anthropic, our jobs are not in danger, vibecoding excludes security, data treatment...

It is likely the opposite that should occur, because of security needings (for example)

A good prompt within an application in production is essential

### Evals

The grader : output good ?

Exact match : not useful excepted in deterministic outputs

Rule-based : cheap but can be useful

LLM-as-judge : passing question and response to an LLM -> best approach in most cases in terms of evaluating an AI system

Evaluate UI/UX ? 

### Optimization

Pay attention to tools, can cost a lot

### Context ingineering

### Q&A Engeneer

