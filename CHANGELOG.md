# Changelog

The sections up to 0.3.1 were written afterwards from the history.

## 1.2.4 - 2026-12-04

- A memory's check now says how its patterns are matched, in both READMEs and in the text Claude reads when it saves or
  updates a memory: capitals count, in the pattern, the `unless` and the tool name, so a check of `bash` stops no Bash
  call; and a pattern with no `*` matches only the whole text, so a field of the call's JSON written alone, such as
  `"run_in_background":true`, needs a `*` on each side (#546). How a check is judged is unchanged.

## 1.2.3 - 2026-12-04

- A release no longer stops at its test gate when the suite runs under load: the test that guards how fast a memory's
  check is judged now times only the check's own comparing, so a check that is slow in itself still fails it, while
  other tests running at the same moment no longer do (#547). Nothing changes for users of the plugin.

## 1.2.2 - 2026-12-04

- The documentation and the descriptions Claude reads when it saves a memory now say exactly what each kind of pattern
  is matched against, per tool: a call mark's and a failure mark's pattern (a command as written, the text a write
  writes, a file tool's path with every `\` written as `/`, any other tool's whole input as JSON text with `\` escaped
  as `\\`), a reply mark's phrases (one line of the reply, capitals ignored, backticks and `*` dropped from the reply)
  and a file rule's pattern (a file's path, or a search's own filter by its literal end, or its path when it has no
  filter). Each carries an example that is tested against the real matcher, and `count_cues` says its cues are matched
  as the marks are. Nothing about how a pattern is matched changed: a call mark on Read, Grep or Glob, or a failure mark
  on a file tool, Grep or Glob, saved with a Windows backslash path still fires at no call, and the text now says to
  write that path with `/`; a mark on a shell command keeps matching the command as written, backslashes included.

## 1.2.1 - 2026-12-03

- The documentation and the descriptions Claude reads for a memory's check now say exactly what its pattern is matched
  against: two texts of the call, each judged on its own, the text a call mark reads (a file tool's path with every `\`
  written as `/`) and the call's whole input as JSON text, compact and in Claude Code's own field order. They also say
  how `unless` works per text, with the way to make an `unless` on a field such as `run_in_background` count. Nothing
  about how a check behaves changed.

## 1.2.0 - 2026-12-03

- A memory can now carry a check: the calls that break its rule, as a tool and a pattern, with an optional `unless`
  pattern. Every call that breaks the rule is stopped before it runs, with the memory as the reason, each time it is
  made and not only the first time in a session, also a call that only reads. Making the same call again unchanged
  right after its stop, with no call run in between, lets it run. Calls that keep the rule run as before, and read
  first changes nothing on a memory with a check. Set it with `check` on `save_memory` or `update_memory`; a rule
  cannot carry one yet.

## 1.1.0 - 2026-12-03

- A memory with a reply mark now checks up to three of Claude's replies in one agent's context, the first check
  included, instead of only the first: a later reply that says its words again is checked again until those three are
  used. A compaction, `/clear` or more than a day idle starts the three afresh. In a conversation begun before the
  update, a memory NeoCortex 1.0.0 had already brought counts as one check made (#543).

## 1.0.0 - 2026-12-02

- The first stable release, after a feature freeze in which only bug fixes and release checks went in (0.16.5 to
  0.16.14). The memory file format, the tool names and the moments at which memories arrive are those of 0.16.14.
- Both READMEs now say that a memory moved between user and project scope on another machine of a synced memory folder
  can be missing here for a while, or stand here twice with a "keep one" notice until the sync tool has removed the old
  copy; wait for the sync tool instead of keeping one (#539).

## 0.16.14 - 2026-12-02

- Internal: before it writes a release, the release script now updates the previous release to this one, served on
  the releasing machine, with the same `claude plugin update` command users run, and refuses the release unless the
  plugin ends on the new commit, enabled, its memory server connected to the same memory folder, a memory the previous
  release saved still arriving, and its session-start hooks finishing without error (#535). Nothing a user of the
  plugin notices.

## 0.16.13 - 2026-12-02

- One repository now gets one place, also when you clone it through an SSH host alias (`git@github-work:...`) or a
  host a service documents for SSH (`ssh.github.com`, `altssh.gitlab.com`): NeoCortex asks `ssh -G` for the alias's
  real host, so its memories arrive in every clone of that repository. The new optional `NEOCORTEX_SSH_CONFIG` names
  the ssh config file to read; when ssh cannot answer, the clone keeps the alias's own place and the session start
  says so (#277).
- Memories and labels a clone already kept under that older place come back: every session start in such a clone
  says how many wait and prints the one-time `move-old-place-memories` command, which lists first and moves them,
  with their labels, deleted memories and kept older copies, under the repository's one place with `--apply` (#542).

## 0.16.12 - 2026-12-01

- An earlier wording of a memory now reads as it was written. `get_memory` showed every line break in an earlier why
  or body as U+FFFD, while the current why and body in the same answer kept theirs; an earlier title and summary keep
  the stand-in they were already shown through, since a line break in a one-line field could forge a line (#506).

## 0.16.11 - 2026-12-01

- A memory that another session moves between your project and your user scope no longer shows up as a second copy
  of itself in a session that loads at that moment, also when it moves there and back within that load. A real second
  copy is still reported; when one of its records is being rewritten while a load reads it, the next load reports it
  (#353).

## 0.16.10 - 2026-12-01

- A Dreamer accept that changes more rules than one confirmation can list is now shown and confirmed a page at a
  time, instead of being refused for ever with advice to split it (#448).
- When a Dreamer accept is refused because another machine's newer NeoCortex wrote a memory, it now tells you to
  update NeoCortex on this machine instead of repairing the record, and a refusal over a memory the proposal only
  counts in another project no longer names that memory (#450, #451).

## 0.16.9 - 2026-11-30

- Internal: the refusal live check now runs three cases by default, each in its own scratch store and session: 30
  memories pushed by the main session, one memory longer than Claude Code shows inline, and a push made by a subagent,
  judged on the refusal the subagent itself got; `--cases` picks a subset, and the run passes only when every case
  passes (#541). Nothing a user of the plugin notices.

## 0.16.8 - 2026-11-30

- Fixed: a stopped call's refusal now reaches Claude whole however long its memories are. Claude Code shows about 50,000
  characters of a refusal and cuts the middle of anything longer, so memories in the cut never reached Claude and the
  call made again ran without them. Within NeoCortex's own 40,000-character bound a refusal reads exactly as before,
  with every memory's whole text in it; past that every memory is still named with its rule, a memory whose whole text is
  not shown says `get_memory <id>` shows it, and the call made again still runs (#540).
- Internal: the refusal live check runs under your own home folder and login, and names how Claude Code cut a refusal
  when it did (#493); the therapy live check judges an offer against the skill's own rule text (#509). Nothing a user
  of the plugin notices.

## 0.16.7 - 2026-11-28

- Fixed: when a change to a memory's files is refused, the way out the refusal names now passes however Claude reads
  it, whether it keeps the rest of the condition as sent, keeps it as stored, or sends the files alone; where "leave the
  files as they are" would be refused under one of those readings, the refusal names another way that passes (#458).
- Fixed: the README names the memory format this version writes (`2.6`), and describes `get_memory`'s `ownMoment` and
  `arrives` answers and what a line of `memories_in_play` cut to its title says about that memory's own moment
  (#504, #521).
- Fixed: `/neocortex:therapy` no longer tells you a new moment for a memory comes before such a mistake; it says the
  moment as the cue it fires on and what happens at it, a failed call included: the memory arrives beside the error,
  after the call ran (#534).
- Internal: the race test and the release gate's check of the hook after a failed file tool now give the verdict the
  code earns (#522, #464); nothing a user notices.

## 0.16.6 - 2026-11-28

- Fixed: a memory saved straight into user scope, or a change to a memory already there, is now refused when its words
  name this place's organisation, repository or context label, as a move to user scope already was; the refusal names
  the kind of name, never the name, and says to save it in this project or word it without the name (#530). Any part of
  a multi-part name counts on its own, so a place labelled `mcp-server` refuses a memory that says "server". When this
  place's record cannot be read, the save, the move and a change that writes new words are refused too.
- Fixed: a move to user scope is now also refused while another session is rewriting this place's record, where it
  went through with the labels unchecked (#530).

## 0.16.5 - 2026-11-27

- Fixed: a memory that is moving between project and user scope on this machine no longer goes missing from a session
  that loads at that moment, in either direction (#538). A memory moved three times within one load can still be
  missing from that one load; the next load finds it.
- Fixed, in part: a load during such a move reports the moving memory as a second copy ("same id as a memory in another
  folder") less often; it can still happen rarely, and the README's known issues say what to do (#353).
- Fixed: the Dreamer no longer offers to retire one of two near-identical memories where the one that stays does not
  arrive, for example a general memory beside a copy that holds only for one label; an offer made before this fix that
  would do so is not carried out (#488).
- Fixed: a repository's or folder's context labels no longer go missing at a session start, or show a false first-visit
  notice, while another session rewrites them; and setting labels no longer answers that another session changed them
  when that session only filled in the organisation and repository (#393).

## 0.16.4 - 2026-11-27

- Fixed: when `/neocortex:therapy` gives a memory a new moment, it no longer tells you the memory will now arrive
  before the mistake. That held only for a call mark on a memory set to be read first, which stops a shell command or
  another call that changes something once, and for a rule's file patterns, which load before each matching write or
  edit. Any other call, failure or reply mark brings the memory after the call, the failure or the reply, so Claude
  can correct the mistake but not prevent it; the sitting's closing words and the README now say so.

## 0.16.3 - 2026-11-27

- Fixed: when a reply mark brings a memory at the end of a turn, Claude Code no longer prints that memory's full text
  between the reply and its repeated closing lines, so the reply you have to answer stays in view. The check now
  carries each memory as its index line (title, summary, scope, id), never its why or body, and the lead no longer
  says "a memory you saved". Claude checks the reply against that summary, so a rule a memory states only in its why
  or body is not checked at a reply: keep a memory's rule in its summary.
- Changed: `memories_in_play` and the correction check say a memory at a reply arrived "as its index line", where they
  said "in full".

## 0.16.2 - 2026-11-27

- Fixed: the Dreamer's recommended plan now keeps its promise. Make its changes as it states them, in the order it
  lists them, and your next session start shows every index summary, and the next report offers no further round.
  The plan used to price the start without its first part's track-record and corrections lines, without the order its
  own rewrites leave (each rewrite makes its memory the newest of its rank), and without room for the warning a failed
  one-time reset adds, so lines stayed cut after a plan was applied. Its rewrite sentence now states each length as
  the most a summary may keep and asks for the rewrites in the listed order; plans may name a few more changes than
  before.
- Fixed: the number of lines a session start says lost their summaries is now the number the Dreamer report gives for
  that start. They disagreed by a few lines on any start that keeps a track record. The one exception is a start that
  warns its one-time reset failed: that warning takes room the report cannot see.
- Changed: the notices that memories await the upgrade or were left behind in another project no longer take index
  room in the start's first part, where they pushed index lines out; they now come at the end of the start, in its
  third part. While one shows, a start can reach 25,843 characters instead of 25,000.

## 0.16.1 - 2026-11-26

- Fixed (live check only, no change to the plugin's behaviour): the therapy live check's stop path no longer fails a
  right answer as "denies that a call was stopped". It used to fail answers that say the record keeps no copy of the
  stopped call, or that carry a hedge on a line above the stop. A negation now counts as a denial only within one
  sentence on one line, and a missing copy of the stopped call counts only when that negation governs the copy itself.

## 0.16.0 - 2026-11-26

- Added: a memory whose stop bothers you can have "read first" taken back. The correction check and the therapy skill
  (at a correction and in the sitting) offer it beside the other forms, but only for a memory that is set to be read
  first and has a cue that can stop a call. Its cue stays, and at a call that changes something it then arrives beside
  the result instead of stopping the call. It arrives as often as before, and the offer says so. The stop ends at the
  very next matching call, this turn included. Asked for on a memory that stops no call, Claude says it ends no stop.
- Added: `get_memory` answers a memory that has a call mark with `arrives`, the same arrival words the correction check
  gives, so the therapy sitting reads the one rule on whether a memory stops a call.

## 0.15.2 - 2026-11-26

- Fixed: the therapy sitting, the correction check and the plugin README said a memory's new mark first fires only
  after the next session start, `/clear` or compaction, while a memory that has not yet arrived in this conversation
  can arrive at its very next matching call, failure or reply, this turn included. Each place now names both cases: a
  memory not yet here arrives at its next matching moment (a reply mark waits for your next message when NeoCortex has
  already kept this turn going once); a memory already here arrives again only after the next session start, `/clear`
  or compaction, in a subagent that has not had it, or after a day in which NeoCortex brought nothing new here, and a
  resume is no such start. A new call mark on a memory set to be read first that has not stopped a call here yet stops
  the next matching call that can change something. A condition offered as a moment now names only the moments the
  memory has (#524).

## 0.15.1 - 2026-11-26

- Fixed: a call or failure mark naming NeoCortex's own tools (such as `mcp__plugin_neocortex_neocortex__save_memory`)
  was stored and answered as if the memory would arrive at those calls, while no NeoCortex hook ever sees them. Such a
  mark is now refused at every save or change, whole when it names other tools beside them, with the own tools named
  and a way out that fits the call. A memory that already holds one keeps it, and every place that reads its moment
  back (its look-up, the cue count, the correction check, memories in play, the therapy sitting and the Dreamer) says
  it can never fire instead of counting it as 0 or as a moment of its own. A write whose arrival words do not change no
  longer says it changed when the memory arrives (#523).

## 0.15.0 - 2026-11-26

- Changed: a memory about a tool call now arrives beside the call's result, and the call runs, so your screen no longer
  shows a red hook error each time one of your memories is about a command, an Agent call or an MCP tool. A call that
  can change something is stopped once, so Claude reads the memory before it runs, only for a memory you set to be read
  first: tell Claude "this memory must be read before that call" and it sets `readFirst`; `readFirst: false` (or null on
  an update) takes the choice back. Memories saved before this release arrive beside until you set them. A call NeoCortex knows
  only reads is never stopped. The stored format rises to 2.6; an older NeoCortex keeps the new setting but still stops
  such calls as before (#528).

## 0.14.4 - 2026-11-25

- Fixed: moving a project memory to every project with `update_memory` or `update_rule` (scope user) carried a name of
  the place it came from (a context label, the organisation or the repository) into every project, while the Dreamer's
  promote refused the same memory. Such a move is now refused with the same check, and the refusal names the kind of
  name, never the name itself. Rewording does not clear it, since earlier wordings and kept words stay with the memory;
  to share the rule everywhere, Claude asks you before saving it as a new memory in user scope without those names.
  When this place's labels cannot be read, the move is refused too (#529).

## 0.14.3 - 2026-11-25

- Fixed: when a save was refused for a call mark or a reply mark, the refusal told Claude to send null to remove the
  mark, which a save does not accept, so Claude's next call failed too. A refusal now says to leave the mark out, and
  that null removes a stored mark only on an update (#515).
- Fixed: a memory whose reason (its why) named a customer, organisation or repository of the place it came from could
  still be promoted to every project, while the same name anywhere else in the memory stopped the promotion. The
  promotion check now reads the why as well (#503).

## 0.14.2 - 2026-11-25

- Fixed: `get_memory` on a memory rewritten many times, such as the session handoff, answered too much for Claude
  Code to show (164,506 characters for one handoff), because every earlier wording was listed with its whole body.
  Now `get_memory` and `update_memory` list the 10 newest earlier wordings, each with its number and its body as
  its length, and count the older ones; `get_memory` with `wording` set to a number shows that wording whole. Every
  earlier wording is still kept: only deleting the memory removes one (#527).

## 0.14.1 - 2026-11-25

- Fixed: when a memory arrives at Claude's reply (its reply mark) and Claude checks the reply against it, the turn now
  ends on the reply's own status line, open question and closing line, so they stay the last thing you see. Before,
  the check ended with one line of its own ("the reply already follows it") that pushed the reply out of view. When
  nothing needs correcting, the check adds no word of its own; a correction, or a memory that did not fit, comes
  first. A subagent hands its caller the whole report back instead of a check line (#526).

## 0.14.0 - 2026-11-25

- New: `/neocortex:therapy` now lists the memories that reached Claude at this session's start only as their title
  and arrive nowhere else (no call, failure or reply of their own), and offers each a moment of its own: a cue said
  in plain words, where the memory then arrives, and how often that cue met a call or reply in your earlier
  sessions. Nothing is written without your answer for that memory (#508).
- New: `memories_in_play` says, for each line the start cut to its title, whether that memory has a moment of its
  own, and `get_memory` answers `ownMoment`. `/neocortex:dreamer` points you to `/neocortex:therapy` for memories
  that need a moment before they can leave the start (#508).

## 0.13.0 - 2026-11-24

- New: when `/neocortex:therapy` offers a call, failure or reply cue for one of your memories, it now says how many
  calls or replies that cue met in your last 40 earlier sessions of this place, and in how many of them, before you
  answer, through the new read tool `count_cues`. A cue that met nothing is said as such and never recommended; where
  the sessions cannot be read, the offer says it could not count and why, never a 0. Nothing read from the session
  logs is kept. The count reads Claude Code's own session logs, whose format NeoCortex does not own: if that format
  changes, the offer says it could not count (#520).

## 0.12.1 - 2026-11-23

- Fixed: saving or changing a memory or rule with a failure mark that names no tool (empty or only spaces) was
  answered as a success while the mark was dropped, so the memory then arrived at no failed call. It is now refused:
  name the tool, or leave the mark out (#513).
- Fixed: when you correct Claude, a memory that reached Claude in this conversation and was deleted since is said to
  be deleted, instead of sending you to repair its record (#514).
- Fixed: when you correct Claude and the conversation's record has lost part of the conversation (after a `/clear`,
  past 24 hours, or when some of its notes could not be read or written), a suspected memory is no longer ruled out as
  "cannot have steered Claude": the check says it may have arrived in the part that was lost (#512).

## 0.12.0 - 2026-11-22

- Added: when you correct Claude, a memory whose arrival stopped a call in this conversation (also a stop your
  correction is not about), or that you say disturbs your work, is named **arrives in a way that hurts** with its
  evidence (the stopped call and when, how often and at which moments it arrived, your words) and offered a form
  that hurts less in place of the moment that hurt: a narrower cue, a failure mark, a reply mark or its index line,
  each with what it gives up. Keeping it as it is stays your answer; nothing changes without your answer; a rule is
  only offered moments at which it still loads in full, through Claude Code's confirmation (#510).
- Changed: a conversation's record keeps each call a memory stopped (record format 2), so a stop is named after a
  compaction too; a record written before the update is still read, never as "nothing arrived" (#510).
- Changed: the start's correction line says that a memory that gets in your way is treated when you correct Claude
  (#510).
- Changed: `correction_check` takes the memories you say disturb you (`disturbing`) and lists each memory's moments
  in this conversation beside its count (#510).

## 0.11.0 - 2026-11-22

- Added: when you correct Claude, it looks for a memory of this place about what you corrected that never reached it
  before the mistake, shows it with the evidence (your words, what did reach Claude, the mistake) and offers it a
  moment of its own that comes before such a mistake: a call, failure or reply mark, a file rule or a condition.
  Nothing changes without your answer; a rule is only offered moments at which it stays a rule, through Claude
  Code's confirmation (#502).
- Added: a write that changes when a memory arrives says where it arrived before and where it arrives now (#502).
- Changed: when the record of what arrived cannot tell, or NeoCortex is not connected, Claude says what it could
  not check and never that no memory could have stopped the mistake (#502).

## 0.10.0 - 2026-11-21

- Added: `/neocortex:therapy`, one command (or the same ask in words) that goes through every memory this place
  sees. Before anything changes it lists the memories whose words mislead Claude or do not land, each with the
  evidence for it, grouped by problem when more than about ten show one; you pick what to work on, and each memory
  changes only on your answer for it. A rule is named with its evidence and offered no wording. When a memory
  arrives (never, too late, or ignored) is not treated by the command yet (#500).
- Added: `search_memories` takes an `offset` and answers `nextOffset`, so a sitting reads on past 50 memories
  (#500).
- Changed: the plugin README describes therapy at a correction and in the command, and the trail of earlier
  wordings a treated memory keeps (#505).

## 0.9.0 - 2026-11-20

- Added: therapy at a correction. When you correct Claude and the correction check suspects a memory, Claude now
  diagnoses it before asking anything: whether its words misled it (they say other than its reason, its intent no
  longer holds, or they do not land), with the evidence beside it. It then offers to reword or reframe it with you,
  and nothing changes without your answer for that memory. A rule (a memory that loads in full, or is enforced) is
  named with its evidence and offered no wording: you change it on your own ask (#474).
- Added: a memory keeps every earlier wording. After a rewording, `get_memory` shows each earlier title, summary,
  reason and body with when it changed, and the update says the earlier wording stays readable until the memory is
  deleted. Memory format 2.5 (#474).

## 0.8.0 - 2026-11-20

- Added: `/neocortex:dreamer`, one command that goes through what the Dreamer found with you: each proposal and each
  change of the recommended plan one at a time, each with what it costs and where the memory still arrives, and no
  memory changes without your answer for it. Say "all the rest" and it lists every remaining change before writing
  any. Claude may also start it itself when a session start says the start is crowded or a proposal waits.
  `dream_proposals` now names what accepting each proposal does and the memories it touches, and every move and
  rewrite `dream_report` offers carries the revision it was priced on, so a change is refused once that memory
  changed (#473).
- Fixed: on macOS a save could fail with "could not read or write its store (EINVAL)" when it met another write
  finishing, such as the sweep a session runs at its start (#499).

## 0.7.0 - 2026-11-19

- Added: `/neocortex:status`, one command that says which part of NeoCortex is broken and what to do next. It
  works whether or not this session's NeoCortex server is connected: it says whether the server is connected,
  whether NeoCortex starts on the memory folder the plugin is set to, what it reads there or why it does not, and
  the one step to take first, then where to reconnect in `/mcp`. Claude may also start it itself when you ask why
  NeoCortex does not work or when NeoCortex is unavailable. It changes none of your memories. The plugin now ships
  a `skills/` folder (#392).

## 0.6.0 - 2026-11-19

- Added: a memory can be marked with the words of a situation in Claude's own replies ("the tests pass",
  "ready to release"). When the reply that ends Claude's turn says one of those phrasings, the memory arrives in
  full at the end of that turn and Claude checks the reply against it before you answer; a subagent gets it
  before it hands back its report. NeoCortex keeps a turn going at most once per message you send, each memory
  arrives once per context, and when NeoCortex cannot check a reply you see one line and the turn ends. The
  memory report counts a reply mark as a moment of its own. New end-of-turn hooks (Stop, SubagentStop); record
  format 2.4, which an older NeoCortex keeps but does not use (#485).
- Changed: a conversation's record of the memories it already had now counts as empty once it is more than a
  day old, so after a day idle every memory arrives once more instead of depending on other sessions (#485).

## 0.5.26 - 2026-11-17

- Fixed: a memory that did not fit a full hook was named once and then never came back in that context. It now
  arrives in full at its next matching call, failed call, read or search in the same context, until it has
  arrived once; when several each fit only alone, each moment brings the next. A memory too large to fit even
  alone is still named once. A call NeoCortex stops now carries every memory about it in the one refusal, so
  nothing about a stopped call is left out and the call made again runs (#492).

## 0.5.25 - 2026-11-17

- Changed: a memory about a call that only reads now arrives beside that call instead of stopping it. A shell or
  PowerShell command NeoCortex knows only reads (a listing, a file shown, a search, a status, joined or with its
  output sent nowhere), an MCP tool whose name says it reads, and a web search run at once, with the memory beside
  their result and no refused call in the session. Every other call a memory is about (a push, a delete, a release,
  a write to an outside system, or one NeoCortex cannot tell only reads) is still stopped once with the memory
  shown first, as before. Each command's options are checked against a list of reading options, so a writing
  option stops the call; no stored memory needs changing (#491).

## 0.5.24 - 2026-11-17

- Fixed: dream_report no longer recommends moving a memory off the start when it would then reach Claude only by
  search. The move list and every plan offer only memories that still arrive at a call or a failure of their own;
  a plan may still shorten the others. The report counts the index memories that reach Claude only at the start,
  if any, and says each needs a moment of its own (a call or failure mark, or a file rule) before it can leave.
  When no plan fits, the report says so; when one does, the move list points to it instead of advising a delete,
  and a plan that needs more than 20 shortened summaries is still found (#476).

## 0.5.23 - 2026-11-16

- Added: when you correct Claude, or ask afterwards whether a memory made it do what you corrected, Claude checks
  the memories NeoCortex delivered into the conversation with the new correction_check tool. Its reply names a
  memory that may have pointed it the other way, with your words as Claude quoted them, the rule, and when and how
  the memory arrived, and asks whether to sharpen it, delete it or dismiss the flag. When the check cannot be made
  (no notes, notes past the 24 hours they are kept, notes that cannot be read) the reply says so, never that no
  memory pointed the other way. A word that looks like a secret is never shown back, and nothing of the correction
  is kept after the reply.

## 0.5.22 - 2026-11-15

- Fixed: the plans dream_report recommends for a crowded start can now be applied as they stand. No plan cuts a
  summary below 120 characters or rewrites one that is already that short; no plan rewrites or moves a handoff, and
  the list of memories that may move never names one; memories that still arrive at a call or a failure of their
  own are offered to move first, and each move says where it still arrives. A plan whose rewrites buy no move is no
  longer named. When no plan fits, the report says why and advises only what can help: deleting or shortening a
  high or enforced line with its own tool, then calling dream_report again.

## 0.5.21 - 2026-11-15

- Fixed: a memory about a skill now arrives beside the skill's own text when Claude loads it, instead of refusing
  the first load in every session. Since 0.5.17 that refusal showed as a red "PreToolUse:Skill hook error" before
  the skill ran on the second try. Loading a skill changes nothing that cannot be taken back, so it is answered like
  a write, a read or a search; a shell command, an MCP tool, an agent spawn or a web fetch is still refused once.

## 0.5.20 - 2026-11-15

- Fixed: a memory about a call now arrives when the command or the text being written holds `${`, such as a shell
  variable (`${HOME}`) or a template literal. Since 0.5.17 such a call got "no memory was judged at this call"
  instead, and ran without its memory. The same holds for a failing command, and for a file path or search pattern
  holding `${` (`templates/${name}.bicep`), which were read as naming no file.

## 0.5.19 - 2026-11-15

- New: a memory saved from something you said keeps your own words beside the rule Claude wrote. Right after the
  save, Claude shows you the rule beside your words, so you can catch a misreading at the moment it is saved;
  `get_memory` and the answers of `save_memory` and `update_memory` show them too, marked as your words as Claude
  quoted them. A correction adds its new words to the ones already kept.
- New: when the rule rests on Claude's reading of what you meant (who acts, which roles or things, where it applies,
  what a short "yes" decided), the save is refused once so Claude asks you one short question first, and your answer
  is kept with your words. Nobody to ask (a subagent, a run without you): the memory is saved as Claude read it.
- New: your words are refused rather than kept when they hold what looks like a token or a password, or when one
  memory would hold more than 2,000 characters of them.
- Changed: memory files are written as format 2.3. A machine still on 0.5.18 or another 2.x version reads them and
  keeps your words, but does not show them.

## 0.5.18 - 2026-11-14

- New: ask Claude "which memories were in play?" and the new tool `memories_in_play` names every memory NeoCortex
  delivered into this conversation so far, each with the moment it last arrived (the session start, a prompt, an edit,
  a read, a search, a call or a failed call), its time and whether it came in full or as its index line. A memory
  changed or deleted since it arrived says so. After a compaction it names apart what arrived before it; after a
  `/clear` it names only what arrived since. A subagent's memories are its own. It covers what NeoCortex delivered,
  not memories Claude fetched itself, and says so.
- New: index part 1 carries a `Track record: conversation` line, the id Claude passes to the tool.
- New: the notes behind it are one file per session in `.neocortex/track` in your home folder, on this machine only,
  removed 24 hours after their last write. A note holds the moment, the tool's name, the time and the memory ids:
  never a memory's, prompt's, call's or error's text, and no file or folder path. A note that cannot be written never
  costs a delivery.
- Changed: a clone install needs its prompt and `SubagentStart` hook entries to pass the session and agent; the
  plugin's own hooks.json has them, and `node scripts/update-clone-hooks.ts` lists them.

## 0.5.17 - 2026-11-14

- New: mark a memory about a call's own input, such as `callInput: {tool: 'Bash', pattern: 'git push*'}`, and it
  arrives in full at the first call that input is about, once per agent and again after a compaction or `/clear`. A
  call that cannot be taken back (a shell command, an MCP tool, an agent spawn, a web fetch) is refused once with the
  memory as the reason, before it runs, and the same call then runs; a write, an edit, a read or a search gets the
  memory beside its result, so Claude can correct the file. The pattern judges the call's own input only: a command,
  a write's content, an edit's new text, a path, or any other tool's whole input. Nothing of a call's own input is
  stored, logged or echoed. A mark on a rule is refused for now.
- Changed: marked memories are format 2.2. A machine on 0.5.16 reads every memory as before and never brings or
  refuses anything because of the new mark.
- Changed: a clone install needs six new `PreToolUse` entries to answer a call (four inside the existing edit, read,
  Grep and Glob groups, a `NotebookEdit` group and one broad group); the plugin's own hooks.json has them, and
  `node scripts/update-clone-hooks.ts` lists them.

## 0.5.16 - 2026-11-13

- New: mark a memory about a failure, such as `failure: {tool: 'Bash', pattern: 'npm test*'}`, and it arrives in full
  when a tool call fails that way: beside the tool's own error, once per agent, and again after a compaction or
  `/clear`. It is matched on the failed call's own input (a shell's command, a file tool's path), never on the
  error's text, and a call you interrupted brings nothing. The mark shows in `get_memory`, a search and a refusal,
  not on the start's index line, and the memory keeps every moment it had. A mark on a rule is refused for now.
- Changed: marked memories are format 2.1. Once a machine on this version has started on a store, every memory there
  reads as 2.1; a machine on an earlier 0.5 version reads them all as before and shows one start line suggesting an
  update.
- Changed: a clone install needs the two new `PostToolUseFailure` entries to answer a failure; the plugin's own
  hooks.json has them, and `node scripts/update-clone-hooks.ts` lists them.

## 0.5.15 - 2026-11-12

- Changed: NeoCortex's hooks no longer read every memory at each Read, Grep, Glob, edit, prompt and subagent start;
  they read only the memories that changed since the hook before. With hundreds of memories a read now answers almost
  as fast as with one: on a 300-memory store a read went from about 76 ms to about 4 ms, and ten reads at once from
  about 710 ms to about 10 ms (measured on one Windows machine). A memory saved, changed or deleted in another session,
  on another machine or by hand still arrives, or stops arriving, at the next call. A session start and NeoCortex's
  tools read every memory as before.

## 0.5.14 - 2026-11-12

- Fixed: when `dream_report` offers to rewrite summaries so the start index fits its budget, it now says how long
  those summaries are today and how much of each remains, such as "rewrite 19 summaries of 280 to 299 characters so
  that 5 to 6 characters of each remain". Before, it said "to at most the length named", and the only number it gave
  per memory was the length of the whole index line, so a plan could leave a summary of one character without
  saying so. Each rewrite in the answer now carries `summaryLength` with both lengths, and the old `line` number
  is gone. Which plans are offered, and their order, do not change.

## 0.5.13 - 2026-11-12

- New: ask Claude to record that in places labelled contoso a memory takes a general rule's place, such as one
  customer's definition of done. Claude saves it as an exception of that rule with the label; the question you
  confirm says the rule stops loading here and in other places labelled contoso, and once you confirm, the rule
  still arrives everywhere else. Giving an exception you already have a label, and changing the labels of a place
  where such an exception applies, ask first in the same way and name the rule.
- Changed: a rule takes at most 20 exceptions with labels. A 21st is refused, naming the 20 and how many to delete
  first. Exceptions already in your store stay as they are, and every change that adds none is still accepted.
- Changed: the refusal for a memory that replaces another now speaks of file patterns only, which are still not
  possible there; a label is no longer refused.
- If several machines share your memory folder, update each one: 0.5.12 refuses to save an exception with a label
  and to give one to an exception you have.

## 0.5.12 - 2026-11-11

- Fixed: an exception with a label, such as one for places labelled contoso, no longer hides the memory it replaces
  in a repo or folder whose labels nobody has set yet, so the general memory arrives there. Until now such a place
  counted as carrying every label, and a contoso exception hid the general memory in every place you had not labelled.
- Changed: a rule question names a place not labelled yet on a line of its own, `in other places (labels not set)` or
  `in other places (in a repo; labels not set)`, for a rule whose own condition names a label, so a change that moves
  what loads there asks you first.
- If several machines share your memory folder, update each one: 0.5.11 still hides the general memory in places not
  labelled yet, and saves a change that moves what loads there without asking.

## 0.5.11 - 2026-11-09

- New: change which files a rule is about, give a pattern to a memory you already have, or drop its patterns, without
  deleting it. Ask Claude; the question you confirm names the files before and after and where the memory now arrives,
  such as `(at other files)` or `(at its files only, no longer at every edit)`. The memory keeps its id and the
  exceptions that name it. A pattern for the files in a folder at any depth, such as `**/infra/*.bicep`, works too; a
  folder from a repository's root and a project memory's patterns are refused, for now.
- Changed: the question for a rule that loads nowhere, such as one whose end date has passed, now says "changed; it
  does not load"; a rule moved between edits of its files and another moment says where it now arrives, such as
  `(now at the startup moment, no longer at its files)`.
- Fixed: a refused save or change of a memory with file patterns now names a call that passes whenever one exists,
  such as "this call passes with its files removed", also when the call was wrong in several parts at once.
- If several machines share your memory folder, update each one: 0.5.9 and 0.5.10 bring a rule whose files were
  changed elsewhere at its new files but refuse such a change themselves, and 0.5.8 brings every file rule at every
  edit, with a warning.

## 0.5.10 - 2026-11-09

- Changed: the README's sections on when and where a memory loads are rewritten as short paragraphs and lists, with
  rules for one kind of file, refused changes and using one store from several machines each in a section of their
  own. They now also say that a rule for a kind of file arrives once at the first read or search of such a file, as
  it does since 0.5.9. NeoCortex itself does not change.

## 0.5.9 - 2026-11-09

- New: a rule about one kind of file, such as how you write Bicep files, arrives when Claude writes, edits, reads or
  searches such a file, wherever it lies, also in a subagent, and at no other edit, read or search. At a write or an
  edit it arrives every time; at a read or a search once per conversation and once in each subagent, and again after a
  compaction or `/clear`. Ask Claude to remember it: Claude proposes the pattern, such as `**/*.bicep`, and you confirm
  it like any rule. The confirmation names the rule's files, and a new rule that would leave another one without room
  at the edit of some file names that one.
- A search filtered only by a language type brings the rule when the type is the file's extension, such as `ts` or
  `py`; for a type such as `ps`, `csharp` or `rust` the rule arrives at the first read of such a file instead.
- For now, a pattern that names a folder, a file pattern on a project memory or on an exception, and a change of a
  saved rule's pattern are refused, with the reason.
- Changed: Read, Grep and Glob now call NeoCortex's hook as well; each call takes about as long as the edit hook
  already does.
- If you run NeoCortex from a clone, the plugin needs nothing, but your `settings.json` does. Run
  `node "<clone>/scripts/update-clone-hooks.ts"` and then again with `--apply`: it gives the edit entry its new inputs,
  the file, the session and the agent. It never adds a hook, so it lists the three new `PreToolUse` groups for `Read`,
  `Grep` and `Glob` with the JSON to paste, which README.md shows as well. Until the edit entry is changed, every rule
  for a kind of file arrives at every edit with a warning that names them; until the read groups are added, such a
  rule arrives at writes and edits only.
- If several machines share your memory folder, update each one: a machine still on 0.5.8 refuses to save a rule for a
  kind of file, and delivers one saved elsewhere at every edit, with a warning, and at no read.

## 0.5.8 - 2026-11-08

- New: you can have Claude record that inside repos a memory replaces a general rule, as an exception that applies
  only inside a repo. Saving or changing one asks you first, as any change to which rules load does; once confirmed,
  the rule no longer arrives in any repo, at any moment, and still arrives in folders outside one. A label or a file
  pattern on such an exception is still refused, with the reason.
- New: reading a memory that does not apply where you are says why, for example "not here: needs a repo", and the
  answer to saving or changing an exception names the memories it replaces.
- Changed: when a memory cannot be read, such as a broken file or one written by a newer NeoCortex, a change to an
  exception of it is refused, with the reason, whenever it would change where that memory is hidden: here, in a repo
  or folder elsewhere, or in another project. Before, some of those changes went through without a word.
- If several machines share your memory folder, update each one: a machine still on 0.5.7 cannot save or change such
  an exception and lets through the changes above that 0.5.8 refuses, and one on 0.4.x reads no memory of the current
  format, so it still delivers the rule in repos.

## 0.5.7 - 2026-11-08

- Changed: a change to a memory that is not yet on the current format now first keeps a copy of the file exactly as it
  was, under `previous/` in your memory folder, as the upgrade of 0.5.6 does. That covers a memory the upgrade has not
  reached yet, one it left behind, and one that came back on the old format later, such as a memory restored by hand
  or saved on a machine that was not updated. It holds for a change by Claude, a move to another scope, an accepted
  Dreamer proposal, the auto memory import and `move-folder-memories`, and one copy per memory is kept: a later change
  keeps no second one. When that copy cannot be written, the change is refused with the reason and the memory stays
  as it was.
- New: while memories still wait to be brought up to date, the session start says how many, in Claude's context and
  as one line on screen; a subagent's start and the refresh prompt say it too, until none wait. A memory the upgrade
  could not bring up to date, such as a file you need to repair by hand, counts there in any project until you repair
  or remove it.

## 0.5.6 - 2026-11-08

- Changed: NeoCortex now brings every memory saved by an earlier version up to the current format by itself, once, in
  the background of the first session after you update: your user memories and those of every project, not only the
  one you are in. Before it rewrites a memory it keeps a copy of the file exactly as it was, under `previous/` in your
  memory folder, which you can copy back by hand; NeoCortex never changes or removes those copies. A memory reads,
  shows and loads exactly as before: its text, dates, labels, links, end date and condition are kept, and no rule asks
  for a confirmation or shows as changed. A `format.json` in your memory folder records that the upgrade finished.
- A memory NeoCortex cannot bring up to date, such as a file with a typo in its frontmatter, stays exactly as it is.
  Session starts name it with the reason until you repair or remove it by hand; the next session then brings it up to
  date.
- Update every machine that shares your memory folder, one at a time: update one, let its first session finish the
  upgrade and the folder sync, then update the others. After the upgrade, a machine on NeoCortex 0.4.32 or older can
  read none of your memories: it says they were written by a newer NeoCortex. Update it.
- Once, at this upgrade, the Dreamer asks again about clean-ups you already answered for the memories it brought up to
  date: a proposal still waiting is withdrawn and proposed again at its next run, one you rejected or kept both on is
  asked once more, and one you accepted that was not yet applied is closed with its reason and writes nothing. Accept
  it again if you still want it.

## 0.5.5 - 2026-11-08

- Fixed: a Dreamer proposal you accepted no longer stays unfinished for good when one of its memories changed, moved
  or was deleted before the accept could be applied. The list of proposals now shows it as closed, with its reason:
  what changed, and what of the accept was written and what was not. Accepting it again gives the same reason and
  writes nothing, and a later proposal over the same memories takes its place. An accept refused for something you
  can clear, such as the rule confirmation or a record to repair, still finishes with the same accept, and one whose
  changes have all landed is marked applied.
- Using one memory folder from several machines? Update NeoCortex on each: a machine still on 0.5.4 keeps listing
  such a proposal as unfinished.

## 0.5.4 - 2026-11-07

- Fixed: accepting the Dreamer's proposal to share one of your project rules with your other places no longer loops on
  a refusal. One prompt shows the rule's text and where it starts loading; confirmed, the rule loads there from the
  next prompt. Such a proposal you accepted on an earlier version, and that never applied, finishes with the same
  accept as long as the rule has not changed since.
- Using one memory folder from several machines? Update NeoCortex on each: a machine still on 0.5.3 keeps refusing
  such an accept.

## 0.5.3 - 2026-11-07

- Changed: the condition of an existing rule can be narrowed, widened or removed in one change you confirm, such as
  moving one customer's rule to another customer's label, or letting it apply everywhere again; the rule keeps its
  id, so the exceptions that name it keep holding. Before, that took three confirmed steps. A rule that is itself an
  exception to another memory still cannot have its condition changed.
- Changed: every question about a rule names, by their labels, the places where it starts or stops loading, such as
  `in other places (labels contoso)`. When none of your memories has a condition, the questions read as before.
- Using one memory folder from several machines? Update NeoCortex on each: a machine still on 0.5.2 refuses a change
  of a rule's condition and asks its questions without labels.

## 0.5.2 - 2026-11-07

- Added: a rule can apply only in places with a context label, such as one customer's rules in the places labelled for
  that customer. Ask Claude to give a rule a label and confirm it as any rule change; the rule then arrives at the
  session start, at every prompt, at a short question, at every edit and in every subagent only in places with that
  label. A place nobody has labelled yet hides nothing, so such a rule arrives there until the place is labelled.
  Claude proposes a label for a rule that belongs to one kind of place, and you confirm it. An existing rule gets a
  label in three steps, each confirmed: make it a note, give the note the label, and make it a rule again; it keeps
  its id.
- Changed: a change of a place's labels that would make a rule start or stop loading there now asks you first and
  names the rules (the first ones and the number of the others when there are many); without your yes, the labels stay
  as they were. A place's first labels still take effect at once. While a memory in your user scope or this project
  cannot be read, a change of a place's labels is refused, naming that memory.
- Using one memory folder from several machines? Update NeoCortex on each: a machine still on 0.5.1 changes a place's
  labels without asking, also when that starts or stops a labelled rule.

## 0.5.1 - 2026-11-07

- Added: a rule can apply only inside a git repository. Ask Claude to keep a rule, such as a definition of done, to
  sessions inside a repo, and it arrives at the session start, at every prompt, at a short question, at every edit and
  in every subagent only there, never in a folder outside one. Claude proposes this condition itself for a rule that
  only makes sense in code work, and you confirm it as any rule change. A rule still takes no labels and no file
  condition. An existing rule gets the condition in three steps, each confirmed: make it a note, give the note the
  condition, and make it a rule again; it keeps its id.
- Using one memory folder from several machines? Update NeoCortex on each: a machine still on 0.5.0 delivers a rule
  that applies only inside a repo in folders too, at its prompts, edits and subagents.

## 0.5.0 - 2026-11-07

- Added: a memory can say where it applies. Ask Claude to keep a memory to places with a given context label, such as
  "only for places labelled contoso", or to sessions inside a git repository, and it stores that as the memory's
  condition. The memory then loads at a session start, a subagent's start and a refresh only where its condition holds,
  with the condition on its index line. `search_memories` still finds it everywhere and says what it would need, such as
  "not here: needs label contoso". A place whose labels nobody has set yet hides nothing, so such a memory shows there
  until the place is labelled. Every later change keeps the condition unless you ask Claude to remove it, and a label
  change made in another session counts at the next answer here.
- A condition is refused, with the reason and with nothing written, on a rule, on a memory that overrides another, and
  as a file condition, none of which is possible yet, and on a project memory, which already applies only in its own
  project. `save_memory`, `save_rule`, `update_memory` and `update_rule` now also refuse a field they do not know,
  instead of dropping it while the answer read as a success.
- Changed: any memory may now override another, not only a project memory a user one, and the memory it overrides stops
  loading only where both apply. An override is still refused for an enforced memory, and now also for one that is more
  specific than the override: there, change that memory itself.
- Changed: memories are now written in format 2.0. NeoCortex 0.4.32 and older cannot read a memory this version saved
  or changed: they say it was written by a newer NeoCortex and leave it alone, and their session start leaves it out.
  Update every machine that shares your memory folder.

## 0.4.32 - 2026-11-05

- Fixed: a shared memory proposed for all your projects could show a second copy from the project you were in, as though
  both would be shared, while only one of them was. It also counted that copy as another project. It now shows your one
  copy and one from each other project, and counts only those.

## 0.4.31 - 2026-11-05

- Each place now records its remote's organisation and repository, learned on your next visit, so a run in one project
  can tell whether a memory belongs to one customer or to all of them. Nothing is added to a place whose labels you have
  not set yet, so the first-visit reminder still appears.
- The Dreamer now proposes a memory that repeats in three or more of your projects to be shared with all of them, once
  per project, moving one copy to user scope and leaving your wording alone. Two things it will not do: it never shares
  a repeat whose projects share a context label or belong to one customer (that waits for a later release), and it
  never shares text that names one of those organisations, repositories or labels. A copy that only repeats the same
  rule in other words is left alone rather than rewritten.
- Fixed: the proposal format is no longer pinned when a record is read. Before this, raising the format would have made
  every proposal and answer that was already stored read as invalid instead of as an older version.

## 0.4.30 - 2026-11-04

- Claude now searches your memories with your own words. A search finds only memories that hold every word in it, so
  a word Claude added on its own could hide the very memory you meant. Only when your words find too little does Claude
  swap one of them for a synonym or a broader word, and it tells you which.

## 0.4.29 - 2026-11-03

- Fixed: with the memory folder on a drive that has no hard links (FAT or exFAT, and some network shares), the Dreamer
  could not store a single proposal and no proposal could be answered: every run ended as failed and started again in
  the next session. Proposals, answers and applies are now written another way there, which still keeps each record
  whole and still refuses one that is already there. On such a drive, two machines that answer the same proposal at the
  same moment can overwrite each other's answer; on a drive with hard links nothing changes.
- Fixed: a file held open for a moment by a virus scanner or a sync client no longer turns a stored proposal or answer
  into an error, after which asking again said it was answered already, and no longer starts a Dreamer run that was
  not due.

## 0.4.28 - 2026-11-03

- Fixed: a memory you deleted in one project could come back through another project's import of Claude Code's
  shared auto memory. When the folder `autoMemoryDirectory` names, or the pinned folder, held the same text, the import
  offered it into user scope, where it then loaded in every project. The import of the shared folders now reads every
  project's import record and keeps out what any of them imported before, whether or not that memory is still there.
  Those memories are listed apart as `suppressed`, each with the project whose record lists it and where that record
  is, and the answer says how to have one anyway: save its text yourself, or remove its line from that import record.
  This place's own auto memory folder still imports into this project as before.
- When another project's import record cannot be read, or its folder cannot be listed, only the import of the shared
  folders waits until that is repaired; this place's own folder still imports, and the answer says so. A record written
  by a newer NeoCortex asks you to update NeoCortex on this machine.

## 0.4.27 - 2026-11-03

- Fixed: `dream_decide_rule`, which applies a Dreamer proposal that changes a rule, now takes `accept` only. A `reject` or
  `keep-both` through it asked you to confirm a rule change that then could not happen; those two answers change no
  memory and belong to `dream_decide`, which asks you nothing.
- The README's description of the Dreamer is now what a user needs: when a run starts, what it reads, the four kinds it
  proposes with what accepting each one does, and what it does not do yet. Nothing about the plugin points at the
  source repository any more.

## 0.4.26 - 2026-11-03

- The Dreamer now proposes on its own, at most once a week: on the first prompt of a session, when its last run is more
  than 7 days old -- or sooner, after a run that failed or was interrupted, since those are never waited out -- the
  server starts one run in the background after the answer to that prompt is composed, so the hook never waits on it.
  The run reads this session's own memories, makes the deterministic proposals for near-identical duplicates, expired
  memories, dead links and old handoffs, and stores them; it writes no memory, only proposals and one run record in
  `dream/run.yaml` beside `proposals/`. It has 5,000 ms of wall clock and keeps what it made when that runs out, and
  `dream_report` now shows the last run and where a budget stop stopped. Two sessions on one machine cannot both claim
  the run, and a run that dies leaves the next session free to try again. Still nothing across projects: a memory
  repeated in three or more of your projects is not proposed on yet.

## 0.4.25 - 2026-11-02

- The README now says what you can control about a memory, instead of leaving it to Claude:
  - A new "When a memory loads" table lists all seven `delivery` values — `index`, `startup`, `prompt`, `question`,
    `subagent`, `edit` and `on-demand` — with when Claude gets the memory and what it gets, and which of them cost you
    every prompt rather than once a session.
  - "What a memory holds" describes every field `save_memory` and `update_memory` take, including the ones the README
    never mentioned: `expires`, `supersedes`, `overrides`, `overrideReason`, `importance` and `enforced`.
  - "Finding a memory again" covers `search_memories` (its query, labels, `includeInactive`, and the report of memories
    that exist but could not be read) and `list_labels`.
- Under the hood, and nothing you see yet: the Dreamer's proposals, decisions and apply records are now kept in the
  store, in a `proposals` folder beside `places`, so they outlive the session. Nothing created a proposal in a live
  session yet at this version, which is why this part changed nothing you could see; 0.4.26 is where the Dreamer
  started making them.

## 0.4.24 - 2026-11-02

- Fixed: a rule write now tells you, in the lines you confirm, when a rule's text will not arrive. Until now you only
  found out at the next session start, in a warning, and the rule was not in context until then.
  - A line that ends with `, N characters` adds ` (more than one hook part holds, so it does not load)` when the rule's
    block is larger than one hook part, or ` (here, the other rules at that moment leave no room, so it does not load
    here)` when rules that sort before it, such as an enforced rule, take the room it needs.
  - A rule the write pushes out of its moment gets a line of its own: `<id> "<title>" here: this write leaves it no
    room at the prompt and question moments, so its text does not load there`. A newer rule sorts before an older one
    of the same rank, so this is the usual case: save a second `prompt` rule of 6,000 characters beside a first one,
    and the first one is named. At most five are named; the rest are counted in one line.
  - Both are judged in the project you are in; another project may have more or less room. Nothing is refused: the
    write goes through when you confirm it.

## 0.4.23 - 2026-11-02

- Fixed: `dream_report`'s `indexBudget` and its `plans` no longer recommend different sets of memories to move. The
  older text used to pick the longest index lines whatever scope they belonged to, so it named user memories whose move
  stops them loading at the start of every project, while the plan beside it reached the same budget without moving any.
  It now takes this project's own memories first, like the plan, and when a plan fits without moving a user memory the
  text names none and points at that plan instead. `toFit` names the fewest moves in that order, so on a store whose
  long lines are the user ones it can count a few more moves than the old ranking did.

## 0.4.22 - 2026-11-02

- Added: the Dreamer works out its own clean-up proposals now, without a model: near-identical duplicates, expired
  memories, links to a memory that no longer exists, and an older handoff. Each waits for your answer in
  `dream_proposals` and an `accept` carries it out as before. Nothing proposed yet in a session at this version: the
  store the server kept was in memory and stayed empty until something ran the finder, which 0.4.26 is the first
  version to do.
- Changed: a handoff counts as old only against another handoff of its own name, so a project with two live
  workstreams keeps a handoff for each instead of counting the second as dead weight. `dream_report`'s count changes
  with it.
- Fixed: a proposal closed because the record of an earlier apply of it could not be read used to disappear from
  `dream_proposals` without a count. It is counted under `closed` now, and the answer says what that means.
- Fixed: an answer recorded by an earlier version still reads after a format change. The answer record no longer names
  one version, so a later one cannot silently make every earlier answer unreadable.

## 0.4.21 - 2026-11-02

- Added: `dream_decide` takes `accept`, which writes the clean-up the proposal describes instead of only recording the
  answer. Each write goes through the same rule guard as `update_memory` and `delete_memory`, in the order the proposal
  states, and a write that fails stops the rest: the answer stays recorded, `dream_proposals` lists that proposal's id
  under `unfinished`, and the same accept again finishes what is left and changes nothing already done. A plan that
  cannot start at all -- a memory changed, moved or deleted since the proposal was made, one that cannot be read, an id
  with two records, a link `update_memory` would refuse, or a memory this session may not write -- is answered before
  anything is written, so the proposal stays open for you to read and refuse.
- Added: the tool `dream_decide_rule`, the confirmed twin of `dream_decide` for an accept whose writes change which
  rules load. Claude Code asks you in its own prompt on every call of it, and an accept that would change a rule through
  `dream_decide` is refused and names this tool instead.
- Not changed, deliberately: nothing created proposals yet at this version. The store the server kept was in memory
  and stayed empty until something added the finder's proposals, so you saw no proposal to accept; 0.4.26 is where
  they started arriving.

## 0.4.20 - 2026-11-01

- Changed: a session's load reads 8 records at a time instead of one. On a memory folder a sync tool keeps current,
  each file costs a round trip, so the old load spent most of its time waiting: on the owner's store (267 records) a
  session's load went from 116 to 44 ms and the whole-store read from 193 to 81 ms. This speeds up every session start
  and every prompt, not only `dream_report`. The memories, their revisions and the order of the problems reported are
  exactly as before. The bound is `LOAD_CONCURRENCY` in the store contract, so another backend picks its own.
- Not changed, deliberately: a memory folder on a mapped network drive or a spinning disk was not measured, and on such
  a share parallel reads could be slower than one at a time.

## 0.4.19 - 2026-11-01

- Changed: `dream_report` answers faster on a large store. The search for ways under the start budget now prices only
  whether a way fits while it walks, and works out how much room its rewrites buy for the three ways it names. On the
  owner's store that is 736 fills of the start down to 413, the search 129 ms down to 69, and the whole report about
  90 ms faster. Every way the previous version named is still named, with the same memories; nothing in the answer
  changes.

## 0.4.18 - 2026-11-01

- Changed: the way `dream_report` recommends now moves this project's own memories before the memories every project
  loads at its start. A user-scope memory moved down stops loading at the start of every other project, so the report
  prefers a plan that changes a few more memories here over one that empties somewhere else. The answer still says how
  many of the memories it moves are user memories. On a store where the shortest plan also hurts other projects, that
  plan is still named, so the choice stays yours.
- Changed: both levers are now searched in both orders — largest line first and this project first — and every count is
  priced rather than stopping at the first that fits, which the new ranking needs.

## 0.4.17 - 2026-11-01

- Added: `dream_report` now shows every way under the start budget, not demotion alone (`indexBudget.plans`). It
  prices moving memories off the start, rewriting their summaries shorter, and the two together, each way priced by
  re-running the start's own fill rather than estimated. It recommends one, fewest memories changed first, and says in
  the same sentence what that recommendation costs outside this place: how many of the memories it moves down stop
  loading at the start of every other project, and how many it only shortens keep a shortened line there. Nothing is
  written; every change a way names is your own `update_memory` call, one memory at a time.

## 0.4.16 - 2026-11-01

- Changed: the server instructions no longer say `delivery: index` is right for almost everything. Claude is told to
  choose `on-demand` for reference memories and for any memory whose summary alone is not actionable, that this
  choice at a save needs no confirmation, and that moving an existing memory to `on-demand` is a rebalance, which is
  your call. Handoffs stay at `index`, because the next session starts from them. `search_memories` and `get_memory`
  still reach an on-demand memory, so it is out of sight at a start, never lost.
- Changed: `save_memory`'s `delivery` field carries the same clause where Claude sets the value. `index` remains the
  field's default; no format change, no new field.

## 0.4.15 - 2026-10-31

- Added: a session start whose index has to shorten lines or leave them out now says so once, in part 1, with both
  counts and the way out. Claude reads the moves `dream_report` prices, offers them to you, and calls `update_memory`
  with `delivery on-demand` only when you agree, one memory per call; the same call with `delivery index` puts a memory
  back on the start. The line is absent from a start that fits, from a subagent's index and from the legacy `startup`
  command, and `/refresh` packs its parts without it. Part 1 keeps room for the line in its longest form, so where
  index part 2 begins does not depend on the counts, and a place under its budget delivers exactly what it delivered
  before. On a store that needs it, part 1 shows one or two more shortened lines than before: the line pays for itself
  out of that part's room.
- Changed: the server instructions tell Claude to offer the shrinking at most once per session, to call
  `update_memory` only on your yes, and to name the way back.

## 0.4.14 - 2026-10-31

- Added: `dream_report` now prices the start index memory by memory (`indexBudget`). It lists the index memories that
  could move off the session start — the ones that are neither enforced nor of high importance, largest line first, at
  most 20 with the rest counted — and says how many of those moves bring the start under its budget (`toFit`) and how
  many characters they free (`freed`). It changes nothing: the move is `update_memory` with `delivery on-demand`, one
  call per memory, which you confirm, and the same call with `delivery index` puts a memory back on the start.
  `toFit` is `null` when even moving every candidate cannot fit the place, because enforced and high lines alone
  overflow it.
- Changed: `dream_report` counts the index lines the start leaves out (`indexNotShown`) from the start's own fill
  instead of reading the number back out of the delivered text, so a memory whose summary quotes that line can no
  longer change the count.

## 0.4.13 - 2026-10-31

- Fixed: a subagent's index and the legacy `startup` command receive part 1 alone, but they were packed as if parts 2
  and 3 would follow. On a store over the budget they showed summaries dropped (`— …`) to make room in parts nobody
  reads, and their last line pointed at an index part 2 that never arrives. They now show whole lines and count what
  does not fit: on a 600-memory store of 16-character titles and 200-character summaries, 40 whole lines and a count of
  560 replace 237 lines of which every one had lost its summary and 354 pointed at part 2, with the remaining 9
  counted only at the end of a part 3 they never receive. The session start is unchanged.

## 0.4.12 - 2026-10-31

- Changed: when the index of a place does not fit the session start, the lowest-ranked memories now show their title
  and id without their summary (`— …`) instead of being left out; only if it still does not fit are the last ones left
  out and counted. Enforced and high-importance memories always keep their summary, and an index that fits is
  unchanged. Claude reads a shortened memory with `get_memory` before acting on it. `dream_report` counts the
  shortened lines (`indexShortened`).

## 0.4.11 - 2026-10-31

- Added: the tool `dream_decide` records your answer to a proposal that `dream_proposals` lists: `reject` or
  `keep-both`, and neither changes a memory. An answered proposal is not asked again; once a memory it shows changes,
  a proposal on the changed memory asks again. At a session start and in the `refresh` prompt, the index says how many
  proposals wait here for your answer, without naming them. Nothing creates proposals yet, so you see no such line
  until a later version adds the Dreamer's first proposals.
- Changed: at a session start, part 1 of the index keeps room for that line, so it may hold one index line fewer than
  before; that line moves to part 2.

## 0.4.10 - 2026-10-30

- Added: the tool `dream_proposals` lists the Dreamer's proposals that wait in the session you work in for your
  answer, and changes nothing. A proposal is listed only where every memory it shows belongs: your user memories or
  this project's. Of memories elsewhere it gives only how many there are, never their titles, ids or projects. Nothing
  creates proposals yet, so it lists none until a later version adds the Dreamer's first proposals.

## 0.4.9 - 2026-10-30

- Added: startup memories now arrive in two parts of 10,000 characters each instead of one, so a long startup rule no
  longer pushes your other startup memories out of the session start. When part 2 holds memories, part 1 names the
  first five of them and counts the rest, so they are never missing without a word. This also lets you deliver a long
  rule once per session instead of with every prompt, with a short reminder at every prompt: the whole startup
  memory, its title and why included, must fit one part.

## 0.4.8 - 2026-10-29

- Added: the tool `dream_report` shows how lean NeoCortex is in the place you work in: how many characters it loads
  at a session start, at every prompt and at every edit, the index lines and startup memories that do not fit,
  near-duplicate pairs among the memories this session sees, this place's memories that repeat in other projects
  (with only the number of other places), expired memories, links to no record, older handoffs and records that did
  not load. It adds counts for the whole store (memories, near-duplicate pairs, repeats, dead weight, records that did
  not load) that name nothing of another project. It only reports and changes nothing.

## 0.4.7 - 2026-10-29

- Added: when you save a memory that reads much the same as one you already have, the answer to `save_memory` lists
  it as a near duplicate, with how close the two are, and asks Claude to show you both and offer to keep one; the
  save itself changes nothing else. The check compares plain word sets, so it finds copies and light rewordings, not
  the same idea written in other words.

## 0.4.6 - 2026-10-28

- Fixed: on Windows, a memory that another session was updating at that moment could be missing from a load, for
  example from the memories given at session start or from `get_memory`, without any notice, or be reported as a
  memory that could not be read. Windows briefly leaves the memory's file name absent, or its file busy, while the new
  version is renamed into place; a load now looks again for up to a quarter of a second before it counts a memory as
  gone or unreadable.

## 0.4.5 - 2026-10-28

- Fixed: `/plugin:neocortex:neocortex:status` now shows you the status. Claude Code gives a prompt's text to Claude,
  not to you, so until now you saw only Claude's own summary of it; the prompt now asks Claude to repeat the status to
  you as it stands, in a code block.

## 0.4.4 - 2026-10-28

- Added: the prompt `/plugin:neocortex:neocortex:status` shows that the server of this session is connected, which
  memory folder it reads, its version and format, the memories it loaded per scope and those that are not active, the
  imported memories waiting to be sorted, and each record it could not load, with the reason. A memory folder that
  cannot be read gives the reason on its first line. When the prompt is missing from the `/` menu, the server is not
  connected: check `/mcp` or `claude mcp list`.

## 0.4.3 - 2026-10-28

- Fixed: a memory can no longer get a second copy in another scope. An import or a move that would put it in a scope
  while another scope holds it is refused, naming the scope that holds it. Before, a re-import or a move into user
  scope could leave two copies and silently stop a confirmed rule from loading in another project.
- Fixed: a memory NeoCortex cannot read (a failed read, a newer format, a broken file) counts as unknown, not as
  absent. An update or delete of it, and a change that would hide or unhide it through `supersedes` or an override, is
  refused, so a rule never starts or stops loading through a memory NeoCortex could not read. The answer says what to
  do: try again, update NeoCortex, or repair the memory.
- Fixed: deleting a user memory that has a second copy in a project, left by an earlier version, no longer lets that
  copy start loading as a rule without asking. A copy in this project goes through the rule check, so a delete that
  changes a rule is sent to `delete_rule`; a copy in another project lets the delete through only when it is no rule
  and has no link, otherwise the delete is refused and names that project.
- Changed: a move to another scope that is refused because another scope holds the memory shows every copy, which
  one is newer, and the ways out. A copy in a project this session cannot see shows its scope, revision, date and
  body length, but no title or summary.
- Fixed: a delete no longer replaces a copy of the same memory that was deleted earlier; the later copy is kept beside
  it in the `deleted` folder as `<id>.2.md`, then `<id>.3.md`.
- Fixed: an error from the operating system is shown by its code, such as `EPERM`, in a load problem and in every tool
  answer, never with the path of your memory folder.

## 0.4.2 - 2026-10-26

- Fixed: an update, a move to another scope or a delete never writes over a memory or a place record whose format is
  lower than this version's own and that no NeoCortex ever wrote; it is shown as unreadable, to be fixed by hand. No
  record can be in that state yet, because every NeoCortex so far writes format 1.0.
- Changed: the `delete_memory` description that Claude reads no longer names a deleted folder; it says NeoCortex keeps
  a deleted memory, so it can be restored by hand. A deleted memory still goes to the `deleted` folder of your memory
  folder.
- Changed: when reading the context labels fails with an error, the notice names it "the place area" instead of the
  folder `places`.

## 0.4.1 - 2026-10-25

- Fixed: NeoCortex no longer leaves an empty folder in `.neocortex/locks` in your home folder for every memory folder
  it writes to; the last write to finish removes its lock folder. Folders that older versions left stay; the empty
  ones are safe to delete.

## 0.4.0 - 2026-10-25

- Changed: `update_memory`, `delete_memory`, `update_rule` and `delete_rule` require the `revision` from the last
  answer that showed the memory. `get_memory`, each search result, `saved`, `updated` and a conflict's `current` carry
  it, so Claude reads a memory again only after a refusal, or first when it knows the memory only from the index.
- Fixed: when another session changed a memory after Claude read it, Claude's update or delete is refused with the
  memory as it is now, instead of silently overwriting the other change.
- Note: a machine still on an older version does not check the revision, so update every machine that shares your
  memory folder.
- Changed: the README says the plugin repository is public and needs no GitHub account or credentials, and has new
  sections on using NeoCortex and its known issues.

## 0.3.11 - 2026-10-25

- Changed: with `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_PROJECT_DIR_NAME` both set, the auto memory import now treats
  the folder that pins like the folder `autoMemoryDirectory` names: its user and feedback memories come into user
  scope, the others unsorted. Before, they came into the project you happened to import from.
- Note: memories imported from such a folder by 0.2.0 stay in that project. The import in another project offers
  them again into user scope, so after importing there you may have two copies; delete one by hand.

## 0.3.10 - 2026-10-25

- Added: while imported Claude Code memories wait unsorted, every session start tells Claude how many there are, and
  Claude offers to sort them: into this repository, everywhere, or left on demand, each only on your yes. Subagents
  do not get the notice.

## 0.3.9 - 2026-10-25

- Added: the auto memory import also brings in the other memories of the folder `autoMemoryDirectory` names, such as
  project and reference memories, into user scope unsorted: no index shows them, and the label
  `auto-memory-unsorted` finds them. After the import Claude offers to sort the ones for this repository, only if you
  say yes. Files in that folder that are no auto memory are named and never imported.

## 0.3.8 - 2026-10-24

- Added: the auto memory import also reads the folder `autoMemoryDirectory` names in your `~/.claude/settings.json`.
  Its user and feedback memories come into user scope, where they load in every project, in a preview of their own
  before this project's folder; its other memories are counted and not imported yet. If you say no to that preview,
  the import can still preview this project's folder on its own.

## 0.3.7 - 2026-10-24

- Fixed: a memory that another session deletes while yours loads your memories no longer shows, for that moment, as a
  memory that cannot be read.

## 0.3.6 - 2026-10-24

- Changed: a prompt counts as a short question, which loads your memories with `delivery: question`, only when it has
  at most 30 words and a question mark: `?`, `？` or `؟`. A leading question word without a question mark, such as
  "what changed in the repo", no longer counts, in any language.
- Changed: the README says what a folder that does not sync means: your memories stay on that machine. When two
  machines change the same memory before the sync tool has carried the first change across, both versions survive
  only if the sync tool keeps a conflict copy.

## 0.3.5 - 2026-10-23

- Fixed: when the auto memory import finds nothing new, Claude now also tells you how many memories of this place were
  imported before, counting any you deleted from NeoCortex since.

## 0.3.4 - 2026-10-23

- Added: for 7 days after a rule that loads in a place is saved or changed, every session start there names it, for
  Claude in the index notices and for you in one line on screen.

## 0.3.3 - 2026-10-23

- Fixed: a memory with `overrides` but no override reason is refused at once, by `save_memory` and `update_memory` as
  well as by the rule tools. Before, a rule change like that first asked you to confirm it in Claude Code, and only then
  failed.

## 0.3.2 - 2026-10-23

- Fixed: `save_memory` and `update_memory` refuse a title, summary, why, body or override reason that holds a lone
  surrogate (half of an emoji or another character), and name it as U+XXXX. A stored one shows as U+FFFD at session
  start, in every hook and in the refresh prompt, so it can no longer break a Claude Code session.
- Added: this changelog, with a section for every release.

## 0.3.1 - 2026-10-23

- Changed: when Claude Code asks you to confirm `save_rule`, `update_rule` or `delete_rule`, the call carries the text
  that will load, and each line of its `affects` names how many characters the rule puts in front of Claude.
- Changed: the heading of a memory that loads in full at session start shows at most 80 characters of its title.
- Changed: the related memories a save lists are those that share a topic label with the new one, rarest label first,
  each with only its id, scope and title; sharing only a kind label, such as `feedback`, no longer counts.
- Fixed: a short id that also matches a memory that could not be read is refused as ambiguous, instead of acting on
  the memory that did load.

## 0.3.0 - 2026-10-22

- Added: the tools `save_rule`, `update_rule` and `delete_rule`, the only way to change a rule: a memory that loads on
  its own, such as at session start, or that is enforced. Claude Code asks you before every call of them, even with an
  allow rule for the plugin's tools.
- Changed: `save_memory`, `update_memory` and `delete_memory` refuse a call that would make a rule start, stop or change
  loading, and name the rule tool to use instead.

## 0.2.2 - 2026-10-22

- Changed: `save_memory` and `update_memory` refuse a title or summary that holds a hidden character, and name it as
  U+XXXX.
- Fixed: a hidden character in a stored title or summary shows as U+FFFD wherever NeoCortex shows that text.

## 0.2.1 - 2026-10-22

- Fixed: with `autoMemoryDirectory` set, the auto memory import no longer answers that there is nothing to import; it
  names the folder it does not import yet.

## 0.2.0 - 2026-10-22

- Added: `/plugin:neocortex:neocortex:import_auto_memory` and the tool `import_auto_memory`, which bring the memories
  Claude Code's auto memory kept for a repository into NeoCortex. Claude shows you what would come in and asks before it
  imports, and the original files are never changed.
- Added: a memory you delete after an import does not come back at the next one.

## 0.1.0 - 2026-10-21

- Added: the NeoCortex plugin, an MCP server and hooks that give Claude each memory at its own moment: at session start,
  with every prompt, before every edit and when a subagent starts.
- Added: the prompt `/plugin:neocortex:neocortex:refresh`, which reloads your memories in a running session.
- Added: the tools `save_memory`, `update_memory`, `get_memory`, `search_memories`, `list_labels`,
  `set_context_labels` and `delete_memory`. The memories are files in the folder you set as `memory_folder`, so they
  stay when you update or remove the plugin.
