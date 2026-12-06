# DiveJSON 1.0 — draft

An open interchange format for scuba dive logs.

**Status of this document:** working draft. It freezes as version 1.0 when its maintainers
tag it; until then, normative text, the JSON Schema, and the fixtures may change together
without a version bump. The canonical home of this specification is <https://divejson.org>; the repository
of record is <https://github.com/divejson/divejson>. This document is licensed
[CC BY 4.0](LICENSE).

## 1. Introduction

A dive log is a diver's property, and it outlives any single application. DiveJSON is a
JSON document format for moving a complete logbook between applications without loss:
dives with full sampled profiles, gas mixtures, trips, training courses, dive sites,
aquatic-life sightings, gear and its service history, certifications, the people the diver
dived, travelled and trained with, and the contacts behind them — the dive centers, shops
and places to stay.

The format exists because the field lacks a working interchange format. UDDF, the nominal
incumbent, is XML, frozen since 2018, and — measurably, in round-trip testing between
shipping implementations — loses trips, gear, weights, and UTC offsets, while some of its
readers fabricate values that were never recorded. DiveJSON's design answers those
failures directly:

- **Nothing invented.** A value that was not recorded is absent, and a reader never
  fabricates one (§5.4).
- **One canonical unit system.** Every measurement is metric with the units fixed by this
  specification; there are no per-document unit declarations for readers to half-implement
  (§5.1).
- **Instants keep their offsets.** Times travel as single strings that carry their UTC
  offset whenever the source recorded one — and never a fabricated one when it didn't
  (§5.2).
- **Self-contained documents.** Every cross-reference resolves inside the document (§5.3).
- **Core is implemented, not aspirational.** Every member defined here has a shipping
  writer and reader in the reference implementation, and conformance fixtures. Everything
  else rides the extension mechanism until an implementation earns it a place (§5.5).

### 1.1 Conformance classes

This specification defines three conformance classes:

- A **DiveJSON document**: a JSON document satisfying the requirements of this
  specification.
- A **writer**: software that produces DiveJSON documents.
- A **reader**: software that consumes DiveJSON documents.

## 2. Notational conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD
NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear
in all capitals, as shown here.

A DiveJSON document is a JSON document as defined by [RFC 8259], encoded in UTF-8. The
terms "object", "member", "array", "number", "string", "boolean", and "null" are used as
defined there. "Member" refers to a name/value pair of a JSON object; this document also
uses "field" informally with the same meaning.

The named object types defined in §4 and §6 (Generator, Diver, Dive, Cylinder, Trip, …)
are collectively the **spec-defined objects**.

## 3. Conformance and the JSON Schema

The normative statement of the format is this document. The JSON Schema at
[`schema/1.0/divejson.schema.json`](../schema/1.0/divejson.schema.json) (JSON Schema
draft 2020-12, canonically `https://divejson.org/schema/1.0/divejson.schema.json`) is a
normative companion: a document that fails the schema for its declared
minor version is not a conforming DiveJSON document.

The schema cannot express every requirement. The requirements listed below are normative
but live outside the schema; the reference validator (`divejson validate`) checks both
the schema and this list:

1. Identifier uniqueness and referential closure (§5.3), a Person Reference's
   `person_uuid` (§6.20), a Sighting's `species_uuid` (§6.3a) and a Cylinder's `gear_uuid`
   (§6.3) included.
2. Cross-member arithmetic: `oxygen + helium ≤ 100` and `end_pressure ≤ start_pressure`
   on a cylinder (§6.3); `avg_depth ≤ max_depth` on a dive (§6.2); `depth_from ≤
   depth_to` on a dive site (§6.10); `ends_on ≥ starts_on` on a trip part (§6.9a) and on a
   course (§6.17); `south ≤ north` on a bounding box (§6.9), on either host a location has
   — a trip part (§6.9a) and a dive site (§6.10).
3. Profile series integrity, in every recording (§6.4a): equal `times`/`values` lengths
   and strictly increasing `times` (§6.5), and `profile.duration` covering the latest
   sample (§6.4).
4. A recording carries at least one of `device`, `profile`, `source_files` and a readout —
   `surface_pressure`, `cns_start`, `cns_end`, `otu_start`, `otu_end` (§6.4a).
5. The offset requirement on `exported_at` (§5.2) — every other date-time may be a
   local time, and the schema's `format` annotations are not required to be enforced by
   validators.
6. `gf_low ≤ gf_high` on a recording's deco model (§6.4c). The schema pairs the two and
   bounds each; which of them is the larger is arithmetic between members, like rule 2's.
7. No record twice in one list of embedded references, and no registry entry twice in one
   list of External Ids: no person twice in one `people` list (§6.20), no species twice in
   one dive's `sightings` (§6.3a), no gear item twice in one dive's `cylinders` (§6.3), and
   no two entries of a dive site's, a species' or a contact's `external_ids` (§6.10, §6.11,
   §6.18) with the same `registry` and the same `identifier`, compared exactly. The schema
   holds a list of bare uuids to the same rule with `uniqueItems`, and cannot hold these:
   it compares whole
   items, and two references to one thing are two different objects to it whenever
   anything beside what they name differs — one person under two roles, one species with
   two counts, one vessel at two pressures, one registry entry with `extensions` on one
   side only.
8. No tag twice on one dive or one dive site, and no name twice on one dive site (§6.2,
   §6.10): two members of a dive's or a site's `tags` that are equal once each is
   **trimmed** — its leading and trailing White_Space code points removed, the Unicode
   property — and **case-folded** — Unicode full case folding, the C and F mappings of
   `CaseFolding.txt`, under which `ß` and `ss` are one — are one tag written twice. A site's
   `other_names` are compared the same way, with each other and with the site's `name`, so
   one that repeats another or the name itself is one name written twice. The schema's
   `uniqueItems` holds the byte-equal case within one list, and this rule the rest.

Requirements addressed to writer and reader *behaviour* — nothing invented (§5.4),
unknown-member and unknown-value tolerance (§5.6), offset preservation (§5.2), the reserved
producer key (§5.5) — are not checkable against a document at all and bind implementations
directly.

The schema for minor version `1.n` describes exactly the members that version defines,
and rejects undefined members outside `extensions` objects. Validating a document against
the schema of a *different* minor version is not conformance-meaningful; the tolerance
rules readers follow across minor versions are §5.6's, not the schema's.

## 4. Document structure

A DiveJSON document is a single JSON object:

| member | type | presence | meaning |
| --- | --- | --- | --- |
| `format` | string | REQUIRED | The literal `"divejson"`. Writers SHOULD emit it as the first member, so a reader may dispatch before parsing further. |
| `version` | string | REQUIRED | The spec version the document conforms to, as `"major.minor"` — for this specification, `"1.0"`. Writers SHOULD emit it second. |
| `exported_at` | string, date-time (§5.2) | REQUIRED | When the document was produced. Always offset-aware: the writer is producing this value now and knows its own offset. |
| `generator` | Generator object | RECOMMENDED | What produced the document. |
| `diver` | Diver object (§6.1) | RECOMMENDED | Whose logbook this is. Omitted only when the source records nothing about its owner (§6.1). |
| `dives` | array of Dive (§6.2) | OPTIONAL | |
| `trips` | array of Trip (§6.8) | OPTIONAL | |
| `courses` | array of Course (§6.17) | OPTIONAL | |
| `sites` | array of Dive Site (§6.10) | OPTIONAL | |
| `species` | array of Species (§6.11) | OPTIONAL | |
| `gear` | array of Gear Item (§6.12) | OPTIONAL | |
| `gear_sets` | array of Gear Set (§6.13) | OPTIONAL | |
| `gear_service_schedules` | array of Service Schedule (§6.14) | OPTIONAL | |
| `gear_service_records` | array of Service Record (§6.15) | OPTIONAL | |
| `certifications` | array of Certification (§6.16) | OPTIONAL | |
| `contacts` | array of Contact (§6.18) | OPTIONAL | |
| `people` | array of Person (§6.20) | OPTIONAL | |
| `extensions` | object (§5.5) | OPTIONAL | |

The order of `format` and `version` is a SHOULD and not a requirement on the document: a
generic re-serialisation — the kind §5.5 asks to preserve extensions it did not understand —
commonly sorts an object's members, and a document it produced is as conforming as the one
it read.

An absent collection is equivalent to an empty one. Writers SHOULD order `dives`
chronologically; readers MUST NOT depend on collection ordering.

The **Generator** object has two members: `name` (string, REQUIRED) and `version`
(string, OPTIONAL — omitted when unknown) — the producing software and its release,
free-form.

## 5. Common rules

### 5.1 Units and scales

Every measurement in a DiveJSON document is metric, in the units fixed by this table.
There are no per-document or per-member unit declarations, and member names carry no unit
suffixes. A writer whose internal storage is imperial MUST convert; how an application
*displays* values is its own business and travels nowhere in the document.

| quantity | unit | JSON type |
| --- | --- | --- |
| depth, altitude, visibility, distance | meters | number |
| temperature | degrees Celsius | number |
| pressure (cylinder, surface, partial) | bar | number |
| weight | kilograms | number |
| volume (cylinder water capacity) | liters | number |
| gas fractions (`oxygen`, `helium`) | percent of the mix | number |
| a dive's `submerged_time` | seconds | integer |
| a gear item's `dive_time`, and a service schedule's and a service record's figures of it | seconds | integer |
| elapsed time on a profile axis — a Series' `times`, a profile's `duration`, an event's `time` | milliseconds | integer |
| CNS | percent | number |
| OTU | OTU (dimensionless) | number |
| gradient factor | percent | number |
| heart rate | beats per minute | number |
| coordinates | decimal degrees, WGS 84 | number |

**Profile channels are integer-scaled** (§6.5): depth and ceiling samples are
**centimeters**, temperature samples are **hundredths of a degree Celsius**, because a
computer's own export states a temperature to 0.01 K, which tenths would round away, and
pressure samples are **tenths of a bar**. The decompression readouts a computer shows the
diver (§6.4) carry their own scales: `ndl` and `tts` samples are **seconds**, the grain a device
counts them down in — a reading, where the axis they are sampled on is milliseconds; `ppo2`
samples are **hundredths of a bar**, because tenths cannot tell 1.30 from 1.32 and real
exports state a ppO₂ to two decimals; `cns` samples are **tenths of a
percent**, finer than a recording's `cns_start` and `cns_end` need to be because a
computer's own export can be — one records `0.069` where another rounds the same reading to
`7`; and `gradient_factor` and `surface_gradient_factor` samples are **whole percent**,
which is what every device that reports them reports. `heart_rate` samples are **whole
beats per minute**, the grain the sensor counts in: every source that carries a heart rate
holds a whole number of beats, whatever unit it spells them in. The scales are part of the format,
chosen so that sampled channels round-trip without floating-point noise while exceeding the
precision of real dive computers. Values everywhere *outside* profile channels are plain
numbers in the base units above.

### 5.2 Dates and times

A **date-time** value is a single [RFC 3339] date-time string, e.g.
`"2026-04-17T11:49:23+02:00"` — the local wall clock together with its UTC offset,
carrying both the instant and the wall clock, which are both logbook data. `Z` and
`+00:00` are conforming and equivalent. Fractional seconds are OPTIONAL.

**When the source did not record an offset, the offset is omitted**, giving a *local
date-time*: the RFC 3339 grammar minus the offset part, e.g. `"2026-04-17T11:49:23"`. A
local date-time means the wall clock was recorded and the instant is unknown. It exists
because real migration sources — UDDF pipelines above all — routinely destroy offsets,
and a converter meeting such a source has no honest third option: fabricating an offset
violates §5.4 and poisons the record undetectably, and dropping the dive is the data
loss this format exists to end. Readers MUST NOT assume an offset for a local date-time,
MUST NOT convert it to any zone, and MUST preserve it as a wall clock.

**Where an offset exists, it travels, and a conforming reader preserves it.** This is
stated explicitly because it is the failure every tested UDDF consumer produced:
converting to UTC or to the reader's zone keeps the instant but destroys the wall clock,
or the reverse. A reader whose storage cannot hold an offset MUST store it separately
rather than discard it.

The one member that MUST always carry an offset is the envelope's `exported_at`: it is
generated at write time by a writer that knows its own offset, not recorded history.

A **date** value is an RFC 3339 full-date string, `"YYYY-MM-DD"`, with no time and no
offset. Dates in a logbook (trip dates, service dates, certification dates) are calendar
facts, not instants.

**A dive's start may be a date alone** (§6.2): the day was recorded and the time of day
was not. It exists for the local date-time's reason — a source that never recorded a time of
day, a paper log transcribed or an export that kept only the date, leaves a converter no
honest third option: midnight is a fabricated time (§5.4), and dropping the dive is the loss
this format exists to end. Readers MUST NOT place such a dive at midnight or at any other
time of day, MUST NOT display a clock for it, and MUST preserve it as a date. No other
date-time member takes a date.

