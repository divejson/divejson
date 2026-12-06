# Changelog

Notable changes to the DiveJSON specification and its conformance suite. The specification's own
version (`major.minor`, declared in every document) is what readers and writers depend
on; the implementations that read and write it are released separately, from their own
repositories.

## Unreleased

- **A diver carries memberships (§5.3, §6.1, §9).** A diver belongs to agencies, federations
  and clubs, each with a member number, and a logbook had nowhere to keep one. The reference
  implementation stores them, and ships them under its `opendiving` producer key as
  `agency_memberships`, the path §5.5 describes into the core. §6.1's Diver gains an OPTIONAL
  `memberships` after `insurances`, an array of a new **Membership** in the source's own order:
  an embedded object with no uuid, a REQUIRED `organisation` of 1 to 255 characters, an OPTIONAL
  `number` of at most 64 and an OPTIONAL `website`, the schema's definition of a Link's `url`
  (§6.18) reused, so absolute with its scheme and at most 512. `organisation` is free text
  rather than §6.16's `agency` vocabulary, because clubs and national federations issue no
  cards, and an insurer's number stays an Insurance's. A reader SHOULD NOT apply the member to
  an existing account without the importing diver confirming it, §5.3 names memberships among
  the embedded objects and §9 counts them in the dossier. The member is additive, so it lands
  inside 1.0 with `$id`, `title` and `version` untouched. `demo-logbook`'s diver carries two,
  a federation with every member and a club with only its name, and `fixtures/invalid/` gains
  `membership-without-organisation` and `membership-website-without-scheme`.

- **A contact carries `external_ids` (§3, §5.3, §6.10, §6.18, §6.20, §9).** A contact taken
  from a registry's record of a business — an OpenStreetMap element, a Wikidata item — kept
  nothing that said which record it was, though a dive site and a species already carry the
  same correspondence. §6.18's Contact gains an OPTIONAL `external_ids` after `position`, an
  array of §6.10's External Id with the same members, the same named registries and the same
  forms, no entry twice and in no meaningful order. A writer adds an entry only where it
  knows the correspondence, because the contact was taken from that record or the diver said
  which it is, and never derives one from a name, an address or a position. §3's rule 7
  reaches a contact's entries, §5.3's caution holds for contacts as for sites — an entry two
  contacts share is evidence that they are one party and not proof, and a reader matching two
  logbooks' contacts takes two for one on an entry only when it sits on exactly one contact
  on each side — §5.3 names a contact's External Ids among the embedded objects, §6.20 names
  a business among what registries identify, and §9 counts the entries in the dossier. The
  member is additive, so it lands inside 1.0 with `$id`, `title` and `version` untouched.
  `technical-dive` and the UDDF writer's `contacts` pair each give the contact that carries
  every member an `openstreetmap` entry, and `fixtures/invalid/` gains a contact carrying one
  entry twice, byte for byte, and one carrying it twice with `extensions` on the second.

  **UDDF has no slot for it in either direction.** None of a contact's shapes carries an
  identifier from outside the file, so `docs/uddf-writing.md` reports the member dropped and
  `docs/uddf-mapping.md` says a reader never fills it. No expected `.uddf` changes.

- **Contacts, people, courses, gear items and trips carry `links`, and a contact's `website`
  becomes one (§5.3, §6.8, §6.12, §6.17, §6.18, §6.20, §9).** A contact held one address and
  the records beside it held none, though a school has a booking page and social accounts, a
  course an e-learning login, a buddy a profile on a network, a regulator a service manual and
  a liveaboard week an itinerary. §6.18 defines a **Link**, an embedded object with no uuid: a
  REQUIRED `url` of at most 512 characters, absolute with its scheme, which the schema now
  checks — a scheme, a colon, at least one character after it and no whitespace, which
  §6.18 lists so that no validator's regular-expression engine decides it — where `website` carried only a `format`
  annotation, and an OPTIONAL
  `label` of at most 120. Any scheme conforms. A contact, a person, a course, a gear item and
  a trip each carry `links`, a list of them in the diver's own order, with no bound and no
  uniqueness rule; on a contact the list stands where `website` stood, and on the other four
  it sits before `notes`. A link is an address for a person to open: no processor
  dereferences one, a reader leaves an absent `label` absent, and a person's links are never
  an identity, so a reader matches nothing on them. §6.20 drops a person's website from what
  it defers, §5.3 names the list among the ordered ones and Links among the embedded
  objects, and §9 counts links in the dossier and holds a renderer to the schemes it means
  to open.

  **UDDF carries a contact's links and a person's, and no labels.** `docs/uddf-mapping.md`
  reads every `<homepage>` of a contact and of a buddy as a link, in file order, each judged
  alone, where it read a contact's first and reported a buddy's; a homepage with no scheme
  or past 512 characters is still dropped and reported. `docs/uddf-writing.md` writes one
  `<homepage>` per link, in a contact block and in a buddy's, and reports every `label`
  dropped, along with a gear item's and a trip's links, which have no slot. `uddf/contacts.uddf`
  gains a second homepage on its dive base and `uddf/people.uddf` a homepage on its first
  buddy.

  **This is a breaking change and it lands inside 1.0**, on the ground the species'
  `external_ids` below stood on: nothing is tagged, and `$id`, `title` and `version` are
  untouched at `1.0`. The `contact` definition keeps `additionalProperties: false`, so a
  contact still carrying `website` no longer conforms, and no reader reads the old member
  as the list. Every fixture document carrying `website` carries a single link with its
  address instead. `technical-dive` and its `write/uddf/` copy give their contact a second,
  labelled link with `extensions`, and links to a person, a course, a gear item and the trip;
  `write/uddf/people.divejson` gives its first person one. `fixtures/invalid/` gains eight
  files: the retired member, a link with no `url`, a `url` with no scheme, a `url` past 512
  characters, three `url`s carrying whitespace — a trailing newline, a byte-order mark and a
  U+0085, on which regular-expression engines disagree — and a `label` past 120, spread over the five
  records that carry the list.

- **Undergarment, tech shorts and slate join the gear vocabulary (§6.12).** Each is kit a
  diver lists and picks per dive, and each had nowhere to go but `other`. The vocabulary
  gains `undergarment` after `vest`, `tech_shorts` after `boots` and `slate` after
  `compass`. An `undergarment` is what is worn under a drysuit for warmth, whatever its cut
  and heated or not, an insulating vest included; `tech_shorts` are pocket shorts worn over a
  suit; a `slate` is anything a diver writes on underwater, a notebook included. §6.12 also
  says what a `vest` is: the neoprene vest, hooded or not, worn with a wetsuit. All three
  values are additive, so they land inside 1.0 with `$id`, `title` and `version` untouched.
  `technical-dive` and its `write/uddf/` copy gain an item of each in the gear set.

  **UDDF has an element for none of them.** `docs/uddf-writing.md` writes each as
  `<variouspieces>`, which a reader brings back as `other`, reported. An undergarment and the
  shorts are not written as a `<suit>`: a reader brings back every suit that is not a dry one
  as a `wetsuit`, a near type substituted for the true one. The reader does not change, and
  `write/uddf/technical-dive.uddf` now carries the three pieces.

- **§6.16's agency vocabulary gains `cdaa`, `isc` and `ise`, and gives up `efr` and `saa`
  (§6.16, §6.17).** It is a REQUIRED vocabulary and freezes at the tag (§7). It gains the Cave
  Divers Association of Australia (`cdaa`), International Scuba Certification (`isc`) and
  InnerSpace Explorers (`ise`), between `diwa` and `other`: each issues cards under its own
  name, and each would otherwise have been `"other"` for the life of 1.x. It gives up two
  values that contradict the rule §6.16's row now states, that a value is a diving organisation
  that issues or issued cards under its own name. `efr` is Emergency First Response, a brand of
  PADI, so its card is `"padi"`'s, the way an old NASDS card is `"ssi"`'s; `saa` is the Sub-Aqua
  Association, the UK's CMAS federation, so its card is `"cmas"`'s. A first-aid body that
  certifies no divers is `"other"`, and `dan` stays, being a diving organisation that issues
  first-aid and oxygen cards for divers. §6.17's course shares the list.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks documents, where the widening below broke only readers: a certification or
  a course whose `agency` is `efr` or `saa` no longer validates. The three additions break
  readers as that widening did. `valid/technical-dive` and its `write/uddf/` copy carry an
  `isc` card and a `cdaa` course, and `fixtures/invalid/` gains a card of `efr` and a course
  of `saa`.

- **Garmin Connect's summary-first FIT export has a native conformance pair.**
  `fixtures/fit/garmin-connect-summary-first.fit` retains native readings and invalid
  sentinels byte for byte, strips identifying metadata and shifts retained timestamps
  together. `docs/fit-mapping.md` specifies session-before-samples ordering, refusal of
  ambiguous multi-session summary-first exports, and the native no-decompression time,
  time-to-surface, ppO₂ and CNS scales. Events keep their timestamps on the recording
  origin without extending the profile duration; the pair covers gas switches and
  labelled dive alerts. The protocol-version text includes this protocol 1.0 file, and
  the units text records why `po2` is read as bar despite the profile's percent label.

