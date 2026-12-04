# NeoCortex

Central memory for Claude Code: one place for everything Claude should know or follow across sessions, projects and
machines. The plugin adds an MCP server and hooks that give Claude each memory at its own moment: at session start,
with every prompt, before every edit, when a subagent starts, when a tool call fails, and before a call a memory is
about. Claude saves memories on its own initiative. They
are files in one folder you choose, outside the plugin, so they stay when you update or remove the plugin.

NeoCortex is proprietary; see [LICENSE](LICENSE). `server/THIRD-PARTY-NOTICES` holds the licences of the open-source
code bundled into the server.

## Requirements

- Claude Code. The one-command install below needs version 2.1.292 or later.
- Node 24.19 or later as `node` on your `PATH`, a real executable. The hooks and the server start `node` without a
  shell, and "On Windows, exec form requires command to resolve to a real executable such as a .exe. The .cmd and .bat
  shims ... can't be spawned without a shell" (<https://code.claude.com/docs/en/hooks>). On Windows, `where.exe node`
  must list a `node.exe`.
- git on your `PATH`. In a repository NeoCortex reads the `origin` remote to know which project's memories belong
  there, and its server does not start in a repository where git cannot run. ssh is optional: it is asked once for an
  ssh remote, to turn an SSH host alias into its real host, and without it the alias's own key is used and the start
  says so. A repository whose remote gave it another key before that resolving, through an alias or a host a service
  documents for SSH, is told at each start how many memories wait under that old place and which one-time command
  brings them here.
- Access to the public GitHub repository `AzureStackNerd/neocortex-plugin`, which needs no GitHub account or
  credentials.

## Install

1. Create the memory folder, for example `C:\Users\<you>\NeoCortex` on Windows or `~/NeoCortex` on macOS and Linux.
   Any folder works. A folder that a sync tool keeps in step between your machines shares your memories between them;
   a local folder that does not sync keeps them on this machine only, and another machine then has memories of its
   own. When two machines change the same memory before the sync tool has carried the first change across, both
   versions survive only if the sync tool keeps a conflict copy, which NeoCortex then reports; otherwise one change is
   lost, and NeoCortex cannot see that. A memory moved between user and project scope on one machine can, for a
   while, be missing or stand twice on your other machines: the move is two file changes, a record written in the new
   scope and the old one removed, and the sync tool does not have to carry them across together or in that order. When
   both stand, a load reports the two records of one memory as a second copy and asks you to keep one. Wait for the
   sync tool instead: that notice goes away by itself once the old record is removed, and keeping one before that can
   delete the record the move wrote, so that none is left once the old one is removed too. NeoCortex has measured no
   sync tool's timing. Accepted as a known risk on 2026-12-03 at 08:40 (UTC+01:00).

