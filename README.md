# Plant Doctor

## Find your way in

| If you are… | Start here | Try this |
| --- | --- | --- |
| A grower | [Compare two fictional observations](#try-the-moisture-example) | See which check changes when a pot stays wet. |
| A developer | [Read the diagnosis rules](src/diagnosis.ts) | Change one moisture observation and compare the suggested checks. |
| A reviewer | [Review test fixtures](tests/plant-doctor.test.mjs) | Propose a reproducible correction; a profile count is not accuracy evidence. |

### Try the moisture example

Both fictional cases describe the same yellowing indoor plant. Only the moisture observation changes.

| Moisture unknown | Soil stays wet |
| --- | --- |
| **First suggestion** · Nitrogen shortage | **First suggestion** · Root-zone oxygen stress |
| **Pattern strength** · Possible pattern | **Pattern strength** · Useful pattern |
| **First check** · Confirm the yellowing is even rather than between green veins. | **First check** · Lift the container and compare its weight with a known dry container. |

Run the [same two observations](examples/compare-moisture.mjs) from the repository root with Node.js 24. The script uses the standalone app’s ranking function and needs no package install.

```sh
node examples/compare-moisture.mjs
```

[Complete repository directory tree](docs/DIRECTORY.md)

## What does a yellow leaf leave out?

A yellow leaf is a good reason to look closer. On its own it tells a grower remarkably little. Plant Doctor gives the question back to the person standing beside the pot: what else can you actually observe? That small pause is the point of the tool.

Start with the [ranking rules](src/diagnosis.ts) and the [regression fixtures](tests/plant-doctor.test.mjs). The standalone app has 37 authored care profiles. The separate website library has 313 condition records; adding the two numbers together would tell you nothing about diagnostic accuracy.

Keep a fictional plant, its stage and its symptoms fixed. Change only the moisture observation from unknown to stays-wet. Record the top suggestion and its next check before and after, even if they stay the same. A small fixture with an explanation is more useful than a photo of someone’s grow.

**Diagnostic app and original website condition library.** Turn a grower's observations into a short list of causes and a sensible next check.

### Setup and usage

Node.js 24 and npm. Run the install command before running the build checks.

```sh
npm ci
npm run dev
```

Try one example and submit a reproducible correction. Open http://127.0.0.1:5173 in a browser. For a data-only view, run `node examples/list-profiles.mjs`. The authored JSON reference contains 37 profiles. The executable rules live in `src/diagnosis.ts`.

### Run the recovered Replit application

The [full-stack source](replit-source/plant-doctor/) includes the original intake, server, schema and diagnostic-provider adapter. Its project-owned leaf artwork is restored. A new SVG favicon replaces an icon whose provenance could not be confirmed. The site library and local rules above have their own entry points.

Use Node.js 24. From the repository root:

```sh
cd replit-source/plant-doctor
npm ci
npm run check
npm run build
PORT=5000 npm start
```

Open http://127.0.0.1:5000/ and inspect `/api/diagnose/status` to see whether a provider is configured. The clean, key-free smoke test served both endpoints. The status reported 46 causes and 9 interactions in this server’s knowledge base. Those counts describe this implementation. Diagnostic accuracy and live model responses require separate evidence.

### Developer entry points

The standalone assessment uses the 37 authored Launch Room care profiles. A distinct 313-profile condition library from the main website contains source-linked condition records, validation and search. The main website diagnosis service uses a shortlist, structured output and a deterministic fallback. Explore `art/`, `data/`, `examples/`, `reference/`, `research/`, `src/`, `tests/` in the full tree.

### Verification

The standalone UI rendered a ranked care plan and its five original rule tests passed. The separate website library validated 313 records and passed all 12 original library tests.

```sh
node --test tests/plant-doctor.test.mjs
npm run build
npm run validate:library
npm run test:library
```

### Release scope

Both rule libraries and the original website diagnosis code are recovered. Case records, private grow histories, photos, an independent accuracy study and parity with the standalone Replit project remain open. potify-launch-room at `6aabc005854f87b5c3bc9065cbc62383e1b58f83`. Diagnostic rules and regression fixtures. Care data and five original project art files come from the November 25 recovery snapshot. The original assessment UI now runs as a standalone Vite application built against the same diagnosis module. A separate profile inventory is available with node examples/list-profiles.mjs. Separately recovered the complete website plant-health-library and original website diagnostic service and UI component sources from potify-website main at b40b28683e548a04619f1e018814dd91aec1256d. Website service is shown as integration source; the public screening UI runs locally. The website validation script independently counted 313 complete entries at this revision, and all 12 original library regression tests passed. This checks structure, uniqueness and search behavior; it does not establish diagnostic accuracy.

[Technical whitepaper](docs/WHITEPAPER.md) · [Marketing and sales plan](docs/MARKETING.md) · [Dated developer log](docs/BUILD-LOG.md)

Existing asset and code terms remain applicable. Public access to a recording, illustration, brand or manuscript does not itself grant commercial reuse rights.