- **A profile carries the heart rate the computer measured (§6.4).** A wrist sensor or a
  strap reports the diver's heart rate through the dive, and the format had nowhere to put
  it. §6.4 gains an OPTIONAL `heart_rate` channel after `pressures`, in **whole beats per
  minute** — the grain every source holds, whatever unit it spells it in — with a floor of 1:
  no diver's heart beats zero times a minute, so a zero is the sensor's absent-marker and is
  written as a gap, which the schema enforces with a Series definition of its own. It is a
  measurement rather than the device's arithmetic, §5.1's units table and scales paragraph
  name it, §9 names it among what a document holds about the diver, and §6.4's *Deferred*
  paragraph no longer names it. The member is additive, so it lands inside 1.0 with `$id`,
  `title` and `version` untouched.

  `fixtures/suunto_json/ocean-heart-rate.json` and `fixtures/fit/ocean-heart-rate.fit` are
  one 48 m dive's two exports, the JSON reduced and the FIT committed whole, and the corpus's
  first files carrying the channel. `docs/suunto-json-mapping.md` reads `HR` in hertz × 60,
  and records the export's two stamping artefacts and that firmware 2.51.28 still writes a
  `gf99` sawtooth, bounded below 100; `docs/fit-mapping.md` reads `record.heart_rate` as
  written; `docs/uddf-mapping.md` reads `<pulserate>` × 60 and `docs/uddf-writing.md` writes
  it ÷ 60, while 3.2.3's `<heartrate>` and Subsurface's `@heartbeat` wait for a file.
  `docs/converting.md` states the floor beside the readouts'. `technical-dive` and its
  `write/uddf/` copy carry the channel with a dropout, and `fixtures/invalid/` gains a heart
  rate of `0`.

- **Shearwater Cloud's readers settle the ceiling, the no-decompression time and the
  logbook**, against a decompression dive whose dive-details form was filled before export:
  `fixtures/shearwater_db/perdix3-deco-dive-11.db` and `fixtures/shearwater_xml/perdix3-deco-dive-11.xml`.
  A no-decompression time of `0` with no stop is an absence on the log's first sample only and
  a reading of 0 s after it, and the byte is no no-decompression time while a stop is
  recorded. A ceiling of `0` stays an absence beside a recorded stop, so the ceiling's
  **untested** mark goes. `docs/shearwater-db-mapping.md` gains *The logbook*: Site and
  Location become a site and Buddy one person, each with an identity key under the format's
  namespace, so the reader writes top-level `sites` and `people`; five notes columns become
  labelled paragraphs; Visibility, AirTemperature, Weather and Platform map where the file
  states their meaning and unit; every other filled column is reported, quoted. The typed tank
  pressures and tank size are reported tied to no cylinder, and the transmitter series keeps
  its **untested** mark. The export's new `dive_site` table is listed as waiting for a file.

- **Shearwater Cloud's database and XML exports are the sixth and seventh source formats
  read**, with `fixtures/shearwater_db/`, `fixtures/shearwater_xml/`,
  `docs/shearwater-db-mapping.md` and `docs/shearwater-xml-mapping.md`. The database pair is a
  whole-database export reduced around two device logs committed whole, so
  `fixtures/README.md`'s binary exception now covers a container built around whole logs as
  well as a `.fit`. Both readers carry the literal brand `Shearwater Research, Inc` and the
  computer's own counter as the device's `dive_number`, which `docs/converting.md`'s Devices
  table records.

- **A contact carries its position (§6.18).** A contact said where it was only as a postal
  address, so a dive center picked from a map, or a mooring with no street, had nowhere to put
  its point. §6.18's Contact gains an OPTIONAL `position`, §6's Position object, after
  `address`, and its *Deferred* paragraph no longer names it. The two are different facts:
  writers MUST NOT fill the position from the address and readers MUST NOT derive either from
  the other, on §6.10's terms, and §9 names the position beside the address. The member
  is additive, so it lands inside 1.0 with `$id`, `title` and `version` untouched.
  `technical-dive`, `demo-logbook` and the UDDF writer's `contacts` pair each give the contact
  that carries every member a position, and `fixtures/invalid/` gains a contact whose
  position lacks `longitude`.

  **UDDF has no slot for it in either direction.** `divebaseType`, `shopType` and the trip
  part's accommodation and operator carry no `<geography>`, and `addressType` holds no
  coordinates, so `docs/uddf-writing.md` reports the member dropped and
  `docs/uddf-mapping.md` says a reader never fills it. No expected `.uddf` changes.

- **A sighting carries an abundance band beside its count, and `survey` is a well-known tag
  (§6.2, §6.3a).** A sighting said how many the diver saw as a number or not at all, so a
  diver who read a school as "many", the order-of-magnitude reading every fish survey uses,
  had to invent a number or record nothing. §6.3a's Sighting gains an OPTIONAL `abundance`,
  one of `few` (2–10), `many` (11–100) and `abundant` (101 and more), a closed vocabulary
  that grows in minor versions. A sighting carries at most one of `count` and `abundance`,
  which the schema holds with a `not` over both members, the idiom `agency_other` already
  uses: a count is the finer fact and a reader derives its band, while a band never becomes
  a count. One animal is `count: 1`, so no band starts below 2, and a sighting carrying
  neither is still seen and not counted. §6.2's well-known tags gain `survey`, a dive whose
  sightings list every species the diver could positively identify. Both are additive, so
  they land inside 1.0 with `$id`, `title` and `version` untouched. `technical-dive` gives
  the carpet shark's sighting a band, so its three sightings carry a count, a band and
  neither, and `fixtures/invalid/` gains a sighting carrying both members.

  **UDDF's `<abundance>` is the integer count.** `docs/uddf-writing.md` says that the band
  is neither that element's integer nor a value of its `occurence` attribute, which records
  how the animals occurred. Sightings are not written to UDDF, so no expected `.uddf`
  changes.

- **Backplate and wing join the gear vocabulary (§6.12).** A backplate-and-wing rig is
  sold and swapped as its parts — one plate under a singles wing and a doubles wing — and
  the vocabulary had one word for all of it, so a plate and its two wings were typed alike
  and only their names told them apart. The gear vocabulary gains `backplate` and `wing`,
  placed after `bcd`. A `bcd` keeps its meaning: it is a buoyancy compensator, and what one
  recorded whole is typed, while a writer that records a rig's parts apart types the
  bladder `wing` and the plate with its harness `backplate`. A harness has no value of its
  own. Both values are additive, so they land inside 1.0 with `$id`, `title` and `version`
  untouched. `technical-dive` gains a steel backplate and a doubles wing in its gear set,
  and `fixtures/invalid/` gains a gear item typed `"harness"`.

  **UDDF has an element for the one and not the other.** `docs/uddf-writing.md` writes a
  `wing` as `<buoyancycontroldevice>`, the element for the broader kind it belongs to, which
  a reader brings back as `bcd`, and a `backplate` as `<variouspieces>`, which comes back as
  `other`; both are reported, since neither type survives. The reader does not change, and
  `write/uddf/technical-dive.uddf` now carries the wing and the plate.

- **A species' registry entries are its `external_ids`, and `worms` is a named registry
  (§3, §5.3, §6.10, §6.11, §6.20).** A species carried its WoRMS AphiaID and its Wikidata
  item as two members of its own, `aphia_id` and `wikidata_qid`, while a dive site carried
  the same kind of fact as a list of External Ids, so one document spelled the Wikidata
  registry two ways. §6.11's species now carries `external_ids`, the list a site carries,
  and neither old member. §6.10 names a third registry, `worms`, whose identifier is the
  AphiaID's digits with no leading zero, and its External Id is now a record's rather than
  a site's. A species conforms with a name or with one entry in `external_ids`, under any
  registry. A reader matches species on the `worms` entry where it matched on `aphia_id`,
  and an equal `worms` pair names one taxon, where an equal pair on two sites is evidence
  and not proof; so a species carries at most one `worms` entry, which the schema holds
  with `maxContains`. No entry twice on a species is a rule-7 case of §3 the validator
  checks, as it is on a site. The opening of §6.11 drops "marine": a species keyed on a
  register that covers fresh water is a species record like any other.

  **This is a breaking change and it lands inside 1.0**, on the ground the `submerged_time`
  rename below stood on: nothing is tagged, and `$id`, `title` and `version` are untouched
  at `1.0`. The `species` definition keeps `additionalProperties: false`, so a species
  still carrying `aphia_id` or `wikidata_qid` no longer conforms, and no reader reads the
  old members as the new list. A `worms` entry on any record, a site's included, is now
  held to the digits where "carried as written" accepted any identifier before; §6.10's
  rule that a minor version names a further registry's form only as guidance is untouched,
  `worms` being named inside the untagged 1.0. Every fixture document carrying `aphia_id`
  carries a `worms` entry with its digits instead. `technical-dive` gives its black coral
  a `wikidata` entry beside its `worms` one and gains a species with no name and two
  entries under one registry the format does not name, sighted on its second dive, and
  `fixtures/invalid/` gains six files: the two retired members, a species with an empty
  `external_ids` and no name, a `worms` entry carrying the LSID, two `worms` entries on one
  species, and one `wikidata` entry twice on a species. Species are not written to UDDF,
  so no expected `.uddf` changes.

