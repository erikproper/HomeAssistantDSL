** TODO 

## Purchases

1. Optical water meter reader (AI-on-the-edge), checked 2026-12-02. Either:
   - (preferred) the project's own AI-On-The-Edge-Cam (Prokyber, Czechia; ESP32-S3, 8 MB PSRAM,
     OV2640 and antenna included, about $36): out of stock at
     https://e-shop.prokyber.com/product/ai-on-the-edge-cam-esp32-s3-with-poe-sd-camera/ and on
     Tindie -- ask to be notified; or
   - parts: an ESP32-CAM (AI-Thinker) with **4 MB PSRAM** (stated on the listing; without it the
     firmware won't run) plus its ESP32-CAM-MB USB base (Amazon.de, AZ-Delivery, Berrybase; a
     two-pack gives a spare); an OV2640 on a 75 mm flat cable, 24-pin 0.5 mm, preferably a wide
     angle (120/160 degree) lens for the ~8-9 cm distance (eBay.de).
   Plus, either way: a small microSD (2-16 GB, at most 32; FAT32, one MBR partition, 32 KB
   clusters, not exFAT -- buy two, cards are the usual boot problem), a 5 V supply of at least 1 A
   with a micro-USB cable long enough for the shelf, and foam tape or a small holder for the
   camera. Check first that Wi-Fi reaches the meter.

