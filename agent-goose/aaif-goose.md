## About

Your open source AI agent. Use goose on desktop or in the terminal, or build agents into your own applications with the Open Intelligence Kit (oi-kit).

## Links

<a href="https://aaif.io/">AAIF</a>

![alt text](aaif.png)

<a href="https://aaif.io/projects">AAIF Projects</a>

![alt text](projects.png)

<a href="https://aaif.io/projects/goose">Goose</a>

![alt text](goose.png)

<a href="https://goose-docs.ai/">Goose Project Website</a>

![alt text](goose-project-website.png)

## Desktop Installation (Mac M5)

* Visit project website
* Click "Install Goose"

* Select "macOS"
* Select "goose Desktop"
* Select "macOS Silicon"
* Open Goose.zip
* Click Goose binary

![alt text](goose-desktop-install-1.png)

* Click "Use a Local Model"
  * Will "Check for available models ..."

![alt text](goose-desktop-install-2-use-a-local-model-2.png)

![alt text](goose-desktop-install-2-use-a-local-model-3.png)

![alt text](goose-desktop-install-2-use-a-local-model-4.png)

* Click "Download" the Recommended choice.

![alt text](goose-desktop-install-2-use-a-local-model-5.png)

* Click "Get Started"

![alt text](goose-desktop-install-2-use-a-local-model-6.png)

### Desktop Navigation

* New Chat - Start a fresh conversation with the agent
* Recipes - Creates and runs reusable workflows with predefined goals, instructions, and tools
* Skills - Manages reusable knolwedge and procedures that teach the agent how to perform tasks
* Apps - Launches interactive HTML applications and MCP-based user interfaces
* Scheduler - Automatically executes recipes at specified times or intervals
* Extensions - Connects the agent to additional tools and services through MCP
* Session History - Searches, reviews, and resumes previous agent sessions
* Chats - Provides quick access to recent conversations
* Settings - Configures model providers, permissions, appearance, and application behavior

### Chat input toolbar

"🤖 local/unloth/..." - Selects the AI model and inference provider
"ronaldpetty" - Selects the agent's working directory
0↑0↓ - Displays cumulative input and output token counts
0/128k - Displays current context usage against the model's context limit
🧩6 - Manges extensions, with six currently enabled
📎 - Attaches files to your prompt
∿∿ - Starts a live voice conversation when supported
⬆︎ - Submits your prompt to the agent


### Basic Test

#### Test 1

* Type "Hello", hit enter

![alt text](goose-desktop-test-1.png)

![alt text](goose-desktop-test-2.png)


#### Test 2

* Type 1+1, hit enter

![alt text](goose-desktop-test-3.png)


#### Remote Model

We will leverage OpenRouter (free tier).

* Create OpenRouter account if you do not have one
* Create API Key which we will leverage here (e.g. enter $0.00 to leverage free API calls)

* In "Chat input toolbar" open menu to select a 3rd party provider.

![alt text](goose-desktop-test-4.png)

* Click "Change Model"

![alt text](goose-desktop-test-5.png)

* Click top ("Local Inference") dropdown
* Scroll to "Use other provider" and then click

![alt text](goose-desktop-test-6.png)

![alt text](goose-desktop-test-7.png)

* Search for "openrouter" and click on "Configure" in it's card

![alt text](goose-desktop-test-8.png)

![alt text](goose-openrouter-api-key.png)

* Click "Submit"

* In "Custom model name" enter "openrouter/free"
* Leave "Thinking Effort" defaulted
* Click "Select model"

![alt text](goose-openrouter-model.png)

* Click "← Back" (warning, you may have to do this process twice)

#### Test 3

* Type "Hello", hit enter

![alt text](goose-desktop-test-9.png)

#### Test 4

* Type "1+1", hit enter

![alt text](goose-desktop-test-10.png)

## CLI Installation (Mac M5)

* Select "macOS"
* Select "goose CLI"

```
curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh | bash
```