- **A dive's cylinder links its gear item, a gear item carries its vessel's facts, and a
  service rule can run on hours of diving (§3, §5.1, §5.3, §5.7, §6.3, §6.4b, §6.12, §6.14,
  §6.15).** A cylinder on a dive and the cylinder the diver owns were two records that could
  not name each other, so a hydrostatic-test schedule could not count the vessel's dives.
  §6.3's cylinder gains `gear_uuid`, and a dive's cylinders name a gear item at most once,
  a rule-7 case of §3 the validator checks; §6.12's gear item gains `volume`,
  `working_pressure` and `material`, allowed on any type and meaningful on a cylinder, and
  the derived `dive_time`, the summed `submerged_time` of the dives `dive_count` counts —
  which now says what a use is: in the dive's `gear_uuids` or a cylinder's `gear_uuid`, once
  per dive. §6.14 gains `interval_hours` as a third arm of its at-least-one rule, with the
  `dive_time_at_start` snapshot and the `next_due_at_dive_time` threshold, and §6.15 the
  `dive_time_at_service` snapshot, all in seconds. The gear vocabulary gains `rebreather`,
  `transmitter` and `scooter`. Every member is additive, so it lands inside 1.0 with `$id`,
  `title` and `version` untouched. `technical-dive` links its sidemount pair to two steels
  of their own and gives its twinset its facts and an hours arm, and `fixtures/invalid/`
  gains eight files, the dangling and the repeated vessel among them.

  **UDDF has the split already**, `<tank>` the equipment and `<tankdata>` the dive's fill:
  `docs/uddf-mapping.md` reads a `<tank>`'s `<tankmaterial>` and `<tankvolume>` into the gear
  item, a `<tankdata>`'s every `<link>`, its vessel's among them, and a linked tank's volume
  where the `<tankdata>` states none, and reads `<rebreather>` and `<scooter>` as
  themselves; `docs/uddf-writing.md` writes the two children, the second link, and the
  cylinder's own volume beside its vessel's, since the readers the export serves take the
  size from `<tankdata>` alone. A working pressure, a gear item's `dive_time` and gear
  service have no UDDF slot. `fixtures/uddf/gear.uddf` is a new hand-built reader pair that
  walks the link rules one `<tankdata>` at a time, and `write/uddf/technical-dive.uddf` now
  carries the three vessels and the sidemount pair's links.

- **A dive's time in the water is `submerged_time`, and `duration` is the profile's alone
  (§5.1, §6.2, §6.4).** The format named two quantities by one word in two units: a dive's
  `duration`, seconds in the water as the computer counts it, and a profile's, milliseconds
  its samples span. Beside `started_at` the dive's reads as ended minus started, which it is
  not — on every Suunto Ocean recording in hand it is about five minutes short of the
  recording — and the one sentence telling the two apart lived in the profile's row. The
  dive's member is now `submerged_time`, a name that carries the definition's exclusion of
  surface time; its definition, type and constraint are unchanged, and so is the profile's
  `duration`.

  **This is a breaking change and it lands inside 1.0**, on the ground the `username`
  removal below stood on: nothing is tagged, and `$id`, `title` and `version` are untouched
  at `1.0`. The `dive` definition keeps `additionalProperties: false`, so a dive still
  carrying `duration` is refused, and no reader reads the old name as the new one.
  `fixtures/invalid/` gains `dive-duration.divejson` for the retired member; every other
  fixture document carrying it moves to the new name, and the `fit/` expected documents mark
  their derived figure `dives/0/submerged_time`. The mapping documents map each source's own
  member — `@duration`, `<diveduration>`, `Duration`, `DiveTime` — to the new name, which
  stays theirs on the source side.

- **Profile temperature samples are hundredths of a degree Celsius (§5.1, §6.4).** The
  channel held tenths, and a Suunto Ocean's app export states every reading to 0.01 K: one
  diver's dive spanning under half a degree carried five levels where its file states 43,
  and §5.1 chooses the scales to exceed the precision of real dive computers. A reader
  scales a source's temperature once, on the decimal it wrote, and rounds once; a coarser
  source fills the grain with zeros, a D5's 23.6 °C being `2360`.
  Each mapping document states its factor, `docs/suunto-json-mapping.md` says which of its
  computers fill the grain, and `docs/uddf-writing.md` writes Kelvin from hundredths, so
  every expected UDDF file is unchanged. Dive-level `bottom_temperature` and
  `air_temperature` were never scaled and stay plain degrees.

  **This is a breaking change and it lands inside 1.0**, on the ground the axis change below
  stood on: nothing is tagged, and `$id`, `title` and `version` are untouched at `1.0`. It
  breaks documents **silently**. The member keeps its name and the schema is unchanged, an
  integer before and after, so a document written in tenths — any export or conversion made
  before this change — validates and reads ten times too cold. A reader that knows which
  writer produced a document may read that writer's earlier output by that knowledge, which
  is the reader's business rather than §5.6's. Every fixture carrying the channel moved with
  the unit: the five Suunto Ocean pairs under `suunto_json/` gain the digits their files
  state, every other pair and every hand-built document is multiplied by ten, and
  `valid/demo-logbook.divejson` gains, beside its `profile_axis` marker, the
  `profile_temperature_scale` marker its writer emits with hundredths. No fixture is added or
  retired.

- **A diver carries no handle, and `username` is removed (§6.1).** §6.1 carried the
  diver's handle in the source application. A handle is the application's own: nobody is
  reached at one, it means nothing at any other host, and the document cannot say which
  host it belongs to, the generator naming software and not an instance. No reader may
  apply it — §6.1 forbids a diver member overwriting the destination account's identity —
  so all it did was add a lookup key to §9's dossier, which loses it. An application that
  wants its handle in its own export has its producer key (§5.5).

  **This is a breaking change and it lands inside 1.0**, on the ground the `full_name`
  removal below stood on: nothing is tagged, and `$id`, `title` and `version` are untouched
  at `1.0`. The `diver` definition keeps `additionalProperties: false`, so a document still
  carrying `username` is refused, and `fixtures/invalid/` trades `diver-username-too-long`
  for `diver-username.divejson`, a well-formed handle that fails as the retired member.
  `valid/demo-logbook.divejson` loses the member, and `docs/uddf-writing.md` its row among
  the members never written.

- **A dive's `duration` is its time in the water, and a reader with no stated figure derives
  it below 1.2 m.** §6.2 said only "the dive's own duration as logged", and the FIT mapping
  read the session's elapsed time, which on a Suunto watch runs through the end-of-dive delay
  it waits at the surface — five minutes over the watch's own dive time on every Ocean
  export in hand. §6.2 now defines `duration` as the time in the water as the computer
  counts it, surface time before, between and after excluded, and `avg_depth` as the
  time-weighted mean over that time; a profile still keeps every sample. `docs/converting.md`
  gains *A dive's time in the water*: a reader takes the figure its source states for the
  dive, and where it states none derives one from the intervals after each sample deeper
  than 1.2 m, listed as `inferred`. `docs/fit-mapping.md` reads `dive_summary.bottom_time`
  and `avg_depth` first, **untested**, then the derivation, then the session's figures. No
  schema change. The four `fixtures/fit/` expected documents move to the derived figures,
  within 12 s and 3 cm of the same dives' stated ones.
- **The diver's `email` is the address they give out, and a reader confirms it on import
  like the phone.** §6.1 said only "the diver's email address", and its import rule put
  `email` beside the name and handle as something a reader must never let overwrite the
  account. An address the diver hands out to be reached at is a contact detail, not account
  identity: the address an application signs its user in with is that application's own and
  not a logbook member. The rule now protects the sign-in address, and lists `email` with
  `phone`, `born_on`, `emergency_contacts`, `insurances` and `portrait_file` as members a
  reader applies only once the importing diver confirms them. No schema change.
  `docs/uddf-writing.md` loses its note that the reference writer omits the diver's email.
- **A dive's entry and exit are the fixes nearest the descent and the surfacing that the
  receiver vouched for.** `docs/converting.md` took the last fix before the deepest sample
  and the first after it, and a receiver just out of the water has not settled: on one
  diver's Suunto Ocean exports the first fix after surfacing sits more than 10 m from where
  the receiver settles on a third of the dives, and 92 m on the worst. Where a format states
  a fix's horizontal error, a converter now takes, on each side of the split, the fix nearest
  it whose error is at most 10 m among the fixes within 40 s of the nearest one; where none
  is, or the format states no error, the nearest fix stands. A fix taken that is not the
  nearest is a `resolved` finding. `docs/suunto-json-mapping.md` reads `EHPE`, the error the
  app's export writes beside every fix, and carries the measurement the bound and the window
  rest on; `docs/fit-mapping.md` reads `record.gps_accuracy`, **untested**, no FIT file in
  hand writing it. The error is read and never written, and the schema does not change.
  `fixtures/suunto_json/suunto-ocean-2026` keeps the fixes its export logs in the six
  seconds after surfacing, and its exit moves 8.5 m to the 10 m one; `ocean-poor-first-fix`
  is a new pair in `fixtures/suunto_json/` and `fixtures/fit/`, one dive's two exports, whose
  exits differ by 79 m because only the JSON states the 47 m error of its first fix.