2. Front-door window/door LED panel (item 67), from Erik's ESP32 discussion of 2026-12-04: an
   ESP32 DevKit V1 (30-pin); 8 yellow 5 mm LEDs (diffused) with snap-in panel bezels for the lid;
   8 resistors of 330-470 Ohm (470 gives about 3 mA per LED, enough for a hallway at night); a
   small project box (about 115 x 90 x 55 mm); a USB-A charger with an open-end USB-A cable (USB-A,
   not USB-C: a USB-C supply gives no 5 V to bare wires); female-to-male Dupont wires to the lid's
   LEDs, so the lid opens freely. To mount the board: two 400-point breadboards joined (the DevKit
   spans one board's full width), or, to stay up for years, a perfboard or screw-terminal breakout.

## Manually (Erik) extend coverage

0. Music Assistant

1. check suggested in both locations
VIE
JLI

2. Ensure we have now all the integrations we need.
VIE
JLI

3. Check for more of the existing integrations, like fritzbox, ems-esp, etc.

4. EMS heater device. More imports? Its via_device by hand: EMS-ESP's discovery carries no
   availability topics, so there was nothing to derive it from (the Zigbee and Z-Wave devices got
   theirs on 2026-11-02): "via_device: integration.ems2mqtt forced;" in utility.heater's block.
 
## Migration & improvements

Priorities (Erik, 2026-11-15), beyond the FHEM radio issue (37): the handover document (32);
finishing Architecture.md and README.md (41); reviewing the code (33), which goes with the
other two.

32. A handover document (Erik, 2026-11-14; important, for the coming days): generate, per house,
    a PDF (generated LaTeX, following LATEX_CONVENTIONS.md; read only, never edited by hand) with
    everything someone else needs to run and manually edit the
    system when Erik can't -- e.g. after an accident, for his wife. Generated from the defs, so it
    stays current with every change. A fixed section structure (to agree); per section, Erik's
    own hand-written text (an optional LaTeX fragment per section, <section>.tex in the
    output folder below) is merged in ahead of that section's generated part. A
    section can be hand-written only (e.g. what matters most, whom to trust, first steps).
    In EU English. Names through macros, never typed literally: a generated .sty defines, per
    device and entity, its names and facts, so the hand-written and generated text both write
    e.g. \EntityName{sensor:/apartment/office/media_drive} (the domain.entity_id, in \tt),
    \FriendlyName{...} (the UI name), \ModelOf{...}, and the like; every built-in name is set by
    a macro in \tt. A key the .sty doesn't define (a device or entity renamed or removed) is a
    LaTeX error, on purpose: it asks for the text to be updated. A "comment" field on devices
    and entities in the defs, carried into the document. Its quote escape (proposed, to agree): doubling, Pascal's
    way ("say ""on"" here"), so a \ stays a \ and LaTeX in a comment is written as is (strings
    take " or ' today, without any escape; parser_tokeniser.go).
    Built up step by step, in parallel with other work. The generator writes only into a folder
    Erik names: body.tex (the sections) and the name macros' .sty. Erik's own main.tex in that
    folder sets layout and title page, loads the .sty and inputs body.tex; the per-section
    hand-written fragments live there too, and body.tex inputs each one that exists.
    Generated contents, to settle: what the house has (hosts, integrations,
    devices per room, what each switch/rule does); how it hangs together (Physical/Logical/
    Conceptual.def, the generator, the coordinator, Zigbee2MQTT/Z-Wave/FHEM, main and ha2mqtt);
    the interfaces (URLs, SSH access, the HA and Zigbee2MQTT frontends); passwords and tokens
    (Settings.def, plus those that live outside the system: FRITZ!Box, cloud accounts, ...);
    everyday tasks step by step (change a battery, replace a sensor, re-pair a plug, restart a
    host, edit a .def, generate, deploy) and what to do when something is down; who to call.
    Since it holds passwords: it stays in each house's Documentation folder in Nextcloud (safe
    enough for these, Erik 2026-11-16), with the PDF also in $HOME/Nextcloud/Joint/SmartHome
    (setting ${documentation}), never in git (nor the generated .tex, nor LaTeX's .aux/.log,
    which hold the same text).
    Started 2026-11-16 (Architecture.md §9.5): generate writes body.tex and house.sty into each
    house's Documentation folder; the sections, the fragments, the name macros, and the rooms
    list (per space its entities, their devices, manufacturer and model) are there. Next: the
    other generated sections, HA's own composed names (\FriendlyName is <sphere>/<path> now),
    the comment field. Taking over the generator: the definitions moved to
    $HOME/Nextcloud/Joint/SmartLiving (2026-11-19, ~/SmartLiving links there); for Erik: have
    Nextcloud sync Joint to Paula's laptop, and install Go, git, the clone, the generator and
    LaTeX there (the architecture chapter's "Installing the generator").

33. Architectural review, code review and documenting
   - Review progress per Go file: REVIEW.md (not ready / ready / re-review / reviewed).
   - Order: (1) GO_* conventions, (2) shared parser stack, (3) Physical.def as one grammar,
     (4) the other .def files, (5) mechanical fixes and splitting generator.go, (6) comments and
     docs. Steps 1 and 2 are done; next is 3. Open from step 2: parse errors are still warnings
     (exit 0, output written); the conventions want no output from input that failed to parse --
     part of step 3, where each file gets one parser result. Also open from step 2, for step 3:
     positions count from the statement, not the file (the line-based readers hand over one
     statement at a time); a keyword such as "or" can still be taken as a name in a condition
     ("a and or b"); the new parser_*.go headers say "Vienna, Austria" (check with Erik).
   - Note (2026-09-05): GO_CONVENTIONS.md §7/§8 specifies a three-layer parser architecture
     (character stream -> tokeniser -> recursive-descent, CDL1 bool-returning style, no `error`
     returns from parse functions). The DSL frontend (Physical.def/Spaces.def parsing) does not
     follow this -- it's line-based `regexp.MustCompile`/`FindStringSubmatch` matching throughout,
     confirmed spanning at least 15 non-test files including the generic layer (`Physical_Parser.go`,
     `layers.go`, `expander.go`), not just the per-integration parsers. Flagged by Erik ahead of
     the code-review step above; expected to be remedied, but deliberately NOT attempted piecemeal
     inside unrelated feature work (e.g. the 2026-09-05 import-grammar unification, which
     stayed in the existing regexp style rather than migrating just the one file it touched) --
     needs its own dedicated pass given the scope (the whole DSL frontend, not one file).
   - Note (2026-09-29): concrete evidence of the cost of NOT having done this yet. A newline
     (and, earlier, a tab) not being treated as plain whitespace kept resurfacing as a real bug in
     new shapes -- first tabs inside a single line, then a one-liner "device X with" wrapped right
     after "with", then (found live, same day) an "is switched by" one-liner wrapped mid-expression
     -- because the line-based matching this item describes has no real notion of "whitespace"
     the way a proper character-stream tokeniser (already built once, correctly, for condition/value
     expressions in `parser_condition.go`) does. Patched pragmatically for now
     (`normalizeDefinitionWhitespace`/`joinWrappedStatementContinuations`, `defined.go`: any
     physical line not ending in a real terminator `;`/`:`, quote-aware, comment/blank-exempt, gets
     joined into the next) rather than waiting for this item -- but the real, durable fix is this
     item: a genuine character-stream/token-stream front end where newline is classified as
     ordinary whitespace throughout, not a per-construct patch job. Treat this as a concrete
     requirement/test case for whenever this pass actually happens, not just an aside.
   - Note (2026-10-05): audited both houses' Conceptual.def for any remaining "free floating"
     entity definitions (an `entity ...;` statement not positioned via a `device ... with: ...
     end;` block) -- Erik's own earlier complaint about the `switch.physical:heating_raw`/
     `flipped` pair (since migrated away). Confirmed clean: Vienna has zero; Junglinster's only
     candidates (7 sites, e.g. `sensors.house_heating_power_meter as furnace`/
     `node.sonos_office_left`) turned out to be the ALREADY-FIXED "wrapped one-liner `device X
     with`" shape from this item's own 2026-09-29 note above -- `joinWrappedStatementContinuations`
     already joins them correctly before `parser.go` ever sees them, confirmed live via
     `coordinator/discovery.yaml`/`devices.yaml` (correct gateway/leaf/area/node_entity for all 7,
     not a generic fallback). `extractEntityDeclaration` (`expander.go`) remains a structurally
     UNGATED catch-all, though -- it's reachable regardless of device-block nesting, so a genuinely
     malformed or unattached future `entity ...;` line would still silently succeed with no
     warning, same root cause as every other entry in this item. Another concrete case for the
     real character-stream/token-stream rewrite (gate the generic fallback to where the grammar
     actually allows it) rather than a point patch -- not fixed now, since this item's own pass is
     the right place for it, not a drive-by.
   - Note (2026-10-22, Erik): keep the `entity <spec> from <domain>.<label>;` form usable when
     cleaning the grammar. Item 16 makes it unnecessary in most lines (a capability named after
     its entity's last path segment, or after its domain), but it stays for the cases where the
     capability's name and the entity's path legitimately differ.

37. FHEM/FS20 integration

    Status (2026-11-08): FHEM is installed on Junglinster's protocols-server-2 (CUL) and -3 (FHZ),
    reached by "integration fhem" (Architecture.md §6.19); the governor runs next to the
    coordinator, with "integration governed" (§6.20); the FS20 test switch works end to end from
    Home Assistant up to the radio (sending only). Plan, decisions and next steps:
    claude-notes/plans/governed-integration.md.

    Tested 2026-11-12/13 on real devices (Erik): the switch and dimmer learned 44444444 4411/4412 and
    follow Home Assistant, a proof of concept; the switch sent to by protocols-server-3, the dimmer
    by protocols-server-2 (only the first of "heard by" sends). The governor's FS20 budget holds
    9 s since 2026-11-15 (the CUL's measured maximum; it held 36 s, so fast flipping got LOVF).
    Checked on site the same day (Erik flipping both fast): no LOVF, held commands sent late, the
    latest one per device kept. The FHZ on protocols-server-3 (the switch) wasn't measured.

    DuoFern works (built 2026-11-13, option A, README): the old setup's one stick on
    protocols-server-3 (behind protocols-server-2's USB extension cable it never initialised),
    code 6FEDCB in Settings.def; the RolloTron 406DDD is utility.test_rollotron ->
    cover.social_house_test_rollotron, tested from HA and on site by Erik (2026-11-14); it stays
    a test device, no real window planned (Erik). FS20 left in Junglinster: only switches, no
    sensors or transmitters (Erik).

    The test dimmer is a governed light too (brightness, "on at 60 %", default off). The plan's
    step 4 waits as item 56.

    Note (2026-09-22, architectural decision, not yet designed in detail): some integrations
    (FHEM is the motivating case) bridge devices that accept on/off commands but never report
    their own state back. Relaying the command alone (FHEM2MQTT's job) isn't enough -- something
    needs to remember the "expected" state and periodically re-broadcast/re-enforce it, since
    there's no device-reported feedback loop to rely on.

    Decided: this "expected state + periodic re-enforcement" responsibility does NOT belong inside
    the coordinator, even though it first looked like a natural extension of it. The coordinator's
    job is COORDINATIVE ("what is available", discovery/existence bookkeeping) -- this new
    responsibility is OPERATIONAL (actually exchanging state/command messages, materially part of
    keeping devices in their expected state). Consequences:
    - It should be its own separate "role" on the Event Bus, a program and service of its own
      (the governor, next to the coordinator on its machine, Erik 2026-11-08) -- not folded into
      the existing coordinator process.
    - It needs to be held to a materially HIGHER reliability bar than the coordinator: an
      operational-role crash means devices can silently drift from their expected state (a real
      user-facing failure), whereas a coordinator crash (like the Junglinster incident this same
      day, see memory: project_junglinster_coordinator_crash_loop_2026_09_22.md) does NOT affect
      live state/command exchange at all -- FHEM2MQTT-style relays keep working regardless of
      whether the coordinator is up. This is the reasoning for why the coordinator, as currently
      built, is allowed to be less bulletproof than a component like this one would need to be.

    Decided 2026-11-02 (from item 26, Erik): of the four kinds of logical-layer work -- clustering
    capabilities, timing, derivation from other devices, abstracted entities covering a device's
    shortcomings -- only the last is operational, and it goes into this separate component; FHEM
    is its first case. Timing stays as built: template entities on main (Architecture.md).
    Before designing: by then the Home Assistant community will likely have settled its stance
    on running radios via ESPHome (Erik), which may change how FHEM/FS20 is reached at all.

    Decided 2026-11-07 (Erik, from the Shelly layer of integration mqtt): FHEM gets a layer of the same shape -- a
    statement inside the device ("fhem ...;", like "shelly "<id>";") that implies the topics,
    metadata and liveness from a family table, with the capabilities still listed by label
    (claude-notes/plans/shelly-layer.md). FHEM's own topics are ours (controlled), unlike Shelly's.

    Discussion (Erik, 2026-11-08); planning started in claude-notes/plans/governed-integration.md.
    Decided since: the "indirect" integration is called "governed"; a radio signal is sent "on by
    doing <button>". The discussion, in Erik's terms:
    - Distinguish (1) devices with a reliable two-way connection -- true light/switch/... devices;
      FHEM's syntax for them is platform-specific and "messy", so sub-integrations still make sense
      -- from (2) devices we "talk" with by radio (also IR and Bluetooth, across integrations,
      triggered by the FHEM/FS20 case), with at most indirect reports of their state.
    - For (2): define outgoing radio signals (FS20) as button capabilities, with a value as
      parameter (on, off, 50%), incoming ones as event capabilities, and create an "indirect"
      integration type at the physical level (needs a better name).
    - The indirect integration defines devices (with their metadata), controls them through
      buttons, and possibly updates their actual state from sensor/event reports. These buttons,
      sensors and events may come from any other integration. It needs its own application,
      running next to the coordinator.
    - Example: the FHEM integration defines a button that makes all known FHEM installations listen
      to its topic, and in parallel send an on/off signal to the FS20 device. The indirect
      integration uses it (and possibly buttons of other radios) to define a switch with an
      "enforced every X" and "optimistic" approach: the state assumed to exist (optimistic) is
      re-sent on the radio through the buttons every X.
    - Another device (of another integration) may let us observe the actual state: a "state
      confirmation" linked to an event, which updates the indirect device's internal shadow state.
      A discrepancy between the reported state and the desired/assumed state leads to immediate
      enforcement of the desired state. Hence "indirect" -- apt, though not the best name.
    - Both FHEM radios are in scope (Erik, 2026-11-08): FS20 and DuoFern -- a cover system,
      reached through FHEM with a dongle, not (yet) supported by Home Assistant itself.
    - Radio-specific (e.g. FS20) throttle groups that limit the requests the indirect
      application sends to a radio: built, as the governor's budget per radio channel (a token
      bucket at the channel's duty cycle, holding what the CUL holds: 9 s since 2026-11-15).

41. Publish -- Architecture.md should be ready for others to read, alongside an up-to-date
    README.md, on GitHub.

    Before then: `metaOptionalReloadServices`'s Jinja-templated "try every optional reload service,
    skip whichever doesn't exist" trade-off (remote_instance_meta_control.go) is noisier than
    intended -- found live 2026-09-10, template.reload/command_line.reload etc. each raise their
    own persistent HA Repair issue on any instance that doesn't have that domain, instead of the
    single load-time warning an unwrapped call would have given. Not a functional bug (continue_on_
    error already keeps the reload itself working), but looks unpolished for a wider audience --
    fix before publishing, e.g. by scoping which optional services get tried per instance instead
    of trying all of them everywhere.

    Possibly upgraded from cosmetic to functional (found live 2026-09-11, testing the sun/daylight
    hassbridge migration on Vienna's protocols-server-2): a meta-reload request there logged
    `Error executing script. Service not found for call_service at pos 3: Action template.reload
    not found` on EVERY attempt (both the original deploy's own trigger and a manual retry), and
    the newly-deployed daylight/node/solar_elevation reporting automations -- which trigger on the
    "automation_reloaded" event `automation.reload` (called dead last in this same script) is
    supposed to emit -- never fired either time. Not confirmed whether `continue_on_error` is
    genuinely failing to reach the later steps, or whether automation.reload DID run and something
    else is the reason our automations didn't see the event; parked per Erik's own instruction,
    not investigated further this session. Worth checking specifically when this item is picked up.

    Third occurrence, 2026-09-22/23 (Junglinster, the `environment.weather` device's
    `sensor.physical_terrace_weather_pressure`) ROOT-CAUSED: a BRAND-NEW template sensor file,
    correctly deployed to `/config/entities/template/sensor/physical/...` (confirmed via direct file
    read), stayed genuinely absent from the running instance until a MANUAL YAML reload, despite the
    deploy's own `PublishMetaReload` -> `homeassistant.reload_all` firing correctly. Root cause,
    confirmed via HA's own upstream tracker: both houses' generated `configuration.yaml` route
    EVERY domain (template, automation, binary_sensor, sensor, switch, script, scene, the input_*
    helpers -- all of it) through `homeassistant: packages: !include_dir_named integrations`, and
    Home Assistant has a long-standing, wontfix upstream limitation that **packages are never
    reprocessed by any reload service** -- not `<domain>.reload`, not `homeassistant.reload_all`
    (just a loop over those same per-domain hooks), and not even `homeassistant.reload_core_config`
    (github.com/home-assistant/core#12069, "Reload core config does not load packages," closed
    wontfix). Only a full restart re-runs the package merge. This isn't a narrow "new files
    specifically" gap -- it means `reload_all` is architecturally a no-op for this project's ENTIRE
    generated native-instance config, which reframes the 2026-09-10/09-11 incidents above as the
    exact same root cause, not a separate flaky-service problem. Full analysis, sources, and the
    live investigation transcript: this session's chat, 2026-09-23.

    DONE+DEPLOYED 2026-09-23: `configuration.yaml` generation (generator.go's `integrationDefs`/
    `generateConfigurationFile`, plus `remote_instance_automations.go`'s remote-instance skeleton)
    reworked to drop the `packages:` wrapper entirely -- confirmed every per-domain
    `integrations/<domain>.yaml` file was always a single `!include*` line for exactly ONE domain,
    never genuine cross-domain package grouping, so nothing was lost. Each domain (template,
    automation, binary_sensor, sensor, switch, script, scene, the input_* helpers, tts) is now a
    plain top-level key in `configuration.yaml` (`<domain>: !include integrations/<domain>.yaml`),
    restoring normal per-domain reload semantics -- `homeassistant.reload_all` should now actually
    work for this project's generated config, closing the 2026-09-10/09-11/09-22 incidents above.
    Deployed to all four live instances (Vienna main + ha2mqtt, Junglinster main + ha2mqtt), each via
    file deploy + a one-time `homeassistant.restart` (this specific structural change needs a
    restart to take effect the first time -- the same packages limitation being fixed here), each
    cross-checked healthy after (HTTP 200, zero config/setup errors, entity registry counts intact:
    128/1078/739/5287 respectively). Full test suite green throughout
    (TestGenerateInstanceAutomationTreesWritesMainAndRemoteTrees updated to assert the new plain-key
    shape instead of the old packages one).

56. (when FS20 sensors or transmitters come; Junglinster has only FS20 switches now, Erik) The
    governed plan's step 4 (claude-notes/plans/governed-integration.md): confirmations (the
    shadow state, from another device's report), the de-doubled transmitters and sensors. An FS20
    remote is a set of buttons (Erik): its presses become conceptual button events, and dimming
    is stepwise by rules, as for the Zigbee dimmers.

59. (when a Matter device is needed, or for someone else who wants Matter in the model-driven,
    federated approach) Thread and Matter run in both houses (README.md, operational notes), but
    no Matter device yet: commission a first one through ha2mqtt (e.g. IKEA's Matter-over-Thread
    GRILLPLATS plug, about 9 EUR; a Wi-Fi Matter plug needs no Thread) and check its entities
    reach the bus. Only if Home Assistant's integration falls short: a bridge of our own, a small
    Go client of the Matter Server's websocket API on our own topics, as the governor is for FS20.

42. Complementary functionality for e.g. zwave2mqtt and zigbee2mqtt to add (with discovery) via a wrapper additional functionality that can only be done via a web UI. For instance, firmware updates, etc. Hmm. Maybe work with these projects to add more functionality via MQTT.

43. Future refinement (2026-08-23, not yet designed): replace the `.def` files with an integrated
    database representing the coordinator+transformer's actual current understanding of the
    conceptual and physical layers -- physical-layer content populated/kept live from what the
    integrations themselves discover (MQTT discovery, device_attr(), live-reported metadata),
    rather than hand-declared and re-generated from static text each `./configure` run -- while
    still allowing reconfiguration of key components (e.g. which `home_assistant <qualifier>`
    instances exist) through it. Large, cross-cutting shift from the current
    Definitions-directory-as-source-of-truth model; needs its own design pass once the MQTT
    migration has landed and the shape of "what the coordinator already knows live" is clearer.
    Reinforced by 2026-08-24's protocols-server-2 rollout: compile-time (generator-authored
    automations, `.def`-driven expected-entity lists) and run-time (coordinator's live MQTT state)
    are still two separate worlds today, stitched together only by redeploys and manual "reload
    YAML" steps on each HA instance -- a merged compile-time/run-time coordinator, backed by that
    same database and possibly its own web UI, would remove that whole class of "did you
    redeploy/reload yet" friction rather than just papering over it with better tooling. Genuinely
    orthogonal to item 16's own parser-rewrite scope (that's about HOW the DSL is parsed; this is
    about WHAT the source of truth even is).

44. Future refinement (2026-09-09, not yet designed): a generic, reversible rewriting strategy
    between "one topic, one JSON payload with several fields" and "several topics, one atomic
    value each, one topic per field" -- treating a JSON payload's own field names as if they were
    additional trailing topic-path segments, e.g. `a/b/c {"k": "1", "l": "2"}` <-> `a/b/c/k 1` +
    `a/b/c/l 2`, in both directions. Directly motivated by hassbridge_commands.go's
    domainStatePayloadTemplate (2026-09-09): MQTT vacuum's state schema needs its state_topic
    payload wrapped as `{"state": "$"}` JSON, a one-off, hand-rolled special case for exactly one
    domain, when what's actually needed is the general mechanism -- every other bridged domain's
    already-atomic per-topic value is just this same idea's degenerate one-field case, and a
    genuinely multi-field state (e.g. vacuum's state + battery_level + fan_speed together) would
    need it for real rather than being hand-extended per field. The user had an MSc student
    previously work on this exact theme (topic/JSON <-> topic-tree rewriting) --
    https://repositum.tuwien.at/handle/20.500.12708/220349 -- worth digging up as a starting point
    before designing this from scratch.

    Related, also found live 2026-09-09: THassBridgeCapability.ValueMap (remote_instance_entity_
    reporting.go's applyValueMap) is this project's first DEVICE-specific (not domain-generic)
    value translation -- a Roomba's own native vocabulary ("home", "run", ...) doesn't match HA's
    MQTT vacuum activity strings ("docked", "cleaning", ...), so Physical.def now lets one
    capability declare its own "map: "<from>" "<to>";" pairs. Handled as a one-off DSL feature for
    now, but it's the same class of problem as the topic/tree rewriting above (both are about
    reshaping a value/payload between two representations) -- worth considering together if/when
    this item is actually designed, rather than as two unrelated mechanisms.

    A second, concrete motivating case (2026-09-21): the same vacuum went into a real fault
    ("stuck near a cliff" -- the Roomba's own iRobot integration exposes this as a detailed error
    reason, likely an attribute alongside its bare `state`) that the bridge today has no way to
    surface at all, since `domainStatePayloadTemplate`'s `{"state": "$"}` wrapping only ever
    carries the one `state` field through -- the detailed reason is silently dropped, main HA only
    ever sees the generic "error" state with no explanation. Once this item's own topic/JSON
    rewriting mechanism exists, relaying that extra field becomes straightforward; on top of that,
    a further (separate, later) step would be a notification/alert layer that actually surfaces a
    vacuum (or any device) entering an error state to the user proactively, rather than requiring
    someone to notice a stalled cleaning cycle and go check the app -- not designed either, but
    worth keeping in mind as the actual end goal this data would serve.

45. Future refinement (2026-09-21, not yet designed, long-run/end-of-list item -- deliberately
    parked behind publishing): replace item 8's own Overkiz-through-HA approach (the Somfy
    Connexoon gateway currently integrated via Home Assistant's Overkiz integration, then bridged
    out to MQTT via hassbridge) with a small, dedicated MQTT gateway built directly on the
    `pyoverkiz` Python API -- using HA merely as an Overkiz-to-MQTT relay introduces unnecessary
    overhead once a purpose-built adapter is an option. FHEM also has an Overkiz integration and
    could expose the devices via MQTT instead, but FHEM itself is an increasingly legacy platform,
    not a direction worth building on.

    The gateway would talk to Connexoon/Overkiz directly, publish device state and availability via
    MQTT, and translate canonical MQTT commands (open/close/stop/position) into the corresponding
    Overkiz calls -- a lightweight protocol adapter analogous to the existing Z-Wave and Zigbee
    gateways, keeping every Overkiz-specific detail out of the DSL/generator and out of Home
    Assistant entirely. Once built, item 8's own hassbridge-based SOMFY cover wiring would need
    replacing with a plain discovery-kind integration talking to this new gateway instead.

    Should follow the Zigbee2MQTT/zwave2mqtt pattern completely, not just the state/command halves --
    i.e. the gateway publishes its own HA MQTT Discovery config topics too, self-describing each
    device the same way Z2M/zwave2mqtt already do, rather than requiring this project's own
    generator/coordinator to hand-author that config. That's what makes it useful beyond this
    project's own "federated via coordinator" architecture -- a plain singleton HA setup (no
    coordinator at all) can point its MQTT integration straight at this gateway and get working
    Overkiz devices with zero project-specific glue, the same way anyone can already point a bare HA
    instance at a Zigbee2MQTT broker. MQTT was designed for exactly this kind of IoT device
    integration -- worth leaning into that as far as it goes, rather than building another
    project-specific adapter shape.

47. Future refinement (2026-10-04, not yet designed): neither the Logical layer nor any Physical.def
    integration kind other than `home_assistant` (hassbridge, kind-3) can be "exported" to the cloud
    broker today. Researched, not yet built: `export` (`device <id> export with: ...; end;`,
    Architecture.md §6.12) is wired exclusively onto `THassBridgeDevice`
    (`integration_hassbridge_storage.go`'s own `Export bool` field) -- there is no
    `TLogicalDevice.Export` field, no `export` keyword recognised anywhere in
    `integration_logical_parser.go`, and no equivalent on `discovery`/`hosts`/`local`/`commandline`/
    `import` devices either. A Logical.def device that derives/combines several physical devices
    into one conceptual entity (e.g. the `server.xanadu`/`server.backups` unification, 2026-10-04)
    has no way to cross-post that combined result to another house's coordinator the way a plain
    hassbridge device already can. Would need a `TLogicalDevice.Export` field plus parser
    recognition, and a coordinator-side mechanism resolving a Logical.def device's own entity_id(s)
    the way `registerExportedHassBridgeDevices`/`crossPostHassBridgeToCloud`
    (Conceptual_DeviceExportRegistration.go/discoveryhassbridge.go) already do for a hassbridge
    device -- not yet designed.

48. Future refinement (moved from 26 on 2026-11-02; not needed at the moment, Erik): device-type
    templates -- a named template expanding into a whole device block (the "basic node" shape
    first); to scope: parameters, where declared, what else would use it.

49. Future refinement (moved from 26 on 2026-11-02; only when a real case comes up):
    "dependency on entity <id>;" and "dependency on availability of entity <id>;" for a raw
    entity on main (integration_logical_parser.go's header).

50. (was 32b; to observe) Utilise Netatmo's new webhooks? Or wait for HA to pick this up?
    Netatmo cuts polling rate limits from 1 March 2027 (developer email, per openHAB issue 22187);
    HA's integration still polls exactly our weather stations and air-quality monitors. Plan: wait
    for HA; re-check January 2027, else build a webhook receiver in the coordinator.
https://dev.netatmo.com/apidocumentation/webhooks

51. (was 32c; to observe) The deploy's reload check can't read Junglinster's log: system_log/list closes the websocket
    (1006, unexpected EOF) on every deploy there (seen three times 2026-11-05), so a reload error
    there goes unreported. Vienna's works. Likely the size of Junglinster's log in one message.
    Seen twice more 2026-11-08, after reloads that went fine (the new entities there, the error
    log clean). Besides the cause: the check should report a failed read as such, not as "reload
    reported errors". It did cost something on 2026-11-11: main's whole MQTT YAML reload had
    failed since the Zigbee2MQTT 2.14.3 update (an invalid template, fixed in 6cc3995), so no
    MQTT entity change took effect, and no deploy reported it. A fallback worth having: call
    mqtt.reload over REST, whose 400 answer names the failing file.

52. Shelly firmware (Erik, 2026-11-07: there will be more Shellies to update). The Shelly layer
    (claude-notes/plans/shelly-layer.md) could give each device an "update" entity that only signals
    an update -- installed and latest version from "info"'s "update" field (needs a value template
    for JSON), no command topic: the update itself is done by hand (Erik). Gen1 plugs on v1.11.8
    don't update themselves: their web page fails ("Could not get the timezone list"), and both
    /ota?update=true and /ota?url=<Shelly's own file URL> go from "updating" back to "pending"
    without a reboot (cause unknown). What worked (2026-11-07, shellyplug-6CC3D8 and -6CC43B to
    v1.14.0): serve the file on the house's network and point the device at it. The file per model
    is in https://api.shelly.cloud/files/firmware ("data" -> model code -> "url", e.g.
    http://firmware.shelly.cloud/gen1/SHPLG2-1.zip); on p-s-1 (192.168.178.85, firewall off):
    download it into a temporary directory, run "timeout 600 python3 -m http.server 8000 --bind
    192.168.178.85" there, and call http://<device>/ota?url=http://192.168.178.85:8000/<file>.zip.
    It fetched it at once and was updated within 20-40 s, its settings (MQTT, retain, update
    period, id) and topic tree unchanged.

53. (to observe, from the raw MQTT work, 2026-11-07) Two coordinator findings: a shadowed state
    topic's shadow messages arrived twice (harmless, same value; cause not known -- maybe the
    liveness "#" subscription overlapping the shadow's own); and switching a device to "is
    retained;" clears its shadows when the coordinator restarts, before main reloads, so its node
    read "off" for those 2 minutes -- the deploy could reload main before restarting the
    coordinator in that case.

54. Junglinster's office innr plugs drop from Zigbee (found 2026-11-09). Baseline, Zigbee2MQTT
    logs 2026-10-27..11-09: real drops (two failed pings) only of office plugs -- shredder 7,
    cycling_fans 7, mini_fans 8, media_drive 4 -- in bursts (the night of 11-01, 10-29, 11-09),
    with no office plug-switched device on at the time. Not the plugs (the two Vienna spares, SP
    220, dropped in Junglinster but not in Vienna; SP 220/120 have no newer firmware, the SP 240s
    are current), not the network's size (56 routers, 62 end devices). Network map 2026-11-09:
    office links strong (LQI 200-255), but of the powered routers that didn't answer the scan, 12
    of 13 are in the office, server room and storage room (the lights behind Z-Wave relays were
    off and don't count). Suspect: the Wi-Fi repeater 2-3 m from the plugs (Wi-Fi channel 6,
    Zigbee channel 11). Test: switch it off for a day or two, or move Wi-Fi to channel 11/13
    (then Thread on 15, not 25); then recount the drops and repeat the map.
    Test started 2026-11-09 evening: Junglinster's FRITZ!Box fixed on Wi-Fi channel 11 (all
    three repeaters followed at once; fritz-repeater-office is 192.168.178.126). Checked and
    excluded: the Sonos speakers are wired (no SonosNet; only the kitchen Move uses Wi-Fi). Vienna
    is on Wi-Fi 11 too (Zigbee 11, Thread 15 there). In a few days: recount the office drops
    against the baseline above, and request a new network map.
    2026-11-09 late evening (Erik saw them missing): office/cycling offline since 21:33 and
    office/cycling_fans since 23:37 (both SP 220), the latter after the channel change. Erik is in
    Vienna, so no power-cycling for now: check whether they come back by themselves (the mesh
    refreshing its routes), and keep counting from there; power-cycle them once someone is there.
    Re-pairing helps (Erik, 2026-11-10, with reports on the internet): office/shredder was
    re-paired 2026-11-01 12:17 (a fresh interview) after 7 drops the night before, and has not
    dropped once since. The two Vienna spares fit too -- they dropped in Junglinster and are fine in
    Vienna, where they were paired anew. So the main lead is now the plugs' pairing, not the place
    or Wi-Fi: re-pair cycling, cycling_fans, mini_fans and media_drive on site (an innr resets by a
    pattern of power cycles), keep Wi-Fi on 11, and count each plug's drops from its re-pairing.
    Re-paired 2026-11-13 (Erik, on site; Zigbee2MQTT's interviews, UTC): cycling 07:08,
    cycling_fans 07:31, mini_fans 07:40 -- all three online again, with their old names. Still to
    re-pair: media_drive. Count from those times: zigbee2mqtt's journal on p-s-1 (unit "zigbee"),
    two failed pings being a drop, as in the baseline.
    Not only the office: master_bedroom/left_table_lamp (a Philips bulb) had failed commands since
    2026-10-27, worsening (1-3 a day, 9 on 11-11, 29 on 11-12), then dropped off; Erik re-paired it
    2026-11-13 06:46 UTC. Count it too.
    New lead (2026-11-13): the coordinator stick. Junglinster's is Silicon Labs EmberZNet 7.5.1
    (Zigbee2MQTT's "ember" driver), since the p-s-1 rebuild around 2026-10-15 -- before that a TI
    stick, Z-Stack, as Vienna still has without drops (its journal starts 10-15, so drops before
    the change can't be checked). The pattern fits the stack, not the devices: plugs of two models
    and a Philips bulb degrade, then drop, and re-pairing (renewing what the stick keeps) cures
    them. media_drive (removed from Zigbee2MQTT 07:56 UTC) doesn't re-pair: it joined as
    0x0000000000000000 (07:50, the interview failing), then with its real address twice through
    office/shredder (08:37, 08:40), interviewed and left again within 20 s (the second time by
    itself), and at 08:45 (all routers open) wasn't heard at all. Next to the stick, joining on
    the stick only: joined 08:51:42 and 08:58, interviewed, left 18 s and 9 s later. Before the
    second leave, dozens of ROUTE_ERROR_ADDRESS_CONFLICT for network address 18849 and "An ID
    conflict was detected for network address '18849'" -- an address no device in Zigbee2MQTT
    has (a node on the network it doesn't know?); the stack then drops the address from its
    tables (herdsman's ezspIdConflictHandler only logs; its "kicked" is misleading). Such ID
    conflicts since 10-15: 10-26, 10-30 (2), 10-31, 11-02, 11-07, 11-13 -- to set against the
    office drops. Network map (09:47 UTC, 118 nodes): no node has 18849; five routers
    (office/heating, server_room/raids1, christmas_tree, loft/main, kitchen/go) keep an active
    route to it as a direct neighbour -- probably leftovers of media_drive's own joins; 45 route
    destinations belong to no known node. One unknown node: 0x00158d0001c105a3 (Xiaomi/Aqara
    prefix), a sleeping end device, 29181, child of the stick, not in Zigbee2MQTT's device list --
    likely one of the redundant Aqaras Erik removed; batteries out, so the stick ages it out.
    Replaced 2026-11-13 by a new Innr SP 240 (0xa4c13815ca863d27, joined 10:14:57 UTC on the
    stick, stayed); the old SP 220 goes to Vienna, as a test on its TI stick. Physical.def's
    hardware lines swapped, the frozen IDs kept. Open from the swap: the coordinator's discovery
    existence keeps the old plug's leaves known-to-exist for good (Seed prunes only
    known-not-to-exist; no retraction reaches them, the old IEEE no longer maps to the device),
    and the old plug's retained discovery configs (homeassistant.physical/+/0x74057c0000004726/...)
    are still on the broker. The generator's firmware updates took the stale update leaf over
    the positioned one (fixed: firmware_updates.go keeps a positioned link).
    Plug models (failed ping rounds 11-06..11-13): the six SP 240s 0 each; SP 220/120 0-71
    (cycling 71, tv 51, gray_sideboard 48, red_highboard 44, cycling_fans 42); Vienna's SP 220s
    (2.03.10) and SP 120 0 each. 2026-11-13 ~12:35 disks1 (SP 220, 2.03.10) offline; Erik removed
    it (forced, 12:51), disks2 (SP 220, 2.03.10) left 20 s later. SP 220 2.03.10 plugs don't stay
    on the stick: old media_drive, disks2, disks1 (joined 13:05 and 13:09, after a Zigbee2MQTT
    restart that resets the stick's tables) all leave 10-20 s after a successful join and
    interview, with no error logged; the 2.3/2.0 ones (cycling, cycling_fans, mini_fans) re-paired
    fine this morning. Guess: the link-key exchange after the join. A debug-log try (13:11-13:15)
    caught no attempt (disks1 had stopped searching). The drops themselves were partly there on
    the old TI stick too (Erik). Idea (Erik): the 2.03.10 and worst SP 220s to Vienna, its
    non-SP 220/120 plugs (nespresso SP 240, workplace SONOFF) or new SP 240s to Junglinster.
    Debug log of disks2's join (13:32, after a round-trip through an old Hue bridge on channel
    25, which can't update it either): join (STANDARD_SECURITY_UNSECURED_JOIN), interview and
    configure fine, then KeyEstablishment TC_RESPONDED_TO_KEY_REQUEST followed by
    TC_REQUESTER_VERIFY_KEY_FAILURE, and DEVICE_LEFT 18 s later. Likely cause: the coordinator's
    IEEE is the old TI stick's (0x00124b002a2e3ee0), migrated onto the ZBT-2 -- Zigbee2MQTT's
    troubleshooting guide, "Post-IEEE (EUI64) migration troubles": the stack doesn't always take
    the migrated IEEE everywhere, and devices leave seconds after pairing. To do, on site (a
    weekend): stop Zigbee2MQTT, check for the EUI64 mismatch with ember-zli (Stack); if there
    is one, clear the stick's NVM3 (ember-zli, Bootloader) with coordinator_backup.json and
    configuration.yaml in the data folder, start, let it restore; give it a day. Then pair
    disks1, disks2 (and the old SP 220) again.
    ember-zli 6.1.0 (Erik, 13:48, Zigbee2MQTT stopped): node and trust center EUI64 both
    0x00124b002a2e3ee0, "EUI64 match. No fix required." -- so not that bug; no NVM3 clear.
    Left: SP 220 2.03.10 against EmberZNet 7.5.1's link-key verification. Only three plugs in
    Junglinster have 2.03.10 (disks1, disks2, the old media_drive); Vienna's five 2.03.10 run
    fine on its TI stick. Decided (Erik, 2026-11-13): the three 2.03.10 plugs go to Vienna, to
    see whether they stay stable there; in the storage room the two test Shelly plugs take
    disks1's and disks2's places for now. The droppers (2.3: cycling, tv, gray_sideboard,
    red_highboard, cycling_fans) wait -- to be seen later.
    disks1 is the Shelly shellyplug-6CC3D8 since 2026-11-13 14:12 UTC (the former test_shelly_plug,
    its block moved into disks1's place in the Shelly section; switch and node keep disks1's
    frozen IDs; power, energy and consumes new; the Innr's firmware entity is left unavailable in
    the registry); disks2 likewise is shellyplug-6CC43B since 14:18 UTC (the former
    test_shelly_plug_2; its test entities, e.g. switch.social_house_test_plug_2, left unavailable).
    Found on the way: (a) a Shelly block in the Zigbee2MQTT section isn't recognised ("shelly"
    line unrecognised), and the generator's stable-id assignment then appended a second "as
    unique_id" to each capability that already had one -- it should leave a frozen ID alone, also
    in a misparsed block; (b) the deploy's reload check failed three times today (10:37, 14:13, 14:18) with
    "system_log/list: websocket: close 1006 (abnormal closure)" -- the check itself, not HA's
    reload: to look into.
    Next week in Vienna (Erik, decided 2026-11-13): Vienna's SP 120 (tv) is replaced by an SP 220
    too, and goes to Junglinster as a test: first just plugged in (paired, undeclared),
    to see whether it holds up there. SP 120s drop in Junglinster as well (studio 0,
    hanging_sideboard 14, mini_fans 25 failed ping rounds 11-06..11-13), so the drops aren't
    SP 220-only; the join failure is (2.03.10 only). Junglinster's own spare SP 240 stays a spare.
    2026-11-13: living/room/tv (SP 220, 2.3) offline from 14:24 UTC (after the 13:50 Zigbee2MQTT
    restart and the ~14:02 power issue); unplugged and replugged by Erik at 16:55, back without a
    re-pair (state ON, LQI 148).
    The stick's tokens (ember-zli 2026-11-13 ~17:05, Get stack config / Get security info / Backup
    NVM3 tokens, /root/ember-zli/tokens_backup.nvm3 on p-s-1): one IEEE everywhere -- the NVM3
    override (0x1E12A) and the trust-center entry (0x1E124) both 0x00124b002a2e3ee0,
    MFG_TOKEN.CUSTOM_EUI_64 unset (all FF). But the link-key table (0x10600, KEY_TABLE_SIZE 12) is
    full: six stale entries (the old media_drive 74057c0000004726, disks2 74057c000000dbcf,
    disks1 c4988600000f73e3, and 74057c0000004f95, 74057c00000062b0, c4988600000f738d -- gone from
    Zigbee2MQTT) and six live ones (shredder, red_highboard, house/server_room/philips_motion,
    house/bathroom/philips_dimmer, house/bathroom/right/philips_motion, the upward_hallway NodOn).
    Likely the TI era's per-device link keys, imported at the migration (as many as fit): a device
    with an entry gets a freshly derived key on joining but is verified against the stored one --
    TC_REQUESTER_VERIFY_KEY_FAILURE; devices without an entry (the SP 240, cycling, cycling_fans,
    mini_fans) join fine. To test: erase disks2's entry, re-pair it. To do: a safe way to erase
    single entries (ember-zli's Repairs menu? else EZSP eraseKeyTableEntry with Zigbee2MQTT
    stopped; not by restoring an edited token backup -- it would reset the frame counters);
    erase the six stale ones; a live device's entry goes before it is re-paired.
    CONFIG.NEIGHBOR_TABLE_SIZE is 16 (firmware default) in a network of 56 routers.
    Confirmed 2026-11-13: the six stale entries erased (17:12 UTC, Zigbee2MQTT off ~6 s; a script
    on ember-zli's own EZSP library, ~/ember-zli/ember-zli/keytable.mjs on p-s-1: lists the
    partners, --erase erases the listed stale ones -- ezspEraseKeyTableEntry), the six live ones
    kept. Then the old media_drive (0x74057c0000004726) joined at 17:14:17 with
    TC_REQUESTER_VERIFY_KEY_SUCCESS and stayed. So the 2.03.10 plugs can join this stick after all;
    before re-pairing a device with a live entry (shredder, red_highboard, the Philips motion
    sensors and dimmer, the NodOn), erase its entry first. Whether the three still go to Vienna:
    Erik's call.
    All three re-paired 2026-11-13, keys verified: 0x74057c0000004726 (17:14, unnamed), disks2
    0x74057c000000dbcf (17:40 -- twice before it joined straight to the far stick and left after
    17-21 s; through a neighbouring plug it stayed), disks1 0xc4988600000f73e3 (17:50, unnamed;
    joining open on all routers). Placement and names: Erik's; Zigbee2MQTT still calls one
    "house/storage_room/disks2", which the Shelly is now.
    Pairing an Innr (Erik): open joining first, then reset or plug it in -- it searches only
    briefly and gives up if joining isn't open yet (as disks1 did at 17:18). After the join it
    sometimes needs unplugging and plugging back in to work properly -- try that before a new
    reset if it leaves or doesn't answer.
    Kept in mind (less needed since the key-table fix): a second Junglinster network on the old TI
    stick (a new IEEE -- its own is the one the ZBT-2 carries
    -- its old network wiped, channel 25, its own Zigbee2MQTT and gateway), if more such devices
    turn up.
    The stick is a Nabu Casa ZBT-2 (serial ...5AB8, next to the ZWA-2). Its firmware update is on
    hold (Erik, 2026-11-13: conservative): 7.5.1 is Nabu Casa's newest stable ZBT-2 Zigbee
    firmware (v2026.02.23); there is no 8.x, only 9.1.1 as a beta (v2026.08.18-beta1,
    v2026.09.17-beta2). Look again when a 9.x is stable, and check Zigbee2MQTT's ember driver
    supports it. How: stop Zigbee2MQTT, back up /var/lib/home-automation/zigbee, unplug the ZBT-2,
    flash from a Mac in Chrome/Edge (WebSerial; Firefox can't) with toolbox.openhomefoundation.org,
    plug it back into any port (the quadlet finds it by serial ID), start, check bridge/info: new
    revision, IEEE still 0x00124b002a2e3ee0. Then recount the drops.
    More drops on site, 2026-11-14/15: office/media_drive (SP 240) on 11-14 at 14:50, right after
    the four server room spots lost power at the wall (route errors for them just before);
    living_room/living/christmas_tree (SP 220, firmware 2.3 of 2020) on 11-15 at 10:49 with its
    power unchanged. Both came back after a power cycle. Most route errors in the log (670 since
    11-14 afternoon) are the office ceiling and the server room spots, switched at the wall:
    routers that come and go. The wall switches stay (core principle: a wall switch always turns
    its light on/off), so the idea is steady routers instead: an always-powered plug or Zigbee
    repeater in the office and near the server room, so nothing depends on a route through those
    lights. Count the drops again after that.
    In Vienna (2026-11-15): one of Junglinster's stale SP 220s (0xc4988600000f73e3, the old
    disks1) paired cleanly and answers fast (LQI 81-84); since 2026-11-16 it is the nespresso's
    plug, and since that evening spare_2 (0x74057c00000062b0) is the workplace's, in place of the
    SONOFF (removed). Erik replaces Vienna's other SP 240s with SP 220s on 2026-11-16/17 (frozen
    IDs keep the names; the defs follow each swap): then compare their drops in Vienna with
    Junglinster's. The SP 240s that come free move to Junglinster: the nespresso's
    (0xa4c138cacc4cc8d1) is out of Vienna's Zigbee2MQTT, to be paired in Junglinster.

55. Podman's bridge broke on Vienna's protocols-server-1 (2026-11-09, during update.containers):
    every start of mosquitto (the only container there on podman's bridge network) failed with
    "netavark: create bridge: netlink: sequence_number out of sync (got 2, want 3)", and systemd's
    retry then left podman0 down without an address -- mosquitto unreachable, Zigbee2MQTT in a
    restart loop, Vienna's devices down for about half an hour. Deleting podman0 didn't help. Fixed
    by running mosquitto on the host network (its quadlet: Network=host instead of
    PublishPort=1883:1883), as the other containers already are. Cause not known: the first bridge
    set-up since the OpenThread Border Router (wpan0, its routes, NAT64) and IPv6 forwarding came
    to that host the day before (PROJECT.md 40) -- likely related. To do: find the cause; before
    Junglinster gets its border router, put its mosquitto on the host network as well (and any
    other bridge-network container there). Junglinster's mosquitto is on the host network since
    2026-11-09 (Erik). Vienna's p-s-1 rebooted the same day, also into its new kernel 1020: Ubuntu's
    Pi A/B boot had kept it in new/ since 2026-10-16, still marked "bad" from a July test boot of an
    earlier kernel ("piboot-try --reset-new --reboot" tried it; now current/ good, old/ 1017).

57. Junglinster, weekend 2026-11-14/15 (Erik on site): change the batteries the battery warnings
    name -- the frient in the laundry kitchen front (the Aqara magnet on the living room windows
    was replaced by a SONOFF SNZB-04PR2 on 2026-11-14; the old one, 0x00158d0001f34715, still to
    remove from Zigbee2MQTT: Remove with "force" in its frontend, by Erik -- the permission
    check blocked it for Claude); take the batteries out of the removed Aqaras (54, the unknown
    node). If there is
    time: the updates pending on p-s-3 (checked 2026-11-13): about 45 (kernel, OpenSSL, FHEM).
    FHEM itself (held by its package) only deliberately, on p-s-2 and p-s-3 together, checking
    the generated fhem.cfg still loads (now with the DuoFern stick).

58. (to observe, found 2026-11-14) Junglinster's Ring events don't reach HA: the doorbell's ding
    and motion events last fired in October 2025, though Ring itself records activity (polling
    works). Cause: HA's firebase_messaging (in HA 2026.11.1) can't decode Ring's newer two-part
    push header, logs "Incorrect padding, shutting down FcmPushClient" and stops listening (HA
    core issues 189885 and 191852; library fix proposed in sdb9696/firebase-messaging PR 37).
    Ring was re-authenticated on 2026-11-14 and all stale "Qemu Python" clients removed (each
    was an earlier HA login), so that isn't it. Wait for an HA release with the fix; no
    third-party workaround on main. After each HA update: ring the bell, check that
    event.social_entrance_front_door_ding fires. Then bring back
    binary_sensor.social_entrance_motion (the old bash generator's template on Ring's
    motion binary_sensor, which HA replaced with event.social_entrance_motion): on for a short
    while after each motion event, which may need the generator to derive a binary_sensor
    from an event. Harmless meanwhile: "Unknown kind: cocoa_camera_v2", the terrace Stick Up
    Cam being newer than the Ring library.
    Rechecked 2026-11-24: still the same, one second after every start (reload, and Erik's second
    re-authentication). The doorbell's "Motion alerts" was off in the Ring app (now on; "Motion
    detection" is the other switch); Ring's alerts are what reach HA, so motion events need both
    once the fix is in. Upstream: firebase-messaging issue 44 (the Crypto-Key header's extra
    "; p256ecdsa=..." part crashes the client for good) and 40 ("Incorrect padding"); proposed
    fixes in PRs 37, 43, 46, 48, 49, none released yet (0.4.5 is the latest).
    After item 33's code review (Erik): consider helping upstream -- reproduce it from Junglinster's
    log, then test or review one of the proposed PRs, or report what the issues don't yet say.
    Rechecked 2026-12-08: unchanged on HA 2026.12.0 (crash one second after the 12-03 start). Still
    no release (0.4.5 of 2025-05 is the latest on PyPI), nothing merged since 2026-06; two more
    proposed fixes (PRs 51, 52, for the unpadded dh/salt and multi-parameter headers); HA issue
    191852 still open. Snapshots are no way round it: HA's Ring camera gives stills only with a Ring
    Protect subscription, which the doorbell doesn't have ("Ring Protect subscription required
    for snapshots", test 2026-12-08); the polled sensor.social_entrance_front_door_ring_last_activity
    does carry each activity's category (motion, ding, on_demand), about 30-60 s late.
    Alternative (2026-12-08): ring-mqtt on protocols-server-1 (its own `ring/` tree, item 66), on
    dgreif/ring's ring-client-api (Node.js; maintained, commits 2026-12). Same bug there: 14.3.0
    pins @eneris/push-receiver 4.3.0, which fails on the new Crypto-Key header ("Public key is not
    valid for specified curve", issue 1877); 4.4.0 fixes that and is in main and 15.0.0-beta.0
    (2026-11-12). Possibly worse (issue 1829, one report of 2026-12-07, unverified): even with
    4.4.0 Ring delivers nothing to the library's registration -- ring.com's browser flow now
    subscribes through a newer service (cgw notification_settings, cookie + CSRF auth), the library
    only through the legacy clients_api subscribe. Here Ring still sends (the crash is on decoding
    a message that arrived), so the push-receiver fix is what's needed. Wait (Erik): for 15.0 and
    issues 1877/1829 resolved, or an HA release with a firebase-messaging fix; in the end perhaps
    propose a patch ourselves. Never the private patched builds offered in those issues (they'd
    run with the Ring login).

60. (to observe, found 2026-11-15) Junglinster's Envoy stopped answering ha2mqtt's Enphase
    integration on 11-15 from 08:58 to 09:35 local ("Cannot connect to host 192.168.178.23:443"),
    and twice for about 2 minutes at night (03:57, 04:02); besides, a 3-11 s gap about once an
    hour. Recovered by itself. Not yet known whether the Envoy left the network (Wi-Fi, reboot) or
    only its API hung: check the pinger's hosts/envoy/node history for that window. If it
    recurs, look at its network link (Wi-Fi signal, or a cable).

61. (found 2026-11-16, after Vienna's nespresso and workplace plug swaps) The coordinator's
    discovery existence state never forgets: discovery_existence/state still holds, as
    "known-to-exist", the removed SP 240's eight leaves under appliance.living_room_kitchen_nespresso
    (next to the SP 220's), and the broker keeps retained discovery_gateways/discovery.*/existence
    /state topics, and entries in discovery_existence/state, for the device ids from before the
    rename (about 40 in Vienna; Junglinster not checked). The stale leaves then show up in
    suggestions/discovery.txt as "not recognized". Not quite harmless: on 2026-11-20 (Junglinster's
    raids1, SP 240 -> SONOFF without an update) the generator placed the old hardware's firmware
    update from them; fixed in firmware_updates.go (only update leaves of the device's current
    identifiers count). Every swap adds some. To decide: leaves no longer declared nor published are dropped (after a
    grace period, so a device that is briefly offline keeps them), and the old per-device topics
    are cleared once.

62. (Erik, 2026-11-21) Apple Home from External.def (Architecture.md §9.6): Junglinster's bridge
    is the YAML one since 2026-11-21. Vienna, on site: delete the UI bridge "HASS Bridge 6Z", take
    the "# " off Vienna's homekit bridge statement in External.def, generate, deploy main, pair.

63. (Erik, 2026-11-25; future, nothing installed yet) A Raspberry Pi photo frame, perhaps on Chromium,
    that shows the album artwork while Music Assistant plays: claude-notes/plans/
    raspberry-pi-photo-frame.md (explored with ChatGPT, for Erik), with the decisions still needed
    and the checks. After Music Assistant ("Manually extend coverage", 0), which needs
    to mature first (Erik, 2026-11-25: trouble with its link to a Sonos pair). Decided (Erik):
    - It replaces both houses' current picture frames (appliance.picture_frame: the slideshow's
      check/start/stop scripts through mqtt_commandline).
    - Three controls per frame, in Home Assistant:
      1. on/off;
      2. photo_only/mixed: mixed shows the album artwork while music plays, photo_only goes on
         with the photos, also while music plays;
      3. which photo collection is shown, out of several, each with a name and a path.
    Alternative to Chromium (Erik, 2026-11-25; in the same plan, not verified): feh extended or
    driven by a program of our own, on MQTT, as a display-only client of Music Assistant (Sendspin:
    artwork, metadata, visualizer). First test (Erik), which decides between the two: can such a
    display-only ("no music") client be grouped with a Sonos, and a Sonos pair, that play through
    their native connection? So far (2026-11-25): with Safari, which also plays the sound, the pair
    was switched to Sendspin over AirPlay; not yet tried with a client without sound.
    To keep: switch.social:picture_frame on/off, with its frozen unique_id, as the rules
    (Junglinster's turn_on/turn_off) and "space off" (Vienna) use it, and the node; mqtt_commandline
    itself, if anything else comes to need it (the frames are all it serves now).
    To settle: what carries out the on/off once mqtt_commandline no longer does; where controls 2
    and 3 are kept (a switch and a select of the house's own, so that rules can set them too, which
    the dashboard then reads); where the collections are declared (proposal: in the frame's device
    block in the definitions, name and path, from which the select's options are generated), and on
    which machine their paths are (the frame, the hub or Nextcloud);
    whether the frames' Raspberry Pi 3 Model B can carry
    Chromium (1 GB; feh was already killed for lack of memory before they got swap, 2026-10-15) or
    needs replacing.

64. (2026-11-27) Left from Junglinster's second-floor swap (Aqara multi -> Tuya ZY-ZTH02, done and
    deployed): remove the old Aqara (0x00158d00033ddfb3) from Zigbee2MQTT.

65. (to observe, Erik, 2026-11-29) Junglinster's kitchen workplace dimmer, the Shenzhen Homa
    HLC821-Z-SC (0x00124b0019e7af0c, Zigbee2MQTT house/kitchen/workplace/dimmer), had been off the
    network since perhaps 2025-07 (commands timed out; the living room's one failed similarly).
    Erik re-paired it on 2026-11-29 (power off, permit join, power on): it answers again, in main
    too. Its firmware (1.0.2) doesn't support power-on behaviour (UNSUPPORTED_ATTRIBUTE). If it
    drops out again: replace it with a SONOFF MINI-ZBDIM, as in the dining area (neutral and load
    fine), or, since the light hangs on a cable with a male/female plug, a Zigbee plug-in unit
    between them (a dimmer plug, to keep the dimming: the light has a phase-dimmable LED driver,
    so trailing edge, e.g. EcoDim ECO-DIM.06-ZGB, which Zigbee2MQTT supports); either way swap the Physical.def hardware
    lines and keep the frozen `as unique_id`s.
66. (Erik, 2026-12-04; when the first other ESPHome device comes online, e.g. the front-door LED
    dashboard) MQTT topic roots name the software that defines the topic layout, one level per
    device: ESPHome devices under `esphome/<device>`, the optical water meter (AI-on-the-edge, not
    ESPHome) under its own root, as `zigbee2mqtt/`, `ems-esp/` and `zwave/` already are. Then move
    Junglinster's smart-meter gateway from `topic_prefix: dsmr` to `esphome/dsmr`: reflash it and
    change its six `dsmr/...` topics in Physical.def; its unique_ids are frozen, so no registry change.
67. (Erik, 2026-12-04; parts in Purchases 2) Front-door LED panel: eight yellow LEDs next to the
    front door, each lit while its window/door (or group) is open.
    - Hardware: ESP32 DevKit V1; LEDs on GPIO 23, 22, 21, 19, 18, 17, 16 and 4 (consecutive on one
      header), each through 470 Ohm to a common GND; 5 V on VIN/GND (disconnect it before plugging
      in USB to flash).
    - ESPHome: `topic_prefix: esphome/door_status_panel` (item 66); `discovery: false` (the
      coordinator does discovery; the discussion's config left ESPHome's own HA discovery on); one
      `switch: platform: gpio` per LED (the discussion's template switch plus output does the same
      in two steps), each with a fixed name, since its topics (`.../switch/<name>/command`,
      `/state`) follow from the name. Commands are published retained, so a rebooted panel picks
      its state up again.
    - Open: which windows/doors the eight LEDs stand for, and how the defs declare the panel and
      drive it (a device whose eight switches rules set from the windoor aggregates, or the
      coordinator publishing directly).
68. (Erik, 2026-12-06; idea) Sidebar links in main to the web UIs on other machines (Zigbee2MQTT,
    Z-Wave JS UI, Music Assistant), as the add-ons' "Open Web UI" does via Ingress, also remotely.
    Proposal: a custom integration that proxies any URL through HA behind its own login (e.g.
    `hass_ingress`, HACS), so nothing more is exposed; the generator writes its configuration from
    Physical.def's machines and ports. Check first: still maintained; the Z2M and Z-Wave JS UI
    websockets work through it. Alternative: a public reverse proxy per service with its own login,
    shown in a "Webpage" dashboard (three more services on the internet; a LAN-only link fails
    remotely, and https HA blocks an http iframe).
69. (Erik, 2026-12-06; idea) Bridge the entity domains HA's MQTT integration lacks (media_player
    first, for Music Assistant's players; also remote, calendar, todo, weather, date/time) from
    ha2mqtt to main. Proposal: one generic mirror, not one integration per domain -- ha2mqtt
    publishes state, attributes (JSON, incl. supported_features) and availability; a small custom
    integration on main recreates the entity in its own domain and sends each service call back as
    `{service, data}`, which ha2mqtt carries out (hassbridge command routing, generalised to every
    domain; the generator writes which entities). Snags: Python, kept up with HA releases;
    entity_picture (album art) points at ha2mqtt, so needs proxying for remote use; services with
    responses (browse_media, Music Assistant's search) need request/response over MQTT. Not
    instead: Music Assistant's own integration on main (native integrations stay on ha2mqtt).
    Long-term ambition (Erik, 2026-12-06). Considered and set aside: tunnelling Music Assistant's
    websocket API (port 8095) over MQTT, a relay on each side, so main's own Music Assistant
    integration gets everything (search, browsing, all actions) at once -- but that puts a native
    integration on main, gains nothing within a house (main reaches protocols-server-1 directly),
    and is one tunnel per protocol; only worth it across houses via the cloud broker (e.g. Vienna
    controlling Junglinster's Music Assistant).
70. (found 2026-12-11) Junglinster's deploy reload check fails every time (2026-12-03, and twice
    on 12-11): "system_log/list: websocket: close 1006 (abnormal closure): unexpected EOF", so the
    deploy reports "reload reported errors" without having read any. A separate websocket client
    right afterwards reads system_log/list fine (no reload errors those times). Cause, from HA's
    log: "Go-http-client ... Disconnected: No PONG received after 27.5 seconds" -- the check holds
    its websocket open through the wait without reading, so gorilla never answers HA's heartbeat
    pings. Fix: open the connection only after the wait, or keep reading (a ping handler) while
    waiting.
71. (Erik, 2026-12-19; to decide) Music Assistant: now its server runs on the Green (main, HA OS
    app, with its Ingress sidebar panel), reading the music from Samba on protocols-server-1, and
    its HA integration is on main -- an exception to "native integrations on ha2mqtt". Two
    separate questions:
    - The server: in a container on protocols-server-1 it reads the files from its own disk and
      streams straight to the speakers (one network hop less), and relieves the Green, the weakest
      machine, which also runs main. Against: its load lands on the hub that carries Zigbee,
      Z-Wave, MQTT and the coordinator; the sidebar panel goes (item 68 brings it back). Measure
      first how loaded the Green is while MA plays and scans: if it copes easily, the gain is small.
    - The integration: stays on main for now, as a deliberate exception -- it only talks to the MA
      server over the network, wherever that runs, and on ha2mqtt main would lose the players until
      item 69's mirror exists.
72. (Erik, 2026-12-19; pick up in the first week of January 2027) Volvo: the custom integration
    thomasddn/ha-volvo-cars is archived, as HA now has a built-in "Volvo" integration by the same
    developer. Found 2026-12-19: Junglinster's ha2mqtt already runs the built-in one (domain volvo,
    the XC40), and all 33 XC40 entities on main are live; main's registry has no entries of the old
    one. Left:
    - Remove the old custom component from main (/config/custom_components/volvo_cars, from
      2025-08, unconfigured) through HACS/Marketplace, which also ends the "removed from the
      Marketplace" warning in main's log.
    - The built-in integration offers 38 XC40 entities that the definitions don't use yet (29 binary sensors, 5 device trackers, 4 sensors)
      (suggestions/home_assistant_ha2mqtt.txt, "not recognized": the lights -- brake, daytime
      running, fog, hazard, high/low beam, position, reverse, registration plate -- and others):
      decide which to declare, e.g. for a "lights left on" warning.
