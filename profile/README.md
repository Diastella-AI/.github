<p align="left"><img src="./diastella-logo.png" width="96" height="96" alt="Diastella"></p>

# Diastella

**Is your failure a known bug in a library you depend on?**

Diastella keeps a linked record of what has broken in open-source software: bug reports, the merged changes that
closed them and the releases that carried them, built from public history on GitHub. Paste an error and the libraries
your project uses. It shows the reports that resemble the failure, the change that closed each one, and whether the
version you run is older than the first release after that change. No language model writes the answer, and every
result opens on GitHub.

The same record can be asked in two more ways:

- **By AI coding agents**, through six read-only tools and a plugin for Claude Code that checks a commit against past
  fixes.
- **With AI**, for a signed-in account: three agents read the record and write up an alert or a new bug report, and
  every claim cites the record it came from.

It reads public history. It does not look inside production, and it does not fix or deploy anything.

## Where to look

| | |
|---|---|
| Try it on a failure of your own | [diastella.com/known-bug](https://diastella.com/known-bug) |
| How it is built, what was measured, what is not proven | [diastella.com/blog/how-diastella-is-built](https://diastella.com/blog/how-diastella-is-built) |
| For coding agents | [diastella.com/agents](https://diastella.com/agents) |
| A first look at an issue | [diastella.com/first-look](https://diastella.com/first-look) |
| The benchmarks, to run yourself | [Diastella-AI/benchmarks](https://github.com/Diastella-AI/benchmarks) |
| The plugin for Claude Code | [Diastella-AI/claude-plugin](https://github.com/Diastella-AI/claude-plugin) |

## Where it stands

A free preview. Nobody outside the company uses it yet, and nothing is for sale. The hosted service is not open
source; the code behind the published measurements is public, so that the numbers can be checked.

Built on [Qdrant](https://qdrant.tech) for the search and [FalkorDB](https://www.falkordb.com) for the graph, with the help
of an AI coding assistant.

Diastella is built by Yash, its founder.

hello@diastella.com