- **A Subsurface site's coordinates, notes, description and locality are read.**
  `docs/ssrf-mapping.md` read a `<site>`'s uuid and name and listed its `@gps` and `<geo>`
  as unmapped for want of a file carrying them. A save made with Subsurface 6.0.5738 carries
  both, and the document now reads `@gps` as two decimals, latitude first, into `position`;
  the one-line `@description` and the `<notes>` child into `notes`, the description first and
  a blank line between them; and the `<geo>` taxonomy into `location.name`, the town, its
  region and its country joined once each — "Dahab, South Sinai, Egypt" — with the ocean
  left out. It says what each `<geo>` category and origin code is, which no file here had
  documented, and lists the ocean, a site's 2015 `notes` attribute and save format 2's
  `<dive><location gps>` as unmapped. `fixtures/ssrf/sites` is the new pair, reduced from
  that save with two sites added by hand, and `fixtures/ssrf/refusals` gains a site whose
  latitude is past 90° and one whose halves a comma separates, both carried without a
  position.

- **A dive site carries its other names, external ids, depth range, water type, altitude,
  entry types and tags (§3, §5.3, §5.6, §6.2, §6.4b, §6.10, §6.20, §7, §9).** A site was a name, a
  locality, a pin and notes, so a second name, the water, the entry and the depths went into
  `notes`, and nothing named the place outside the logbook. §6.10 gains eight OPTIONAL
  members: `other_names`, in the diver's own order; `external_ids`, a list of **External
  Ids** — a `registry` in §5.5's producer-key form and an `identifier` — where `wikidata`
  holds an item's `Q` number and `openstreetmap` an element's type and number, and any other
  registry is carried as written; `depth_from` and `depth_to`, the depths the site is dived
  at; and `water_type`, `altitude`, `entry_types` and `tags`, on the dive's vocabularies,
  range and rules. A site's water type, altitude and entry types are the place's and a
  dive's the day's, and neither is derived from the other. §5.3 names an external id as the
  key that crosses logbooks for a site, as an AphiaID is for a species, and says an equal
  pair is evidence and not proof: a reader takes two sites for one only where the entry sits
  on exactly one site on each side. §3's rule 2 gains `depth_from ≤ depth_to`, rule 7 no
  registry entry twice on one site, and rule 8 a site's tags and its other names, compared
  with each other and with its name. §6.10 lists nine well-known site tags, and §6.2's
  `altitude` becomes the water the dive was made in rather than the site's, as do the FIT and
  Suunto JSON documents' sentences that leaned on it. The schema shares the dive's water
  type, entry type and tags definitions with the site rather than copying them. The members
  are additive, so they land inside 1.0 with `$id`, `title` and `version` untouched.
  `technical-dive`'s Harrys Wall carries every one, on both sides of its UDDF write pair, and
  `fixtures/invalid/` gains a file for each bound, pattern, vocabulary and repeat, and for
  each §3 rule changed.

  **UDDF holds three of them.** `docs/uddf-mapping.md` reads `<aliasname>` as
  `other_names`, `<geography><altitude>` as `altitude` and `<sitedata>`'s `<minimumdepth>`
  and `<maximumdepth>` as the depth range, and reports by name every other child of a
  `<site>`, its `<geography>` and its `<sitedata>`, each with its reason under *Deliberately
  not mapped*; `fixtures/uddf/sites.uddf` pins the reads and the drops.
  `docs/uddf-writing.md` writes the same three back and reports the site's external ids,
  water type, entry types and tags, which UDDF has no slot for.

- **A location has one name, and `full_name` is removed (§6.9).** A location carried two
  text members that nothing bound to each other: `name`, the place as a person writes it, and
  `full_name`, the fullest written form the source held for it. A name that runs out through
  its region to its country — "Dahab, South Sinai, Egypt" — is how a person writes a place
  when they take the trouble, and a lookup fills it for nothing, where the place and its
  country alone is often ambiguous; once the name carries the region, the fuller form says
  nothing a reader uses. §6.9's `name` row gives that shape as its second example, beside the
  name alone, and the member goes with the paragraph saying nothing binds it to `name`.
  Nothing structured replaces it: a location is a named place and not an address, and where
  it has a `position` its town, region and country can be looked up again. Appendix B's site
  carries its region in its locality's name.

  **This is a breaking change and it lands inside 1.0**, on the ground the `display_name`
  rename below stood on: nothing is tagged, and `$id`, `title` and `version` are untouched at
  `1.0`. The definition keeps `additionalProperties: false`, so a document still carrying
  `full_name` is refused, and `fixtures/invalid/` gains `location-full-name.divejson` for it,
  a member removed being a tightening that owes a file. Every other fixture loses the member.

  **In UDDF a trip part's place is its `<geography><location>`.** A `<trippart>` has two text
  slots where a location has one, and writers spend its `<name>` on a label for the stretch —
  "Red Sea Liveaboard" — as often as on a place, which §6.9a gives no member to.
  `docs/uddf-mapping.md` reads the `<location>` as the part's `location.name` wherever it has
  text and the `<name>` otherwise, reporting a `<name>` that differs, so a nameless part whose
  `<location>` has text has a place rather than losing it. `docs/uddf-writing.md` writes a
  part's `location.name` into both slots with the location's coordinates beside it, so a part
  with a `position` keeps it where it was dropped for want of a fuller name.
  `fixtures/uddf/opendiving` reads its part as "Sha'ab Ali, Egypt" with the label reported,
  and every write pair with a located part — `contacts`, `opendiving`, `people` and
  `technical-dive` — carries a `<geography>` on each such part.

- **A dive carries its rating, tags, type, air temperature, current, waves, weather, entry
  type and boat name (§3, §5.3, §6.2, §6.4a, §6.4b, §9).** A dive had nowhere for how the
  diver rated it, what they labelled it, what kind of dive it was or what it was dived in,
  so "night dive, strong current, from the boat, four stars" went into `notes`. §6.2 gains
  nine OPTIONAL members: `type` — `open_circuit`, `closed_circuit`, `semi_closed`,
  `freedive`, `snorkel` or `surface_supplied` — the diver's own statement of the kind of
  dive, which §6.4a names as the member a recording's `mode` is not, neither derived from
  the other; `rating`, 1 to 5, an unrated dive carrying none; `tags`, free text in the
  diver's own order, each 1–64 code points; `air_temperature` in °C; `current`, `waves` and
  `weather`, from vocabularies of five, four and seven values; `entry_type` — `shore`,
  `boat`, `pier` or `pool`; and `boat_name`, 1–255. Every vocabulary grows in minor
  versions, and none has an `other`. §3 gains rule 8, no tag twice on one dive once trimmed
  and case-folded, which `uniqueItems` cannot say, and defines both terms — Unicode full case
  folding, under which `ß` and `ss` are one, and White_Space trimmed from either end — which
  the spec used and never defined; §6.4b's paragraph on trimming points at it. §5.3 names a
  dive's `tags` among the lists whose order is the diver's, and §9's list of free text gains
  the tags and the boat's name. The members are additive, so they land inside 1.0 with
  `$id`, `title` and `version` untouched. `technical-dive`'s first dive carries all nine, on
  both sides of its UDDF write pair, and `fixtures/invalid/` gains `tags-repeated-by-case`
  and `tags-repeated-by-whitespace` for rule 8's two halves, `tags-repeated` for the byte-equal
  case, a file for each end of the tag's and the boat name's lengths — `tag-empty`,
  `tag-too-long`, `boat-name-empty` and `boat-name-too-long` — `rating-out-of-range` for the
  `0` some applications store for unrated, and a file for each vocabulary: `type-unknown`,
  `current-unknown`, `waves-unknown`, `weather-unknown` and `entry-type-unknown`.

  **UDDF holds five of them.** `docs/uddf-mapping.md` reads
  `<airtemperature>`, `<apparatus>`, `<platform>`, `<current>` and `<rating>`, and
  `fixtures/uddf/conditions.uddf` pins each read: UDDF's ten-step rating reads onto five,
  rounding up, and its six-step current onto five, each reported `resolved`, as is
  `rebreather`, which names closed and semi-closed circuits alike and reads as
  `closed_circuit`; the platform's kinds of boat fold into `boat` silently.
  `docs/converting.md`'s `resolved` widens to a value read onto a coarser scale, and says why
  a vocabulary fold is not one. `docs/uddf-writing.md` doubles the rating, writes the type
  and the entry type where UDDF has a word for them and reports the rest — `semi_closed`
  reading back as `closed_circuit`, and a freedive, a snorkel, a plain boat and a pool not
  written — and lists the tags, the waves, the weather and the boat's name among the members
  with no UDDF slot. The `.ssrf`, DM5 XML and Suunto JSON documents say where Subsurface's
  `@rating`, `@tags`, `<temperature @air>`, `@wavesize` and `@current`, DM5's `<Boat>` and
  `<DiveTags>`, and Suunto's `Feeling` would land, and that each waits for a file that states
  one.

