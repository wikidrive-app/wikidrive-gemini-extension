# WikiDrive for Gemini CLI

Your working rules, across connected AIs. Gemini CLI loads your WikiDrive prompt for each kind of work and quietly saves your
corrections, standing rules ('when …, do …') and preferences to your private WikiDrive, which ChatGPT, Claude and
Codex read too. Every save is quoted in the chat; say 'undo' to remove it.

Ask for work as usual after signing in. Your AI chooses the topic and loads fitting saved prompts from My Drive; you do not need to name or create topics or folders.

## Install

1. `gemini extensions install https://wikidrive.app/git/gemini.git`
2. Start Gemini CLI and type `/mcp auth wikidrive` to sign in to WikiDrive.
3. Gemini CLI asks before each WikiDrive tool runs; choose "Always allow" for the wikidrive server if you want it to
   work quietly.

The hooks run locally (Node.js) and send nothing over the network. They keep session markers for loaded topic names
and correction counts. Saved rules load through your authenticated WikiDrive connection when work starts. Startup
removes the local rule cache made by older versions of the plugin.