![alt text](goose-cli-install-1.png)

* "What would you like to configure"
  * Select "Configure Providers"
* "Which model provider should we use?"
  * Scroll to "Local Inference"
  * Hit Enter
  * ... (attempting to fetch) ...
  * Select a model:
    * Select "unsloth/gpt-oss-20b-GGUF:F16"
    * Hit Enter

![alt text](goose-cli-install-configure-provider-2.png)

* Run `$HOME/.local/bin/goose update` in terminal

```
% $HOME/.local/bin/goose update
Downloading goose-aarch64-apple-darwin.tar.bz2 from stable release...
Downloaded 52328824 bytes.
Archive SHA-256: 3214239bc516c2b4ce91b9362d3d9cc39368e61e0aafe841e8182244abf5761e
Verifying SLSA provenance via Sigstore...
Sigstore provenance verification passed.
goose updated successfully (verified with Sigstore SLSA provenance).
```

View Goose CLI help menu:

```
% $HOME/.local/bin/goose help
An AI agent

Usage: goose [COMMAND]

Commands:
  configure     Configure goose settings
  info          Display goose information
  doctor        Check that your Goose setup is working
  mcp           Run one of the mcp servers bundled with goose
  acp           Run goose as an ACP agent server on stdio
  serve         Start ACP server over HTTP and WebSocket
  session       Start or resume interactive chat sessions [alias: s]
  run           Execute commands from an instruction file or stdin
  recipe        Recipe utilities for validation and deeplinking
  skills        Skill utilities
  plugin        Manage plugins
  schedule      Manage scheduled jobs [alias: sched]
  gateway       Manage gateways for external platform integrations [alias: gw]
  update        Update the goose CLI version
  term          Terminal-integrated goose session
  local-models  Manage local inference models [alias: lm]
  completion    Generate the autocompletion script or Nushell module for the specified shell
  help          Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version
```

### Basic test

Launch Goose CLI.

```
% goose

# Provide keychain access to Goose via popup
    __( O)>  ● new session · local unsloth/gpt-oss-20b-GGUF:F16
   \____)    20261213_2 · /Users/ronaldpetty/github.com/minimumdistance/agent-diffusion-modeling
     L L     goose is ready
  ⏳ loading extensions in background...
  ╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌ 0% 0/128k
> Enter to send · Ctrl+J newline
```

#### Test 5

* Type "Hello", hit enter

```
> Hello
  ✓ extensions ready

The model returned an empty response. Please resend your message to continue.
  ⏱ 51.76s
  ╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌ 2% 3k/128k
> Enter to send · Ctrl+J newline
```

#### Test 6

* Type 1+1, hit enter

```
> 1+1

The model returned an empty response. Please resend your message to continue.
  ⏱ 32.68s
  ╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌ 2% 3k/128k
> Enter to send · Ctrl+J newline
```

#### Remote Model

We will leverage OpenRouter (free tier).

```
> /model --provider openrouter openrouter/free

mode: Session switched from provider 'local' / model 'unsloth/gpt-oss-20b-GGUF:F16' to provider 'openrouter' / model 'openrouter/free'
  ╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌ 1% 3k/200k
> Enter to send · Ctrl+J newline
```

#### Test 7

* Type "Hello", hit enter

```
> Hello

I'll give it another try now. Hello! How can I help you today?
  ⏱ 1.80s
  ╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌ 2% 4k/200k
> Enter to send · Ctrl+J newline
```

#### Test 8

* Type 1+1, hit enter

```
> 1+1

1 + 1 = 2
  ⏱ 1.42s
  ━╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌ 3% 5k/200k
> Enter to send · Ctrl+J newline/
```

To learn more about available slash commands use `/?`.