- **A dive's sightings carry a count and a note (§3, §5.3, §6.2, §6.3a, §6.11, §9).** A
  dive's `species_uuids` said which species the diver saw and nothing else: not how many, and
  not what the diver wrote about them. §6.3a's **Sighting** is one species seen on one dive,
  embedded in it: a `species_uuid`, an OPTIONAL `count` above zero — absent is seen and not
  counted, which is never written as `1` — and OPTIONAL `notes`. A dive's `sightings` replaces
  `species_uuids`, in the diver's own order. §3's rule 7 widens from no person twice in one
  `people` list to no record twice in one list of embedded references, so a dive names a
  species in one sighting at most, which `uniqueItems` cannot say of objects either; three
  lionfish are one sighting with a count of three. §5.3 names the sighting among the embedded
  objects that reference a record, §6.11's species is what a sighting references, and §9's
  list of free text gains sightings.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below, and it is the one that could not wait for a minor version: a uuid list becoming a
  list of objects is a change of type, which §7 forbids after the tag. It breaks documents:
  `species_uuids` is an undefined member, which the schema rejects and
  `fixtures/invalid/undefined-member.divejson` already names, so no invalid fixture is added
  for it. Every fixture carrying it moved — the `invalid/` copies of `technical-dive`
  included, each still failing on its own defect, and `valid/demo-logbook`'s eight empty
  lists, renamed by hand. `valid/technical-dive` carries one sighting with a count and a note
  and one bare. `fixtures/invalid/` gains `sighting-dangling-reference` and
  `sighting-species-repeated`.

  **UDDF has a slot, and it stays empty both ways.** `docs/uddf-writing.md` writes neither
  the species nor a dive's sightings, and says why: a `<species>` under
  `<informationafterdive><observations>` sits under a class the format does not carry, and
  UDDF's class-free spelling, names in a `<notes>` paragraph, carries no count and no note.
  `docs/uddf-mapping.md` names `<observations>` among what it deliberately does not map,
  since no file in hand fills it.

- **People are records (§3, §4, §5.3, §6.2, §6.8, §6.9a, §6.16–§6.18, §6.20, §9).** A dive
  could not say who the diver dived with, a trip who came on it, or a course who taught it
  and who learned beside the diver, and the instructor was a pair of strings on a course and
  on a certification. §6.20's **Person** is one record for all of them — the buddy, the
  guide, the instructor, a fellow student, the companion who stayed on the boat — with a
  `name`, an `email`, a `phone` and `notes`, in a new top-level `people` collection. A dive,
  a trip and a course reference people through a `people` list of **Person References**,
  each a `person_uuid` and an OPTIONAL `role` — `buddy`, `guide`, `instructor`, `student`
  or `companion`, what the person was on that occasion; absent, they were there. A
  certification names its instructor through `instructor_uuid`, the second reference not
  named after its collection, so §5.3's resolution sentence names both. A trip's `people` is
  its own fact and a reader never fills it from the dives. §3 gains rule 7, no person twice
  in one list, which `uniqueItems` cannot say of objects. §6.18's contact becomes the
  organisation a diver dealt with and nothing else: a dive's `contact_uuid` names the contact
  that ran it, and §6.9a sends a reader to each dive's `people` and `contact_uuid` for whom a
  stretch was dived with. §9's dossier names the people, their contact details being other
  persons' data.

  **A person carries no identity**, and §6.20 says why: a diver's uuid is one application's,
  so the same person holds unrelated ones in two files, and an application that links a
  person to an account of its own carries the link under its producer key. `email` is the
  portable contact a reader may match on.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks documents: `instructor_name` is an undefined member on a course and on a
  certification, which the schema rejects, and every fixture carrying it lost it — the
  `invalid/` copies of `technical-dive` included, each still failing on its own defect rather
  than on the removed member. `instructor_number` stays on both, as the number the card
  prints. `valid/technical-dive` carries four people across every host and every role but
  `guide`, and `valid/demo-logbook` one referenced from a dive and its trip.
  `fixtures/invalid/` gains `person-dangling-reference`, `person-referenced-twice` and
  `instructor-dangling-reference`.

  **UDDF's people read in and write back out, and Subsurface's are read.**
  `docs/uddf-mapping.md` reads a `<diver><buddy>` into a person, a dive's link to it into a
  reference with the role `buddy` — or `student`, where the buddy carries `<student/>` — and
  a link to a dive base's `<guide>` into a reference to the buddy it names with the role
  `guide`, reporting the rest of what a buddy carries. `docs/uddf-writing.md` writes every
  person as a `<buddy>`, a dive's `guide` as a `<guide>` under its `<divebase>`, and every
  other role, and a trip's and a course's people, as reported. `docs/ssrf-mapping.md` reads
  the buddy field, split on commas, and the divemaster, one person per name across the file.
  `fixtures/uddf/people` and `fixtures/ssrf/people` are the reading pairs and
  `fixtures/write/uddf/people` the writing one.

- **Contacts are records (§4, §5.3, §5.6, §6.2, §6.9a, §6.15–§6.19, §7, §9).** A course and a
  certification each named the organisation that ran it in a `training_center` string, a
  service record named its shop the same way in `performed_by`, a dive could not say who ran
  it, and a trip part could not say where the diver slept. §6.18's **Contact** is
  one record for all of them — the dive center, the school, the shop, the hotel, the boat, a
  friend's house — with a `name`, a set of `roles`, a `phone`, an `email`, a `website`, an `address` and
  `notes`, in a new top-level `contacts` collection. §6.19's **Address** is its own object,
  anchored on a REQUIRED `country`, which UDDF's `<address>` requires too. A dive, a course, a
  certification and a service record reference a contact through `contact_uuid`, and a trip
  part through `accommodation_uuid`: the first reference out of an embedded object, and the
  first not named after its collection, so §5.3 says that an embedded object may reference a
  record and stay a value, and that such a member resolves where its definition says.
  `performed_by` stays, for the person who did the work. §9's dossier names contacts and their
  addresses, and lists the record types carrying notes rather than counting them.

  **`roles` is the format's first array of closed values**, because a resort runs dives and
  rents rooms, and a school sells gear. Its vocabulary — `dive_center`, `school`, `shop`,
  `accommodation`, `liveaboard`, `club`, `other` — is OPTIONAL so that it can grow in a minor
  version, and §5.6 and §7 gain the rule that makes that safe: a reader drops an item it does
  not know and keeps the rest, treating the member as absent only when nothing remains. The
  single-value rule applied to a whole array would let one new value erase every value beside
  it.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones below.
  It breaks documents: `training_center` is an undefined member on a course and on a
  certification, which the schema rejects, and every fixture carrying it lost it.
  `valid/technical-dive` carries a contact with every member, referenced from all five hosts,
  and `valid/demo-logbook` one referenced from the four hosts it has. `fixtures/invalid/` gains
  `accommodation-dangling-reference`, a part's reference to no contact, which §3's rule 1 now
  reaches inside a trip; `contact-roles-repeated`; and `address-without-country`.

  **UDDF's shapes read into it and it writes back out.** `docs/uddf-mapping.md` reads a
  `<divebase>`, a `<shop>` and a trip part's `<accomodation>` and `<operator>` into contacts
  with the role each slot implies, folding the inline ones into the contact they name, a
  dive's link to a base or a shop into `contact_uuid`, and skips the name-only base Subsurface
  writes into every export. `docs/uddf-writing.md` writes a contact to a `<shop>` where that is
  all it is and to a `<divebase>` otherwise, a dive's reference as a link after its site
  links, and a part's as an inline copy, reporting the roles the slots do not say back.
  `fixtures/uddf/contacts` is the reading pair, built from the XSD because no export in hand
  carries any of the shapes, and `fixtures/write/uddf/contacts` the writing one.

- **A profile's axis is milliseconds (§5.1, §6.4, §6.5, §6.6).** On a whole-second axis a
  converter kept the first of two readings of one channel that rounded to the same second
  and dropped the other, and threw away every sub-second offset its source stated — while
  the Suunto app stamps samples to the millisecond, a freediving computer logs up to four a
  second, and a freedive is a dive. A Series' `times`, a profile's `duration` and an event's
  `time` are now elapsed milliseconds. §5.1 gives the axis a row of its own and keeps seconds
  for a dive's `duration`; `ndl` and `tts` stay seconds, being readings rather than the axis
  they sit on. `docs/converting.md`'s rounding and collision rules hold at the new grain,
  each mapping document states its source's factor, and `docs/uddf-writing.md` writes a
  millisecond that is not a whole second as a fractional `<divetime>`, so a document whose
  samples fall on whole seconds writes no fraction at all.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below: the draft's status line lets normative text, schema and fixtures change together
  until the tag, and nothing is tagged. `$id`, `title` and `version` are untouched at `1.0`.
  It breaks documents **silently**. The members keep their names and the schema is
  unchanged, every one of them a non-negative integer before and after, so a document
  written in seconds — any export or conversion made before this change — validates and
  reads a thousand times short. A reader that knows which writer produced a document may read
  that writer's earlier output by that knowledge, which is the reader's business rather than
  §5.6's. Every fixture carrying a profile moved with the unit; `suunto_json/suunto-ocean`
  gains the offsets its file states, and `uddf/legacy-writer` keeps a reading at `30.4 s`
  that it lost to the one at `30 s`. No fixture is added or retired.

