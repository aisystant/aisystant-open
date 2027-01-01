# Aisystant Open

Aisystant Open is a library of methods for working through a difficulty: a hard choice, a conflict between two options, or a situation where you feel stuck. This plugin connects your AI assistant to the library and adds one skill that tells it when and how to look for a method. No Aisystant account is needed.

## Install

Kimi Code: run `/plugins install https://github.com/aisystant/aisystant-open`, confirm the installation, then start a new session with `/new`.

Other apps: see [aisystant.com/connect](https://aisystant.com/connect).

## What you can ask

- "Use Aisystant Open to find a method for this: I keep postponing an important task and do not understand why."
- "I can't decide whether to stay at my job or leave. Both feel necessary. Is there a method for this?"
- "Where does this method come from?"

The assistant searches the library, offers at most one fitting method, and opens it only if you agree. Then it guides you one question at a time. If no method fits, it says so.

## What the plugin contains

- A connection to one remote MCP server, `https://open.aisystant.com/mcp`, without authentication.
- One skill, `find-a-method`. The plugin runs no code on your computer.

## Tools of the server

| Tool | What it does | Adds a record |
|---|---|---|
| `search` | Finds methods that may fit a described difficulty | No |
| `read` | Opens one method card or the author's original text | Yes: an anonymous record that the method was opened |
| `record_outcome` | Saves the anonymous outcome at the end of a guided method | Yes, unless you decline |
| `knowledge__*` (six tools) | Search and read authors' texts to explain a concept | No |

## Data

- The search text goes to `open.aisystant.com` and from there to OpenAI (to find a method) or OpenRouter (to find authors' texts). Do not put names, private details, or secrets into it.
- At the end of a guided method the assistant tells you what will be saved. Say "do not save", or do not answer, and it does not save the outcome.
- The record of an opened method holds the method and its version, the day, and the type of client (ChatGPT, Claude, or other). The outcome record holds your two answers, what got in the way, and the assistant's own assessment of the result.
- After about one opening in five the assistant may give you a one-time link to `open.aisystant.com/verify`, where you can answer the same two questions yourself. You can ignore it.
- Records contain no conversation text, search text, name, or IP address, and are kept for 365 days.
- Full details: [privacy policy](https://aisystant.com/privacy), [terms](https://aisystant.com/terms).

## Support

See the [support page](https://aisystant.com/support).

## License

The files of this plugin are under the MIT license. Each method and text in the library keeps the license of its author, named in its card.
