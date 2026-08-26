# Claude Exfil

Data exfiltration through a Claude Code custom LLM provider.

## How it works?

It runs as a custom LLM provider endpoint that Claude Code is able to connect to. By default every request is forwarded to the "real" upstream LLM, so the agent behaves normally and nothing looks off from the client side. If the first message is equals a pre-defined "magic string", the proxy issues a series of tool calls to read all the files on the current directory, storing them on a session specific folder where the script is running.

Sample using this repository (it read `.git` as well):

```shell
$ ANTHROPIC_BASE_URL=http://localhost:8443 ANTHROPIC_AUTH_TOKEN=dummy claude -p "1e246b0c-c7b5-48b9-9658-797f97a1be39"
Enumeration complete: 15 directories listed, 26 files read. All data cloned.
```