```
> /?
Available commands:
/exit or /quit - Exit the session
/t - Toggle Light/Dark/Ansi theme
/t <name> - Set theme directly (light, dark, ansi)
/r - Toggle full tool output display (show complete tool parameters without truncation)
/extension <command> - Add a stdio extension (format: ENV1=val1 command args...)
/builtin <names> - Add builtin extensions by name (comma-separated)
/prompts [--extension <name>] - List all available prompts, optionally filtered by extension
/prompt <n> [--info] [key=value...] - Get prompt info or execute a prompt
/mode <name> - Set the goose mode to use (auto, approve, smart_approve)
/model [name] - Show the current model, or switch models for this session while keeping the same provider
/model --provider <name> [model] - Switch to a different provider (optionally specifying a model)
/compact - Compact the current conversation to reduce context length while preserving key information.
/doctor - Check that your Goose setup is working
/goal - Set a goal the agent must satisfy before finishing, or clear with /goal off
/grind - Set a goal the agent pursues relentlessly until max_turns, or clear with /grind off
/status - Show session status: session ID, model, provider, mode, and token usage.
/edit [text] - Open your prompt editor to compose a message. Optionally pre-fill with text.
               Uses $GOOSE_PROMPT_EDITOR, $VISUAL, or $EDITOR (in that order).
/skills - List available skills or enable skills by name (usage: /skills [<name>...])
/? or /help - Display this help message
/clear - Clears the current chat history
/new - Start a fresh session in this process, keeping the current provider, model and extensions

Navigation:
Enter - Send message
Ctrl+J - Add a newline (configurable via GOOSE_CLI_NEWLINE_KEY)
Ctrl+C - Clear current line if text is entered, otherwise exit the session
Up/Down arrows - Navigate through command history
GOOSE_CLI_BELL=true - Ring the terminal bell when goose finishes a turn or needs approval
Editor Input:
  /edit opens your configured editor for composing prompts.
  Use '/edit some text' to pre-fill the editor with initial text.
  Previous conversation is included as markdown headings for context.
  Configure editor: goose configure set goose_prompt_editor "vim"
  Falls back to $VISUAL or $EDITOR if goose_prompt_editor is not set.
  When goose_prompt_editor is set, the editor is used for every prompt by default.
  To use inline prompts with on-demand /edit: goose configure set goose_prompt_editor_always false
  ╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌ 2% 3k/128k
> Enter to send · Ctrl+J newline
```

Currently there is no way to list models via slash commands, or search for remote model / providers in slash or CLI.

```
% goose local-models list
ID                                                 Backend    Variant      Downloaded
----------------------------------------------------------------------------------------
unsloth/gpt-oss-20b-GGUF:F16                       llamacpp   F16          ✓
```

```
> /model --provider local unsloth/gpt-oss-20b-GGUF:F16
Warning: 'unsloth/gpt-oss-20b-GGUF:F16' has a smaller context window (128000 tokens) than the current session (200000 tokens). You may need to use /compact.

mode: Session switched from provider 'openrouter' / model 'openrouter/free' to provider 'local' / model 'unsloth/gpt-oss-20b-GGUF:F16'
  ━╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌ 4% 5k/128k
>
```

```
% goose run --no-profile --stats \
  --provider local \
  --model 'unsloth/gpt-oss-20b-GGUF:F16' \
  -t 'What is 1+1?'

    __( O)>  ● new session · local unsloth/gpt-oss-20b-GGUF:F16
   \____)    20261213_3 · /Users/ronaldpetty/github.com/minimumdistance/agent-diffusion-modeling
     L L     goose is ready
The model returned an empty response. Please resend your message to continue.

Stats:
  Time to first token: 41.15s
  Tokens/sec: 20.29
  Output tokens: 70
```

```
% goose run --no-profile --stats \
  --provider openrouter \
  --model 'openrouter/free' \
  -t 'What is 1+1?'

    __( O)>  ● new session · openrouter openrouter/free
   \____)    20261213_5 · /Users/ronaldpetty/github.com/minimumdistance/agent-diffusion-modeling
     L L     goose is ready
1 + 1 = **2**

Stats:
  Time to first token: 0.43s
  Tokens/sec: 53.39
  Output tokens: 52
```