- **A recording carries its device's readouts and its salinity setting (§3, §6.2, §6.4a).**
  `surface_pressure`, `cns_start`, `cns_end`, `otu_start` and `otu_end` sat on the dive, where
  a dive worn on two computers has two answers to each and the format could hold one — the
  argument §6.4a already made for `mode`. And the dive's `water_type` offered `en13319`,
  which is a computer's calibration rather than a kind of water, and could say nothing of a
  second computer set differently. The five move to §6.4a with their constraints unchanged,
  and §3's rule 4 counts a readout among what makes a recording, since a CNS figure a diver
  copied off their computer is a record nothing else can produce. The recording gains
  `salinity` — `fresh`, `en13319` or `salt` — and `water_type` keeps `salt`, `fresh` and
  `brackish`; a reader derives neither from the other. `mode`, `deco_model` and `salinity`
  still do not make a recording, and a water density in kg/m³ is deliberately not here: it
  is a different member from a named setting, and arrives in a minor version when a reader
  maps one. `docs/converting.md` gains the rule for a readout a source states on the dive —
  the primary recording takes it, reported `resolved` where there are two.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks documents: a readout on a dive is an undefined member now, and
  `"water_type": "en13319"` fails the enum. `fixtures/invalid/` gains
  `dive-readout-outside-recording`, the retired shape, and `water-type-en13319`, the value
  the enum no longer holds. Every other `invalid/` document moved its readouts onto its
  primary recording with the valid corpus, so each keeps its one defect;
  `dive-profile-outside-recording` has no recording to take them and drops them.
  `valid/two-computers` carries a readout set on each of its recordings, and they differ, and
  `valid/technical-dive` a `salinity` of `en13319` on a dive in salt water. A recording of
  readouts alone is in both corpora: `valid/technical-dive`'s third dive carries a `cns_end`
  and nothing else, and `ssrf/trip-grouping`'s third dive gains an `@cns` and an `@otu` that
  arrive on a recording of their own.

- **A dive's start may be a date (§5.2, §6.2, §6.4a).** `started_at` was a REQUIRED
  date-time, so a source that recorded the day and not the time — a bare UDDF `<datetime>`,
  Subsurface's `2002-06-18T`, a `.ssrf` dive with no `@time` — left a converter midnight,
  which is §5.4's fabrication and reads back as a dive that began at midnight. A dive's
  `started_at` may now be a full-date: readers MUST NOT place such a dive at any time of day
  or show a clock for it, and MUST preserve it as a date. A recording's `started_at` stays a
  date-time, and a recording that states none on such a dive has an axis whose origin is the
  day. §5.2's naming rule names `started_at` as the one member holding either kind.
  `docs/uddf-writing.md` writes the bare date, which UDDF's documentation spells and its XSD
  refuses, and says why.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks readers rather than documents: every document that validated still does,
  while a reader written against an earlier draft may parse a dive's start as a date-time
  and meet one that is not. `valid/technical-dive` gains a dive logged with its day alone. No
  `invalid/` file is added: a malformed start fails the schema's patterns, the rejection
  `trailing-newline-datetime` already pins for a date-time.

- **`notes` has no length limit (§6, §9).** Seven record types capped a note at 10 000
  characters, a figure with no ground in the format — the free text a converter reads from
  every other format is unbounded — so a converter truncated a longer note and reported the
  rest dropped, and a cap cannot rise in a minor version once readers size storage to it.
  `$defs/notes` loses its `maxLength`, the seven rows say nothing about length, and §9 says
  notes of any length on **seven** record types, where it said six. The other bounded
  strings keep their bounds: each is a name, a number, a label or an identifier, short by
  what it is, where a note is prose. Those that were unbounded stay so.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks readers rather than documents: a reader that sized its storage at 10 000
  meets a longer note. No fixture is added or retired.

- **§6.16's agency vocabulary is widened (§6.16, §6.17).** It is a
  REQUIRED vocabulary and freezes at the tag (§7), and the seed missed agencies with real
  card holders — a freediving agency among them — each of which would have been `"other"` for
  the life of 1.x. It gains `ndl`, `utd`, `saa`, `scotsac`, `iac`, `protec`, `pdic`, `nase`,
  `sei`, `ymca`, `erdi`, `aida`, `molchanovs`, `pfi`, `apnea_academy`, `fii`, `nss_cds`,
  `nacd`, `idea` and `diwa`, each an agency that issues or issued cards; `pdic` and `ymca`
  issue none now and name cards a logbook still holds. §6.17's course shares the list. The
  "seeded wide" sentence stays and now says the vocabulary takes no further values after
  the tag, when an agency not on it is `"other"`.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks readers rather than documents: a reader written against an earlier draft
  treats a value it does not know as absent (§5.6), which a REQUIRED member cannot survive.
  `valid/technical-dive` carries an `aida` card.

- **A cylinder's `po2_limit` is `ppo2_limit` (§6.3).** The planned ceiling, the profile's
  `ppo2` channel and the `ppo2_high` event are one quantity, and the ceiling alone spelled it
  another way. The member is renamed in the schema, in the five mapping rows that write it
  and in every fixture that carries it; `docs/uddf-writing.md` names only `<maximumpo2>`.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks documents: `po2_limit` is an undefined member, which the schema rejects
  and `fixtures/invalid/undefined-member.divejson` already names, so no invalid fixture is
  added.

- **The order of `format` and `version` is a SHOULD (§3, §4).** Writers had to emit
  `format` first and `version` second, and a document whose members came in another order
  failed validation — while the reader §5.5 asks to preserve extensions it did not
  understand is a generic re-serialisation, and in two mainstream ecosystems the default one
  sorts keys: Go's `encoding/json` sorts a map's, and Rust's `serde_json` keeps a sorted map
  unless its `preserve_order` feature is on. Nothing dispatches on the first bytes of a JSON
  file. §4 says SHOULD, and §3's list loses the rule, so its rule 7 is rule 6.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks readers rather than documents: every document that validated still does.
  `fixtures/invalid/version-not-second.divejson` and `version-before-format.divejson`
  retire, since an `invalid/` file must fail and nothing fails either now.

- **The `divejson` producer key is reserved (§3, §5.5).** A converter following
  `docs/converting.md` writes its source's provenance and its `inferred` list under
  `extensions.divejson`, while §5.5 reserved nothing, so a 1.0 producer could lawfully have
  taken the key and a later reservation would have broken it. It is reserved now, and a
  writer that does not follow that document MUST NOT use it. It is a writer-behaviour rule of
  §5.4's kind, and §3 lists it with them: a document carrying the key is conforming when such
  a converter wrote it, so nothing in a document shows a violation, and no fixture and no
  validator rule accompany it.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below. It breaks no document; a writer that put its own members under the key moves them.

- **A diver carries a portrait, and a member holding a Stored File ends `_file` (§5.2, §6.1,
  §6.7, §9).** `portrait_file` is one optional Stored File on the Diver: a photograph that
  identifies the diver to another person, the picture as the diver supplied it, whole, since
  each reader crops it to its own frame. §6.1's rule on what an import applies only once the
  importing diver confirms it names the portrait beside the four check-in facts, §6.7 and
  §9's archives bullet list it beside card scans, and §5.2 states the naming every Stored
  File member already follows — `_file`, and `_files` for an array — with no exceptions. The
  member is additive, so it lands inside 1.0 with `$id`, `title` and `version` untouched.
  `technical-dive` carries one on both sides of its UDDF write pair, and `fixtures/invalid/`
  gains `duplicate-file-uuid-portrait`, a portrait sharing a card side's uuid, which §5.3
  forbids and the schema cannot see.

  **UDDF has no home for it** in either direction: `<owner>` has no image, and the images a
  `<notes><link>` reaches carry no role, so `docs/uddf-mapping.md` reads none of them as a
  portrait and `docs/uddf-writing.md` reports the member dropped.

- **A diver carries a phone, a date of birth, emergency contacts and insurances, and the
  Diver's own strings are bounded (§6.1, §9).** The four are what a dive desk asks a diver
  for, and they shipped under the `opendiving` producer key before arriving here, the path
  §5.5 describes into the core. `phone` is one free-text number and `born_on` a date;
  `emergency_contacts` and `insurances` are arrays of two new objects, the contacts in the
  order they are to be called. An **Emergency Contact** requires a `name` and an
  **Insurance** a `provider`, so a phone with nobody beside it, or a number with no insurer,
  never travels. §6.1's rule that a document never overwrites an account's identity or
  settings now names what those are, and a reader SHOULD NOT apply the four new members
  without the importing diver confirming them; §9's dossier gains them, an emergency
  contact being another person's data.

  **The members are additive and the bounds are a tightening**: `name` ≤ 255, `username` ≤
  64 and `email` ≤ 255, the person-facing strings the schema had left unbounded. A minor
  version could not tighten a constraint (§7); the untagged draft can, so this lands inside
  1.0 with `$id`, `title` and `version` untouched. `fixtures/invalid/` gains
  `diver-name-too-long`, `diver-username-too-long` and `diver-email-too-long` for the
  tightening, and `emergency-contact-without-name` and `insurance-without-provider` for the
  two new REQUIRED members.

  **UDDF has a home for three of the four.** `docs/uddf-mapping.md` and
  `docs/uddf-writing.md` map `born_on` to `<birthdate>`, `phone` to `<contact><phone>` and
  each insurance to a `<diveinsurances><insurance>`, a date written as a `<datetime>` at
  midnight, and report `emergency_contacts` and an insurance's `number`, which have none. An
  owner that records any of them and no name is a diver in both directions:
  `owner-profile-only` is that pair each way, and the `opendiving` and `technical-dive`
  pairs carry the rest.