2. In a terminal, add the marketplace and install the plugin, with the full path of that folder as its option
   `memory_folder`. In PowerShell:

   ```powershell
   claude plugin marketplace add AzureStackNerd/neocortex-plugin
   claude plugin install neocortex@azurestacknerd --config "memory_folder=C:\Users\<you>\NeoCortex"
   ```

   In bash or zsh on macOS or Linux:

   ```bash
   claude plugin marketplace add AzureStackNerd/neocortex-plugin
   claude plugin install neocortex@azurestacknerd --config "memory_folder=$HOME/NeoCortex"
   ```

   With Claude Code 2.1.292 or later, `claude plugin install neocortex --marketplace AzureStackNerd/neocortex-plugin`
   does both in one command; add the same `--config`.

   `memory_folder` must be an absolute path to a folder that exists. The install checks neither (measured with Claude
   Code 2.1.306): with a relative path the server does not start, and with a folder that does not exist it starts but
   refuses every read and save, naming the folder.

   `claude plugin install` in a shell "never prompts for userConfig values"
   (<https://code.claude.com/docs/en/plugins/troubleshooting>). Without `--config` it installs the plugin and prints
   that the option is not set, and NeoCortex does not run until it is. Set it in a session with
   `/plugin configure neocortex@azurestacknerd`, or install in a session with `/plugin install neocortex@azurestacknerd`,
   which asks for it. The same `/plugin configure` changes the folder later; that does not move the memories in the old
   folder.

   The repository is public, so this needs no GitHub account or credentials. With the shorthand above, Claude Code
   tries your SSH key first and falls back to HTTPS. If the SSH check gets in the way, set
   `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` to clone over HTTPS only
   (<https://code.claude.com/docs/en/env-vars>): `setx CLAUDE_CODE_PLUGIN_PREFER_HTTPS 1` on Windows, or
   `export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` in your shell's profile on macOS and Linux.

3. Turn off Claude Code's built-in auto memory, so NeoCortex is the only memory. The plugin cannot do this for you: of
   the settings a plugin ships, "Only two keys take effect from a plugin, agent and subagentStatusLine"
   (<https://code.claude.com/docs/en/plugins/components>). In a session, the auto memory toggle in `/memory` "saves
   `autoMemoryEnabled` to your user settings at `~/.claude/settings.json`" (<https://code.claude.com/docs/en/memory>);
   or add the key there yourself:

   ```json
   {
     "autoMemoryEnabled": false
   }
   ```

   Read this first if Claude Code has saved auto memories for you. "When false, Claude doesn't read from or write to
   the auto memory directory" (<https://code.claude.com/docs/en/settings-reference>). Their files are not deleted:
   "`MEMORY.md` and topic files stay until you or Claude edits or deletes them"
   (<https://code.claude.com/docs/en/memory>), in `~/.claude/projects/<project>/memory/`. To bring them into
   NeoCortex, run `/plugin:neocortex:neocortex:import_auto_memory` in a session in that repository, before or after you
   turn auto memory off; it imports one repository at a time. The prompt has Claude show you what would come in and
   ask you before it imports: one memory per topic file, and one per `MEMORY.md` list item that links no topic file,
   into that project's scope. The original files are never changed. A folder set with `autoMemoryDirectory` in your
   `~/.claude/settings.json` is read too: its user and feedback memories come into user scope, where they load in
   every project, in a preview of their own before the repository's; its other memories come into user scope
   unsorted, labelled `auto-memory-unsorted` and loaded only on request, and after the import Claude offers to move the
   ones that belong to the repository you are in into its project. As long as one of them is unsorted, every session
   start, but no subagent start, reminds Claude to offer the sort: into the repository, everywhere, or left to load
   only on request without the label. A file there that is no auto memory, neither
   `MEMORY.md`, nor linked from it, nor of an auto memory type, is named and not imported. NeoCortex reads only that
   key from that file, from the repository's `.claude/settings.json` and
   `.claude/settings.local.json`, and from the managed settings files; the import's answer names each folder those
   other files set, which it does not read, rather than saying there is nothing to import. A memory you delete after an
   import does not come back at the next one: the memory labelled `auto-memory-import` lists what was imported, and
   deleting it lets the next import bring back what you deleted. Each import rewrites that list and keeps only the lines with a
   hash; any other field you set on that memory stays.

4. Start Claude Code again. A plugin installed from the shell loads "the next time you start Claude Code, or when you
   run `/reload-plugins` in a session that's already open" (<https://code.claude.com/docs/en/plugins/install>).

## Check that it runs

When NeoCortex seems broken — no memory arrives, `UserPromptSubmit hook error` shows under a prompt, or the start names
a NeoCortex failure — run `/neocortex:status` in that session. It says which part is broken and what to do next: whether
this session's NeoCortex server is connected, which memory folder the plugin is set to, what NeoCortex reads there or
why it cannot, and the one step for that reason. It needs only the plugin to have loaded, not its server, so it also
works while the server is off. When it is not in the `/` menu, the plugin did not load: the `/plugin` Errors tab says
why.

`claude mcp list` and `/mcp` are further checks, and they answer less: for a NeoCortex server that does not start they
show only `✘ Failed to connect — CONNECTION_CLOSED: Connection closed`, not why. `/neocortex:status` is what turns
that into a reason.

In a session, `/mcp` lists the server as `plugin:neocortex:neocortex`, and it must show as connected. From a shell,
`claude mcp list` prints the same name followed by `✔ Connected` (measured with Claude Code 2.1.306). Connected does
not prove that the memory folder exists; see `memory_folder` above. When the server is not connected, check `node`
under [Requirements](#requirements) and `memory_folder` under [Install](#install).

`/plugin:neocortex:neocortex:status` shows that the server of this session is connected, which memory folder it
reads, its version and format, the memories it loaded per scope and those that are not active, and each record it
could not load, with the reason. A memory folder that cannot be read gives the reason on its first line. Claude Code
gives the prompt's text to Claude, not to you, so the prompt asks Claude to repeat the status to you as it stands, in
a code block. When the prompt is missing from the `/` menu, the server is not connected: check `/mcp` or
`claude mcp list`, as above.

## Use

You do not have to do anything. Claude saves a memory on its own when you correct it, confirm an approach, or tell it
about yourself, a decision or where something lives, and it updates a memory that turns out wrong. You can also ask it
to remember something, or to forget it. A memory has a scope: `user` loads in every project, `project` only in the
repository it was saved in, which NeoCortex knows by that repository's `origin` remote. Outside a repository, or in one
without `origin`, `project` means that folder only, not its subfolders.

At every session start Claude gets an index: one line for each active memory delivered by index, with its scope,
title, summary and id, as many as fit. When they do not all fit, the lowest-ranked lines lose their summary first
(shown as …), never those of enforced or high-importance memories; only what still does not fit is counted, and Claude
finds it with `search_memories`. When that happens, the index says so once; `/neocortex:dreamer` then goes through the
moves `dream_report` prices with you (Claude may start it on that notice, or you type it), and moves a memory off the
start with `update_memory` and `delivery on-demand` only when you agree, one memory at a time. Those moves never touch
a handoff, and they offer only a memory that still arrives at a
call, a failure or a reply of its own: a move that would leave a memory reachable only by `search_memories` is never
recommended, and when that leaves no way under the budget the report says so. Every report also counts the memories that
reach Claude only at the start and says each needs a moment of its own before it can leave, and that `/neocortex:therapy`
offers one to the memories that show only their title at a session start. A subagent gets part 1 alone
and keeps every line whole, so it counts what does not
fit instead of shortening. Memories
delivered at startup come in full. Claude reads a memory in full when the detail matters. `/plugin:neocortex:neocortex:refresh` reloads your memories in a running session, for
example after another machine changed them.

### When a memory loads

Every memory has a `delivery` that decides when Claude gets it. `save_memory` and `update_memory` take it, and the
default is `index`.

| `delivery` | When Claude gets it | What Claude gets |
| --- | --- | --- |
| `index` | At every session start | One line: scope, title, summary and id. The default, for a memory that must fire on its own |
| `startup` | At every session start | The whole memory |
| `prompt` | At every prompt you send | The whole body |
| `question` | At a short question you send | The whole body, first; the `prompt` memories follow if both fit |
| `subagent` | When a subagent starts | The whole body, in the subagent only |
| `edit` | Before every edit of a file. With a file pattern: at a write or edit of a matching file, and once at the first read or search of one; see [Rules for one kind of file](#rules-for-one-kind-of-file) | The whole body |
| `on-demand` | Only when Claude asks for it by id or search | Nothing until then; `get_memory` and `search_memories` always reach it |

A memory can also carry a **failure mark** (`failure: {tool, pattern}`). It then arrives when a tool call fails the way
its tool and pattern say, once per agent and beside the tool's own error. Its `tool` is compared exactly as Claude Code
names it, capitals counting, so `bash` fires at no failed `Bash` call, and its pattern is judged against the call's own
input and never against the error text, as the passage below says. A rule
cannot carry one yet. A mark naming NeoCortex's own tools is refused, since no NeoCortex hook sees a failed call of
them, so it would never arrive.

**What a failure mark's pattern is matched against.** A glob with the same matcher as a call mark's: `*` matches any
run of characters, / and spaces included; capitals count, and the whole text must match; every other character stands
for itself (? [ and { too). A failed Bash or PowerShell call by its whole command; a failed Read, Write, Edit,
MultiEdit, NotebookEdit, Grep or Glob by the path it names, with every `\` written as `/` and its own filter never
judged; any other tool's whole input as JSON text, compact and in Claude Code's field order, a quote or `\` inside a
value escaped, so a Windows path's `\` is `\\` there. A mark naming several tools judges each call by that tool's own
text. Never the error's own text. Empty: every call of that tool. Examples: `npm test*` at a failed command `npm test`;
`**/infra/*.bicep` at a failed Read of `C:/repo/infra/main.bicep`; `*/x/secret.env` at a failed Read of
`C:\x\secret.env`; `{"pattern":"ABC"}` at an MCP call whose whole input is exactly that.

A memory can carry a **call mark** (`callInput: {tool, pattern}`) instead, or as well. It then arrives in full at the
first call in each agent's context whose own input the tool and pattern are about, once per agent and again after a
compaction or `/clear`. The pattern judges what the call is about to do, as the passage below says, and its `tool` is
compared exactly as Claude Code names it, capitals counting, so `bash` fires at no `Bash` call. A call
NeoCortex knows only reads — a command that only lists, shows, searches or echoes, an MCP tool whose name reads, a web
search — gets the memory **beside its result**, so the call runs at once, and so do a write, an edit, a read, a search
and a skill, so Claude can correct the file or follow the memory while doing what the skill says. Every other call — one
that cannot be taken back, and one NeoCortex cannot tell only reads — gets the memory **beside its result** too, after
the call ran; it is **refused once** with the memory as the reason, before it runs, and the same call then runs, only
when the memory is set to be **read first** (`readFirst: true`), your choice per memory, and beside is the default for
every memory saved before that choice existed. A refusal's reason is not held to the 10,000 characters a hook's context
gets, so every memory about that call is in it: within 40,000 characters each memory's whole text is in the refusal, and
past that every memory is still named with its rule while the whole text of any not shown is one `get_memory` call away.

**What a call mark's pattern is matched against.** A glob over the call's own input: `*` matches any run of
characters, / and spaces included; capitals count, and the whole text must match; every other character stands for
itself (? [ and { too). Per tool: a Bash or PowerShell command as written; a Write's content, an Edit's new
text, each of a MultiEdit's new texts, a NotebookEdit's new source; a Read's, Grep's or Glob's path, with every `\`
written as `/`, a Grep's or a Glob's own filter never judged, and no text at all for one that names no path; any other
tool's whole input as JSON text, compact and in Claude Code's field order, a quote or `\` inside a value escaped, so a
Windows path's `\` is `\\` there. A mark naming several tools judges each call by that tool's own text. A write is
never judged by the path it names: a memory about which file it is belongs in appliesWhen.files. Empty: every call of
that tool. Examples: `*/x/secret.env` at a Read of `C:\x\secret.env`.

A memory may carry a **check** (`check: {tool, pattern, unless?}`) instead of, or beside, its call mark: the calls that
break its rule. A call the check names is **stopped before it runs**, every time, with the memory as the reason — also
one NeoCortex knows only reads — and the same call made again unchanged, right away, runs, so a wrong stop costs one
repeat; made again after another call that ran, it breaks the rule again and is stopped again, so "right away" is
meant literally. On a
memory with a check, read first changes nothing: only a breaking call is stopped. A check is refused on a rule, changed
and removed with `update_memory` (`check: null` takes it back), and a move to another scope reads its text with the
leak check as it reads the rest of the memory.

**What a check's pattern is matched against.** `*` matches any run of characters, every other character itself;
capitals count, and the whole text must match, for the pattern and for your `unless`, so a pattern with no star matches
only the whole text. A check's `tool` is compared exactly as Claude Code names them, capitals counting, so a check of
`bash` stops no `Bash` call. Each call gives two texts, and each is judged on its own: the text a call mark reads (a
shell's `command`, a write's text, a file tool's path with every `\` written as `/`, any other tool's whole input), and
the call's whole input as JSON text, as Claude Code hands it to the hook, so a check also sees fields a call mark
never reads, such as a shell's `run_in_background` or a write's `file_path`. Over that JSON text a pattern with no star
matches only an input that is exactly that text, so a field written alone needs a `*` on each side:
`*"run_in_background":true*` stops a Bash call sent to the background. A call breaks the rule when one text matches the
pattern and that same text does not match `unless`; so an `unless` naming a field only the JSON holds keeps nothing
while the plain command matches too, unless the pattern starts with a field's name (`*"command":*hc wait*`) so that only
the JSON can match it. The JSON text is compact (`"run_in_background":true`), quotes and backslashes inside a value are
escaped (`\"`, `\\`), and the fields stand unsorted, in Claude Code's order (measured with 2.1.332: `command` first,
`run_in_background` last), so a pattern over two fields, such as `*hc wait*"run_in_background":true*`, names them in
that order.

Its `tool` may name several tools separated by `|`, such as
`Write|Edit|MultiEdit|NotebookEdit`, so one memory about written words arrives at every kind of write. A memory that
merely mentions a command is not marked about it, a call the mark is not about brings nothing, and a rule cannot carry
one yet. A mark naming NeoCortex's own tools is refused, since no NeoCortex hook sees a call of them, so it would never
arrive; one naming them beside other tools is refused whole, so the mark is given again without them.

A memory can carry a **reply mark** (`reply: {phrases}`) as well: the words of a situation in Claude's own reply, such as
`["tests pass", "all green"]`. When the reply that ends a turn says any one of them, the turn does not end yet: the
memory arrives as its title and summary, never its why or body, and Claude checks that reply against what they say; the
turn then ends with that reply's own closing lines still the last thing you read, when it needed no correction. State a
memory's rule in its summary if you want the check to hold Claude to it, since only the summary reaches the check. Only
the reply that ends a turn is heard, never text before an earlier tool call, a tool call's input or your own message.
What each phrase is matched against is below. It arrives at most three times in one agent's context and again after a
compaction or `/clear`, or more than a day idle, and a memory Claude already had at a call or a failure arrives at no
reply of that context; each time it fires it costs **one extra reply**, so NeoCortex keeps a turn going at most once per
message you send. A subagent's final reply is heard the same way before it hands back, and its whole report then reaches
the session that started it; Claude Code's own helper agents are not. When NeoCortex cannot check a reply, you see one
line at the end of the turn and the turn ends. A rule cannot carry one yet.

**What a reply mark's phrases are matched against.** Matched within one line of the reply, capitals ignored, a word
boundary at its start and none at its end; `*` in a phrase matches any run of characters, not of words; backticks and
`*` are dropped from the reply, ’ reads as ', a run of spaces as one; a phrase with no letter or digit is refused.
Examples: `tests pass` at `All 14 tests passed.`.

**Rules.** A memory that loads on its own at a moment (`startup`, `prompt`, `question`, `subagent` or `edit`), or that
is enforced, is a rule. Claude changes a rule only with `save_rule`, `update_rule` or `delete_rule`, and Claude Code
asks you before every one of those calls; see [Permissions](#permissions).

**Cost.** A `prompt` rule is paid at every prompt you send, so keep that for what must fire that often. A `startup`
memory costs once a session, and an `index` memory costs its one line until Claude fetches the rest.

### Where a memory applies

A memory can say where it applies, beyond its scope, in `appliesWhen`. Every part you give must hold:

- `labels`: only in places that carry every one of these context labels. Ask Claude, for example, "remember that, but
  only for places labelled contoso".
- `inRepo: true`: only in a session inside a git repository, such as a definition of done.
- `files`: only for one kind of file; see [Rules for one kind of file](#rules-for-one-kind-of-file).

A project memory takes neither `labels` nor `inRepo`: its project already fixes where it applies.

Where the condition holds, the memory's index line shows it, such as `[user · labels contoso]`. Where it does not, the
memory stays out of the session start, a subagent's start and a refresh. `search_memories` and `get_memory` still find
it everywhere and say what it would need, such as `not here: needs label contoso`.

**Places and their labels.** The index header shows the context labels of the place you work in, and Claude changes
them with `set_context_labels`. A place nobody has labelled yet hides no memory, so a labelled memory shows there until
the place gets labels. A place's first labels take effect at once. A later change that would make a rule start or stop
loading there asks you first and names those rules, through `set_context_labels_rule`.

**Conditions on rules.** A rule with `labels` or `inRepo` arrives at its own moment, such as a prompt, an edit or a
subagent's start, only where its condition holds. Claude proposes such a label itself for a rule that belongs to one
kind of place, and you confirm it like any rule change. Every rule question names the places where the rule starts or
stops loading, such as `in other places (labels contoso)`; a place not labelled yet has its own line, `in other places
(labels not set)`, where a labelled rule loads and an exception with a label hides nothing. `update_rule` narrows,
widens or removes a rule's condition in one change, which you confirm; the rule keeps its id and the exceptions that
name it. An update that leaves `appliesWhen` out keeps the condition, and `null` or `{}` removes it.

**Exceptions inside repos or in places with a label.** A memory with `overrides` can take `inRepo` and labels, and no
file condition. Inside repos, or in places that carry every label it lists, it then hides what it overrides, and
elsewhere it does not, so a repository's own definition of done can replace the general one in repos only, and one
customer's in places labelled with that customer only. Where nobody has set the labels yet, an exception with a label
hides nothing. You confirm it like any rule change. A rule takes at most 20 exceptions with labels; a write that would
give it more is refused, naming them and how many must go.

### Rules for one kind of file

Ask Claude, for example, "remember how we write Bicep files". Claude proposes `appliesWhen.files` with a pattern such as
`**/*.bicep` and delivery `edit`, and you confirm it like any rule. The question names the rule's files, such as
`(files **/*.bicep)`.

Such a rule arrives:

- before every write or edit of a matching file, and at no other edit;
- once in each agent's context at the first read of such a file or search for one: a Read, a Grep in that file, a
  Glob or a Grep file filter that names that kind of file, such as `**/*.bicep`, or a Grep by a language type that is
  the file's extension, such as `ts` or `py`. For a type such as `ps`, `csharp` or `rust` it arrives at the first read of such a file instead. Once it
  has arrived in full, later reads in that context bring nothing; a rule that a full hook could only name comes again at
  the next matching read, and after a compaction or `/clear` it comes once more;
- in the main conversation and in every subagent, each in its own context.

A pattern names one kind of file: it has no slash, such as `*.md`, or starts with `**/`, such as `**/infra/*.bicep`. It
matches such a file wherever it lies, in a subfolder, a worktree, another repository or a temp folder, in any letter
case. A new rule that would leave another one without room at the edit of some file names that one in its question.

**What a file pattern is matched against.** Patterns for one kind of file, such as `**/*.bicep`, `*.md` or
`**/infra/*.bicep`: no slash, such as `*.md`, or starting with `**/`, such as `**/infra/*.bicep`; capitals ignored;
`*` stays inside one file name, `**` spans folders; `?` is one character, `[...]` one of a set, `{a,b}` either word; a
backslash, or a folder from the repository's root, is refused at save with the pattern that works. The memory arrives
at an edit of such a file, wherever it lies, and once per agent at a read or search of one. Needs delivery edit and
user scope. A file pattern is judged against the path of the file an edit or a read names, with every `\` read as `/`,
the whole path from its root. A search with a filter is judged by that filter, compared by its literal end, and a
filter ending in a wildcard names no kind: the filter is a Grep's glob, a Grep's type as the files of that extension,
or a Glob's pattern; a search with no filter is judged by its path, exactly as a read is; and a rule that ends in a
wildcard has no literal end, so it arrives at every search that names a kind. Examples: `**/infra/*.bicep` at
`C:/repo/infra/main.bicep`.

To change which files a rule is about, or to give a pattern to a memory you already have, ask Claude: it changes the
memory in place, so it keeps its id and the exceptions that name it. The question names the files before and after,
such as `(files **/*.bicep -> files **/*.bicepparam)`, and says where it now arrives, such as `(at other files)` or
`(at its files only, no longer at every edit)`. Dropping every pattern makes a rule arrive at every edit again.

Not possible yet, and refused with the reason: a pattern that names a folder from a repository's root (`infra/*.bicep`,
`/*.bicep`; `**/infra/*.bicep` is possible), files on a project memory or on a memory with `overrides`, and moving a
memory with patterns to another scope. A pattern no file can match, such as `infra/` or one with an open `[`, is refused
too, and one written by hand is named at every edit. At a clone whose `settings.json` still has the older edit entry, an edit passes no file, so every such
rule arrives at every edit and the first line says so.

### When a change is refused

A refused call writes nothing and says why. When it names a way out, that call would pass. NeoCortex also refuses a call
with a field the tool does not know, and a change to an exception of a memory it cannot read, such as a broken file or
one written by a newer NeoCortex, when that would change where that memory is hidden, here or in another place.

### Using one store from several machines

Update NeoCortex on each machine. A machine that is still on an older version does not know the newer conditions:

- 0.5.0 delivers a rule that applies only inside a repo in folders too;
- 0.5.1 changes a place's labels without asking, also when that starts or stops a rule;
- 0.5.2 refuses a change of a rule's condition and asks its rule questions without labels;
- 0.5.7 refuses an exception that applies only inside a repo;
- 0.5.8 refuses a rule for a kind of file, and delivers one saved elsewhere at every edit, with a warning, and at no
  read;
- 0.5.10 refuses a change of a saved memory's file patterns, and delivers one changed elsewhere at its new files.

### What a memory holds

`save_memory` and `update_memory` take these fields. `scope`, `title`, `summary`, `why` and `body` are required;
the rest are optional.

| Field | What it does |
| --- | --- |
| `scope` | `user` loads in every project; `project` only in this repository |
| `title` | The memory's name, one line, with no invisible or control character |
| `summary` | The rule itself in one sentence, at most 300 characters. It is what loads at every start, so acting on it alone must be right |
| `why` | Why the memory exists, or why the choice was made |
| `body` | The detail |
| `labels` | Topic labels, such as `bicep` or `powershell`. `list_labels` shows the ones in use; `search_memories` filters by them |
| `importance` | `low`, `normal` or `high`. It ranks a memory that does not fit at a start, below `enforced` and nothing else |
| `delivery` | When it loads; see [When a memory loads](#when-a-memory-loads) |
| `enforced` | Another scope can never override this memory. Use it for the rules that must not be lost to a project's own wording |
| `expires` | `YYYY-MM-DD`: after that date the memory no longer loads, and it becomes a candidate for `dream_report` to retire |
| `appliesWhen` | Where it applies, beyond its scope: `labels` a place must all carry, `inRepo: true` for inside a git repository; see [Where a memory applies](#where-a-memory-applies) |
| `supersedes` | Ids of memories this one replaces. A live memory they name stops loading, here and everywhere it would |
| `overrides` | Ids of memories this one departs from. Any memory may override another, and the target stops loading where both apply: in its project for a project memory, or where its `appliesWhen` holds, such as only inside repos; an `enforced` memory cannot be overridden, and neither can one that is more specific than the override |
| `overrideReason` | Required with `overrides`: why this memory departs from the one it names |

`supersedes` and `overrides` both take ids, not titles, and both are links you can also read back with `get_memory`
on either side. To undo one, `update_memory` the memory that carries the link and remove the id from the field.

### Finding a memory again

`search_memories` takes a `query` and, optionally, `labels`. Every word of the query must appear in a memory's title,
summary, why, body or labels, and every label you give must be on the memory, so two words narrow and do not widen. It
returns each match's scope, title, summary and id, not its body: `get_memory` with the id gets the whole memory, its
own words included, plus its `ownMoment`: whether it has a moment of its own, meaning a call, failure or reply mark
that can fire, so `/neocortex:therapy` can tell a memory that reaches Claude only as its title from one that arrives
at its own cue. `ownMoment` false beside a mark the record shows means that mark can never fire, and the sitting names
it as such. A memory with a call mark also answers with `arrives`, how that call arrives in words: "is stopped once"
only when the memory is set to be read first and its tool is one whose call can change something, and beside the result
otherwise. The sitting reads `arrives` rather than judging from the tool's name, since NeoCortex alone knows which
calls stop. A
memory delivered `on-demand` is reachable this way, so choosing that delivery hides it from a start without losing it.
It also reports the memories that exist but could not be read, with how many and which of their stored text matches, so
a memory that did not load never looks like no match. Its `includeInactive` returns the expired, replaced and
overridden ones too, which the default search leaves out; use it to find what an `expires` date or a `supersedes` link
took out of context, before deciding whether to change it. It lists at most 50 matches a page: when more remain, the
answer's `nextOffset` is where the next page starts, and passing it back as `offset` reads on from there.

Because every word narrows, the server's instructions tell Claude to use your own words in any search. Only when that
finds too little does it swap one of them for a synonym or a broader word, and it tells you which.

How well that works is a number, not an opinion: `scripts/search-measure.ts` in the source repository asks a fixed set
of questions of a fixed store with no model in the loop, and prints recall per question and one figure, so a change to
search can be compared before and after. A question whose words do not all appear in any memory returns nothing today;
the fixture records that as the expected answer and names the story meant to change it, so the row reads `FLIPPED`
rather than silently passing when it does.

`list_labels` shows the topic labels in use, with how many memories carry each, the context labels of the places this
store knows with how many places carry each, and each repository's remote organisation and repository name. Reusing a
label from that list is better than inventing a near duplicate, because a label is what makes two memories findable
together.

Claude is told to delete a memory only when you ask; to have Claude Code ask you as well, keep `delete_memory` out of
the allow rule (see [Permissions](#permissions)). A deleted memory moves to the folder `deleted` in your memory folder,
under the same path, from where you can put it back by hand. When that folder already holds a deleted copy of the same
memory, the later one is `<id>.2.md`, then `<id>.3.md`; rename it to `<id>.md` when you put it back.

### Why a memory keeps misleading Claude: `/neocortex:therapy`

Type `/neocortex:therapy`, or ask Claude to go through your memories, and it sits down with you over every memory this
project sees. First it looks, then it shows one list, and only then does it treat anything.

**The list comes first, with nothing changed yet.** Each memory on it is named by title and short id with what is
wrong with it and the evidence for it, said as what the evidence suggests and never as a verdict, so you can disagree.
Three things it looks for: a summary that says other than the memory's `why`, a summary nobody can act on (a list of
keywords, no verb), and a memory you name yourself as outdated. A long list is grouped by what is wrong with each
memory, the largest group first, and it names ten of a group at a time.

**A memory that reaches you only as its title gets a moment of its own.** Some memories show at each session start as
nothing but their title, because the start had no room for their summary, and one with no cue of its own arrives
nowhere else. This sitting makes a group of them, says which line showed only its title and that it has no cue, and
offers each a moment: a call, a failure or a reply it then arrives at, counted against your recent sessions before you
answer, so a cue that met nothing is never the one recommended. Which cut memories have a cue is read from the same
list of what arrived at your start, which says it for every line it cut, so a crowded start names all of them and not
the first hundred. A memory that changed since the start (expired, replaced or overridden, deleted, or no longer
holding here) is not offered one, and a handoff is not either; where that cannot be told, the sitting says it cannot
tell rather than counting the memory as having no cue. A memory you corrected Claude about earlier in the conversation
is still this sitting's: it is not "did not arrive", it has no cue. Writing a moment leaves the title line on the start
until `/neocortex:dreamer` moves it off, so the memory arrives twice until then.

**One treatment at a time, and nothing changes without your answer.** For a memory whose words drifted, it offers a
rewording back to the intent; for one that did not land, a clearer wording with the same meaning; for one you call
outdated, a reframe that keeps the `why` and changes the conclusion. A rule gets its diagnosis and no proposed
wording: the rule's own words are yours to set, and Claude Code asks you to confirm the change it affects. Your answer
is for one memory at a time: pick one to have it diagnosed in full, say a memory is not a problem or that you are
unsure, give a wording of your own instead of Claude's, ask for "all the rest" in one reply, or ask for the next ten of
a group. A "not a problem" leaves that memory off this sitting's list, unchanged.

**What it read, and what it did not.** It judges a memory from its summary and `why`. A shown memory, and every rule,
is read in full, so its `body` is in front of you before you decide. It says how many memories it read. A store with
more than a hundred memories is read two pages at a time, and it tells you how many are left; the rest come on your
word.

**Nothing here is lost, and nothing is remembered as said.** A treatment keeps the memory's `why` and every earlier
wording, readable with `get_memory`, until you delete the memory; only a delete removes them. In this sitting you did
not correct Claude, so a yes to a wording Claude proposed writes that wording only: no words of yours are stored that
you did not say. When you give a wording of your own, that is what joins your words.

**A cue comes with how many calls it met.** Before you answer, every call, failure or reply cue in an offer is
counted against your own **recent sessions** of this project, and the offer says the number of calls or replies it met
and the sessions it met them in: "met 12 calls in 4 of the last 40 sessions of this place". It is a count of calls and
replies met, not of arrivals; it names the sessions actually counted, and says how many could not be read. A cue that
met nothing is said as such and never recommended. Where the sessions cannot be read — none kept on this machine, a log
NeoCortex cannot open, a shared transcript folder — the offer says it **could not count** the cue, and why, and never
that the cue fires. It reads the session logs and keeps none of them: no call, reply or error text, and no path, ever
reaches an answer. A user memory's cue is counted over this project's sessions only, and the offer says so.

**This sitting treats the words, and the memories that arrive nowhere but a title.** A memory that arrives too late,
or is ignored, is a different problem, and this command does not treat it yet; it says so and lists that memory's
wording fault if it has one. A memory whose arrival hurts is treated where you correct Claude, as the next paragraph
says. A rewording leaves where the memory arrives as it is. A reframe changes the conclusion or narrows where it
applies, and a narrowed condition is a real change in arrival: the memory then comes up at fewer places, and its offer
says where.

**At a correction, a memory whose arrival hurts is given a form that hurts less.** When you correct Claude, the check
names a memory whose arrival stopped a call in this conversation, or one you say disturbs your work, and it opens its
diagnosis with **arrives in a way that hurts**, in bold. A stop is treated at every correction, also one your
correction is not about and one that did what it was set to do: you are offered its forms, and keeping it as it is
stays your answer to give. Outside a correction, a remark that a memory disturbs your
work gets one line: a memory that hurts is treated when you correct Claude, and nothing is treated for it in a turn of
your own. The evidence
is yours: your own words, the refused call as Claude saw it (or, once it has left Claude's context, the tool and the
time the record kept), and how often and at which moments the memory arrived, with what the record could not read said
as such. The form offered takes the place of the moment that hurt, and each form says what it gives up before you
answer: a narrower cue (the tool and pattern or the phrases, as they are and as proposed, with which calls it still
meets and which it no longer does), taking back read first (the call stops no more and the cue stays, so it arrives
beside the result after the call ran; it gives up being read before the call, and it arrives as often as before),
a failure mark (it then arrives only when such a call fails, beside its error,
after the call has run), a reply mark (at the end of a reply that says its phrase, after the call), or its index line
(it then arrives only as its one line at each session start, its text only when looked up). Taking back read first is
offered only where there is a stop to end: a memory set to be read first with no check, whose cue is a call on a shell
or on a tool that can change something, which the correction check's words for that memory say as "is stopped once".
Where the memory's check is what stops the call, the offer is to narrow that check or to remove it (`check: null`) and
never to take back read first, which ends no stop there. A form the
memory already has is said as the moment kept, never as a second mark of that kind, and a memory with two or three marks
keeps the ones that did not hurt. A **rule** is offered another moment at which it still loads in full, or a narrower
condition, and never a wording; Claude Code asks you to confirm it with what it affects, and a mark or its index line
only when you ask for one, since the rule then stops being a rule.

**The new form fires at its next moment, not at once.** When the offer is written, the moment that hurt is gone in the
same write. **A stop ends sooner than a new mark fires:** taking back read first ends it at the very next matching call
that changes something, this turn included, in every agent. In the agent where it already stopped a call the memory has
arrived, so it arrives there again only as a memory that has already arrived has, below; in one that has not had it,
such as a subagent, the call runs without a stop and the memory arrives beside its result. A memory that has not
arrived at a call, failure, read or reply in this conversation yet — including one
whose moment hurt in an earlier session or in a subagent and that has not arrived here either — can arrive at the very
next matching call, failure or reply, this turn included, though a reply mark waits for your next message when NeoCortex
has already kept this turn going once. One that has already arrived here arrives again only after the next session
start, `/clear` or compaction, in a subagent that has not had it, or after a day in which NeoCortex brought nothing new
here; a resumed session is no such start; a reply mark that has checked at least one but fewer than three of Claude's
replies here brings the memory again at the next reply that says its words, as a new mark would. A new call mark on a
memory set to be read first that has not stopped a call here yet stops the next matching call that can change
something. A rule's new load moment holds from its next such moment. The offer and the end name both cases.

**A memory that cannot have hurt here is never named that way.** One that is on demand with no mark, whose condition
does not hold in this project, that expired or was replaced or overridden, a handoff, another project's, or one whose
record does not load is not named as arriving in a way that hurts; when you name it, Claude says why it does not arrive
here. A handoff is offered nothing, since the next handoff replaces it.

**At a correction, a memory that did not arrive is found and given a moment of its own.** When you correct Claude, the
correction check looks at what NeoCortex delivered before the mistake and at the memories of this project that bear on
what you corrected. A memory whose subject is exactly that, which did not arrive, is named as one that did not arrive
when it should, said as what the evidence suggests and never as a verdict, from three sides: your correcting words,
what reached Claude before the mistake (nothing, only its name in a warning, or only its title line cut short, and
when), and the mistake itself. Its diagnosis opens with that label, in bold, and says where the memory arrives today
in words: its delivery, the marks of its own, and the condition it applies at, worded the same way here and in the
write's own answer. It then offers a moment of its own for such a mistake — a call, failure or reply mark's
tool and pattern, a file rule, or a condition that takes this project in — and says what that moment does. A mark or
file rule comes before the mistake only as a call mark on a memory set to be read first, which stops a shell command or
another call that changes something once (never a write, an edit, a read or a skill), or as a file rule, which loads
before each write or edit of a matching file; a call, failure or reply mark otherwise brings the memory after the call,
the failure or the reply, so Claude can correct the mistake but not prevent it. A condition brings the memory by what
it carries: its index line from the next session start, `/clear` or compaction when it is delivered at index, and its
marks as above. Nothing changes until you answer. The
moment is added beside the one the memory already has, never in place of it, and the answer says both. A **rule** is
offered another moment too, but only at moments at which it still loads, and Claude Code asks you to confirm it with
what it affects.

**When the check could not read something, it says so rather than guessing.** If the record of what arrived cannot be
read, some of it is damaged, this conversation began with a `/clear`, NeoCortex was updated during this conversation so
its earlier notes cannot be read, or this project's labels or repository cannot be read, the answer names what could
not be checked and why, and never that no memory misfired or that none stopped a call. A memory you deleted since is
said to be deleted, never sent to repair its record or to look itself up; one that only reached Claude by name in a
warning is said so too. A memory whose timing was fine but whose words made Claude act wrongly is still treated here,
as before: the two dysfunctions are named apart, each with its own evidence and its own offer.

**Nothing changes without your answer.** A memory offered another moment is written only on your yes; a no changes
nothing and it is not offered again in this conversation. The write's own answer says what changed and where the
memory now arrives, naming the moment it had and the one it has now.

**At a correction it works beside your correction, not as this sitting.** Claude treats the memories that answer named
alone, with your correcting words as the evidence, and offers no list of the project and no ask to look it over. It
writes nothing there either until you answer. What changed with this version is what it can treat there: a memory that
did not arrive is given a moment, as the paragraph above says, and a memory whose words misfired is reworded as before.

The command is listed in the `/` menu. Claude can start it too, when you ask in words to go through your memories.

### Which memories were in play

Ask Claude "why did you do that?" or "which memories were in play?" and the tool's description tells it to call
`memories_in_play` (that it does so on such a question was not checked in a session), which names every
memory NeoCortex delivered into this conversation by then: each once, with the moment it last arrived (the session
start, a prompt, an edit, a read, a search, a call or a failed call), its time, whether it came in full, as its index
line or only named in a warning, and how many times. A memory changed since it arrived says so, so you do not judge
today's text as what Claude read; one deleted or no longer loading here says that too. After a compaction it names
apart the memories that arrived before it and are no longer in context in full; after a `/clear` it names only what
arrived since. A subagent's memories are its own. A memory whose index line the start cut to its title says so, and that
line ends with whether the memory has a moment of its own — a call, failure or reply that still brings it — or that this
cannot be told now, because the memory was deleted since or its record cannot be read; a memory that changed status
since says that instead, so a line that no longer arrives at the start is never offered as one that arrives nowhere
else. When the memory folder itself could not be read today, the answer says so in a sentence of its own, and only then
is every line's moment unknown rather than one memory's. It covers what NeoCortex delivered, not a memory Claude fetched
itself with `get_memory` or `search_memories`, and it says so.

Index part 1 names the conversation in a `Track record: conversation` line, which is what Claude passes. The notes
behind it are one file per session in `.neocortex/track` in your home folder, on this machine only, removed 24 hours
after their last write. Notes older than the 24 hours they are kept are no longer named, so a session you resume after a
long gap answers with the notes since it, never with the ones from before. A note holds the moment, the tool's name, the
time, whether the call it is about was stopped, and the memory ids: never a memory's, prompt's, call's or error's text,
and no file or folder path. When a note cannot be written, the delivery still arrives as before, Claude is told once, and
the answer names those deliveries as unknown rather than as no memory.

**After an update to NeoCortex, notes from before it are said to be unreadable, never counted as none.** A note's format
is in its file's name, and a record of the previous format cannot be read by this version. When one lies beside the
current session's record, the answer says that what arrived, and what a memory stopped, before the update cannot be
checked here, and checks what was noted since; it never says that nothing arrived or that no memory stopped a call. With
only the old record on disk the answer says the same, rather than that nothing was delivered. The old record is removed
once it has not been written for the 24 hours a record is kept, and only when its session has no current record written
within that period, so a conversation that runs on across the kept period does not lose it.

### Tidying your store: the Dreamer

The Dreamer looks for the memories that are worth cleaning up and proposes what to do with each, one proposal at a
time, for you to answer. It never changes a memory on its own: a proposal writes nothing until you accept it.

**Going through it: `/neocortex:dreamer`.** Type `/neocortex:dreamer`, or ask Claude to tidy your memories. It shows
what the Dreamer found in this place, then offers each proposal and each change of the recommended plan one at a time,
each with what it costs and where the memory still arrives afterwards, and changes a memory only on your answer for
it. Ask for "all the rest" and it shows every remaining offer with its cost first; your one answer then stands for
exactly those. A move or rewrite you decline is offered again the next time, since nothing records it.

**It looks on its own, at most once a week.** When the last run is more than 7 days old, the first prompt you send in a
session starts one run in the background, after the answer to that prompt is written, so nothing you see waits on it.
A run that failed or was interrupted is retried sooner: it does not cost you a week of waiting. Two sessions open at
once on one machine still make one run, and a session start is where a run never starts. The run stays inside a
budget of 5,000 ms of its own work; when that runs out it keeps the proposals it already made and records where it
stopped, so nothing is half-cleaned without a word.

**It reads only what the session can show you**: your `user` memories and those of the project the session runs in. A
memory of another project is never proposed on, because a proposal over text you cannot see is no proposal you could
answer.

What it proposes, without a model, from what it finds:

| Kind | What it found | What accepting it does |
| --- | --- | --- |
| `duplicate` | Two memories that load in the same place whose text is nearly identical | Keeps the newer text and makes it `supersedes` the older one, when the newer one loads everywhere and at every moment the older one did; a project copy of a user memory is retired instead, on that same condition. Two near-identical memories with different conditions or deliveries are listed but offered no clean-up |
| `expired` | A memory whose `expires` date has passed | Deletes the memory (it can be put back from the `deleted` folder) |
| `dead-link` | A `supersedes` or `overrides` id that no live memory has | Removes every such link from that memory |
| `repeat` | A project memory with nearly the same text in at least three places of yours (the other places counted, never named) | Makes it a `user` memory, which loads in every place unless it carries a condition; when a `user` memory already covers it, deletes this copy instead, and when one repeats it but does not cover it, neither is offered |
| `old-handoff` | A `handoff`-labelled memory that a later `Handoff: <name>` in the same scope replaced | Deletes the older handoff |

**Answering one.** `dream_proposals` lists the proposals that wait in this session, each showing the memories it is
about. `dream_decide` records your answer: `accept` writes the clean-up, `reject` and `keep-both` change nothing. A
write that would change which rules load needs `dream_decide_rule` instead, and Claude Code asks you before that call.
When the accept makes a rule load in more places, such as sharing a project rule with all your places, that one prompt
shows the rule's text as it will load.
A proposal whose memory changed, moved or was deleted since it was made is closed rather than applied, so nothing is
written on stale text.

**The report.** `dream_report` shows this place's cost at each moment, the moves that would bring an oversized start
under its budget, near duplicates, and what the last dream run did: when it started, whether it ended `ok`, `budget` or
`failed`, how many proposals it created, and which stage a budget stop stopped. Its plans keep every rewritten summary at
120 characters or more, never rewrite or move a handoff, and offer only a memory that still arrives at a call, a
failure or a reply of its own, so no move it recommends leaves a memory reachable only by `search_memories`; when no plan fits
within those bounds it says so rather than naming one, counts the index memories that reach Claude only at the start, and
says each needs a moment of its own before it can leave. It changes nothing.

What the Dreamer does not do yet: anything that needs a model, such as merged rewrites, contradictions or shortened
summaries, and proposing a condition for a repeat it promotes. A promote moves the memory as it is: a proposal says
whether it carries a condition and so loads only in some places, and shows that condition.

## Permissions

The server's tools are `save_memory`, `update_memory`, `get_memory`, `search_memories`, `list_labels`,
`set_context_labels`, `set_context_labels_rule`, its confirmed twin for a label change that starts or stops a rule here,
`delete_memory`, `save_rule`, `update_rule`, `delete_rule`, `import_auto_memory`,
`dream_report`, which shows how optimized NeoCortex is for this place and changes nothing -- and since the Dreamer
proposes on its own, at most once a week, on the first prompt of a session, it also shows that last run and where a time
budget stopped it -- `dream_proposals`, which
lists the Dreamer's proposals that wait in this session and changes nothing, `dream_decide`, which records the user's
answer to one of them -- reject and keep-both change no memory, accept writes the clean-up the proposal describes --
`dream_decide_rule`, its confirmed twin for an accept whose writes change which rules load, which carries the text such
a write makes load, `memories_in_play`, which names the memories NeoCortex delivered into this conversation and
changes nothing (see [Which memories were in play](#which-memories-were-in-play)), `correction_check`, which answers
when the user corrects Claude with the delivered memories that may have pointed it the other way and the evidence for
each, and changes nothing either: the user treats, sharpens, deletes or dismisses, and the answer says so, `count_cues`,
which says how often each call, failure or reply cue offered for one memory would have fired in this place's recent
sessions and keeps none of what it reads (see [Why a memory keeps misleading Claude](#why-a-memory-keeps-misleading-claude-neocortextherapy)),
and `hook_context`, which
is for the hooks, not for Claude. `import_auto_memory` previews the memories Claude Code's auto
memory kept for this project, or those of the folder `autoMemoryDirectory` names, and imports
the plan of a preview. In a permission rule
a tool of the plugin is `mcp__plugin_neocortex_neocortex__<tool>`, and `mcp__plugin_neocortex_neocortex__*` matches
all of them (<https://code.claude.com/docs/en/plugins/components>). To let Claude use them without a permission prompt,
add the rule to `permissions.allow` in `~/.claude/settings.json`, next to the rules already there:

```json
{
  "permissions": {
    "allow": ["mcp__plugin_neocortex_neocortex__*"]
  }
}
```

That includes `delete_memory`. To keep the prompt for a delete, list the other tools one by one instead, such as
`mcp__plugin_neocortex_neocortex__search_memories`.

It also includes `import_auto_memory`, so Claude Code does not prompt before an import writes; only the conversation
asks you, as the prompt tells Claude to. To be prompted before every call of it as well, add it to `permissions.ask`
next to that allow rule:

```json
{
  "permissions": {
    "allow": ["mcp__plugin_neocortex_neocortex__*"],
    "ask": ["mcp__plugin_neocortex_neocortex__import_auto_memory"]
  }
}
```

"Rules are evaluated in order: deny, then ask, then allow. The first match in that order determines the outcome", and
"a matching ask rule prompts even when a more specific allow rule also matches the same call"
(<https://code.claude.com/docs/en/permissions>). The rule names the tool, not its mode, so it prompts for the preview
too (not measured).

The allow rule does not cover `save_rule`, `update_rule`, `delete_rule`, `dream_decide_rule` and
`set_context_labels_rule`: they change which rules load, and Claude Code asks before every call of them. Such a call carries the text that will load, and each line of its `affects` names how many
characters a rule puts in front of Claude; how Claude Code shows a long argument in the prompt is not checked. "Allow
rules that match the tool don't skip the prompt either"
(<https://code.claude.com/docs/en/mcp>, Require approval for a specific tool). In `dontAsk` mode, and with
`--permission-prompt-tool`, Claude Code denies them. An application built on the Agent SDK is the exception: "The
Agent SDK's `canUseTool` callback does receive these calls and can approve them" (same page), so there the application
decides. A rule such an application approves is still named for 7 days in the index notices of every session start
where it loads that runs NeoCortex's hooks. NeoCortex's own tools refuse a call that would make a rule start or stop
loading unless a person confirms it in the client's prompt. That covers every call through the tools; it cannot cover
two sessions or machines writing at the same moment, a client that ignores the flag, or an edit of the memory files
that bypasses the tools.

## Known issues

These are open and will be fixed in a later version:

- A machine whose ssh config cannot be read, or that has no ssh, keeps a repository cloned through an SSH host alias
  under the alias's own key, so it sees only its own project memories for it; the session start names that in its
  Notices. What such a clone already holds under the alias's key comes back by the one-time `move-old-place-memories`
  command that the start of a clone with an old place prints: on a machine that resolves the alias to its real host,
  so that the same clone has that old place.
- Versions up to 0.4.0 left an empty folder in `.neocortex/locks` in your home folder for every memory folder they
  wrote to. They hold no memories; you can delete the empty ones.
- A memory moved three times within one load (a few milliseconds) can be missing from that one load's answer; the next
  load finds it.
- A session start that meets another session rewriting this place's record waits up to a quarter of a second for it;
  if the rewrite takes longer, that start shows the place without its context labels, as a first visit. The next start
  finds them.
- A load that meets a real second copy of one memory while one of its two records is being rewritten (an update by
  another session, or your sync tool) reports that copy at the next load, not at that one (#353).
- While another session moves a memory between scopes, moving that same memory can rarely be refused: "cannot move
  memory `<id>` to `<scope>`: it has another record in `<place>`; nothing was changed", and then it asks which record to
  keep. In this race both records are the same memory, so do not delete either; try the move again.
- When two machines change the same memory before your sync tool has carried the first change across, one change can
  be lost; see step 1 under [Install](#install).

## Update

Auto-update is off by default for this marketplace, as for every marketplace that is not one of Anthropic's own or
added from claude.ai (<https://code.claude.com/docs/en/plugins/install>). To update, in a shell:

```shell
claude plugin update neocortex@azurestacknerd
```

Or in a session, run `/plugin` and choose either of these (<https://code.claude.com/docs/en/plugins/install>):

- On the **Installed** tab, select `neocortex` and then **Update now**.
- On the **Marketplaces** tab, select `azurestacknerd` and then **Update marketplace**, which "refreshes the
  marketplace's listing, updates the plugins you installed from it".

The new version "loads in your next session, or after you run `/reload-plugins` in a running one"
(<https://code.claude.com/docs/en/plugins/cli-reference>). Your memories stay: they are in your memory folder, not in
the plugin. What each version changed is in [CHANGELOG.md](CHANGELOG.md).

From 0.5.0 on, a memory is written in format 2.0, which NeoCortex 0.4.32 and older cannot read. Update every machine
that shares your memory folder.

The first session after an update brings every memory still on an older format up to date, once, in the background,
and keeps a copy of each as it was in the folder `previous` inside your memory folder. A memory that is changed before
that, by Claude, by a Dreamer proposal you accept or by a move to another scope, keeps its copy first; when that copy
cannot be written, the change is refused with the reason and the memory stays as it was. To put a memory back, copy its
copy over it by hand; for a memory that was moved, copy it into the scope it left and remove the moved one. NeoCortex
never changes or removes a copy. Until every memory is up to date, each session start says how many still wait, on
screen and to Claude. A memory it cannot read stays as it was and is named at every session start until you repair or
remove it. After that, a machine still on 0.4.32 or older that shares the folder reads none of your memories and says
at its start that NeoCortex must be updated: update one machine first, let its first session finish (the start no
longer says that memories wait) and the folder sync, then the others.

## Remove

```shell
claude plugin uninstall neocortex@azurestacknerd
```

The uninstall "also deletes the plugin's stored options and secrets and its data directory"
(<https://code.claude.com/docs/en/plugins/cli-reference>), so `memory_folder` is forgotten and a later install needs
`--config` again. The memory folder and its memories stay (both measured with Claude Code 2.1.306).
`claude plugin marketplace remove azurestacknerd` then removes the marketplace too. To have Claude Code's auto memory
back, use the toggle in `/memory` or remove `"autoMemoryEnabled": false` from `~/.claude/settings.json`.
