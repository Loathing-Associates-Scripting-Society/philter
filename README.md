# Philter

Philter cleans up your Kingdom of Loathing inventory using rules you set in KoLmafia. Use it to keep a reserve, autosell or mallsell extras, move items to storage locations, or take other actions you choose.

This is the my fork of [Philter by Loathing Associates Scripting Society](https://github.com/Loathing-Associates-Scripting-Society/philter), which in turn builds on [Bale’s OCD Inventory Control](https://kolmafia.us/threads/ocd-inventory-control.1818/). It keeps the existing OCD ruleset format. Report fork-specific issues on [Crotha/philter](https://github.com/Crotha/philter/issues).

## Install or update

Use a current [KoLmafia build](https://github.com/kolmafia/kolmafia/releases). In KoLmafia’s Graphical CLI (gCLI), run:

```text
git checkout https://github.com/Crotha/philter.git main
```

Already running another copy of Philter or OCD-Cleanup? Back up your cleanup rules, stocking rules, and ZLib settings under `data/`. Remove the old project from KoLmafia before installing this fork: the two copies ship files with the same names. `git list` or `svn list` can help identify the installed project. Philter uses [ZLib](https://kolmafia.us/threads/zlib-zarqons-useful-function-library.2072), declared in `release/dependencies.txt`.

To update after installation, use `git update` in the gCLI; this updates installed Git projects, not just Philter.

## Set up your rules and preview a cleanup

1. Open KoLmafia’s relay browser and choose **Philter Manager** from the **run script** menu.
2. In **Add Items**, pick an action for each item you want Philter to handle. Leave anything you are unsure about uncategorized. Click **Save all**. Use **Edit Rules** for items you’ve already categorized.
3. For an initial preview, turn on **Simulate only** in the Manager, or run `zlib BaleOCD_Sim = true` in the gCLI. On this version, simulation skips the cleanup actions and stocking but is **not strictly read-only**: it can still empty Hagnk’s if `autoSatisfyWithStorage` is enabled and storage hasn’t been emptied this ascension. Check that KoLmafia preference before previewing.
4. Run `philter` in the gCLI. If prompted to **abort to categorize** missing items, **Yes** stops the run and **No** continues with categorized items, provided `BaleOCD_MallDangerously` is off. Review the log before turning simulation off.

The JavaScript CLI uses `data/OCDdata_<name>.txt` for cleanup rules and `data/OCDstock_<name>.txt` for stocking rules. The default name is your character’s name. The CLI needs a nonempty cleanup ruleset.

### Settings worth checking

| ZLib setting | What it controls |
| --- | --- |
| `BaleOCD_Sim` | Preview cleanup actions instead of executing them; see the storage caveat above. |
| `BaleOCD_MallDangerously` | When enabled, the CLI can mallsell uncategorized items. Leave this off unless you explicitly want that. |
| `BaleOCD_RunIfRoninOrHC` | `ask` (default), `never`, or `always` when you can’t interact. |
| `BaleOCD_MallMulti` and `BaleOCD_UseMallMulti` | Optionally send mall-sale items to another account. Check the recipient before running live. |
| `BaleOCD_DataFile` and `BaleOCD_StockFile` | Choose which named cleanup and stocking rulesets to load. |
| `BaleOCD_Stock` | Set to `1` to enable stocking. |

## Build from source

Philter’s CLI and relay API are written in TypeScript. Rollup generates JavaScript for KoLmafia; Vite builds the React Manager for the relay browser. The legacy `ocd-cleanup.ash` script and the Classic Manager are separate from that TypeScript build.

From the repository root, with Node.js and npm installed (verified with Node.js `26.12.1` and Yarn Classic `1.22.22`):

```sh
npx --yes yarn@1.22.22 install --frozen-lockfile
npx --yes yarn@1.22.22 build
npx --yes yarn@1.22.22 lint
```

- `build:cli` just rebuilds `release/scripts/philter.js` and its shared code dependency.
- `build:manager` builds the Manager and its relay backend, including `release/relay/relay_Philter_Manager.js`.
- `build` builds both and compiles the KoLmafia end-to-end harness. Compiling that harness does not run it. The harness can spend Meat when run in KoLmafia.

KoLmafia installs from `release/`, as declared in `manifest.json`. Review and commit changed generated files alongside their source changes. A GitHub Release or uploaded ZIP is not required for the gCLI checkout above. If you’re learning the codebase, start with `packages/cli/src/index.ts` for the gCLI entry point and `packages/cli/src/planner.ts` for how inventory and rules turn into a cleanup plan.