- **A dive site's `location` is the object a trip part's already was (§6.9, §6.10).** The
  format said where things are in two ways: a trip part carried a structured place with a
  position and a geocoded extent, while a dive site carried a free-text locality. Both
  members were spelled `location`, both were filled from the same lookup, and one of them
  kept a composed label and threw away everything else the lookup returned. §6.9's **Trip
  Location** is now **Location** and both hosts reference it, so a reader that can frame a
  map on a trip's place can frame one on a site's. §3's `south ≤ north` rule names both
  hosts, §5.3's list of objects with no independent identity says "locations", and §6.10
  gains the prose that keeps a site's two positions apart: `position` is the site's own
  pin, `location.position` is the locality's centre, and neither may be filled from the
  other. `docs/uddf-mapping.md`'s two place tables now read into one object, and
  `docs/uddf-writing.md` records what a site's locality costs on the way out — its
  `<geography><location>` holds the name, so the full name, the centre and the box are
  reported dropped where a part loses only its box.

  **The two text members are `name` and `full_name`**, where they were `name` and
  `display_name`. `name` is the place as a person writes it — `"Moalboal"` typed,
  `"Dahab, Egypt"` looked up — and `full_name` is the fullest written form the source held
  for it. The old member is removed rather than re-pointed: it meant the fuller form, which
  is what `full_name` now holds, and it is named after the one word geocoders disagree
  about — Nominatim's `display_name` is the long string where Google Places' `displayName`
  is the short one. Nothing binds the two to each other, and §6.9 says so as an observation
  rather than as a rule: `full_name` is usually the longer and is not required to contain
  `name`.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below: the draft's status line lets normative text, schema and fixtures change together
  until the tag, and nothing is tagged. `$id`, `title` and `version` are untouched at `1.0`.
  It breaks documents as well as readers — a `sites[].location` string is no longer of the
  declared type, and `display_name` is an undefined member that every definition being
  `additionalProperties: false` rejects outside `extensions`. An exporter that has not moved
  fails loudly rather than filing a postal chain where readers expect a place name.
  `fixtures/invalid/` gains `site-bbox-south-exceeds-north.divejson`: the box rule has two
  hosts now, and a validator that walks only trips passes the trip-hosted file perfectly.

- **A trip is a sequence of parts (§6.8, §6.9a), and it carries no dates of its own.** A
  trip was one date range beside an ordered list of undated places, which models a week in
  one place and nothing else: the two shapes divers actually log — a liveaboard week and
  then a hotel week, a drive down a coast stopping in three towns — both collapsed into one
  span with a list of names next to it, and the file could not say which dives happened
  where. §6.9a's **Trip Part** is the stretch that carries its own `starts_on`, its own
  `ends_on` and its own `location`; §6.8's `locations` becomes `parts`, `starts_on` and
  `ends_on` come off the trip, and a trip's span is the earliest `starts_on` among its parts
  and the latest `ends_on`. §6.9's Location is what a part's `location` holds. §3's
  `ends_on ≥ starts_on` rule moves from the trip to the part, and §5.3's list of objects
  with no independent identity gains the part.

  **A trip may now have no dates at all.** Each of a part's dates is independently optional,
  as a course's are, so a trip whose parts carry none has no span — and that is why
  `starts_on` is dropped rather than moved down still REQUIRED. A place the diver recorded
  and never dated is a record, and a transit day is a part with dates and no place.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below: the draft's status line lets normative text, schema and fixtures change together
  until the tag, and nothing is tagged. `$id`, `title` and `version` are untouched at `1.0`.
  It breaks documents as well as readers — `trips[].locations`, `trips[].starts_on` and
  `trips[].ends_on` are undefined members now, and every definition being
  `additionalProperties: false`, the schema rejects each. `fixtures/invalid/trip-dates-reversed.divejson`
  puts its reversed range on a part and the three `bbox-*` files hang their box off
  `parts[].location`, so no invalid fixture is added and none retires.

  **UDDF is where the gap was loudest, and it closes.** `<trippart>` was already a stretch
  with its own dates and its own place, so `docs/uddf-mapping.md` stops folding a file's
  per-part dates into one span and `docs/uddf-writing.md` stops putting a trip's whole span
  on the first part it emits. `fixtures/write/uddf/technical-dive.uddf` is the pair that
  shows it: three `<trippart>`s where there were two, and each of the three shapes §6.9a
  allows.

- **A course's `agency` is OPTIONAL (§6.17).** A course a private instructor taught has no
  agency, and a REQUIRED member left a writer inventing one — the failure §5.4 exists to
  forbid, and §5.4's own test says a course is interpretable from its name. §6.16's
  certification `agency` stays REQUIRED: a card is the artefact an agency issued, so a
  certification naming none is not a poorer record but a different claim. §6.17 now states
  the vocabulary freeze in its own words, because §7 grants new enum values in OPTIONAL
  members and an inherited licence would let a course's agencies drift from the
  certification's — the one thing sharing that vocabulary exists to prevent.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below: the draft's status line lets normative text, schema and fixtures change together
  until the tag, and nothing is tagged. `$id`, `title` and `version` are untouched at `1.0`.
  It breaks readers rather than documents — every document that validated still does, while
  a reader written against an earlier draft may take a course's `agency` for granted and now
  meets one without it. `agency_other` without an `agency` stays invalid, which the pairing
  conditional already gave for free and `fixtures/invalid/course-agency-other-without-agency.divejson`
  now holds it to.

- **A dive's number is `number`, a certification's is `number` (§6.2, §6.16), and §5.2
  states the rule those two were the only members breaking: a member is never prefixed with
  the name of the object that carries it.** The prefix is a flat-table habit nested JSON
  does not need, and on the dive it collided with a different fact: §6.4b's `dive_number` is
  a device's own count of the dives it recorded, not the diver's numbering, and every
  sentence about either had to name a section to say which one it meant. The names tell them
  apart now, so those sentences say it in the member. The device keeps `dive_number` — it is
  prefixed with *another* object's name, which the rule permits, and it is the only
  `dive_number` left in the format.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the ones
  below: the draft's status line lets normative text, schema and fixtures change together
  until the tag, and nothing is tagged. `$id`, `title` and `version` are untouched at `1.0`.
  A document written against an earlier draft carries `dive_number` on its dives and
  `certification_number` on its certifications, both undefined members now: the schema
  rejects each, every definition being `additionalProperties: false`, and a reader that
  meets one ignores it (§5.6). That failure is the one
  `fixtures/invalid/undefined-member.divejson` already names, so no invalid fixture is added
  and none retires.

- **A recording carries its mode and its deco model (§6.4a, §6.4c), and a profile carries
  the decompression readouts (§6.4).** What a dive computer *computes* is a class of data
  the format had no room for, and none of it survives the dive: the recording gains `mode`
  — `open_circuit`, `closed_circuit`, `semi_closed`, `gauge` or `freedive` — and
  `deco_model`, a new object holding the algorithm family, the device's own name for the
  model, a Bühlmann gradient-factor pair and the device's conservatism setting; the profile
  gains six channels, `ndl` and `tts` in seconds, `ppo2` in hundredths of a bar, `cns` in
  tenths of a percent, and `gradient_factor` and `surface_gradient_factor` in whole percent.
  Both sit on the recording rather than on the dive, because two computers on one dive run
  two models and show two clocks, which is why divers wear two. §5.1 gains the scales, §3
  gains the `gf_low ≤ gf_high` rule the schema cannot express, and the schema gains a series
  definition whose values are floored at zero — every one of the six is a quantity with no
  negative reading, so a source's negative is its absent-marker rather than a value.

  **A freedive is a dive now.** `converting.md`'s *not a scuba dive* rule covered two things
  under one sentence — a record that is no dive at all, which is still skipped, and a
  freedive, which was dropped whole for want of a member saying what kind of dive it was.
  There is a member. `fixtures/suunto_xml/freedive.xml` converted to a conforming logbook
  with no dives in it and now converts to the dive it always was.

- **An event's `type` is OPTIONAL, and `other` is gone (§6.6).** This is the breaking half.
  §7 forbids adding values to a REQUIRED member's vocabulary, so a REQUIRED `type` would
  freeze the event vocabulary at the 1.0 tag and every alarm a computer records — a ceiling
  violation, a fast ascent, a ppO₂ alarm — would be `other` with a label for the life of
  1.x. Absent `type` now means unclassified and makes `label` REQUIRED, which is exactly
  what `other` meant, so `other` goes rather than stand as a second spelling of it (§5.4).
  The vocabulary is seeded from what real alarms name: `ascent_rate`,
  `safety_stop_mandatory`, `safety_stop_violation`, `deep_stop_violation`,
  `ceiling_violation`, `ndl_reached`, `ppo2_high`, `pressure_low` and `depth_alarm`, beside
  the existing `gas_switch`, `deep_stop`, `safety_stop` and `bookmark`. §7 gains a rule that
  a value defined after 1.0 travels with a `label`, so a 1.0 reader meeting one treats the
  type as absent (§5.6) and still has a labelled marker at the right second.

  **This is a breaking change and it lands inside 1.0**, on the same ground as the one
  below: the draft's status line lets normative text, schema and fixtures change together
  until the tag, and nothing is tagged. A document written against an earlier draft may
  carry `"type": "other"`, which the schema now rejects; the same event with its `label` and
  no `type` is the conforming spelling. `fixtures/invalid/event-other-without-label.divejson`
  retires — `other` is no longer a type it can fail on — and two files replace it:
  `event-without-type-or-label.divejson` and `deco-model-gf-order.divejson`.

