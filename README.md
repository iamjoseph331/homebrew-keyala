# Homebrew tap for Keyala

Install the signed, notarized macOS MCP server for Claude Code and Codex on Apple silicon or Intel.

```sh
brew tap iamjoseph331/keyala
brew trust --cask iamjoseph331/keyala/keyala-agent
brew install --cask keyala-agent
```

## Switching from the formula

Run the following once if you previously installed the formula. Keep your existing connection and MCP settings.

```sh
brew update
brew trust --cask iamjoseph331/keyala/keyala-agent
brew fetch --cask keyala-agent
brew unlink --formula keyala-agent
brew install --cask keyala-agent && keyala-agent --version && brew uninstall --formula keyala-agent
brew untrust --formula iamjoseph331/keyala/keyala-agent
keyala-agent status
```

If installation fails before the cask is linked, restore the old executable with `brew link --formula keyala-agent`.

Upgrade with `brew upgrade --cask keyala-agent`. For staging pairing and client setup, see the
[agent guide](https://github.com/iamjoseph331/Keyala/tree/dev/sdk/agent-mcp).

## Maintainers

The Keyala release script generates `Casks/keyala-agent.rb` from
`sdk/agent-mcp/release/keyala-agent.rb.in`. Edit that template in Keyala.