**Member naming follows the value kind**: members holding date-times end `_at`
(`created_at`, `archived_at`, `exported_at`, a dive's `started_at`); members holding
dates end `_on` (`starts_on`, `serviced_on`, `certified_on`); members holding a Stored File
(§6.7) end `_file` (`front_file`, `portrait_file`) and arrays of them `_files`
(`source_files`). There are no exceptions: a dive's `started_at` is the one member that may
hold either kind, and it ends `_at` because the date-time is the kind it usually holds.

**A member is never prefixed with the name of the object that carries it**: a dive's
number is `number` and a certification's is `number`, neither restating the object it
already sits on. A prefix that names something *else* stays, and says what — `trip_uuid`
on a dive points at a trip, `gear_uuids` on a gear set at gear items, `gas_number` on a
cylinder labels a gas, `dive_count` on a gear item counts dives, and `dive_number` on a
device counts that device's (§6.4b) — as does one qualifying the member itself, like
`original_filename`. There are no exceptions.

### 5.3 Identity and cross-references

Every record in a top-level collection carries a `uuid` member: an [RFC 9562] UUID in its
canonical lowercase text form. The producer assigns it; any version is acceptable.
Stored-file records (§6.7) and the diver (§6.1) carry uuids too.

- Every `uuid` in the document MUST be unique — one identifier space across all
  collections, stored-file records and the diver included.
- Cross-references between records are by `uuid`, through the members named `*_uuid` and
  `*_uuids`. Every referenced uuid MUST resolve to a record in the corresponding
  collection of the **same document** — a DiveJSON document is self-contained. A writer
  that cannot include a referenced record MUST omit the reference, never emit a dangling
  one. The corresponding collection is the one a member's name names, except where the
  name says what the record is *to* its host rather than which collection it is in: such a
  member resolves where its definition says — a trip part's `accommodation_uuid` in
  `contacts` (§6.9a), and a certification's `instructor_uuid` in `people` (§6.16).
- A reference-list member (`site_uuids` and `gear_uuids` on a dive, `gear_uuids` on a
  gear set) MUST NOT contain the same uuid twice, and a list of embedded references MUST
  NOT reference the same record twice: a `people` list (§6.20) names a person once, a
  dive's `sightings` (§6.3a) a species once, and a dive's `cylinders` (§6.3) a gear item
  once.
- Reference-list order is meaningful, and so is the order of the `tags` on a dive and on a
  dive site, of a site's `other_names` and of a record's `links`: writers MUST preserve the
  source order. A dive's `site_uuids` leads with the primary site, and the rest of that
  list — like `gear_uuids` on a dive and on a gear set, a dive's `sightings`, every `tags`
  list, a site's `other_names`, every `links` list and every `people` list — is the diver's
  own order, whatever it means to them.

uuids identify records *within* a logbook and, for the same diver's data, across
exports. They are not portable identities for shared realities: the same physical dive
site or animal species in two different logbooks will carry two unrelated uuids. What
names a shared reality is an identity from outside the logbook. The `worms` entry among a
species' `external_ids` (§6.11) names the same taxon everywhere, and that identity, not the
uuid, is the interchange key. A dive site's `external_ids` (§6.10) name the place's entries in
registries outside the logbook, and a contact's (§6.18) the party's, and two entries with the
same `registry` and `identifier` name the same registry entry — which is evidence that two
sites are one place, or two contacts one party, and not proof. A site or a contact may carry
several entries, and two sites or two contacts of one logbook may share one, since nothing
promises that a registry's object is as fine as a diver's record. So a reader matching the
sites or the contacts of two logbooks MUST NOT take two records for one on the strength of an
entry unless that entry sits on exactly one record of that collection on each side.

Embedded objects (sightings, cylinders, recordings, profile, trip parts, locations,
addresses, positions, person references, a site's, a species' or a contact's External Ids, a record's
Links, a diver's emergency contacts, insurances and memberships) have no independent identity; stored-file records (§6.7) do carry a `uuid`
because files are addressable objects in the source logbook. An embedded object may still **reference** a
record: a sighting names the species seen (§6.3a), a cylinder the gear item it is (§6.3), a
trip part the contact the diver stayed at (§6.9a) and a person reference a person (§6.20),
under the same resolution rule as a record's own references, and each stays a value with no
identity of its own.

### 5.4 Absent members, null, and "nothing invented"

A member whose value was never recorded is **omitted**. There is exactly one spelling of
"not recorded", and it is absence: **writers MUST NOT emit `null`**, and the schema
rejects it. (A reader that meets a stray `null` anyway SHOULD treat the member as absent
rather than fail — but the document that carried it is not conforming.) An empty string
is a recorded value (an empty note), not an absence, and an absent collection is
equivalent to an empty one.

**Writers MUST NOT emit a fabricated value for something the source did not record.**
There are no default values in this format: no implied "air" for a missing gas mix, no
`0` for a missing depth, no `(0, 0)` for a missing position, no synthesized profile
samples. This rule is normative and load-bearing — fabricated defaults are the documented
failure mode of existing dive-log interchange, where tested consumers have invented
six-point dive profiles and zero-zero coordinates for data that was simply absent.

Symmetrically, **readers MUST NOT substitute defaults for absent values** when importing;
an absent value imports as absent. A reader MAY *derive* values it clearly labels as
derived (an average depth computed from a profile, say) but MUST NOT present a derivation
as recorded data.

The REQUIRED members of each object are the minimal set without which the record cannot
be interpreted at all. They are deliberately fewer than what the reference implementation
itself always writes: a converter from a poorer format MUST be able to omit what its
source never had rather than invent it.

### 5.5 Extensions

Every spec-defined object MAY carry an `extensions` member: an object whose member names
are **producer keys** and whose values are any JSON value (an object is RECOMMENDED).

```json
"extensions": {
  "opendiving": { "units": "metric" },
  "com.example.divekit": { "mood": "great" }
}
```

- A producer key MUST match `^[a-z0-9][a-z0-9._-]*$`. Use a reverse-DNS name for a domain
  you control (`com.example.divekit`) or an established product name (`opendiving`, the
  reference implementation's key). Choose one key and keep it stable.
- The key `divejson` is reserved for converters that follow
  [`docs/converting.md`](../docs/converting.md): such a converter writes what a source said
  about itself, and the list of the members it inferred, under it, and that document defines
  both. A writer that does not follow it MUST NOT use the key.
- A writer MUST NOT emit members this specification does not define anywhere *except*
  inside `extensions`. This is what keeps the core vocabulary meaningful: a member
  outside `extensions` is either spec-defined or a conformance error, never a guess.
- A reader MUST ignore extension entries it does not recognize, and MUST NOT fail on
  any well-formed `extensions` content.
- A reader that re-emits a document SHOULD preserve extension entries it did not
  understand. A reader importing into its own storage is not expected to preserve them.

Extensions are the path into the core: a member that proves itself under a producer key —
an implementation stores it and is prepared to keep reading and writing it — is a
candidate for the next minor version.

### 5.6 Unknown members and forward compatibility

Minor versions of this specification are strictly additive (§7). A reader implementing
version `1.m` reading a document declaring `1.n` where `n > m` will therefore encounter
members — and, in members with closed value sets, values — it does not know. **Readers
MUST ignore members they do not recognize** — process the document as if the unknown
members were absent — and MUST NOT reject a document for containing them. **In a member
defined with a closed value set, a reader encountering a value it does not recognize
MUST treat that member as absent** (not recorded); this is what makes §7's promise that
minor versions may add enum values actually hold for old readers, and it is why §7
forbids growing the vocabulary of a REQUIRED member.

**An array whose items come from a closed value set is read item by item.** A reader
encountering an item it does not recognize MUST drop that item and keep the rest, and MUST
treat the member as absent only when no item remains. The rule above is written for a single
value; applied to a whole array it would let one value added in a minor version erase every
value beside it. `roles` on a contact (§6.18) and `entry_types` on a dive site (§6.10) are
such members.

This tolerance rule is addressed to readers. It does not license writers to emit
undefined members: writer conformance is §5.5's rule, checked strictly by the schema for
the version the document declares.

### 5.7 Derived members

A few members are **derived**: the source application computed them from other records
rather than recording them as facts (they are marked "derived" where they are defined —
`dive_count` and `dive_time` on a gear item; `last_service_on`, `next_due_on`,
`next_due_at_dive_count` and `next_due_at_dive_time` on a service schedule). Writers MUST
emit values that are true in the source logbook at export time. A reader importing into its
own store SHOULD recompute derived members from what it imported rather than trust them,
since its own view of the underlying records may differ.

Point-in-time *snapshots* (`dive_count_at_start` and `dive_time_at_start` on a schedule,
`dive_count_at_service` and `dive_time_at_service` on a service record) are not derived:
they are historical facts with no recomputation procedure, and readers restoring a logbook
import them as recorded.

`created_at` members record when each record entered the source logbook. They are logbook
history: a reader restoring or migrating a logbook SHOULD preserve them.

## 6. Object definitions

Presence column: **R** = REQUIRED, **O** = OPTIONAL — omitted when not recorded, never
null (§5.4). Types are JSON types; `date-time` and `date` are strings per §5.2, `uuid`
per §5.3. String length limits are counted in Unicode code points. Every object below
MAY additionally carry `extensions` (§5.5); the tables do not repeat it.

A **Position** is an object `{"latitude": …, "longitude": …}`, both members REQUIRED,
WGS 84 decimal degrees (latitude −90 to 90, longitude −180 to 180). Grouping the pair
into one object is deliberate: half a coordinate is unrepresentable, which is §5.4
enforced by shape rather than by rule.

### 6.1 Diver

The owner of the logbook. The member is RECOMMENDED: a writer that knows anything about
the owner emits it, and a converter whose source records nothing about an owner omits
it entirely — an ownerless logbook is still a logbook, and minting identity for one
would be §5.4's fabrication applied to people. In particular, a converter MUST NOT mint
a fresh `uuid` per export: §5.3 presents uuids as stable for the same diver's data
across exports, and a per-export uuid is fake continuity that misleads deduplicating
importers.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | O | The diver's identity within this document (§5.3) — stable across the same source's exports. |
| `name` | string | O | ≤ 255. Display name. |
| `email` | string | O | ≤ 255. The address the diver gives out to be reached at. The address an application signs its user in with is that application's own and not a logbook member. |
| `phone` | string | O | ≤ 32. The diver's phone number, as written — free text, not E.164, since a number a person writes down carries spaces, a trunk prefix or an extension that a normalized form would lose. One number, the way `email` is one address. |
| `born_on` | date | O | The diver's date of birth. |
| `emergency_contacts` | array of Emergency Contact | O | The people to call if something happens to the diver, **in the order they are to be called**: the first is called first. Writers MUST preserve that order and readers MUST NOT re-sort it. |
| `insurances` | array of Insurance | O | The diver's dive insurance, one element per policy, in the source's own order. |
| `memberships` | array of Membership | O | The organisations the diver belongs to — a training agency, a federation, a club — one element per membership, in the source's own order. |
| `portrait_file` | Stored File | O | §6.7 — a photograph that identifies the diver to another person: head and shoulders, the face visible. It is the picture as the diver supplied it, whole, and each reader crops it to its own frame; the format says nothing about proportions. One file rather than an array, which would let a document claim two portraits of one person. |
| `created_at` | date-time | O | When the account or logbook was created. |

An **Emergency Contact** is an embedded object, with no uuid, carrying a REQUIRED `name`
(string, 1–255) — the person to call — and two OPTIONAL members: `phone` (string, ≤ 32,
written as the diver's own is) and `relationship` (string, ≤ 64, free text: "partner",
"sister", "dive buddy"). An emergency contact is a person, so it carries a name or is not
recorded at all: a number with nobody named beside it leaves whoever dials it not knowing
whom to ask for.

An **Insurance** is an embedded object, with no uuid, carrying a REQUIRED `provider`
(string, 1–255) — the insurer, as the diver names it — and two OPTIONAL members: `number`
(string, ≤ 64), the identifier the insurer knows the diver by, whatever the insurer calls
it (a policy number, a member number), and `expires_on` (date), the last day of cover. A
number with no insurer beside it identifies nothing, which is why `provider` is the member
an insurance cannot omit.

A **Membership** is an embedded object, with no uuid, carrying a REQUIRED `organisation`
(string, 1–255) — the agency, federation or club, as the diver names it — and two OPTIONAL
members: `number` (string, ≤ 64), the member number as the organisation prints it, and
`website` (string), the organisation's site, constrained exactly as a Link's `url` (§6.18)
is: ≤ 512, absolute with its scheme, no whitespace, and never dereferenced by a processor.
`organisation` is free text and not §6.16's `agency` vocabulary on purpose: a diver belongs
to clubs and national federations that issue no cards, and a closed list seeded for card
issuers would turn nearly every one of them into `"other"`. A membership is what an
organisation knows the diver by as a member, not what covers them: a dive insurer's member
or policy number is an Insurance's `number`, in `insurances`, even where the insurer calls
its customers members. As with an insurance, a number with no organisation beside it
identifies nothing, which is why `organisation` is the member a membership cannot omit.

Application preferences (display units, notification settings) are not logbook data and
have no core members; the reference implementation carries its own under its producer
key, e.g. `"extensions": {"opendiving": {"units": "metric", "gear_service_emails":
true}}`. Readers importing a logbook into an existing account MUST NOT let any diver
member overwrite the destination account's own identity or settings — its name, handle,
sign-in address and preferences — and SHOULD NOT apply `email`, `phone`, `born_on`,
`emergency_contacts`, `insurances`, `memberships` or `portrait_file` to it without the importing diver
confirming them. Nothing in a document tells a restore of the diver's own logbook from
somebody else's: an emergency contact taken unseen from another person's would be the
wrong person to call, and a portrait would put another person's face beside the diver's
name.

### 6.2 Dive

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `number` | integer | O | The diver's own numbering. Unbounded; duplicates are legal (renumbering histories are messy and this format records, not adjudicates). |
| `started_at` | date-time or date | R | Local wall clock, with its UTC offset when the source recorded one (§5.2) — or the date alone, where the source recorded the day and not the time of day (§5.2). |
| `submerged_time` | integer | O | Seconds; > 0. The time the diver spent in the water, as the dive computer counts it: from the moment the dive started to the moment it ended, with surface time excluded — before the descent, between a surfacing and a descent within the same dive, and after the final surfacing, including the delay a computer waits before closing a dive. It MAY differ from any recording's profile span, which keeps every sample the device recorded (§6.4). |
| `notes` | string | O | |
| `type` | string | O | One of `"open_circuit"`, `"closed_circuit"`, `"semi_closed"`, `"freedive"`, `"snorkel"`, `"surface_supplied"` — the diver's own statement of what kind of dive it was. `snorkel` is the outing, not the tube §6.12 names by the same word. No "other": an unlistable kind of dive is simply not recorded. An OPTIONAL member, so this vocabulary grows in minor versions (§7). It is not a recording's `mode`, and neither is derived from the other (§6.4a). |
| `rating` | integer | O | 1–5, the diver's own, 1 the lowest and 5 the highest. An unrated dive has no `rating` (§5.4): a source that stores unrated as `0` has recorded none. |
| `tags` | array of string | O | The diver's own labels for the dive, each 1–64 code points, in the diver's own order (§5.3), and no tag twice once trimmed and case-folded (§3). Free text on purpose: every logbook's list of dive types is one its diver extends, which a closed vocabulary cannot be. A writer trims each tag and leaves the whitespace inside it alone. |
| `max_depth` | number | O | Meters; > 0. |
| `avg_depth` | number | O | Meters; > 0, and MUST be ≤ `max_depth` when both are present. The time-weighted mean depth over the time `submerged_time` counts. |
| `bottom_temperature` | number | O | °C; unbounded (ice divers and volcanic vents exist). |
| `visibility` | number | O | Meters; ≥ 0. A number, not an integer — half-meter visibility is a real low-vis fact. |
| `weight` | number | O | Kilograms of ballast; ≥ 0. `0` is a recorded "no lead", distinct from absent. |
| `water_type` | string | O | One of `"salt"`, `"fresh"`, `"brackish"` — the water the dive was in. No "other": an unlistable water type is simply not recorded. The density a computer was set to is a setting of that computer, the recording's `salinity` (§6.4a). |
| `altitude` | integer | O | Meters above sea level of the water the dive was made in; −450 to 6500 (Dead Sea to the highest reported altitude dives). A dive site carries its own (§6.10), and neither is derived from the other. |
| `air_temperature` | number | O | °C; unbounded, like `bottom_temperature`. The air at the surface. |
| `current` | string | O | One of `"none"`, `"light"`, `"moderate"`, `"strong"`, `"extreme"` — the current the diver met. No "other": an unlistable current is simply not recorded. An OPTIONAL member, so this vocabulary grows in minor versions (§7). |
| `waves` | string | O | One of `"calm"`, `"slight"`, `"moderate"`, `"rough"` — the water's surface. No "other": an unlistable sea is simply not recorded. An OPTIONAL member, so this vocabulary grows in minor versions (§7). |
| `weather` | string | O | One of `"clear"`, `"partly_cloudy"`, `"overcast"`, `"rain"`, `"storm"`, `"snow"`, `"fog"` — the weather at the surface. No "other": an unlistable weather is simply not recorded. An OPTIONAL member, so this vocabulary grows in minor versions (§7). |
| `entry_type` | string | O | One of `"shore"`, `"boat"`, `"pier"`, `"pool"` — where the diver entered the water from. `pier` covers a jetty, a dock, a pontoon and a harbour wall. How they entered — a giant stride, a back roll — is not an entry type, and a tag can carry it. No "other": an unlistable entry is simply not recorded. An OPTIONAL member, so this vocabulary grows in minor versions (§7). |
| `boat_name` | string | O | 1–255. The name of the boat the dive was made from. A liveaboard is a contact, with the `liveaboard` role (§6.18); a day boat's name is what is left. |
| `entry_position` | Position | O | Where the diver entered the water. |
| `exit_position` | Position | O | Where the diver surfaced. |
| `trip_uuid` | uuid | O | → `trips`. |
| `course_uuid` | uuid | O | → `courses` (§6.17). The training course this dive was logged on. |
| `contact_uuid` | uuid | O | → `contacts` (§6.18). The contact that ran the dive. |
| `site_uuids` | array of uuid | O | → `sites`; the first element is the primary site, the remaining order is the diver's own (§5.3). |
| `gear_uuids` | array of uuid | O | → `gear`; the diver's own order. |
| `sightings` | array of Sighting | O | §6.3a — the species the diver saw on this dive, each with how many and what they wrote about it; the diver's own order, and no species twice. |
| `people` | array of Person Reference | O | §6.20 — who the diver dived with, each with what they were on this dive; the diver's own order, and no person twice. |
| `cylinders` | array of Cylinder | O | §6.3, in the diver's own cylinder order. |
| `recordings` | array of Recording | O | §6.4a — one entry per device that recorded this dive, the first primary. |
| `created_at` | date-time | O | §5.7. |

What stays on the dive is the **diver's logbook entry**: `submerged_time`, `max_depth`,
`avg_depth`, `bottom_temperature`, the positions and `cylinders` are the dive as its owner
logs it, and a hand-entered dive carries them with no recording at all. A writer that seeds
them from a device's record is not emitting a derived member (§5.7): the dive's figure is
the logbook's, a recording's samples are the device's, and the two legitimately diverge — a
diver corrects the first and never the second. The diver's own account of the dive — its
`type`, `rating` and `tags` — and the conditions it was dived in, from `air_temperature` to
`boat_name`, are on that list too. The oxygen clocks and the surface pressure are not: they
are a device's own arithmetic, and each recording carries its device's (§6.4a).

**Well-known tags (informative).** These are the tags a reader looking for a kind of dive
will meet most often, and the spellings worth matching on: `night`, `wreck`, `cave`,
`drift`, `deep`, `ice`, `training`, `photo`, `spearfishing`, `sidemount`, `solo`, and
`survey` — a dive whose sightings list every species the diver could positively identify, as
a survey protocol asks, so a reader filtering on it should also ask that sightings exist. The
list binds no writer — a diver's tags are theirs to spell — and a reader matching a tag against
it compares the two trimmed and case-folded, as §3 compares two tags on one dive.

### 6.3a Sighting

One species seen on one dive. Embedded in the dive; no uuid.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `species_uuid` | uuid | R | → `species` (§6.11). What the diver saw. |
| `count` | integer | O | > 0. How many the diver counted. An estimate is still this number: a shoal the diver put at about forty is `40`. |
| `abundance` | string | O | One of `"few"` (2–10), `"many"` (11–100), `"abundant"` (101 and more) — the diver's order-of-magnitude reading of how many there were, where there is no number. No "other": an unlistable band is simply not recorded. An OPTIONAL member, so this vocabulary grows in minor versions (§7). |
| `notes` | string | O | What the diver wrote about this sighting. |

**A sighting carries at most one of `count` and `abundance`.** A counted sighting has its
number, a sighting read in a band has its band, and one animal is `count: 1` — no band
starts below 2, so one animal has one spelling. A reader that bins sightings derives a
count's band from the ranges above, where a count of 1 falls in none, and takes a band as
written; a band never becomes a count.

**A sighting carrying neither means seen and not counted**, and absence is the only spelling
of it: a writer MUST NOT emit `1` for a sighting nobody counted (§5.4), since one animal is
a recorded fact and an uncounted sighting is not. Nor is there a `0`: an animal looked for
and not found is a survey's record, not a sighting.

**One sighting per species per dive.** A dive's `sightings` names a species at most once
(§3), so three lionfish are one sighting with a `count` of `3`, never several sightings
whose counts a reader would have to add up.

### 6.3 Cylinder

One cylinder (or other gas source) on one dive. Embedded in the dive; no uuid. **An
entry is one gas supply as the diver manages it**: a manifolded twinset is one entry
with the combined water capacity (a D12 is `volume: 24.0`), while two sidemount bottles
carrying the same trimix are two entries, each with its own pressures — entries are gas
supplies, not distinct blends. An entry converted from a mix-only source
(a UDDF `mix`, a configured gas-list slot) is a cylinder with its vessel members absent,
per §5.4 — nothing invented, nothing required.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `volume` | number | O | Liters of water capacity; > 0. |
| `start_pressure` | number | O | Bar; > 0 and ≤ 350. A recorded 0 start pressure is not a measurement, it is a device's absent-marker — writers MUST NOT emit it (§5.4). |
| `end_pressure` | number | O | Bar; ≥ 0 and ≤ 350. `0` is legal here (an out-of-gas ascent is a recorded fact). |
| `oxygen` | number | O | Percent; 0–100. **Absent means not recorded, not 21** — readers MUST NOT assume air (§5.4). |
| `helium` | number | O | Percent; 0–100. |
| `ppo2_limit` | number | O | Bar; 0.4–2.0. The planned ppO₂ ceiling for this gas — the quantity a profile's `ppo2` channel samples (§6.4), under the same name. |
| `gas_number` | integer | O | ≥ 0. The dive computer's own label for this gas, scoped to this dive — **a label, not an array index**; some devices number from 0, some from 1. It is the join key from every recording's `profile.pressures[].gas_number` and `gas_switch` events (§6.4a). |
| `role` | string | O | One of `"bottom"`, `"deco"`, `"diluent"`, `"oxygen"`. |
| `usage` | string | O | One of `"parallel"` (breathed alongside others, e.g. sidemount pairs), `"staged"` (carried for a later phase). |
| `gear_uuid` | uuid | O | → `gear` (§6.12). The vessel this gas supply is: the diver's own cylinder, whose facts — water capacity, working pressure, material — are recorded once, on the gear item. It SHOULD name a `"cylinder"`; the format cannot require it, since a gear item's `type` is OPTIONAL. Absent for a rental or a vessel the diver never recorded. No gear item twice in one dive's `cylinders` (§3). |

When both pressures are present, `end_pressure` MUST be ≤ `start_pressure`. When both
fractions are present, `oxygen + helium` MUST be ≤ 100 — the remainder is treated as
nitrogen; the ~1 % of argon and trace gases in air is not modeled, matching
dive-planning convention.

**A dive's cylinders name a vessel at most once.** An entry is one gas supply, so one
vessel is one entry: a manifolded twinset is one gear item linked from one cylinder, and two
sidemount bottles are two gear items linked from two. A cylinder that links a vessel keeps
its own `volume` as this dive's record — the two may differ, and an absent one is not
recorded (§5.4) whatever the vessel's says. The vessel's working pressure and material live
on the gear item alone: what a cylinder is rated to is a fact of the vessel, while what was
in it is this dive's `start_pressure`.

### 6.4a Recording

One device's record of one dive, embedded in the dive. A dive worn on two computers has
two recordings; one recording exported twice — an application's JSON beside the same
device's binary — is one recording carrying two files.

The section is lettered rather than numbered so that §6.4 onward keep the numbers every
cross-reference already uses; §6.4a and §6.4b are read in the order they appear here,
before Profile, because a recording is what a profile now sits inside.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `device` | Device | O | §6.4b — what recorded it. |
| `mode` | string | O | One of `"open_circuit"`, `"closed_circuit"`, `"semi_closed"`, `"gauge"`, `"freedive"` — the mode **this device ran in**. Absent means not recorded, and a reader MUST NOT assume open circuit (§5.4), however a source format's own documentation glosses an absence. |
| `deco_model` | Deco Model | O | §6.4c — the decompression model this device ran, and the settings it ran it with. |
| `salinity` | string | O | One of `"fresh"`, `"en13319"`, `"salt"` — the water density **this device** was set to, which it divides the pressure it measures by to show a depth; `en13319` is the EN 13319 convention, between the other two. An OPTIONAL member, so this vocabulary grows in minor versions (§7). |
| `started_at` | date-time | O | The device's own start (§5.2). **Absent means the dive's `started_at`**; a writer that knows a different one MUST write it — a second computer starts when its diver's wrist goes under, not when the first one's did. A recording's profile `times` are elapsed from this instant. Where the dive's `started_at` is a date (§5.2), a recording that states none has an axis whose origin is that day: the axis is elapsed and needs no instant, and a recording that knows its instant writes it. |
| `surface_pressure` | number | O | Bar; 0.4–1.2 (ambient pressure at §6.2's 6500 m altitude ceiling is ≈ 0.44 bar). The ambient surface pressure this device used. |
| `cns_start` | number | O | CNS %, ≥ 0, at dive start, as this device computed it. No upper bound — real computers report over 100. |
| `cns_end` | number | O | CNS %, ≥ 0, at dive end. |
| `otu_start` | number | O | OTU accumulated at dive start; ≥ 0. |
| `otu_end` | number | O | OTU accumulated at dive end; ≥ 0. |
| `source_files` | array of Stored File | O | §6.7 — the original dive-computer files this recording was read from, in the order they were attached. |
| `profile` | Profile | O | §6.4. |

`surface_pressure`, `cns_start`, `cns_end`, `otu_start` and `otu_end` are the recording's
**readouts**: figures the device computed and showed, which depend on its algorithm and on
the diver's exposure history, and which nothing in a logged dive reconstructs.

A recording MUST carry at least one of `device`, `profile`, `source_files` and a readout —
a §3 requirement the schema does not express. An object carrying none of them describes
nothing, while a computer worn that recorded no samples *is* a fact about the dive and
travels as a device-only recording: a source that names a device and records no samples
yields one recording carrying that device and nothing else. A readout is such a fact too,
being a record of the dive that nothing else can produce, so a recording carrying nothing
but a `cns_end` is one — the CNS figure a diver copied off their computer into a hand-kept
log. `mode`, `deco_model` and `salinity` do not satisfy that rule and are not on its list:
a setting with no device, no samples, no file and no readout behind it is a setting nothing
recorded a dive with.

**`mode`, `deco_model`, `salinity` and the readouts are the device's, not the dive's**, for
the reason the recording exists at all. A mode is how one computer was configured, and a
dive routinely has two answers: a backup run in gauge mode beside a primary on open circuit
is ordinary practice, and the dive was not a gauge dive. So is a deco model — two computers
running different gradient factors on one dive give the diver two ceilings and two no-deco
clocks, which is exactly why divers wear two — and so are the oxygen clocks and the surface
pressure they computed. The diver's own statement of what kind of dive it was is a
different member, the dive's `type` (§6.2).

**`salinity` is a calibration and not a kind of water.** Two computers on one dive may be
set differently, and a diver in fresh water may have left theirs on `salt`; the dive's
`water_type` (§6.2) says what the water was. A reader MUST NOT derive the dive's
`water_type` from a recording's `salinity`, nor a `salinity` from the dive's `water_type`
(§5.4). **`mode` and the dive's `type` are two facts on the same terms**, a setting of one
device and the kind of dive the diver made: a reader MUST NOT derive the dive's `type` from a
recording's `mode`, nor a `mode` from the dive's `type`.

**`recordings` is ordered, and the first entry is primary**: the one a reader shows by
default, and the one whose file a consumer that can hold only one takes. Order rather
than a flag on the primary, because a flag every writer has to set is a value every
reader has to default (§5.4), and because a reader that shows one record of a dive is
already choosing the first.

**Cylinders stay on the dive and are shared by every recording.** `cylinders[].gas_number`
(§6.3) is the join key from each recording's `profile.pressures[].gas_number` and
`gas_switch` events, so two devices' channels resolve against one list — the list the
diver maintains. A device's own gas labels are that device's; where two recordings label
one supply differently, it is the dive's `cylinders` that say which supply it was.

### 6.4b Device

What recorded a dive: the hardware, not a piece of kit the diver keeps. A device is data
on a recording and never a gear item (§6.12) — a logbook that minted a `computer` gear
item per dive from a model string would fill its kit list with duplicates of one computer,
while a logbook holding two records of one dive needs to tell the two devices apart. The
two can describe the same physical object without being the same record. A `"transmitter"`
gear item is the same two-sidedness: the pod is a gear item in the diver's kit list, and what
it sent is a pressure series on the computer's recording (§6.5), never a device of its own.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `brand` | string | O | 1–64. The maker, as the source spelled it; readers comparing two devices SHOULD case-fold. The same word §6.12 uses for the maker of a piece of kit, and deliberately so: a computer described on both sides of a logbook is one machine, and two words for its maker would read as two facts. |
| `model` | string | O | 1–64. The product, as the source names it. |
| `serial` | string | O | 1–64. The device's own serial, opaque — never parsed for meaning. |
| `firmware` | string | O | 1–32. The version the device was running. |
| `name` | string | O | 1–64. What the device calls itself, as its owner set it. |
| `dive_number` | integer | O | ≥ 0. The device's own counter — how many dives this piece of hardware has recorded. A counter starts at 1 on a new or factory-reset device and starts again on the next one, so it is not the diver's numbering, which is §6.2's `number`. |

**None of these strings may be empty**, which the schema's own lower bounds enforce — an
absent value is absence (§5.4), and a device that records nothing at all about itself is not
written: a writer emits no `device` member rather than an object with no members in it.
**A writer also trims every string before writing it**, which binds the writer rather than
the document: no requirement on §3's list forbids surrounding whitespace, so nothing
validates it, and `"  Perdix 2  "` is a conforming document. A reader strips before it
compares, so a writer that skips the trim costs itself a match rather than a valid file —
which is why the comparison rules elsewhere say *trimmed and case-folded* rather than
assuming it was done upstream. §3's rule 8 is the one such comparison the validator makes,
between two tags on one dive or one site and among a site's names, and it trims and
case-folds as those rules do.

The serial earns its place for one reason: it is the only thing that reliably tells one
device's record from another's when a diver wears two computers of one make. §6.12 carries
one too — the diver's own record of a piece of kit — and the two are one machine seen from
the logbook's two sides, which is what lets a writer recognise a `computer` gear item and a
device as the same hardware rather than guessing from the strings around them. It is a
stable identifier for a piece of hardware and therefore personal data, which §9 says in
its own terms for both members; a writer publishing documents rather than handing them to
their owner should know it is in them.

### 6.4c Deco Model

The decompression model one device ran on one dive, and the settings it ran it with.
Embedded in the recording (§6.4a); no uuid. Lettered for the same reason §6.4a and §6.4b
are: it is read here, before Profile, because the model is the thing the profile's
decompression channels are readouts of.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `algorithm` | string | O | One of `"buhlmann"`, `"rgbm"` — the **family** the model belongs to, not the product. An OPTIONAL member, so this vocabulary grows in minor versions (§7) as files that name another family arrive. |
| `name` | string | O | 1–64. The device's own name for its model, as the source spelled it — `"Suunto Fused RGBM 2"`, `"ZHL-16C"`. Free text on purpose: vendors name and version their models as they please, and a closed vocabulary of product names would be wrong within a firmware release. |
| `gf_low` | integer | O | Whole percent, 0–100. The Bühlmann gradient factor the device surfaced the first stop on. |
| `gf_high` | integer | O | Whole percent, 0–100. The gradient factor at the surface. `gf_low` and `gf_high` are written **both or neither** — one alone names no setting — and `gf_low` MUST be ≤ `gf_high` (§3). |
| `conservatism` | integer | O | The device's own conservatism setting, on **the device's own scale** — Suunto's P−2 to P2, VPM-B's +0 to +5. Negative values are real, and the number means nothing without the model and the device that set it, which `name` and the recording's `device` say. |

A deco model with no members is not written: the object exists to carry what the source
recorded about the model, and an empty one says nothing a missing `deco_model` does not
(§5.4, and §6.4b's rule for an empty `device`).

**`algorithm` is a family and `name` is a product**, and the two are separate members
because sources state them separately: one file names `<buehlmann>` as an element and never
spells a product, another writes `"Suunto Fused RGBM 2"` as a string and never names a
family. A reader that wants to know whether a ceiling came out of a dissolved-gas model asks
`algorithm`; a reader showing the diver what their computer said shows `name`. Neither is
derived from the other — deriving a family from a product string would be a reader guessing
at vendors' naming (§5.4), and deriving a name from a family would invent one.

**There is no tissue table here**, and that is deliberate rather than an omission: a
compartment loading means something only inside the algorithm that computed it — a Suunto
RGBM compartment is not a ZHL-16C one — so a reader could display such an array and never
compute from it. Tissue state rides `extensions` (§5.5) until an implementation that can
consume it earns it a place.

### 6.4 Profile

The sampled record of one recording of a dive (§6.4a), embedded in that recording.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `duration` | integer | R | Milliseconds spanned by the profile's **samples**; ≥ 0, and MUST be ≥ the largest `times` entry in any channel. An event `time` MAY fall outside it — see below. MAY differ from the dive's logged `submerged_time`, and from another recording's span — a gap after the last sample is real: a computer that stops *sampling* at the surface can keep *timing* the dive. |
| `depth` | Series | O | Samples in **centimeters** (§5.1). |
| `ceiling` | Series | O | Decompression ceiling, in **centimeters**. Present only while a ceiling existed: a gap in `times` means "no deco obligation", not a sensor dropout — and readers MUST NOT interpolate across a ceiling gap, which would fabricate an obligation that was not there. |
| `temperature` | Series | O | Samples in **hundredths of a degree Celsius**. |
| `pressures` | array of Pressure Series | O | One entry per cylinder **this recording's device** monitored; samples in **tenths of a bar**. Two recordings of one dive each carry their own entries, and both join to the dive's `cylinders` by `gas_number` (§6.3, §6.4a). |
| `heart_rate` | Series | O | The diver's heart rate, in **whole beats per minute**; ≥ 1. What the device's sensor — on the wrist or on a strap — reported at that instant. |
| `ndl` | Series | O | Remaining no-decompression time, in **seconds**; ≥ 0. |
| `tts` | Series | O | Time to surface, in **seconds**; ≥ 0. The device's own figure for how long an ascent from here would take, stops included. |
| `ppo2` | Series | O | The partial pressure of oxygen the device computed, in **hundredths of a bar**; ≥ 0. What the device calculated from the gas it believed it was breathing, which is not a cell reading. |
| `cns` | Series | O | The CNS oxygen clock during the dive, in **tenths of a percent**; ≥ 0. Unbounded above — real computers report over 100 %. Its counterparts are the recording's `cns_start` and `cns_end` (§6.4a), and neither is derived from the other. |
| `gradient_factor` | Series | O | The gradient factor of the **leading tissue**, in **whole percent**; ≥ 0. How close that compartment is to its M-value: a device's GF99. Unbounded above — a value over 100 is a compartment past its M-value, and real exports carry far larger ones. |
| `surface_gradient_factor` | Series | O | The gradient factor the leading tissue would have on surfacing directly from here, in **whole percent**; ≥ 0, and unbounded above for the same reason. |
| `events` | array of Event | O | In time order. |

**`heart_rate` is a measurement, like depth and temperature, and present only where the
sensor reported one.** A dropout is a gap in `times`, never a zero: no living diver's heart
beats zero times a minute, so a zero is a device's way of saying it has no figure, which
§5.4 spells as absence. The channel's floor is 1 for that reason, where the decompression
channels below floor at 0, their absent-marker being a negative. The format carries what the sensor recorded, however
accurate a wrist sensor is underwater; judging the readings is the application's business,
not the reader's.

**The decompression channels are the device's own arithmetic, and nothing else can produce
them.** They depend on the model the device ran, on its settings and on the diver's
exposure history, none of which a logged dive carries — the same argument §6.4a makes for the
readouts and §6.4 makes for `ceiling`. A reader that computes any of them from
depth and a gas fraction has derived a value and MUST say so (§5.7); it MUST NOT write one
into these members.

Each of them is **present only where the device reported one**, and §6.5's gap rule applies
unchanged: an instant the device said nothing for is an instant missing from that channel's
`times`, never a null in its `values` and never a zero standing in for a missing reading
(§5.4). A zero in any of them is a reading — which is why none of them may carry a negative
one, the negative being what several devices write to mean "no figure". `ndl` and `ceiling`
MAY carry a sample at the same time: a device that has gone into decompression reports a
no-decompression time of zero beside the ceiling it now owes, and both are what the diver
was shown.

**Deferred**, and named here so a reader knows they were considered rather than missed: the
depth and time of the **next decompression stop**, a rebreather **setpoint**, the readings
of individual **O₂ cells**, **compass bearing**, and **remaining bottom time**. Each is a
quantity real computers record and no file this version was written against carries, and §1's rule is that core is what implementations actually store. They
arrive in a minor version when one does (§7), which costs a reader nothing (§5.6).

**An event may fall after the last sample, and readers MUST preserve it where it is.**
`duration` spans the samples, so an event `time` greater than `duration` is conforming and
means exactly what it says: the event happened then. Dive computers produce this routinely
— a diver presses a marker button at the surface after the recorder has written its final
sample, and the marker is real logbook data. A reader MUST NOT clamp such an event to
`duration`, drop it, or extend `duration` to swallow it: the first two destroy a recorded
fact and the third invents a sample span the file never had, which §5.4 forbids. A reader
that plots a profile clips to its own axis rather than rescaling the data.

The integer scales are load-bearing, not stylistic: integers make round-trip
bit-fidelity unconditional — no dependence on any writer's float formatting — which is
this format's first principle applied to its bulkiest data.

### 6.5 Series and Pressure Series

A **Series** is `{"times": [...], "values": [...]}`: two parallel integer arrays.
`times` holds elapsed **milliseconds** from the start of the **recording** the series
belongs to — its `started_at` where it has one, and the dive's otherwise (§6.4a) — ≥ 0 and
**strictly increasing**; `values` holds the readings in the channel's scale. The axis is
finer than a second because devices are: a freediving computer can log four samples a
second, and a source that stamps each sensor's readings separately stamps them to the
millisecond, so a whole-second axis would make a reader drop one of two readings that were
never the same instant. The arrays MUST be the same length and MUST NOT contain nulls — a
sensor dropout is a gap in `times`, never a null in `values`. Sampling MAY be irregular;
readers MUST NOT assume a fixed interval.
Two recordings of one dive keep their own axes: a reader placing both on one timeline
works from each recording's own start and MUST NOT assume they share an origin.

A **Pressure Series** is a Series plus `gas_number` (integer, REQUIRED, ≥ 0): the
recording device's label tying this cylinder's channel to the dive's cylinders and
gas-switch events. The correspondence to a `cylinders` entry with the same `gas_number`
SHOULD hold but is not guaranteed — a device can report a channel for a transmitter the
diver never described as a cylinder, and two devices of one dive label the same supply
however each of them pleases.

### 6.6 Event

A point event on one recording's profile timeline (§6.4a).

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `time` | integer | R | Elapsed milliseconds from the start of the recording this profile belongs to — its `started_at` where it has one, and the dive's otherwise (§6.4a, §6.5); ≥ 0. |
| `type` | string | O | What happened, from the vocabulary below. **Absent means unclassified** — the device recorded something at this instant and nothing in this vocabulary says what — and then `label` is REQUIRED. |
| `gas_number` | integer | O | On a `gas_switch`: what was switched to, in the device's own labeling (§6.3). Absent when the device recorded a switch without saying to what. |
| `label` | string | O | The device's own wording, carried verbatim. REQUIRED when `type` is absent and MUST NOT be empty there — an event that is neither classified nor labelled carries no information at all. Written beside a `type` whenever the device had wording of its own: the type says what class of thing happened and the label says what the diver was shown. |

The vocabulary of `type`:

| value | what the device is saying |
| --- | --- |
| `gas_switch` | the breathing gas changed, to `gas_number` where the device said which |
| `deep_stop` | a deep stop |
| `safety_stop` | a safety stop |
| `bookmark` | the diver marked this moment themselves |
| `ascent_rate` | the ascent was faster than the device allows |
| `safety_stop_mandatory` | the device made a safety stop compulsory rather than advisory |
| `safety_stop_violation` | a safety or deep stop the device required was left early or not made |
| `deep_stop_violation` | a deep stop the device required was left early or not made |
| `ceiling_violation` | the diver went shallower than the decompression ceiling |
| `ndl_reached` | the no-decompression time ran out and the dive became a decompression dive |
| `ppo2_high` | the partial pressure of oxygen passed the device's limit |
| `pressure_low` | the cylinder pressure passed the device's warning threshold |
| `depth_alarm` | the depth passed a limit the diver or the device set |

**`type` is OPTIONAL, and that is what lets this vocabulary grow.** Events are the least
standardised thing dive computers record and the place vendors differ most; §7 forbids
adding values to a REQUIRED member's vocabulary, so a REQUIRED `type` would freeze the list
above at the 1.0 tag and every alarm a future computer records would be unclassified for the
life of 1.x. There is exactly one spelling of "unclassified", and it is an absent `type`
with a label (§5.4); an `"other"` value beside that would be a second spelling of it.

A reader meeting a `type` it does not know treats the member as absent (§5.6) and is left
with a labelled marker at the right instant, which is what an unclassified event is anyway.
§7 requires a writer to emit a `label` alongside any value defined after 1.0, so that
fallback always has wording to fall back to. A reader MUST NOT copy an unrecognised `type`
into `label`: inventing the device's wording is §5.4's fabrication.

### 6.7 Stored File

Metadata for a binary the source logbook stores — one of a recording's original
dive-computer files (§6.4a), a scan of a certification card, or the diver's portrait
(§6.1). The bytes themselves are not in the document; inside an archive (Appendix A) they
travel as members of the container.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `original_filename` | string | R | ≤ 255. As the diver uploaded it. |
| `content_type` | string | R | ≤ 64. The stored media type. |
| `byte_size` | integer | R | ≥ 0. |
| `sha256` | string | R | Lowercase hex SHA-256 of the stored bytes — 64 characters. This is the digest of the bytes as stored in the source system, so a restored copy can be verified end-to-end. |
| `archive_path` | string | O | Inside an archive: the container-relative path of the bytes (Appendix A). In a bare document: absent — there is no container for it to point into. |

The reference implementation records which of its parsers understood each dive-computer
file under its producer key (`"extensions": {"opendiving": {"parser_key":
"suunto_json"}}`); parser registries are application-specific and have no core member.
Two files of one recording (§6.4a) — an application's JSON export beside the same
device's binary — carry a `parser_key` each, since the two were read by different
parsers and each record describes its own bytes.

### 6.8 Trip

A trip is a **sequence of parts** (§6.9a), each a stretch of it with its own dates and its
own place: a liveaboard week and then a hotel week are two parts, and so are three towns
down a coast. The trip records no dates of its own — its span is the earliest `starts_on`
among its parts and the latest `ends_on`, and a trip whose parts carry none has no span at
all, which is a record rather than a defect. It carries no list of its dives either: the
link lives on the dive (`dives[].trip_uuid`) and a reader rebuilds the grouping by walking
them.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `name` | string | R | 1–255. |
| `parts` | array of Trip Part (§6.9a) | O | In the diver's own order, which is not necessarily date order (§6.9a). Absent or empty is a trip whose stretches were never recorded, and it has no span. |
| `people` | array of Person Reference | O | §6.20 — who came on the trip, whether or not they dived; the diver's own order, and no person twice. Not the dives' people gathered up: see below. |
| `links` | array of Link | O | §6.18 — the trip's addresses: a booking, an itinerary, a shared album. In the diver's own order. |
| `notes` | string | O | |
| `created_at` | date-time | O | §5.7. |

**A trip's `people` is a fact of its own, and a reader MUST NOT fill it from the trip's
dives**, nor a dive's from its trip's. Who came on a trip is not who was on each dive: a
companion who stayed on the boat came on the trip and is on none of its dives, and a group
that split across two boats dived with different people on each. No walk of the dives
derives the first, and copying the trip's list onto a dive would put people on it the diver
never said were there (§5.4).

### 6.9a Trip Part

One stretch of a trip: a date range, a place, or both. Embedded value object; no uuid.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `starts_on` | date | O | |
| `ends_on` | date | O | MUST be ≥ `starts_on` when both are present. Each date is independently optional, as on a course (§6.17): a part logged with only its start is a real state, and so is a place the diver named and never dated. |
| `location` | Location (§6.9) | O | Where this stretch of the trip was. Absent for a transit day, or for a stretch no geocoder resolved and the diver never named. |
| `accommodation_uuid` | uuid | O | → `contacts` (§6.18) — the first reference not named after its collection (§5.3). Where the diver slept during this stretch: a hotel, a friend's house, the boat of a liveaboard. One per part, since a change of accommodation is a new part. |

A part carries **no name of its own**: `location.name` is the place's name, and a part with
no location is identified by its dates, or by its position in the array when it has
neither. Every member being absent is conforming — an empty object is a stretch of a trip
the source recorded nothing about, which §5.4 spells as absence rather than as a
fabricated date.

**Parts keep the diver's own order**, which is recorded data: writers MUST preserve it and
readers MUST NOT re-sort it. It is not date order, and cannot be — an undated part has no
place in one. A part carries no ordinal member, because the array's order is the order.

**Parts MAY overlap and need not be contiguous.** Leaving one place and arriving at the
next on the same day is two parts sharing a date, and a gap between two of them is a real
thing to record; neither is a defect and no rule here forbids either.

**A part records where the diver stayed and not who they dived with.** Those are each dive's
`people` and `contact_uuid` (§6.2), and a reader wanting them for a part walks the trip's
dives: a stored answer on the part could contradict the dives beneath it, and the dives are
right even when one stretch's diving was split between two operators.

### 6.9 Location

A named place. Embedded value object; no uuid. A part of a trip (§6.9a) and a dive site
(§6.10) each carry one, and it is the same object on both: a place a geocoder resolved,
or one the diver simply named.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `name` | string | R | 1–255. The place as a person writes it — the name alone ("Moalboal"), or extended outward through its region to its country ("Dahab, South Sinai, Egypt"). |
| `position` | Position | O | §6's Position object — where the *place* is. |
| `bbox` | Bounding Box | O | The geocoded extent of the named place — the rectangle a geocoder returned for it, so a reader can frame a map around the whole area without re-geocoding. Requires `position`. |

A **Bounding Box** is an object with four REQUIRED number members — `south` and `north`
(−90 to 90), `west` and `east` (−180 to 180). `south` MUST be ≤ `north`; `west` MAY
exceed `east`, which means the box crosses the antimeridian. A location with a bare
`name` and nothing else is fully conforming — a place the diver named but no geocoder
resolved.

### 6.10 Dive Site

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `name` | string | R | 1–255. |
| `other_names` | array of string | O | Each 1–255. Other names the site goes by — a local-language name, another spelling, one shop's nickname, a wreck's ship name, a former name — in the diver's own order (§5.3), and none repeating another or the site's `name` once trimmed and case-folded (§3). |
| `location` | Location (§6.9) | O | The locality the site is in ("Las Galletas, Tenerife"). Absent where the source recorded none, which is the common case. |
| `position` | Position | O | §6's Position object — where the *site* is. |
| `external_ids` | array of External Id | O | The place's entries in registries outside the logbook, below. No entry twice (§3), in no meaningful order. |
| `depth_from` | number | O | Meters; ≥ 0. The shallowest depth dived at the site. |
| `depth_to` | number | O | Meters; ≥ 0. The deepest depth dived at the site, and MUST be ≥ `depth_from` when both are present. |
| `water_type` | string | O | One of the values of a dive's `water_type` (§6.2) — `"salt"`, `"fresh"`, `"brackish"` — the water at the site. |
| `altitude` | integer | O | Meters above sea level of the site's water; −450 to 6500, §6.2's range. |
| `entry_types` | array of string | O | Values from §6.2's `entry_type` vocabulary — `"shore"`, `"boat"`, `"pier"`, `"pool"` — every way divers enter the water there. No value twice, in no meaningful order. An OPTIONAL member, so this vocabulary grows in minor versions (§7), and a reader drops a value it does not know and keeps the rest (§5.6). |
| `tags` | array of string | O | The diver's own labels for the site, under every rule a dive's `tags` follow (§6.2): each 1–64 code points, in the diver's own order (§5.3), and no tag twice once trimmed and case-folded (§3). |
| `notes` | string | O | |
| `created_at` | date-time | O | §5.7. |

**A dive site carries two positions and they are different facts.** `position` is the
site: the pin a diver dropped, the entry point, the wreck. `location.position` is the
locality the place resolved to and `location.bbox` its extent, which is an area rather
than a point and exists so a reader can frame a map on the locality without geocoding it
again. Writers MUST NOT fill either position from the other, and readers MUST NOT take
`location.position` for the site's own coordinates.

**A site's `water_type`, `altitude` and `entry_types` are the place's, and a dive's
`water_type`, `altitude` and `entry_type` (§6.2) are what was recorded that day.** The two
are different facts on the same terms as the two positions: a boat dive at a site divers
usually reach from the shore is a real record, and so is a dive logged at no site at all.
Writers MUST NOT fill either from the other, and readers MUST NOT derive one from the other
(§5.4). An application that offers a site's values when a diver logs a new dive there is
behaving as an application, and what the diver then saves is the dive's own. So is the
depth range the place's: `depth_from` and `depth_to` are where the site is dived, which no
walk of one diver's dives derives.

An **External Id** is an embedded object, with no uuid, naming a record's entry in one
registry outside the logbook — a dive site's here, a species' in §6.11 and a contact's in
§6.18. Its two members are REQUIRED: `registry` (string), the registry's name, in §5.5's
producer-key form `^[a-z0-9][a-z0-9._-]*$`, and `identifier` (string, 1–255), what the
registry calls the place, the taxon or the party. Like every object this specification
defines, it MAY carry `extensions`. This version names three registries, and the schema
holds the identifier of each to its form:

| `registry` | `identifier` |
| --- | --- |
| `wikidata` | The Wikidata item: `Q` and its number, with no leading zero — `"Q1234567"`. |
| `openstreetmap` | The OpenStreetMap element: its type — `node`, `way` or `relation` — a slash, and its number, with no leading zero — `"node/313862678"`. |
| `worms` | The World Register of Marine Species record: its AphiaID, digits with no leading zero — `"127160"`. |

Any other registry is carried as written, named as a producer key is: a reverse-DNS name for
a domain the registry controls, or its established name. Its `identifier` is held to its
length and nothing else, and a minor version that names a further registry says what its
identifiers look like as guidance, never as a schema constraint: §7 forbids a minor version
to tighten a constraint, and a document that carried the registry before it was named stays
conforming.

**Two entries are equal when their `registry` and their `identifier` are, compared
exactly** — no trimming and no case-folding, the forms above being exact. An equal pair
names the same registry entry. On two sites that is evidence that they are one place and
not proof of it (§5.3): a site may carry several entries of one registry, and two sites may
carry one entry. On two contacts it is evidence on the same terms that they are one party
(§6.18). On two species an equal `worms` pair names one taxon (§6.11).

**OpenStreetMap does not promise that an element's number is permanent**: an element can be
deleted and the same place or the same business mapped again under another number. An
`openstreetmap` entry names the element as it was when the writer recorded it, and a reader
that finds nothing under it treats that as no match, not as a defect in the document.

**A site's tags and a dive's are one vocabulary**, the same diver's labels: `wreck` on a
site and `wreck` on a dive are one tag, compared as §3 compares two tags on one dive.

**Well-known site tags (informative).** These are the tags a reader looking for a kind of
site will meet most often, and the spellings worth matching on: `wreck`, `cave`, `wall`,
`reef`, `drift`, `lake`, `channel`, `quarry`, `river`. The list binds no writer — a diver's
tags are theirs to spell — and a reader matching a tag against it compares the two trimmed
and case-folded, as §3 compares two tags on one site.

### 6.11 Species

A species the diver has sighted. Species records are a projection of the source
application's catalog, limited to what the document's sightings reference (§6.3a).

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | The document-internal identity a sighting references. |
| `external_ids` | array of External Id | O | The taxon's entries in registries outside the logbook (§6.10). No entry twice (§3), at most one under `worms`, in no meaningful order. |
| `scientific_name` | string | O | 1–255. |
| `common_name` | string | O | 1–255. |
| `rank` | string | O | ≤ 64. WoRMS's open vocabulary (`"Species"`, `"Genus"`, `"Family"`, …) — not an enum. |
| `created_at` | date-time | O | §5.7. |

A species record MUST carry at least one of `scientific_name`, `common_name`, or one entry
in `external_ids` — an identity-less sighting is uninterpretable, but a sighting logged by
common name alone is real logbook data a converter must be able to carry. An entry under
any registry satisfies the rule, named in §6.10 or not, since a reader that knows the
registry can interpret it. Each name requires at least one character and so does an
entry's `identifier`, so an empty string can never stand in for an identity, and nor can an
empty `external_ids`.

A reader with its own species catalog matches on the `worms` entry, not on names and never
on `uuid`; a record without one simply doesn't match. An equal `worms` pair names the same
taxon, where an equal pair on two sites is only evidence (§5.3): a WoRMS record is exactly
as fine as a species record, so two species records of one document carrying one `worms`
entry are one taxon to such a reader. A species carries at most one `worms` entry, where a
site may carry several entries of one registry, because two would name two WoRMS records —
a synonym beside the record it points at, say — and leave a reader no one entry to match
on. A `wikidata` entry names the taxon's Wikidata item, `"Q1126155"` for *Amphiprion
ocellaris*, which links onward to Commons imagery and cross-references; the `worms` entry
remains the matching key. The embedded record exists so the document is readable without a
WoRMS connection; it is a snapshot, not an authority — a reader maintaining a catalog
SHOULD resolve an unknown AphiaID against WoRMS rather than create catalog entries from the
snapshot.

### 6.12 Gear Item

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `name` | string | R | 1–255. |
| `brand` | string | O | ≤ 255. |
| `serial` | string | O | 1–64 and non-empty; a writer trims it before writing, on §6.4b's terms. The maker's serial for this piece, opaque — never parsed for meaning. **Shorter than every other string in this section on purpose**: §6.4b bounds a device's `serial` at 1–64, and a gear serial that could not fit there could never equal one. Allowed on any gear type, though a `"computer"` is where it does its work — it is what identifies the piece of kit as the hardware a recording's device (§6.4b) describes, rather than leaving a writer to guess from a name and a maker. It is a stable hardware identifier and therefore personal data; §9 says so. |
| `type` | string | O | One of `"mask"`, `"snorkel"`, `"fins"`, `"wetsuit"`, `"drysuit"`, `"vest"`, `"undergarment"`, `"hood"`, `"gloves"`, `"boots"`, `"tech_shorts"`, `"bcd"`, `"backplate"`, `"wing"`, `"regulator"`, `"rebreather"`, `"computer"`, `"transmitter"`, `"cylinder"`, `"light"`, `"scooter"`, `"smb"`, `"mirror"`, `"whistle"`, `"reel"`, `"knife"`, `"line_cutter"`, `"shears"`, `"compass"`, `"slate"`, `"camera"`, `"other"`. A `"vest"` is the neoprene vest, hooded or not, worn with a wetsuit; an `"undergarment"` is what is worn under a drysuit for warmth, whatever its cut and heated or not, an insulating vest included; `"tech_shorts"` are pocket shorts worn over a suit; and a `"slate"` is anything a diver writes on underwater, a notebook included. A `"transmitter"` is a tank-pressure pod and a `"scooter"` a diver propulsion vehicle. A `"bcd"` is a buoyancy compensator, and is what one recorded whole is typed — a jacket, a back-inflate or a rig logged as one piece — while a writer that records a rig's parts apart types the bladder `"wing"` and the plate with its harness `"backplate"`. An OPTIONAL member, so this vocabulary can grow in minor versions (§7) — an air horn rides `"other"` until it earns a value. |
| `volume` | number | O | Liters of water capacity; > 0 — a manifolded twinset's combined, as §6.3 counts it. |
| `working_pressure` | number | O | Bar; > 0 and ≤ 350. What the vessel is rated to, never what was in it: no relation to any dive's `start_pressure` is implied, and a 232 bar cylinder filled to 240 is a recorded fact. |
| `material` | string | O | One of `"steel"`, `"aluminium"`, `"carbon"`. An OPTIONAL member, so this vocabulary grows in minor versions (§7). |
| `links` | array of Link | O | §6.18 — the item's addresses: its manual, the maker's page for it. In the diver's own order. |
| `notes` | string | O | |
| `rented` | boolean | O | |
| `archived` | boolean | O | Retired from active use. |
| `archived_at` | date-time | O | |
| `dive_count` | integer | O | ≥ 0. **Derived** (§5.7): how many dives in the source logbook used the item. A dive uses an item when the item is in its `gear_uuids` or is one of its cylinders' `gear_uuid` (§6.3), and counts once however many ways it names the item. |
| `dive_time` | integer | O | Seconds; ≥ 0. **Derived** (§5.7): the summed `submerged_time` (§6.2) of the dives `dive_count` counts, a dive without one contributing nothing — the figure a schedule's `interval_hours` runs on (§6.14). |
| `created_at` | date-time | O | §5.7. |

`volume`, `working_pressure` and `material` are the **vessel's facts**: allowed on any gear
type, though a `"cylinder"` is where they do their work — recorded once on the vessel rather
than on every dive's cylinder that links it (§6.3).

### 6.13 Gear Set

A named bundle of gear items the diver equips together.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `name` | string | R | 1–255. |
| `weight` | number | O | Kilograms of ballast the set implies; ≥ 0. |
| `gear_uuids` | array of uuid | O | → `gear`, in the set's own order. |
| `created_at` | date-time | O | §5.7. |

### 6.14 Service Schedule

A recurring maintenance rule for a gear item.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `gear_uuid` | uuid | R | → `gear`. |
| `type` | string | R | One of `"service"`, `"visual_inspection"`, `"hydrostatic_test"`, `"battery"`, `"oxygen_clean"`, `"other"`. |
| `label` | string | O | ≤ 120. Distinguishes multiple rules of one type. |
| `starts_on` | date | R | When the rule's clock starts. |
| `interval_months` | integer | O | > 0. |
| `interval_dives` | integer | O | > 0. |
| `interval_hours` | integer | O | > 0. Hours of diving between services, counted on the item's `dive_time` (§6.12). At least one of the three intervals MUST be present. |
| `dive_count_at_start` | integer | O | ≥ 0. **Snapshot** (§5.7): the item's lifetime use count when the rule started — the baseline `interval_dives` counts from. |
| `dive_time_at_start` | integer | O | Seconds; ≥ 0. **Snapshot** (§5.7): the item's `dive_time` when the rule started — the baseline `interval_hours` counts from. |
| `active` | boolean | O | |
| `last_service_on` | date | O | **Derived** (§5.7). |
| `next_due_on` | date | O | **Derived** (§5.7). |
| `next_due_at_dive_count` | integer | O | **Derived** (§5.7): the lifetime count at which service falls due — a threshold, not a remaining count. |
| `next_due_at_dive_time` | integer | O | Seconds; ≥ 0. **Derived** (§5.7): the `dive_time` at which service falls due — a threshold, not a remaining time. |
| `created_at` | date-time | O | §5.7. |

The intervals name the clock each one runs on — the calendar's months, the dives logged and
the hours of diving — which is why they carry a unit where §5.1's measurements do not: they
are three clocks on one rule, told apart by what they count.

### 6.15 Service Record

One performed maintenance event.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `gear_uuid` | uuid | R | → `gear`. |
| `gear_service_schedule_uuid` | uuid | O | → `gear_service_schedules`. Absent when the record predates its rule or the rule was deleted — history outlives the rule. |
| `type` | string | R | Same vocabulary as §6.14; copied at write time so it survives the schedule's deletion. |
| `serviced_on` | date | R | |
| `dive_count_at_service` | integer | O | ≥ 0. **Snapshot** (§5.7). |
| `dive_time_at_service` | integer | O | Seconds; ≥ 0. **Snapshot** (§5.7): the item's `dive_time` when the service was performed. |
| `label` | string | O | ≤ 120. |
| `performed_by` | string | O | ≤ 255. Who did the work, as free text — a technician's name, or *self* where the diver did it. The place it was done at is `contact_uuid`. |
| `contact_uuid` | uuid | O | → `contacts` (§6.18). The shop or dive center the work was done at. |
| `notes` | string | O | |
| `created_at` | date-time | O | §5.7. |

### 6.16 Certification

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `agency` | string | R | One of `"padi"`, `"ssi"`, `"naui"`, `"sdi"`, `"tdi"`, `"cmas"`, `"raid"`, `"bsac"`, `"gue"`, `"iantd"`, `"psai"`, `"dan"`, `"andi"`, `"snsi"`, `"acuc"`, `"pss"`, `"ida"`, `"ndl"`, `"utd"`, `"scotsac"`, `"iac"`, `"protec"`, `"pdic"`, `"nase"`, `"sei"`, `"ymca"`, `"erdi"`, `"aida"`, `"molchanovs"`, `"pfi"`, `"apnea_academy"`, `"fii"`, `"nss_cds"`, `"nacd"`, `"idea"`, `"diwa"`, `"cdaa"`, `"isc"`, `"ise"`, `"other"`. This vocabulary is REQUIRED-member frozen after 1.0 (§7), which is why it was seeded wide, and after the tag it takes no further values: an agency not on it is `"other"`. Each value is a diving organisation that issues or issued cards under its own name — `"pdic"` and `"ymca"` issue none now, and a logbook still holds theirs. A brand of a listed agency is that agency: an old NASDS card is `"ssi"`'s, and an Emergency First Response card is `"padi"`'s. National CMAS federations are `"cmas"`. Anything else is `"other"`, a first-aid body that certifies no divers included. |
| `agency_other` | string | O | ≤ 64. REQUIRED when `agency` is `"other"`; MUST be absent otherwise. |
| `name` | string | R | 1–255. The certification's name, free text on purpose — agency catalogs are unbounded. |
| `number` | string | O | ≤ 64. |
| `certified_on` | date | O | |
| `expires_on` | date | O | |
| `instructor_uuid` | uuid | O | → `people` (§6.20) — the second reference not named after its collection (§5.3). The instructor who certified the diver. |
| `instructor_number` | string | O | ≤ 64. The instructor's number as the card prints it. |
| `contact_uuid` | uuid | O | → `contacts` (§6.18). The contact that ran the course the card came out of. |
| `course_uuid` | uuid | O | → `courses` (§6.17). The course this card came out of. One course can issue several certifications; a certification names at most one course. |
| `notes` | string | O | |
| `front_file` | Stored File | O | §6.7 — the scan of the card's front. A card has one front and one back, so the members say so; an array with a side discriminator would let a document claim two fronts. |
| `back_file` | Stored File | O | §6.7. |
| `created_at` | date-time | O | §5.7. |

### 6.17 Course

A training course. The course carries no list of its dives or certifications — the
links live on the children (`dives[].course_uuid`, `certifications[].course_uuid`), and
a reader rebuilds the grouping by walking them, the same direction as trips: the course
is the thing that keeps existing when a dive is deleted. One course can issue several
certifications (combined-card programs exist); a dive or certification names at most
one course.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `name` | string | R | 1–255. |
| `agency` | string | O | The same vocabulary as §6.16's `agency`, shared deliberately — a course and the cards it issued can never name the same agency two ways. That sharing freezes this vocabulary after 1.0 exactly as §6.16's is frozen, and §7's licence to add values to an OPTIONAL member's vocabulary does not reach it: a value defined here and not there would be the second way. Absent means the course names no agency — a course a private instructor taught has none — and readers MUST NOT substitute one (§5.4). |
| `agency_other` | string | O | ≤ 64. REQUIRED when `agency` is `"other"`; MUST be absent otherwise — §6.16's pairing rule, where "otherwise" covers an absent `agency` as much as any other value. |
| `status` | string | O | One of `"planned"`, `"in_progress"`, `"completed"`, `"incomplete"`, `"provisional"`, `"not_passed"` — a booked course exists before its first dive, a referral leaves one open for months, and some agencies issue provisional passes. Absent means not recorded; readers MUST NOT assume `"completed"` (§5.4). |
| `starts_on` | date | O | |
| `ends_on` | date | O | MUST be ≥ `starts_on` when both are present. Each date is independently optional — a planned course has no dates yet, a referral course spans months with fuzzy edges, and a course with only one known date is a real state. |
| `instructor_number` | string | O | ≤ 64. The instructor's number, as on §6.16, and carried on both deliberately rather than normalized away: imported history arrives certification-first, with no course to hang it on, so a certification stands alone. The instructor themselves is one person (§6.20), whom the course names among its `people` and the card through `instructor_uuid`. |
| `contact_uuid` | uuid | O | → `contacts` (§6.18). The contact that ran the course. A course and the cards it issued reference one record rather than carrying two copies of its name. |
| `people` | array of Person Reference | O | §6.20 — who taught the course and who learned beside the diver: its instructors with the role `instructor`, fellow students with `student`. The diver's own order, and no person twice. |
| `links` | array of Link | O | §6.18 — the course's addresses: its online materials, its e-learning, a reading list. In the diver's own order. |
| `notes` | string | O | |
| `created_at` | date-time | O | §5.7. |

### 6.18 Contact

A party the diver dealt with — a business, a club or a household: the dive center a dive
went out with, the school that ran a course, the shop that serviced a regulator, the hotel,
the boat or the friend's house where a stretch of a trip was spent. One record, however many
of those it was, referenced wherever the diver met it — a dive (§6.2), a course (§6.17), a
certification (§6.16), a service record (§6.15) and a trip part's `accommodation_uuid`
(§6.9a). Like a course, a contact carries no list of what references it, and a reader
rebuilds that by walking the referencing records. An individual the diver was *with* — a
buddy, a guide, an instructor — is not a contact but a person (§6.20): organisations dealt
with, individuals been with.

**One record rather than one per role**, because the party is one. UDDF has five shapes for
it — a dive base, a shop, an accommodation, an operator and a vessel — and every one is a
name with an optional `<address>`, `<contact>` and `<notes>`, differing in a field or two
each; a resort that runs dives, rents rooms and sells gear is one record here, not three
copies that drift apart. And like a dive site, a contact is the diver's own record rather
than an entry in a shared directory: the same shop in two logbooks is two records with
unrelated uuids (§5.3). Its `external_ids` say where a registry outside the logbook lists the
party, and do not make the record that listing.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `name` | string | R | 1–255. As the diver writes it. |
| `roles` | array of string | O | What the contact is, from the vocabulary below; no value twice, in no meaningful order, and possibly empty. An OPTIONAL member, so this vocabulary grows in minor versions (§7), and a reader drops a value it does not know and keeps the rest (§5.6). |
| `phone` | string | O | ≤ 32. As written — free text, not E.164, on §6.1's terms. |
| `email` | string | O | ≤ 255. |
| `links` | array of Link | O | The contact's addresses — its site, a booking page, its social accounts — in the diver's own order. A Link is below. |
| `address` | Address (§6.19) | O | Where the contact is. |
| `position` | Position | O | §6's Position object — where the contact is on a map: its door, its pier, its mooring. Placed by the diver, typed, or taken from a directory the diver picked the contact from. Writers MUST NOT fill it from `address`, and readers MUST NOT derive either from the other (§5.4); an application that offers the diver a point for an address, and stores what the diver then saves, is behaving as an application, on §6.10's terms. |
| `external_ids` | array of External Id | O | The party's entries in registries outside the logbook (§6.10) — its OpenStreetMap element, its Wikidata item. No entry twice (§3), in no meaningful order, and added only as below. |
| `notes` | string | O | |
| `created_at` | date-time | O | §5.7. |

The vocabulary of `roles`:

| value | what the contact does |
| --- | --- |
| `dive_center` | runs dives and day boats |
| `school` | teaches courses |
| `shop` | sells or services equipment |
| `accommodation` | has rooms — a hotel, a resort's rooms, a guest house, a flat, a friend's house |
| `liveaboard` | operates boats a diver sleeps on |
| `club` | a membership association, usually non-profit — a French *club de plongée*, a BSAC branch |
| `other` | none of these — an aquarium, a navy school |

**A resort is two values**, `dive_center` and `accommodation`, and there is no `resort`: an
overlapping value would file one party two ways. **A role is what the contact is, not
what one reference used it for** — a dive's `contact_uuid` names the contact that ran the
dive whatever roles that contact carries. An empty `roles` records nothing an absent one does
not.

**A writer adds an entry to a contact's `external_ids` only when it knows the
correspondence**: the contact was taken from that registry's record, or the diver said which
record it is. It never derives one from the contact's name, its address or its position (§5.4)
— businesses share names, and the registry's element nearest a point is a guess, not a fact
the logbook recorded. An entry shared by two contacts is evidence that they are one party and
never proof (§5.3).

A **Link** is an embedded object, with no uuid, naming one address the diver keeps on a
record — a contact's here, and a trip's (§6.8), a gear item's (§6.12), a course's (§6.17)
and a person's (§6.20). Like every object this specification defines, it MAY carry
`extensions`.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `url` | string | R | ≤ 512. An absolute URL, scheme included: a scheme, a colon, at least one character after it and no whitespace, which the schema checks. Whitespace here is every character ECMA-262's `\s` or Python's `str.isspace` counts — U+0009 to U+000D, U+001C to U+0020, U+0085, U+00A0, U+1680, U+2000 to U+200A, U+2028, U+2029, U+202F, U+205F, U+3000 and U+FEFF — so that no validator's regular-expression engine decides it. The scheme is not restricted, so a `mailto:` or a `tel:` address is a link like an `https:` one. |
| `label` | string | O | ≤ 120. What the diver calls the link — "Bookings", "Course materials". Absent means the diver named it nothing, and a reader MUST NOT fill it from the page behind the address (§5.4). |

A record's `links` are in the diver's own order (§5.3). The list has no bound and no
uniqueness rule: two entries carrying one address are redundant rather than contradictory,
and comparing two addresses as strings would miss a trailing slash anyway. **An address is
for a person to open, and a processor never dereferences it** (§9): a reader carries it as
written, and software rendering one as a hyperlink decides which schemes it will open.

**Deferred**, and named so a reader knows they were considered: a contact's alias names, a
fax number or a language, a rating, a dive base's prices and guides, a hotel's category, and
everything about a vessel. Nothing this version was written against
stores any of them (§1); each arrives in a minor version when something does (§7), and
§5.5's extensions carry it until then.

### 6.19 Address

A postal address. Embedded value object; no uuid. A contact (§6.18) carries one.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `street` | string | O | ≤ 255. The street line, number included, as written. |
| `city` | string | O | ≤ 255. |
| `postcode` | string | O | ≤ 32. |
| `region` | string | O | ≤ 255. The state, province, county or governorate, as the address writes it. |
| `country` | string | R | 1–255. As written. |

**`country` is the anchor**, and the one member an address cannot omit: it is the part of an
address every other part is read inside, and the one UDDF's `<address>` requires as well. A
street with no country beside it places the contact nowhere a reader could look, so a source
that records the rest of an address and no country has recorded no address.

### 6.20 Person

An individual the diver was with — the buddy beside them, the guide who led the dive, the
instructor who taught the course, a fellow student, the companion who came on the trip and
stayed on the boat. One record, referenced with a role per occasion from any number of dives
(§6.2), trips (§6.8) and courses (§6.17), and from a certification as its instructor
(§6.16). Like a contact, a person carries no list of what references it.

**A person is the diver's own record about somebody**, not that somebody's record of
themselves: the name is what the diver wrote rather than what the person calls themselves,
and the same person in two logbooks is two records with unrelated uuids (§5.3), as a contact
or a dive site is.

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `uuid` | uuid | R | |
| `name` | string | R | 1–255. As the diver writes it. |
| `email` | string | O | ≤ 255. An email address, as a contact's is (§6.18). |
| `phone` | string | O | ≤ 32. As written — free text, not E.164, on §6.1's terms. |
| `links` | array of Link | O | §6.18 — where the diver finds the person: a profile on a network, a homepage. In the diver's own order, and never an identity: see below. |
| `notes` | string | O | |
| `created_at` | date-time | O | §5.7. |

**It carries no identity for the person, and that is deliberate.** An identity would have
to name the same person in every logbook, and nothing a writer holds does, where a place,
a taxon and a business have registries that do (§6.10, §6.11, §6.18). A diver's
`uuid` (§6.1) is one application's identifier, which a reader importing a logbook never
applies to its own account, so one person holds unrelated diver uuids in two applications'
files; and a converter reading a format whose owner carries no identifier of its own
derives one from whatever stands in for it, so every UDDF file whose owner id is the literal
`owner` converts to the same diver uuid, whoever's logbook it is. An application that links a
person to an account of its own carries that link under its producer key (§5.5), where it
means what that application says it means. `email` is the portable contact, and a reader MAY
match on it if it chooses. **A link is an address to open, not an identity**, and a reader
matches nothing on one: a profile on a network names an account there, which the diver
recorded and the person may since have given up, renamed or handed on.

A **Person Reference** is an embedded object, with no uuid, naming one person on one
occasion:

| member | type | presence | constraints / meaning |
| --- | --- | --- | --- |
| `person_uuid` | uuid | R | → `people`. |
| `role` | string | O | What the person was on this occasion, from the vocabulary below. An OPTIONAL member, so this vocabulary grows in minor versions (§7), and a reader that does not know a value treats `role` as absent and keeps the reference (§5.6). |

A dive's, a trip's and a course's `people` is an array of them, in the diver's own order
(§5.3), naming a person at most once (§3).

The vocabulary of `role`:

| value | what the person was |
| --- | --- |
| `buddy` | dived alongside the diver |
| `guide` | led the dive professionally — a divemaster, a dive guide |
| `instructor` | taught |
| `student` | learned: a fellow student, or the diver's own student where the diver taught |
| `companion` | came along with no diving role |

**An absent `role` means the person was there**, and nothing more is said about as what.
There is no `other`: `role` is OPTIONAL, so a value meaning *none of these* would be a second
spelling of leaving it out, which is the argument §6.6 makes for an event's `type`.

**One role per reference, not a set.** A contact's `roles` is a set because a party *is*
several things at once (§6.18); a person on one occasion was there in one capacity, and where
two apply the more specific is written — the instructor on a one-student course dive is its
instructor, not its buddy. The role is the occasion's rather than the person's, which is why
it sits on the reference: Tuesday's buddy is Thursday's guide.

**A certification's instructor is a reference of its own**, `instructor_uuid` rather than a
list, because a card is signed by one instructor. The course it came out of names the same
person among its `people` with the role `instructor`, so one record serves both, and the
number printed on the card stays on the card and the course as `instructor_number` (§6.16,
§6.17).

**Deferred**, and named so a reader knows they were considered: a person's photograph,
address and date of birth, and their certification level and agency, which are the
other person's facts and stale the day they pass a course; and an identity that names the
same person everywhere, an account at a host or a federated handle, for the reason above.
Each arrives in a minor version when an implementation stores it (§1, §7), and §5.5's
extensions carry it until then.

## 7. Versioning

A document declares the specification version it conforms to in its `version` member, as
`"major.minor"`. The policy:

- **Minor versions are strictly additive.** `1.(n+1)` may define new OPTIONAL members
  and, in OPTIONAL members only, new enum values; it MUST NOT remove a member, change a
  member's type, meaning, or units, tighten a constraint, or add values to the
  vocabulary of a REQUIRED member — a reader's only safe response to an unknown value is
  treating the member as absent (§5.6), which a REQUIRED member cannot survive. REQUIRED
  vocabularies grow only through their existing `"other"` values, or at a major version.
  Under these rules everything a conforming `1.n` reader does with a `1.(n+1)` document
  remains correct.
- **An event `type` value defined after 1.0 travels with a `label`** (§6.6): a writer
  emitting such a value MUST also emit the event's `label` wherever the source recorded
  wording for it. The general rule above already makes the value safe to add — `type` is
  OPTIONAL, so a 1.0 reader treats one it does not know as absent (§5.6) — and this one
  makes it useful: the reader that just lost the classification still has the device's own
  words at the right instant rather than a bare time. Where the source classified an event
  and recorded no wording at all, the writer has nothing to put there and a 1.0 reader is
  left an event it can only place in time; that is the residue of this rule, not a licence
  to invent wording (§5.4).
- **An OPTIONAL array of closed values grows the same way**: a minor version may add values
  to the vocabulary its items come from, and a reader that does not know one drops that item
  and keeps the rest (§5.6) rather than losing the member. `roles` on a contact (§6.18) and
  `entry_types` on a dive site (§6.10) are such members.
- **A reader accepts any document whose major version it implements**, whatever the
  minor. A reader MUST reject, or clearly flag as unsupported, a document whose major
  version it does not implement.
- **A writer declares exactly the lowest version that defines everything it emitted.**
- A major version may break anything, and is expected never to be needed: the additive
  rules above, the growable OPTIONAL vocabularies, and the `extensions` mechanism exist
  precisely so the format can grow without one. Implementers can treat 1.x as stable
  forever; a major would mean this design failed.

Each minor version publishes its own JSON Schema; §3 defines the schema's per-version
scope.

## 8. Media type and file extension

The media type for DiveJSON is `application/vnd.dive+json`. The `+json` structured-syntax
suffix applies: absent specific knowledge of DiveJSON, processors may treat a document as
generic JSON [RFC 8259]. There are no media-type parameters; the encoding is always
UTF-8.

The RECOMMENDED file extension is **`.divejson`**. On platforms that require one, the
Macintosh file type code is `TEXT`.

Registration of the media type in the IANA vendor tree (per [RFC 6838] §3.2) is planned
for when this specification freezes at 1.0, naming <https://divejson.org> as the
published specification; until the registration completes, the type is used as declared
here. The registration template's required security section is §9 of this document.

## 9. Security considerations

DiveJSON shares the security considerations of JSON [RFC 8259]. A document contains no
executable content, no external references that a processor is required to dereference,
and no processing instructions; readers MUST NOT execute or dereference anything found in
one. Beyond generic JSON concerns:

- **A DiveJSON document is a personal dossier.** By design it is a *complete* logbook:
  precise timestamped positions (dive-site coordinates, per-dive entry/exit satellite
  fixes, and the locality centres and bounding boxes a trip part and a dive site each
  carry) that together form a movement history, and the registry entries a dive site and
  a contact carry (§6.10, §6.18), which name a place the diver has been, or a party they
  dealt with, as exactly as a pin does and which anyone can look up; the diver's name, email
  address, phone number and date of birth, their dive insurance, the clubs and federations they belong to and their member numbers, and their heart rate through every dive whose computer
  measured one (§6.4), which is data about their health; an emergency contact's name and phone number, and the
  people the diver was with — their names, emails, phones, the
  diver's notes about them and their links (§6.20), which point at their accounts outside
  the logbook — which are **other persons'** data, carried without those persons having
  exported anything; certification and instructor numbers, which
  function as identity documents; the contacts the diver trained, dived, shopped and slept
  at, with their addresses, positions and links (§6.18); the serial numbers of the dive computers on their wrist
  (§6.4b) **and of the kit they own** (§6.12), which are stable hardware identifiers that
  link two documents to one diver even when every other member differs — and the kit list
  carries them for gear that never recorded a dive, so a document with no `recordings` at all
  can still hold one; and free text: notes, of any length, on dives and their sightings,
  trips, courses, sites, gear, service records, certifications, contacts and people, the
  tags on a dive and on a site, a site's other names, and the name of the boat a dive was
  made from.
  Software handling documents SHOULD treat them with the care of a personal data export:
  serve them only to their owner, over authenticated channels, without shared caching.
- **Archives raise the stakes** (Appendix A): they add the referenced binaries, which can
  include scans of certification cards and the diver's portrait (§6.1) — ID-like personal
  documents — and, among producer-added members, even a profile photo (the reference
  implementation ships the diver's avatar in its archives). Extraction of third-party archives MUST treat member paths as untrusted (reject
  absolute paths and `..` traversal), and SHOULD verify each extracted file against its
  `sha256` before use.
- **Numeric and size limits.** Documents can be large — a sampled profile per recording
  and a dive may have several, thousands of dives; instructors' and divemasters' logbooks
  run five figures — and `notes` has no length limit. Readers SHOULD bound memory
  (streaming or spooled parsing, input size caps) and MUST NOT let unexpected magnitudes in
  numeric members index or allocate unchecked.
- **Re-rendering text.** Free-text members are arbitrary user content. Software
  re-rendering them into HTML must escape them; software exporting them into spreadsheet
  formats should neutralize formula-leading characters (`=`, `+`, `-`, `@`) — a document
  produced by an attacker and re-exported as CSV is a formula-injection vector. A link's
  `url` (§6.18) is the same content: any scheme conforms, so software rendering one as a
  hyperlink holds it to the schemes it means to open, a `javascript:` address being as
  valid in a document as an `https:` one.
- **Digests correlate.** `sha256` values let anyone holding two documents prove they
  reference identical files. This is the mechanism working as intended (end-to-end
  restore verification) but is worth knowing when publishing documents.
- **Duplicate JSON member names** are not conforming JSON-for-interchange; readers SHOULD
  reject documents containing them rather than let two parsers disagree about the
  winning value.

## Appendix A. The archive convention (informative)

A DiveJSON document describes stored files (§6.7) but does not contain their bytes. The
archive convention packages both: a ZIP container in which

- the member `logbook.divejson` at the container root is a DiveJSON document, and
- every stored-file record whose bytes are included names, in its `archive_path`, the
  container-relative path of the member holding those bytes.

The document itself is the manifest — there is no separate manifest member. An
`archive_path` is relative, uses `/` separators, and never contains `.` or `..`
components; a record without `archive_path` is metadata whose bytes the
container does not carry. Each included member's bytes hash to the record's `sha256`.

A producer MAY include additional members (the reference implementation adds a UDDF
rendering, CSV views, and the diver's avatar image); consumers of the convention ignore
members the document does not reference. The RECOMMENDED extension for the container is
`.zip`, and the container carries no DiveJSON-specific media type.

## Appendix B. Example (informative)

A minimal but realistic document — one dive with a cylinder and one recording carrying a
short profile, its site, the trip and the course it was logged on, the card the course
issued, the diver, one contact — the dive center that ran the dive and the course and put
the diver up — and one person, the instructor who taught the course, dived it beside the
diver and signed the card:

```json
{
  "format": "divejson",
  "version": "1.0",
  "exported_at": "2026-08-28T10:15:00+00:00",
  "generator": { "name": "Example Logbook", "version": "2.4.0" },
  "diver": {
    "uuid": "019fec35-54b9-7874-a1c7-b504a3e8e778",
    "name": "Sam Reef"
  },
  "dives": [
    {
      "uuid": "019fec36-b9ec-71c6-a03e-64f59b8b92b1",
      "number": 42,
      "started_at": "2026-04-17T11:49:23+02:00",
      "submerged_time": 2460,
      "max_depth": 18.4,
      "water_type": "salt",
      "trip_uuid": "019fec36-b882-7e23-97fa-9e297e8c9701",
      "course_uuid": "019fec36-b8e1-7a40-8c3d-2f6b1e0d9a55",
      "contact_uuid": "019fec36-b8a9-7d02-8f3e-61c0b7a4d2e9",
      "site_uuids": ["019fec36-b8b8-7cc9-a4b9-ede85f907c94"],
      "people": [{ "person_uuid": "019fec36-b8c4-7a15-9e2d-4f81c3a7b6d0", "role": "instructor" }],
      "cylinders": [
        { "volume": 12.0, "start_pressure": 200.0, "end_pressure": 70.0, "oxygen": 32.0 }
      ],
      "recordings": [
        {
          "device": { "brand": "Suunto", "model": "Ocean" },
          "profile": {
            "duration": 2460000,
            "depth": { "times": [0, 60000, 120000, 2400000], "values": [0, 950, 1840, 310] },
            "temperature": { "times": [0, 1200000], "values": [2614, 2237] },
            "events": [{ "time": 2100000, "type": "safety_stop" }]
          }
        }
      ]
    }
  ],
  "trips": [
    {
      "uuid": "019fec36-b882-7e23-97fa-9e297e8c9701",
      "name": "Dahab, April",
      "parts": [
        {
          "starts_on": "2026-04-15",
          "ends_on": "2026-04-22",
          "location": { "name": "Dahab, Egypt" },
          "accommodation_uuid": "019fec36-b8a9-7d02-8f3e-61c0b7a4d2e9"
        }
      ]
    }
  ],
  "courses": [
    {
      "uuid": "019fec36-b8e1-7a40-8c3d-2f6b1e0d9a55",
      "name": "Advanced Open Water",
      "agency": "padi",
      "status": "completed",
      "contact_uuid": "019fec36-b8a9-7d02-8f3e-61c0b7a4d2e9",
      "people": [{ "person_uuid": "019fec36-b8c4-7a15-9e2d-4f81c3a7b6d0", "role": "instructor" }]
    }
  ],
  "sites": [
    {
      "uuid": "019fec36-b8b8-7cc9-a4b9-ede85f907c94",
      "name": "House Reef",
      "location": {
        "name": "Dahab, South Sinai, Egypt",
        "position": { "latitude": 28.5091, "longitude": 34.5136 },
        "bbox": { "south": 28.44, "north": 28.6, "west": 34.45, "east": 34.6 }
      },
      "position": { "latitude": 28.567251, "longitude": 34.533257 }
    }
  ],
  "certifications": [
    {
      "uuid": "019fec36-b926-7231-a80d-b5542f143976",
      "agency": "padi",
      "name": "Advanced Open Water Diver",
      "certified_on": "2026-04-18",
      "instructor_uuid": "019fec36-b8c4-7a15-9e2d-4f81c3a7b6d0",
      "course_uuid": "019fec36-b8e1-7a40-8c3d-2f6b1e0d9a55",
      "contact_uuid": "019fec36-b8a9-7d02-8f3e-61c0b7a4d2e9"
    }
  ],
  "contacts": [
    {
      "uuid": "019fec36-b8a9-7d02-8f3e-61c0b7a4d2e9",
      "name": "Blue Hole Divers",
      "roles": ["dive_center", "school", "accommodation"],
      "phone": "+20 69 555 0199",
      "links": [
        { "url": "https://bluehole.example/" },
        { "url": "https://bluehole.example/book", "label": "Bookings" }
      ],
      "address": { "city": "Dahab", "country": "Egypt" }
    }
  ],
  "people": [
    {
      "uuid": "019fec36-b8c4-7a15-9e2d-4f81c3a7b6d0",
      "name": "Karim Nabil",
      "email": "karim@bluehole.example"
    }
  ]
}
```

## References

- [RFC 2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels",
  BCP 14, RFC 2119, March 1997. <https://www.rfc-editor.org/rfc/rfc2119>
- [RFC 8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words",
  BCP 14, RFC 8174, May 2017. <https://www.rfc-editor.org/rfc/rfc8174>
- [RFC 8259] Bray, T., Ed., "The JavaScript Object Notation (JSON) Data Interchange
  Format", STD 90, RFC 8259, December 2017. <https://www.rfc-editor.org/rfc/rfc8259>
- [RFC 3339] Klyne, G. and C. Newman, "Date and Time on the Internet: Timestamps",
  RFC 3339, July 2002. <https://www.rfc-editor.org/rfc/rfc3339>
- [RFC 9562] Davis, K., Peabody, B., and P. Leach, "Universally Unique IDentifiers
  (UUIDs)", RFC 9562, May 2024. <https://www.rfc-editor.org/rfc/rfc9562>
- [RFC 6838] Freed, N., Klensin, J., and T. Hansen, "Media Type Specifications and
  Registration Procedures", BCP 13, RFC 6838, January 2013.
  <https://www.rfc-editor.org/rfc/rfc6838>
- JSON Schema: A Media Type for Describing JSON Documents, draft 2020-12.
  <https://json-schema.org/specification>
- WoRMS — World Register of Marine Species. <https://www.marinespecies.org/>
- EN 13319:2000, "Diving accessories — Depth gauges and combined depth and time measuring
  devices — Functional and safety requirements, test methods".