- **A dive carries `recordings` (§6.4a), and the dive-level `profile` and `source_file`
  are gone.** A recording is one device's record of one dive — its device (§6.4b), its own
  start, its source files and its profile — and a dive has a list of them, in order, the
  first primary. Three things a logbook meets constantly had no shape before this: a diver
  wearing two computers, whose second record every reader here dropped; one recording
  exported twice, as an application's JSON beside the same device's binary, which arrived
  as two dives with two identities and half the data each; and a computer worn that
  recorded nothing, which is a fact about the dive with nowhere to sit. `recordings` is
  each of those, and §6.4b's device — brand, model, serial, firmware, name and the
  device's own dive counter — is what tells one apart from another. The serial reverses a
  sentence two mapping documents used to carry, that nothing in a logbook needs one:
  nothing did, until a logbook had to hold two records of one dive.

  **This is a breaking change and it lands inside 1.0**, which the draft's own status line
  allows — normative text, schema and fixtures may change together until the tag, and
  nothing is tagged. `$id`, `title` and `version` are untouched at `1.0`. A document
  written against an earlier draft has a `profile` on its dive, which the schema now
  rejects outright; `fixtures/invalid/dive-profile-outside-recording.divejson` is that
  shape, kept as a negative fixture so the failure is a named one. §3's beyond-schema list
  gains a rule — a recording carries at least one of `device`, `profile` and
  `source_files` — and its profile-series rule now reads per recording.

  **A gear item carries a `serial` (§6.12), and a device's maker is `brand` on both
  objects.** The two changes are one: a `computer` in the kit list and a recording's device
  are the same machine described from the logbook's two sides, and until now nothing let a
  writer say so. A serial does — equality between §6.12's and §6.4b's is what identifies
  them as one piece of hardware, where a comparison of names and makers is a guess — so
  §6.12 gains one, bounded at 1–64 rather than this section's usual 255 because a gear
  serial that could not fit a device's could never equal one. It is allowed on any gear
  type; only a computer has anything to fold with. And §6.4b's maker becomes `brand`, the
  word §6.12 already used, because two words for one fact read as two facts — the newer and
  smaller of the two collapses, rather than renaming every gear type's `brand` to a word
  that suits a wetsuit no better than it suits a reel.
  `docs/uddf-writing.md` carries the test a writer applies, and
  `docs/uddf-mapping.md` the `<serialnumber>` that feeds it. §9's personal-data bullet names
  both members now: a serial is a stable hardware identifier wherever it sits, and the kit
  list carries them for gear that never recorded a dive.

  Cylinders stay on the dive. Two devices label one gas supply however each pleases, and
  the diver keeps one list; `gas_number` remains the join key from every recording's
  pressure channels and gas switches, which is why a second computer's channels resolve
  against the dive's cylinders rather than against a list of their own.

  Every fixture carrying a profile moved with it, and `docs/converting.md` gains the table
  saying where each of the five readers takes a device from. Two readings a reader used to
  refuse are now carried, for the same reason each was refused: a device's own dive counter
  and its serial identify hardware rather than a dive, which is exactly what §6.4b is for.
  `docs/uddf-mapping.md` gains a *Generators this reader knows* table, whose one entry
  reads a `Z` from Shearwater Cloud Desktop as the local wall clock it is rather than the
  UTC it claims — a `resolved` finding, which widens that kind from a value whose scale was
  ambiguous to one whose meaning was.
- Initial draft of the DiveJSON 1.0 specification, its JSON Schema (2020-12), the
  conformance fixtures, and the `divejson validate` CLI. The draft freezes as v1.0 when
  its maintainers tag it.
- `divejson convert` reads UDDF. The format has only ever met the implementation that
  wrote it, and reading somebody else's data is the thing it exists for — so the converter
  is as much a test of the specification as a tool: it is what turns "an open interchange
  format" from a claim with one implementation behind it into one that has read a file it
  did not write. Its rules are written down separately, in `docs/uddf-mapping.md`, because
  the portable part of a converter is its rules; every fixture in the new `fixtures/uddf/`
  is paired with the document it must produce, which makes that directory a conformance
  suite for converters rather than a set of samples. The unit conversions are where a
  converter is most exposed, and no fixture here can reach them: a wrong factor produces a
  document that passes every check the corpus makes and describes a dive nobody took, so
  the tests that cover them belong to the implementation.
- Training courses (§6.17): a `courses` collection, with `course_uuid` links on dives
  and certifications, following the reference implementation shipping them — the draft
  absorbing pre-freeze additions is the policy working as intended.
- `profile.duration` spans the profile's **samples**, and an event `time` may fall past
  it (§6.4, §3 rule 3). The previous rule required `duration` to cover the latest event
  as well, which no dive computer guarantees: a marker button pressed at the surface
  after the recorder's final sample produces exactly that document, and the old rule
  forced a writer either to drop the marker or to invent a sample span the file never
  had — the second forbidden by §5.4. §6.4 now states the reader's obligation positively:
  preserve such an event where it is, and clip when plotting rather than rescaling.
- The tools moved out. The Python implementation — the validator, the UDDF converter and
  the `conform` runner — now lives in
  [divejson/divejson-py](https://github.com/divejson/divejson-py) and is released to PyPI as
  `divejson`; this repository keeps the specification, the schema, the fixtures and the
  documents, and its CI installs a pinned release to run them. What a repository holding
  both could do in one pull request, an amendment now takes two — the price of a format
  that expects ports, and of an implementation with no privileged standing over the suite
  it is measured against. `docs/converting.md` is new: the converter rules that hold
  whatever the source is, lifted out of `docs/uddf-mapping.md`, which keeps what is UDDF's.
- Three more source formats join the corpus: Subsurface's `.ssrf` save file, ANT/Garmin FIT
  and the Suunto app's JSON export, each with its pairs under `fixtures/` and its mapping
  document under `docs/`. That is the two-repository order working as designed — the reader,
  its pairs and its document land in an implementation repository first, are released, and
  are adopted here verbatim against that release. FIT is the first binary input in the tree,
  and the first committed whole rather than reduced by hand: a `.fit` cannot be hand-built
  without proving only that an encoder and a decoder agree. Five rules the new documents
  turned out to share moved into `docs/converting.md`, which is where a rule that holds for
  more than one format belongs — among them that a ceiling of zero is not a ceiling, and
  where a satellite fix belongs on a dive that has two of them.
- The corpus gains a direction. `fixtures/write/uddf/` holds the first **writer** pairs — a
  DiveJSON document, and the UDDF file a correct writer produces from it, a reader pair with
  its halves swapped — and `docs/writing.md` is new: the rules a converter follows whatever
  format it is *writing*, the counterpart to `docs/converting.md` rather than an extension
  of it, which scopes itself to reading. It opens by settling the inversion the two
  documents live with, since §1.1 defines a "writer" as software that produces DiveJSON: a
  converter is a §1.1 writer, and something turning a document back into UDDF is a §1.1
  reader. What is UDDF's own is in `docs/uddf-writing.md`, and `CONTRIBUTING.md`'s adoption
  bar now states a reader's and a writer's separately, because what the suite can hold an
  adapter to differs by direction.
- Suunto's DM5 XML is the fifth source format read, with `fixtures/suunto_xml/` and
  `docs/suunto-xml-mapping.md`. Four rules its document turned out to share with a sibling
  moved into `docs/converting.md` — a date-time matched by pattern rather than by a standard
  library's ISO parser, a time of day with no seconds, nothing a source recorded being
  quantized, and a record that is not a scuba dive being skipped and reported rather than
  arriving mislabelled by omission, DiveJSON having no member for the kind of a dive.
- Two sentences here were wrong and are corrected: `fixtures/README.md` said there were no
  writer pairs yet, and `docs/suunto-json-mapping.md` attributed first-entry-wins to a
  sample axis that merges — contradicting itself forty lines later, and mis-stating what a
  cylinder's extremes are taken over.
- The corpus adopts the four pairs the first implementation carried ahead of it, and CI
  returns to a released pin — `divejson==0.5.0`, which is the chore that closes the order
  `CONTRIBUTING.md` opens for a change to what validates. Three of the four are one dive
  read three ways: a Suunto Ocean's own FIT recording, the app's JSON of the same
  recording, and Subsurface's save of it beside a second computer's, whose two
  `<divecomputer>` elements both carry samples and so become two recordings with two
  profiles — the first element supplying the dive's own depths and temperature, the second
  its own start 32 s later, and the `Serial` and `FW Version` `<extradata>` a device's
  serial and firmware. The fourth is the corpus's first Shearwater Cloud Desktop export, so
  `docs/uddf-mapping.md`'s generator rule — a `Z` read as the local wall clock it is — is
  held to a file this repository carries rather than to files it does not.
- `docs/uddf-writing.md` gains the two round-trip findings a UDDF writer reports and that
  document described neither of. A dive that links a `computer` gear item no recording's
  device matches sends its profile and its device counter back on **that** machine, because
  a reader takes both off the first `<divecomputer>` the dive links while the links run in
  the kit list's order with the device elements appended after; and a dive whose own
  computers are reached in another order gets its recordings back reordered, which §6.4a
  makes a fact about the document rather than a presentation detail. What is *gained* — a
  linked computer no recording answers to — stays unreported, nothing being lost by it.
