# scriv.lic review: what to change, with escrivener as a worked example

**For:** Kyrandos, author of `scriv.lic`
**Reviewed:** `scriv.lic` v1.4.0 (1,386 lines)
**Reference rewrite:** `escrivener.lic` v1.0.0 (228 lines, plus an 86-line spec), full source in
[Appendix A](#appendix-a-escrivenerlic)
**Date:** 2026-12-11

---

## How to read this

scriv solves a real problem: "which of my scrolls has spell X?" This review explains what in it should
change and why. Each section follows the same pattern:

1. what scriv does now;
2. why that is a problem, with evidence where there is some;
3. how to do it with what Lich5 already provides, with the matching code from escrivener;
4. the habit to take away.

escrivener is the same idea rebuilt from scratch. Read it as one way to apply these points, not as
the only right answer. Everything in it was tested; [Section 12](#12-testing-it) and the appendices
show how.

### The lessons at a glance

| # | Lesson | scriv today | escrivener |
|---|---|---|---|
| 1 | Check every pattern against real game text | invoke regex has 0 matches in about 580M log lines | every pattern taken from real logs |
| 2 | Let Lich capture command replies | hand-built sentinel capture, batched `put`, type-ahead retries | `Lich::Util.capture_command` |
| 3 | Let Lich tell you what you carry | LOOK IN every worn item and parse two text layouts | one `Lich::Common::Inventory.refresh` |
| 4 | Use gameobj-data types | hard-coded `SCROLL_NOUNS` | `item.type` includes `scroll` |
| 5 | Don't build a daemon to run your own commands | permanent process plus an `UpstreamHook` that eats `;scriv` | run, print, exit |
| 6 | Learn the mechanic before tracking it | per-scroll use counts and "pristine" | re-read: invoking erases the spell |
| 7 | Don't keep state you can't keep true | ledger, uids, twin matching, invdb, locker ordinals | report only what the game shows now |
| 8 | Match names on word starts | `include?`: `pack` matches `backpack` | not needed any more (fix shown anyway) |
| 9 | Use Lich's settings storage, don't hide failures | JSON under `EduBarbarian/`, a corrupt file silently replaced | `CharSettings` when needed; failures reported |
| 10 | Use `Lich::Messaging` for output | hand-written `<preset>` and `<d cmd>` XML | `msg`, `make_cmd_link`, `xml_encode` |
| 11 | Keep parsing pure, small and reload-safe | 77 methods in one module, I/O mixed into parsing | a pure `Parse` module, constants reset on reload |
| 12 | Test it: specs and a real Lich run | none | specs on real lines, offline Lich run, broken-on-purpose check |

---

## 1. Check every pattern against real game text

**What scriv does.** Invoke tracking rests on this pattern:

```ruby
INVOKE_OK_RX = /You raise (?:the |your |an? )?(.+?) and gesture to invoke the (.+?) spell\./.freeze
```

**Why it's a problem.** "gesture to invoke" does not appear once in a search of about 580M lines of GS4
logs (many players, years of play). What the game really sends when you invoke from a scroll:

```
As you begin your invocation the ink leaps from the page and seeps into your skin.
You suddenly feel enlightened as Elemental Defense II takes hold in your mind.
As your voice fades, so too does the ink on the scroll, leaving a blank space where the Elemental Defense II spell had previously been written.
```

The main counter therefore never fires. Only the vibrant-ink fallback ever counts a use, and it only
knows which spell was used if you typed `invoke <number>` within the last 15 seconds.

**What the game sends for READ** (raw XML, ids changed):

```
It takes you a moment to focus on the <a exist="5491322" noun="scroll">aged scroll</a>.
On the <a exist="5491322" noun="scroll">aged scroll</a> you see
    (109) <a exist="5491322" coord="2524,1994" noun="109">Dispel Invisibility</a> in vibrant ink
    (1102) <a exist="5491322" coord="2524,1994" noun="1102">Limb Repair</a> in vibrant ink
<prompt time="...">&gt;</prompt>
```

Two things follow from this sample:

- **Anchor on the item id.** Every line of the reply carries the item's `exist` id. Starting the
  capture on `exist="<id>"` means room chatter can never start it.
- **The count-only reply comes from LOOK.** `There are 3 spells inscribed on the X.` is not a READ
  reply. The logs show which command came before each reply:

| Command before the reply | Spell list | Count only |
|---|---|---|
| `read #N` / `read scroll` / `read #N in #N` | 227 | 0 |
| `shop inspect N` | 0 | 41 |
| `look at #N` | 0 | 14 |
| `look in #N` | 0 | 13 |

Holding the scroll does not matter. For the two characters with the most of these replies, 4,036
full spell lists came from scrolls that were not in hand.

**Other READ replies** that are not spell lists:
- `The ancient writing on the X scroll is impossible to decipher, try REDEEMing it instead.`
- `Invoking this mouse-inked vellum will grant you permanent access...`

escrivener reports these as "no spell list", not as blank.

**escrivener's patterns**, all taken from logged text:

```ruby
SPELL_LINE = /\A\s*\((\d+)\)\s+(.+?)(\s+in vibrant ink)?\s*\z/
BLANK_LINE = /\AOn the .+ you see\s*\z/
NOT_FOUND  = /I could not find what you were referring to\.|What were you referring to\?/
```

**The habit:** before writing a regex, capture the real text with `;logxml` (or search old logs) and
build the pattern from that. Keep one real sample next to each pattern, as a comment and in a spec.

---

## 2. Let Lich capture command replies

**What scriv does.** `capture_many` installs its own `DownstreamHook`. It sends each command followed by
`look at #0`, whose "could not find" reply marks the end. It polls with `pause 0.05`, toggles
`Script.current.silent` itself, and filters out LNet and broadcast lines with its own regexes:

```ruby
send_cmd = cmds.size == 1 ? method(:fput) : method(:put)
cmds.each do |cmd|
  send_cmd.call(cmd)
  send_cmd.call(SENTINEL_CMD)
end
started = Time.now
limit = 4 + cmds.size * 0.5
pause 0.05 until idx >= cmds.size || Time.now - started > limit || Time.now - last_activity > 3
```

**Why it's a problem.**
- **It causes type-ahead errors.** Sending up to 12 reads plus 12 sentinels with `put` triggers
  "Sorry, you may only type ahead 1 command." `read_one` exists to recover from that: three tries, a
  match on `/type ahead/`, a 1-second pause.
- **It can't tell why a reply is missing.** A missing reply and a real empty reply both come back as
  an empty array.
- **Fragile end marker.** If a command's own reply is also "could not find", the sentinel logic has to
  guess which "could not find" belongs to whom (`own_miss`).

**The Lich5 way.** `Lich::Util.capture_command` (Lich 5.25.1 and later) does all of this:
- start and end patterns;
- hides the reply from the game window (`quiet: true`);
- a timeout;
- resends after fput refusals;
- a result with a status: `:complete`, `:no_start`, `:no_end` or `:error`.

From escrivener:

```ruby
# The XML lines of the reply to command, hidden from the game window, or nil
# when the game did not send all of it in time.
def self.capture(command, start_pattern)
  capture = Lich::Util.capture_command(command, start_pattern, quiet: true, silent: true, usexml: true, timeout: 5)
  capture.lines if capture.complete?
end

# ...
scroll.reading ||= Parse.read_reply(capture("read ##{scroll.id}", /exist="#{scroll.id}"|#{Parse::NOT_FOUND}/))
```

One command at a time, through `fput`. No sentinel, no polling, and no type-ahead recovery, because
nothing provokes type-ahead errors. A missing reply arrives as `nil` and is shown to the player as "no
answer from the game, run ;escrivener again".

On Lich older than 5.25.1, `Lich::Util.issue_command(..., quiet: true)` is the same idea, minus the
status.

**The habit:** search `lich-5/lib/util/util.rb` before writing a hook-based capture.

---

## 3. Let Lich tell you what you carry

**What scriv does.** `gather_scrolls` sends `look in #id` for every worn item. That includes armor and
weapons, which it learns to skip with a `@non_containers` set. It then parses the replies, handling
both the per-item layout and the categorized "Scrolls [1]: ..." layout. It decides from the text
whether a container is closed or empty, and searches only the top level.

**Why it's a problem.**
- **Many round trips.** One request per worn item.
- **Guessing from display text.** Text layout depends on the player's settings.
- **Missed scrolls.** A scroll case inside a backpack is never searched.
- **Setup burden.** Players have to list their bags so the script doesn't look inside everything.

**The Lich5 way.** `Lich::Common::Inventory.refresh` (Lich 5.21 and later) asks the game for the whole
item tree in one request. It returns every item you carry, nested containers included, with each
item's parent and its `closed`/`locked` flags. It works on every frontend: `refresh` sends the request
itself. Only passively catching an inventory reply nobody asked for is limited to Saga.

From escrivener:

```ruby
def self.gather
  snapshot = Lich::Common::Inventory.refresh
  return nil unless snapshot

  scrolls = snapshot.all.filter_map do |item|
    next unless item.type.to_s.split(',').include?('scroll')

    chain = ancestors(item)
    next unless on_you?(item, chain)

    reading = Parse::Reading.new(:closed, []) if chain.any?(&:closed?)
    Scroll.new(item.id, Parse.short_name(item.name), place(item, chain), reading)
  end
  # ...then READ each one that isn't in a closed container
end

# Held, worn, or inside something held or worn; not on the ground.
def self.on_you?(item, chain)
  top = chain.last || item
  top.held? || top.worn?
end
```

The player sets nothing up. Every scroll on them is found, including in nested containers. Scrolls in
a closed container are named with "open it and run ;escrivener again" instead of silently missing.

Two details:
- **Use the full name.** Refer to it as `Lich::Common::Inventory`. Lich only creates the top-level
  `Inventory` alias if nothing else already uses that name.
- **Bound walks up the container chain.** escrivener stops at `Inventory::MAX_TREE_DEPTH`.

**The habit:** before parsing display text for game state, check whether Lich already parses it.
Places to look: `GameObj` (hands, `inv`, `contents`), `Inventory`, `XMLData`, `Spell`, `Char`.

---

## 4. Use gameobj-data types instead of noun lists

**What scriv does.** `SCROLL_NOUNS = %w[scroll vellum paper papyrus parchment palimpsest]`.

**The Lich5 way.** gameobj-data.xml already defines a `scroll` type with the same nouns. It is
maintained centrally and shared by every script. `GameObj#type?('scroll')` and
`Inventory::Item#type` both use it.

**The habit:** use `type` and `type?`. If the data is wrong, fix it once in gameobj-data, for
everyone.

---

## 5. Don't build a daemon to run your own commands

**What scriv does.** scriv stays running. An `UpstreamHook` catches your own `;scriv ...` input, swallows
it, and queues it for the running copy. A main loop polls every 0.25 seconds:

```ruby
def self.parse_upstream(command)
  if (m = HOOK_CMD_RX.match(command))
    CMD_QUEUE.push(m[1])
    nil
  # ...

def self.main_loop
  loop do
    begin
      drain_events
      drain_cmd_queue
      # ...
    rescue StandardError => e
      say "error in main loop: #{e.class}: #{e.message}"
    end
    pause 0.25
  end
end
```

**Why it's a problem.**
- **It re-does Lich's job.** Lich already parses `;name args` and starts the script with those
  arguments. scriv has to re-implement trigger characters (`$lich_char_regex` for Genie) to do it
  again.
- **Moving parts.** Two hooks, two queues, a polling loop, and `exit` from inside the command handler.
- **Hidden errors.** A `rescue StandardError` around everything hides errors and keeps going.
- **It only existed for the invoke counter,** which (Section 1) never fired.

**The Lich5 way.** Read the arguments once, do the work, and let the script end:

```ruby
def self.run(args)
  return help if args.match?(/\Ahelp\z/i)

  scrolls = gather
  return say('The game did not send your inventory. Try again in a moment.') unless scrolls

  report(scrolls, Parse.spell_filter(args))
end

EScrivener.run(Script.current.vars[0].to_s.strip)
```

**The habit:** stay running only when you must watch the game stream. When you must, keep the hook
tiny and let Lich deliver commands, for example with `;send` or `;e`.

---

## 6. Learn the mechanic before tracking it

**What scriv does.** It counts uses per spell and per scroll, and labels scrolls pristine, normal or
infused by which bag they sit in. A pristine scroll is demoted to normal after an invoke, but the list
of invoked scrolls (`@used_uids`) is only held in memory.

**Why it's a problem.** Invoking from a scroll erases that spell. The game says so: "leaving a blank
space where the X spell had previously been written."
- **Use counts:** a per-scroll counter is mostly 0 or 1. The spells that are left are already visible
  by reading the scroll again.
- **"Pristine":** it is only "the bag I keep it in", and it is forgotten whenever the script stops.

**The escrivener approach.** Read every scroll on every run. The list is always what is on the scroll
right now. Showing where each scroll is (`aged scroll (mottled vruulskin backpack)`) tells you which
bag it's in without any setup.

**The habit:** play the mechanic and log it before designing state around it. Here, one invoke with
`;logxml` running would have shown the spell being erased.

---

## 7. Don't keep state you can't keep true

**What scriv does.** It keeps a persistent ledger with its own scroll uids. When a scroll vanishes from
your bags it is marked "stored". When a scroll with the same name and spells reappears, it is assumed
to be the same one (the "twin" match). It opens another script's SQLite database (invdb's `inv.db3`)
to retire stored scrolls. It reads lockers with guessed commands like
`read 2nd obscure scroll in locker`, then checks each reply to see whether it read the right scroll.

**Why it's a problem.** Each of these is a guess:
- **Twins:** two identical scrolls can't be told apart, so records get merged or retired wrongly.
- **invdb:** it depends on invdb's private table layout. Any change there breaks scriv, and a
  `rescue StandardError; nil` hides the breakage.
- **Locker reads:** the code's own comment says the game "may quietly read a different item", which
  is why every read needs checking afterwards.
- **Cost:** most of scriv's size is this guessing machinery.

**The escrivener approach.** Report only what the game shows now. No ledger, no "stored", no invdb.
If players want locker contents, the honest version is a one-off snapshot: read a named open
container by `#id`, show the results, done. Nothing is matched back to old records.

**The habit:** prefer re-asking the game over remembering. Only remember what you can re-check, and
show the player how old the information is.

---

## 8. Match names on word starts, not substrings

**What scriv does.**

```ruby
words.all? { |w| name.include?(w) || item.noun.to_s.downcase == w }
```

**Why it's a problem.** `pack` matches `backpack`, and `cloak` matches `longcloak`. A setting can quietly
select the wrong container.

**A better match.** Each word you type must start a word of the item's name, in order. escrivener no
longer needs container settings at all, but this is the match an interim version of it used:

```ruby
# "green sat" matches "deep green satchel": each word starts a word of the name, in order.
def name_matches?(item_name, pattern)
  words = pattern.downcase.split
  return false if words.empty?

  item_name.to_s.downcase.match?(/\b#{words.map { |w| Regexp.escape(w) }.join('.*\b')}/)
end
```

**The habit:** once you know the item, use its `#id`; match names only to turn what the player typed
into an item.

---

## 9. Use Lich's settings storage, and don't hide failures

**What scriv does.**
- **Storage:** JSON at `LICH_DIR/EduBarbarian/scrollinventory_<char>.json`, with migration code for
  older layouts.
- **Silent reset:** if the file can't be read, it says so once and starts a fresh, empty ledger,
  overwriting the old one on the next save.

**The Lich5 way.**
- **`CharSettings['key'] = value`** stores per-character, per-script settings in Lich's own database,
  saved straight away.
- **Report failures:** if something can't be loaded, tell the player and stop. Don't replace the data
  silently.

escrivener ended up with no settings at all. An interim version stored its container list as
`CharSettings['containers'] = names`.

---

## 10. Use `Lich::Messaging` for output

**What scriv does.** It builds `<preset id='whisper'>...</preset>` and
`<d cmd="...">...</d>` strings by hand, and works out the frontend's trigger character for links.

**The Lich5 way.** `Lich::Messaging` handles each frontend (Wrayth/Stormfront XML, Wizard, plain text)
and escapes text:

```ruby
Lich::Messaging.msg('info', "[escrivener] #{message}")                      # coloured note
Lich::Messaging.msg_format('bold', heading)                                 # bold heading
Lich::Messaging.make_cmd_link(label, "read ##{scroll.id}")                  # clickable link
Lich::Messaging.xml_encode(text)                                            # escape player-visible text
```

Escape every piece of text that comes from the game (item names, spell names) before putting it in
XML output. A name containing `&` or `'` would otherwise break the line.

---

## 11. Keep parsing pure, small and reload-safe

**What scriv does.** 77 methods in one module. Parsing, game I/O, persistence and output are mixed
together, so none of it can be tested without a live game.

**The escrivener approach.**
- **A pure `Parse` module:** constants, the `Entry` and `Reading` structs, `read_reply`, `short_name`,
  `spell_filter`. No game calls, so a spec can test it directly ([Appendix B](#appendix-b-spec)).
- **One status per scroll:** `read_reply` returns one of `:spells`, `:blank`, `:other`, `:missing`,
  `:no_reply`, or (set before reading) `:closed`. Every scroll ends up in the output, named under its
  status. None disappear silently.
- **Reload-safe constants:** a `.lic` re-run evaluates the file again in the same Lich process.
  Removing the constants first loads the current definitions without "already initialized constant"
  warnings:

  ```ruby
  %i[SPELL_LINE BLANK_LINE NOT_FOUND ARTICLE Entry Reading].each do |name|
    remove_const(name) if const_defined?(name, false)
  end
  ```

- **No blanket `rescue StandardError`:** if something fails, the player sees a Lich error with a
  backtrace that can be reported.

---

## 12. Testing it

`.lic` files can't be `require`d, but they can still be tested well.

1. **Specs on real text** ([Appendix B](#appendix-b-spec)). The `scripts` repo's
   `spec/spec_helper.rb` has `extract_lic_module`, which pulls a module out of a `.lic` so RSpec can
   test it. escrivener's spec feeds `Parse` real READ replies with the ids changed. It also checks that
   re-loading the module gives no constant warnings; that check was confirmed to fail when a constant
   is left out of the reset list.
2. **A real Lich run, offline** ([Appendix C](#appendix-c-offline-test-fixture),
   [Appendix D](#appendix-d-replay-driver-patch-and-test-run)). lich-5 has a stream-replay harness
   that starts the real `lich.rbw` with no game connection and feeds it a recorded game stream.
   escrivener was run that way on lich-5 `main` and on the oldest version it supports (5.25.1). The
   checks: which commands it sent, what the player saw, and what must never appear (replies leaking
   into the window, the potion or the floor scroll being read).
3. **Break it on purpose.** A test that passes either way proves nothing. A copy of escrivener with
   the "is it on you" check removed was run through the same scenario and failed, as it should.
4. **Lint:** `rubocop` with the shared Elanthia Online config. No offenses.

Results:

| Check | Result |
|---|---|
| Specs | 9 examples, 0 failures |
| Offline Lich run, lich-5 `main` | pass |
| Offline Lich run, lich-5 v5.25.1 | pass |
| Broken copy | fails as expected |
| No inventory reply | prints "The game did not send your inventory. Try again in a moment." |
| rubocop | no offenses |

Not yet done: a run against the live game, and timing on a large scroll collection (escrivener sends
one READ per scroll).

---

## 13. Mistakes made while writing escrivener

The rewrite had bugs too. Testing caught them, which is the point of Section 12:

| Mistake | How it showed up | Fix |
|---|---|---|
| Compared `obj == GameObj.right_hand` | the offline run showed a scroll in the right hand as "left hand": `GameObj.right_hand` returns a fresh copy each call | compare ids: `obj.id == GameObj.right_hand&.id` |
| Treated "no reply" like "no spell list" | a timed-out READ was reported as "not a spell scroll" | its own `:no_reply` status, checked with `capture.complete?` |
| An empty LOOK IN reply showed nothing | the offline run had a container that never answered, and nothing was printed | report it; later LOOK IN was replaced by `Inventory.refresh` |
| Assumed `Inventory` was Saga-only | misread one comment | the source shows `refresh` sends its own request on any frontend |

**The habit:** read the Lich source for the behaviour you depend on, then prove it with a test that
can fail.

---

## 14. Features escrivener leaves out, and how to bring them back properly

| scriv feature | Why it was dropped | A sound way back |
|---|---|---|
| Use counts | invoking erases the spell; the regex never matched | an opt-in watch mode that hooks the real "blank space where the X spell" line and reports it |
| Stored / locker tracking, `search`, `forget`, `prune` | built on guessed identity and ordinal reads | a one-off snapshot of a named open container, read by `#id`, labelled with when it was taken (reading by id inside a locker is still unverified) |
| invdb integration | depends on another script's private database | ask invdb's author for a supported query interface |
| Pristine/normal/infused kinds and colours | the location column already shows the bag | nothing |
| `set show` | no kinds to filter | nothing |

---

## Checklist for the next script

- [ ] Every regex built from captured game text, with a sample in a comment and in a spec
- [ ] Command replies through `Lich::Util.capture_command`, one command at a time
- [ ] Game state from Lich (`Inventory`, `GameObj`, `XMLData`), not parsed from display text
- [ ] Item kinds from gameobj-data `type`
- [ ] No permanent process unless watching the stream is the point
- [ ] No persistent state you can't re-check against the game
- [ ] Items acted on by `#id`; names matched on word starts
- [ ] Settings in `CharSettings`; failures reported, never silently reset
- [ ] Output through `Lich::Messaging`, with game text escaped
- [ ] Pure parsing module, reload-safe constants, no blanket rescue
- [ ] Specs on real text, an offline Lich run, and one deliberately broken run

---

## Appendix A: escrivener.lic

The complete script, v1.0.0. It goes in the `scripts` repo as `scripts/escrivener.lic`. The `Parse`
module inside it holds all of the reply parsing and is what the spec in Appendix B tests.

````ruby
# frozen_string_literal: true

=begin

  Lists the spells on every scroll you are carrying, grouped by spell.

  Finds every scroll on you, in your hands or in any container you wear or hold (containers
  inside containers too), reads each one, and prints one line per spell with the scrolls that
  hold it. Scroll names are links that READ that scroll. Every run reads your scrolls again, so
  a spell you have invoked off a scroll is gone from the list.

  ;escrivener                          list every spell on the scrolls you carry
  ;escrivener <spell number or name>   only that spell, e.g. ;escrivener 1115 or ;escrivener bravery
  ;escrivener help                     this text

  Based on scriv.lic by Kyrandos.

            author: Elanthia-Online
      contributors: Kyrandos
              game: Gemstone
              tags: scrolls, spells, inventory, magic
          requires: Lich >= 5.25.1
           version: 1.0.0

  1.0.0 (2026-12-11)
    - initial release, based on scriv 1.4.0
    - finds scrolls anywhere on you, with nothing to set up
    - shows where each scroll is and marks spells in vibrant ink
    - names scrolls that are blank, in a closed container, or did not answer instead of leaving them out

=end

module EScrivener
  %i[Scroll].each { |name| remove_const(name) if const_defined?(name, false) }

  # Pure parsing of game replies and item names, kept apart from the game I/O.
  module Parse
    # Drop constants left by an earlier run this session so a restart loads the
    # current definitions without already-initialized warnings.
    %i[SPELL_LINE BLANK_LINE NOT_FOUND ARTICLE Entry Reading].each do |name|
      remove_const(name) if const_defined?(name, false)
    end

    # READ replies, after tags are stripped:
    #   It takes you a moment to focus on the aged scroll.
    #   On the aged scroll you see
    #       (109) Dispel Invisibility in vibrant ink
    #       (1102) Limb Repair
    # (LOOK AT gives only "There are 2 spells inscribed on the aged scroll."; READ lists them.)
    SPELL_LINE = /\A\s*\((\d+)\)\s+(.+?)(\s+in vibrant ink)?\s*\z/
    BLANK_LINE = /\AOn the .+ you see\s*\z/
    NOT_FOUND  = /I could not find what you were referring to\.|What were you referring to\?/
    ARTICLE    = /\A(?:an?|some|the)\s+/i

    Entry = Struct.new(:num, :name, :vibrant)
    # status is :spells, :blank, :other (no spell list, e.g. a redeemable palimpsest or a note),
    # :missing (it was moved before it was read), :no_reply (the game did not answer in time)
    # or :closed (it is inside a closed container, so it was not read).
    Reading = Struct.new(:status, :spells)

    module_function

    def text(line)
      line.to_s.gsub(/<[^>]*>/, '').gsub('&gt;', '>').gsub('&lt;', '<').gsub('&quot;', '"')
          .gsub('&apos;', "'").gsub('&amp;', '&').strip
    end

    # "a luminous scroll" -> "luminous scroll"
    def short_name(name)
      name.to_s.sub(ARTICLE, '')
    end

    # @param lines [Array<String>, nil] the XML lines of a complete READ reply, nil when there was none
    def read_reply(lines)
      return Reading.new(:no_reply, []) if lines.nil? || lines.empty?

      text = lines.map { |line| text(line) }
      spells = text.filter_map do |line|
        m = SPELL_LINE.match(line)
        Entry.new(m[1].to_i, m[2], !m[3].nil?) if m
      end
      return Reading.new(:spells, spells.uniq(&:num)) unless spells.empty?
      return Reading.new(:missing, []) if text.any? { |line| line.match?(NOT_FOUND) }
      return Reading.new(:blank, []) if text.any? { |line| line.match?(BLANK_LINE) }

      Reading.new(:other, [])
    end

    # A spell number matches exactly; anything else matches part of the spell's name.
    def spell_filter(query)
      return nil if query.to_s.strip.empty?
      return ->(entry) { entry.num == query.to_i } if query.match?(/\A\d+\z/)

      ->(entry) { entry.name.downcase.include?(query.downcase.strip) }
    end
  end

  Scroll = Struct.new(:id, :name, :where, :reading)

  def self.say(message)
    Lich::Messaging.msg('info', "[escrivener] #{message}")
  end

  # The XML lines of the reply to command, hidden from the game window, or nil
  # when the game did not send all of it in time.
  def self.capture(command, start_pattern)
    capture = Lich::Util.capture_command(command, start_pattern, quiet: true, silent: true, usexml: true, timeout: 5)
    capture.lines if capture.complete?
  end

  # The containers holding item, innermost first.
  def self.ancestors(item)
    chain = []
    parent = item.parent_item
    while parent && chain.size < Lich::Common::Inventory::MAX_TREE_DEPTH
      chain << parent
      parent = parent.parent_item
    end
    chain
  end

  # Held, worn, or inside something held or worn; not on the ground.
  def self.on_you?(item, chain)
    top = chain.last || item
    top.held? || top.worn?
  end

  def self.place(item, chain)
    return 'right hand' if item.in_right_hand?
    return 'left hand' if item.in_left_hand?

    chain.map { |container| Parse.short_name(container.name) }.join(' in ')
  end

  def self.gather
    snapshot = Lich::Common::Inventory.refresh
    return nil unless snapshot

    scrolls = snapshot.all.filter_map do |item|
      next unless item.type.to_s.split(',').include?('scroll')

      chain = ancestors(item)
      next unless on_you?(item, chain)

      reading = Parse::Reading.new(:closed, []) if chain.any?(&:closed?)
      Scroll.new(item.id, Parse.short_name(item.name), place(item, chain), reading)
    end
    scrolls.each do |scroll|
      scroll.reading ||= Parse.read_reply(capture("read ##{scroll.id}", /exist="#{scroll.id}"|#{Parse::NOT_FOUND}/))
    end
  end

  def self.link(scroll, label = scroll.name)
    Lich::Messaging.make_cmd_link(label, "read ##{scroll.id}")
  end

  def self.encode(text)
    Lich::Messaging.xml_encode(text)
  end

  # "aged scroll (backpack), burnt scroll x2* (satchel)": one label per scroll name and place,
  # linked to the first of them; * marks spells in vibrant ink.
  def self.holders(pairs)
    pairs.group_by { |scroll, entry| [scroll.name, scroll.where, entry.vibrant] }.map do |(name, where, vibrant), group|
      count = group.size > 1 ? " x#{group.size}" : ''
      "#{link(group.first.first, name)}#{count}#{vibrant ? '*' : ''} (#{encode(where)})"
    end.join(', ')
  end

  def self.report(scrolls, filter)
    by_spell = Hash.new { |hash, key| hash[key] = [] }
    scrolls.each do |scroll|
      scroll.reading.spells.each { |entry| by_spell[entry.num] << [scroll, entry] if filter.nil? || filter.call(entry) }
    end

    _respond Lich::Messaging.msg_format('bold', "Scrolls: #{scrolls.size} on you, #{by_spell.size} different spells")
    if by_spell.empty?
      _respond(filter ? '  None of your scrolls hold that spell.' : '  No spells found on your scrolls.')
    else
      by_spell.sort.each do |num, pairs|
        _respond "  #{encode("(#{num}) #{pairs.first.last.name}")}  #{pairs.size}: #{holders(pairs)}"
      end
      _respond '  * in vibrant ink' if by_spell.values.flatten(1).any? { |_scroll, entry| entry.vibrant }
    end
    report_unlisted(scrolls, filter)
  end

  # Scrolls that did not show a spell list. With a spell filter only the unread ones matter:
  # they might hold that spell.
  def self.report_unlisted(scrolls, filter)
    notes = {
      closed: 'in a closed container, open it and run ;escrivener again',
      no_reply: 'no answer from the game, run ;escrivener again',
      missing: 'moved before it could be read',
      blank: 'blank',
      other: 'no spell list'
    }
    notes = notes.slice(:closed, :no_reply) if filter
    notes.each do |status, note|
      group = scrolls.select { |scroll| scroll.reading.status == status }
      next if group.empty?

      labels = group.map { |scroll| "#{link(scroll)} (#{encode(scroll.where)})" }
      _respond "  #{encode(note.capitalize)}: #{labels.join(', ')}"
    end
  end

  def self.help
    respond <<~HELP
      escrivener - lists the spells on the scrolls you carry
        ;escrivener                          list every spell on your scrolls
        ;escrivener <spell number or name>   only that spell, e.g. ;escrivener 1115 or ;escrivener bravery
      Scrolls anywhere on you are found, in containers inside containers too.
      Scroll names are links that READ the scroll.
    HELP
  end

  def self.run(args)
    return help if args.match?(/\Ahelp\z/i)

    scrolls = gather
    return say('The game did not send your inventory. Try again in a moment.') unless scrolls

    report(scrolls, Parse.spell_filter(args))
  end
end

EScrivener.run(Script.current.vars[0].to_s.strip)
````

## Appendix B: spec

`spec/scripts/escrivener_spec.rb` in the `scripts` repo. It uses the repo's `spec/spec_helper.rb`
(`find_lic_source`, `extract_lic_module`) to pull the `Parse` module out of the script and run it on
real reply lines with the ids changed. Run with `bundle exec rspec spec/scripts/escrivener_spec.rb`.

````ruby
# frozen_string_literal: true

require_relative '../spec_helper'

# Spec for escrivener.lic. The script needs the Lich runtime, so its pure Parse
# module (constants and reply parsing) is extracted verbatim and module_eval'd
# into a spec-local Harness. Reply lines are from real game logs, with ids changed.
module EScrivenerSpec
  SOURCE_PATH = find_lic_source('escrivener.lic', from: __dir__)
  SOURCE = File.read(SOURCE_PATH)

  module Harness; end
  Harness.module_eval(extract_lic_module(SOURCE, 'Parse', source_path: SOURCE_PATH), SOURCE_PATH)
end

RSpec.describe 'escrivener.lic Parse' do
  subject(:parse) { EScrivenerSpec::Harness::Parse }

  describe '.read_reply' do
    it 'lists spells in vibrant and plain ink' do
      lines = [
        'It takes you a moment to focus on the <a exist="5491322" noun="scroll">aged scroll</a>.',
        'On the <a exist="5491322" noun="scroll">aged scroll</a> you see',
        '    (109) <a exist="5491322" coord="2524,1994" noun="109">Dispel Invisibility</a> in vibrant ink',
        '    (1115) <a exist="5491322" coord="2524,1994" noun="1115">Wither</a>',
        '<prompt time="1795416305">&gt;</prompt>'
      ]
      reading = parse.read_reply(lines)
      expect(reading.status).to eq(:spells)
      expect(reading.spells.map(&:to_a)).to eq([[109, 'Dispel Invisibility', true], [1115, 'Wither', false]])
    end

    it 'decodes entities in spell names' do
      lines = ['On the <a exist="1" noun="scroll">burnt scroll</a> you see',
               '    (503) <a exist="1" noun="503">Thurfel&apos;s Ward</a> in vibrant ink']
      expect(parse.read_reply(lines).spells.first.name).to eq("Thurfel's Ward")
    end

    it 'keeps the spell list when a count line comes before it' do
      lines = ['There are 2 spells inscribed on the <a exist="1" noun="palimpsest">shimmering palimpsest</a>.',
               'On the <a exist="1" noun="palimpsest">shimmering palimpsest</a> you see',
               '    (302) <a exist="1" noun="302">Smite</a>', '    (211) <a exist="1" noun="211">Bravery</a>']
      expect(parse.read_reply(lines).spells.map(&:num)).to eq([302, 211])
    end

    it 'finds no spell list in a count-only reply' do
      lines = ['It takes you a moment to focus on the <a exist="1" noun="vellum">ink-stained vellum</a>.',
               'There are 3 spells inscribed on the <a exist="1" noun="vellum">ink-stained vellum</a>.']
      expect(parse.read_reply(lines).status).to eq(:other)
    end

    it 'tells blank, missing, unanswered and non-spell scrolls apart' do
      expect(parse.read_reply(['On the <a exist="1" noun="scroll">torn scroll</a> you see', '']).status).to eq(:blank)
      expect(parse.read_reply(['I could not find what you were referring to.']).status).to eq(:missing)
      odd = ['The ancient writing on the <a exist="1" noun="scroll">ancient scroll</a> is impossible to decipher, try REDEEMing it instead.']
      expect(parse.read_reply(odd).status).to eq(:other)
      expect(parse.read_reply(nil).status).to eq(:no_reply)
      expect(parse.read_reply([]).status).to eq(:no_reply)
    end
  end

  describe '.short_name' do
    it 'drops the leading article only' do
      expect(parse.short_name('a luminous scroll')).to eq('luminous scroll')
      expect(parse.short_name('some bloodstained vellum')).to eq('bloodstained vellum')
      expect(parse.short_name('a sheet of burnt vellum')).to eq('sheet of burnt vellum')
      expect(parse.short_name('scroll')).to eq('scroll')
    end
  end

  describe '.spell_filter' do
    let(:wither) { EScrivenerSpec::Harness::Parse::Entry.new(1115, 'Wither', false) }

    it 'matches a number exactly or part of a name' do
      expect(parse.spell_filter('1115').call(wither)).to be true
      expect(parse.spell_filter('111').call(wither)).to be false
      expect(parse.spell_filter('WITH').call(wither)).to be true
      expect(parse.spell_filter('  ')).to be_nil
    end
  end

  it 'reloads without already-initialized constant warnings' do
    body = extract_lic_module(EScrivenerSpec::SOURCE, 'Parse')
    expect { EScrivenerSpec::Harness.module_eval(body) }.not_to output(/already initialized/).to_stderr
  end
end
````

## Appendix C: offline test fixture

A GS4 game stream for lich-5's stream-replay harness (`spec/support/stream_replay`). It is
anonymized; the reply formats come from real logs. It needs the driver patch in Appendix D:

- `<!-- await-sent: REGEX -->` holds the replay until the script has sent a matching command;
- `{{1}}` is filled with the first capture group of that match, the request id
  `Inventory.refresh` sends.

````xml
<mode id="GAME"/>
<playerID id='700001'/>
<settingsInfo  client="1.0.1.28" major="32" crc='1009451187' instance='GS4'/>
<app char="Aldric" game="GS" title="GemStone IV: Aldric"/>
<streamWindow id="main" title="Story" location="center" target="drop" resident="true"/>
<endSetup/>
### stream-replay:body-below ###
<right exist="9000001" noun="vellum">ink-stained vellum</right><left>Empty</left>
<prompt time="1795416300">&gt;</prompt>
<!-- await-sent: _inventory manager (\S+) -->
<inventoryManager id='{{1}}' room='230007'><i id='9000001' loc='righthand,player' name="an,ink-stained,vellum" weight='1'/><i id='9100001' loc='worn,player' name="a mottled,vruulskin,backpack" weight='5' in_max='100'/><i id='9200001' loc='in,9100001' name="an,aged,scroll" weight='1'/><i id='9200002' loc='in,9100001' name="an,aged,scroll" weight='1'/><i id='9200003' loc='in,9100001' name="a,greyed,palimpsest" weight='1'/><i id='9200009' loc='in,9100001' name="a,pure,potion" weight='1'/><i id='9100003' loc='in,9100001' name="a leather,scroll,case" weight='2' in_max='10'/><i id='9200004' loc='in,9100003' name="a,luminous,scroll" weight='1'/><i id='9100002' loc='worn,player' name="a brushed,nubuck,satchel" weight='2' flags='closed' in_max='50'/><i id='9200005' loc='in,9100002' name="a,shimmering,parchment" weight='1'/><i id='9300001' loc='atfeet,player' name="a,torn,scroll" weight='1'/></inventoryManager>
<prompt time="1795416301">&gt;</prompt>
<!-- await-sent: read #9000001 -->
It takes you a moment to focus on the <a exist="9000001" noun="vellum">ink-stained vellum</a>.
There are 3 spells inscribed on the <a exist="9000001" noun="vellum">ink-stained vellum</a>.
<prompt time="1795416302">&gt;</prompt>
<!-- await-sent: read #9200001 -->
It takes you a moment to focus on the <a exist="9200001" noun="scroll">aged scroll</a>.
On the <a exist="9200001" noun="scroll">aged scroll</a> you see
    (109) <a exist="9200001" coord="2524,1994" noun="109">Dispel Invisibility</a> in vibrant ink
    (1102) <a exist="9200001" coord="2524,1994" noun="1102">Limb Repair</a> in vibrant ink

<prompt time="1795416303">&gt;</prompt>
<!-- await-sent: read #9200002 -->
It takes you a moment to focus on the <a exist="9200002" noun="scroll">aged scroll</a>.
On the <a exist="9200002" noun="scroll">aged scroll</a> you see
    (109) <a exist="9200002" coord="2524,1994" noun="109">Dispel Invisibility</a> in vibrant ink
    (1115) <a exist="9200002" coord="2524,1994" noun="1115">Wither</a>

<prompt time="1795416304">&gt;</prompt>
<!-- await-sent: read #9200003 -->
The ancient writing on the <a exist="9200003" noun="palimpsest">greyed palimpsest</a> is impossible to decipher, try REDEEMing it instead.
<prompt time="1795416305">&gt;</prompt>
<!-- await-sent: read #9200004 -->
It takes you a moment to focus on the <a exist="9200004" noun="scroll">luminous scroll</a>.
On the <a exist="9200004" noun="scroll">luminous scroll</a> you see
    (1115) <a exist="9200004" coord="2524,1994" noun="1115">Wither</a>

<prompt time="1795416306">&gt;</prompt>
````

## Appendix D: replay driver patch and test run

**Driver patch.** lich-5's replay driver normally plays the stream on a fixed schedule and never
answers the script. This patch to `spec/support/stream_replay/driver.rb` (applied to a throwaway lich-5
checkout, not committed anywhere) makes the fixture wait for the script's commands:

````diff
@@ def run
         game_input = +''
+        @game_input = game_input
@@ def feed(conn, snapshot_path)
-      @fixture.body_lines.each do |line|
-        write_line(conn, line)
+      captured = []
+      @fixture.body_lines.each do |line|
+        if (m = line.match(/\A<!-- await-sent: (.*) -->\s*\z/))
+          re = Regexp.new(m[1])
+          wait_until(10, "sent #{m[1]}") { @game_input.match?(re) }
+          captured = Array(@game_input.scan(re).last)
+          next
+        end
+        line = line.gsub(/\{\{(\d)\}\}/) { captured[Regexp.last_match(1).to_i - 1].to_s }
+        write_line(conn, line)
````

**Test copy of the script.** The run uses a copy of `escrivener.lic` with two lines added before the
last line:

- one copies `gameobj-data.xml` (generated with `bin/migrate` in the `scripts` repo) into the offline
  Lich's empty data directory, which real installs already have;
- one waits for the fixture's first state (the scroll in hand) before the script starts scanning.

```ruby
FileUtils.cp('/path/to/dist/gameobj-data.xml', DATA_DIR)
wait_until { GameObj.right_hand&.id }
EScrivener.run(Script.current.vars[0].to_s.strip)
```

**Run and expectations.** `run_lic.rb` is a small wrapper that starts the replay driver with the
script, then checks the client output (`--expect`, `--forbid`) and the commands sent to the game
(`--expect-sent`):

```bash
bundle exec ruby run_lic.rb --lich <lich-5 checkout> --script escrivener.lic \
  --stream escrivener_inv_stream.xml \
  --expect-sent '^_inventory manager ' \
  --expect-sent '^read #9000001$' --expect-sent '^read #9200001$' --expect-sent '^read #9200002$' \
  --expect-sent '^read #9200003$' --expect-sent '^read #9200004$' \
  --expect 'Scrolls: 6 on you, 3 different spells' \
  --expect '\(109\) Dispel Invisibility  2: aged scroll x2\* \(mottled vruulskin backpack\)' \
  --expect '\(1115\) Wither  2: aged scroll \(mottled vruulskin backpack\), luminous scroll \(leather scroll case in mottled vruulskin backpack\)' \
  --expect 'In a closed container, open it and run ;escrivener again: shimmering parchment \(brushed nubuck satchel\)' \
  --expect 'No spell list: ink-stained vellum \(right hand\), greyed palimpsest' \
  --forbid 'read #9200009' --forbid 'read #9200005' --forbid 'read #9300001' \
  --forbid 'torn scroll' --forbid 'moment to focus'
```

This passed on lich-5 `main` and on the v5.25.1 tag. A copy with the "on you" check removed
(`next unless on_you?(item, chain)` replaced by `nil`) failed, as it should. A second run with no
inventory reply in the stream printed `The game did not send your inventory. Try again in a moment.`
