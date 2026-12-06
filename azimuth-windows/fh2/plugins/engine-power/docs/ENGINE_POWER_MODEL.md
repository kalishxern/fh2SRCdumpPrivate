# Engine power model

EO Engine Power estimates the most power and torque each engine can make with
every upgrade fitted. The numbers are **estimates**: they are computed from the
game's tables, not read from the game. This page says how, what has been
compared with what, and what is missing. The model is `engine_power.sql`; the
comments at the top of that file are the exact definition.

## Result tables

Built in the in-memory game database when the plugin runs (and by
`tools/engine_power.py` offline). Other plugins may read them.

`FH2_EnginePowerOption(EngineID, OptId, Hp, HpRpm, Nm, NmRpm)` has one row per
engine and induction option. `OptId`: 0 no forced induction, 1 single turbo,
2 twin turbo, 3 quad turbo, 4 centrifugal supercharger (CSC), 5 displacement
supercharger (DSC). The game's quad-turbo table has no rows, so no engine has option 3.
`Hp` is horsepower (kW × 1.34102), `Nm` is N·m, and the rpm columns give where the peak
is on the 50 rpm grid (the lowest rpm on a tie).

`FH2_EnginePower(EngineID, Kw, Hp, HpRpm, HpOpt, Nm, NmRpm, NaHp, NaNm, Redline, RankHp)`
has one row per engine: the option with the most power (`HpOpt`, the lowest
`OptId` on a tie). `Nm` and `NmRpm` are the torque peak of that option, not the
highest torque of any option. `NaHp` and `NaNm` are the option 0 peaks. `Redline`
is the highest camshaft's redline. `RankHp` 1 is the most powerful engine; ties go
to the lower `EngineID`. Engines without a usable camshaft, torque curve or
redline have no row.

## The model

All units are N·m and kW. A torque curve has one value per 100 rpm.

1. **Parts.** For each of Displacement, Exhaust, FuelSystem, Ignition, Intake,
   OilCooling, PistonsCompression, Valves and Manifold take the row with the
   highest Level. `A = 1 + Σ(TorqueScale − 1)` over those rows: the gains add up,
   they are not multiplied. Where several rows share the top Level, the largest
   `TorqueScale` counts. The camshaft and each induction table use the row with
   the highest Level too, and the lowest `Id` among rows that share it.
2. **Natural torque.** At each rpm, `Tna = TorqueScale(curve) × v(rpm) × A`.
   `v` is the torque curve of the highest-Level camshaft, interpolated linearly
   between its 100 rpm entries. The last entry of a curve is an end marker and
   is not used; between the last valid entry and the redline the torque stays
   flat at that entry's value. Samples run every 50 rpm from 1000 rpm to that
   camshaft's redline. An engine with no usable curve value gets no result.
3. **Turbos.** `boost = Rob × (MinScale + (MaxScale × IC − MinScale) × u)` with
   `u = clamp((Tna × rpm × 2π/60000 − PowerMinScale) / (PowerMaxScale − PowerMinScale), 0, 1)`.
   `IC` is `MaxScaleScale` of the highest-Level intercooler (1 without one).
4. **Superchargers.** `boost = Rob × (ZeroRPMScale + (RedlineRPMScale − ZeroRPMScale) × rpm / redline)`.
5. **Result.** `torque = Tna × boost` (boost is 1 without forced induction),
   `power = torque × rpm × 2π/60000`. The peaks over the samples are the result
   for that option. The best option is the one with the most power.

Not modelled: restrictor plates, the torque fall-off above 9000 rpm, hybrid assist
(the Porsche 918, for one, is shown as its engine alone). No drivetrain loss is
applied, and the car's weight plays no part.

## What has been compared with what

**Tests.** The SQL is tested against an independent Python implementation
(`tests/reference_model.py`) on invented engines that cover the odd cases (short
curves, redlines off the 50 rpm grid, tied Levels, missing parts), against
engines worked out by hand, and, when `FH2_ENGINE_EXPORT` is set, on a real
export. That shows the SQL does what this page says. It does not show the model
matches the game.

**The game's own graph limits.** The only reference in the data is
`Data_Engine.EngineGraphingMaxPower` and `EngineGraphingMaxTorque`, the limits of
the game's engine graph. On all 355 engines (the JSON export and the real `gamedbRC.slt`
give the same figures, and `python tools/check_graph_limits.py gamedbRC.slt` repeats them;
the tolerance is 0.3 %):

| Option | Engines | Torque agrees | Power agrees | Both |
|---|---:|---:|---:|---:|
| No forced induction | 355 | 65 | 6 | 4 |
| Single turbo | 156 | 1 | 0 | 0 |
| Twin turbo | 174 | 2 | 1 | 1 |
| Centrifugal supercharger | 83 | 0 | 0 | 0 |
| Displacement supercharger | 133 | 4 | 2 | 1 |

(An engine can agree under more than one option. No engine has a quad-turbo option.)
What this supports:

- The way the parts combine. The additive form agrees with the game's torque limit
  on 65 engines; multiplying the same scales agrees on 2.
- The torque curve, its scale and the camshaft choice, at the torque peak, for the
  65 engines whose limit agrees with the no-forced-induction option.
- The boost formulas, weakly. Eight boosted setups agree on one limit within 0.3 %
  and seven of them agree on both within 2.5 % (the eighth, `HUM_H1Alpha_06`,
  agrees on torque, but its power limit is 1,475 hp against the model's 944 hp).
- The W12 Bentley (engine 2169): model 1,092 hp and 1,258 N·m with twin turbo;
  the game's limits are 1,071 hp and 1,240 N·m, so the model is about 2 % above.

What it does not support:

- The power peak for most engines. Among the 65 whose torque limit agrees, the
  power limit is below the model's no-forced-induction power for 63, by a median of
  42 %. The power limit follows no rule I tried: from stock parts or from all parts,
  at the stock or the highest redline, each reproduces it for only 3 to 6 engines.
  The limits may be hand-set or computed some other way; the data does not say.
- Everything for engines whose limits agree under no option, which is most of
  them (280 of the 355; 75 agree under at least one). For several, mostly turbo
  setups, the model is far above the game's limits: `TOY_SupraFF_95` (single turbo)
  is 2,073 hp against a limit of 1,489 hp, and `POR_911GT3RS_12` (twin turbo) is
  1,206 hp against 500 hp. Nothing here says whether the model or the limit is
  right. **Treat results above about 1,500 hp as unconfirmed.**

**In the game.** Nothing has been compared with the numbers the game shows, so
the model has not been confirmed there. `docs/README.txt` lists a few cars to
compare, chosen to show where the model could be wrong.

## Known gaps

- There is no quad-turbo option. The game defines `List_UpgradeEngineTurboQuad` but it has no
  rows, and no engine has quad turbo as its stock aspiration. The W16 of the Bugatti Veyron
  (engine 788, named "8.0L W16 - Quad Turbo") is stored as a twin turbo, so it gets the
  no-forced-induction and twin-turbo options. The model gives it 1,350 hp and 1,609 N·m, about
  7 % under the game's graph limits of 1,450 hp and 1,721 N·m. A twin-turbo `MaxScale` 7 %
  higher than its row's (1.87 instead of 1.748) would match both limits within 0.5 %, but the
  data does not say where such a boost would come from.
- The 50 rpm grid can miss a power peak that falls between two samples. For the
  no-forced-induction option the largest shortfall on any of the 355 engines,
  against samples every 1 rpm, is 0.013 %.
- The best option is judged on power alone.

## Engine swap order

With `AllEngineSwaps=1` Extra Options gives every car one swap row per engine, with
`Id = 1073741824 + Ordinal × 32768 + EngineID` and a `Level` of `EngineID + 16`. The
plugin's second phase ranks the engines by `Hp` (strongest first, ties and engines
without a result by `EngineID`) and gives the *r*-th strongest engine the *r*-th
smallest of the Levels already in use. So the Levels are only handed around: the set
of Levels, its range and its uniqueness are unchanged, and the check that no swap row
shares an (`Ordinal`, `Level`) pair with another row of its car still holds (the
phase checks it and undoes itself if it does not). `StrongestFirst=0` reverses the
order.

On the real database, Extra Options' expansion adds 124,494 swap rows on 353 cars. They share
355 Levels, one per engine, so the sort hands 355 Levels around. After it every car's swap
list is in power order, and a second run changes nothing.

Not known, because nothing has been run in the game:

- whether the native engine selector lists upgrades by `Level`, which is what this
  relies on;
- whether a saved car stores its swap by `Id` (the engine would stay the same when
  the order changes) or by `Level` (it would change).

## When the plugin runs

Extra Options hands the database to plugins after it has built its merged copy, so
only when that happens: with `AllEngineSwaps=1`, with transmission swaps, or with a mod
that ships a database. Otherwise the plugin is never called. The call comes after the swap
rows have been expanded and cached, so what the plugin writes is not cached and is done
again at every launch. The plugin's mod folder has to be active in the load order.

If a plugin's initializer has not finished within 5 seconds, Extra Options defers the
call to the next local-car update, and it then runs on that thread. The plugin works inside
a SAVEPOINT, but nothing in the Extra Options source says that no other thread is using the
same connection at that moment. This was read in `shared/plugins.c`; it has not been run.

## SQLite 3.6.19

The game ships SQLite 3.6.19 (2009). The SQL has not been run on that version. It avoids
what that version lacks: no `WITH`, window functions, `printf`, `instr`, `iif`, multi-row
`VALUES`, `UPDATE ... FROM` or automatic indexes (the SQL creates the keys and indexes its
joins need). `tests/lint_sql.py` rejects newer syntax by pattern, and any function outside
a short list of old ones (the functions come from SQLite's authorizer hook). It is not a
3.6.19 parser. Query plans differ too: the Extra Options loader's own source warns that
the game's SQLite can drop rows when it reorders an ordinary join, and the model has
joins of three and four tables that would lose samples silently if that happened. Run
the plugin on SQLite 3.6.19 and compare the row counts of the `FH2_EP_*` tables before
trusting it. The tests ran on SQLite 3.53.1.

Both phases have run on a real `gamedbRC.slt` (SQLite 3.53.1), so the table and column names
the SQL uses exist there. That database has 288 tables, no indexes and no UNIQUE
constraints; the Extra Options swap code adds the indexes the sort relies on.

Cost, on SQLite 3.53.1 and the real database after Extra Options' expansion (124,494 swap
rows): the model phase takes 0.3 s and the sort phase 0.4 to 0.5 s. Neither has been timed
in the game or on SQLite 3.6.19.

## Reproducing

```text
python -I -W error::ResourceWarning -m unittest discover -s tests
python tools/check_graph_limits.py /path/to/gamedbRC.slt
python tools/engine_power.py /path/to/gamedbRC.slt --search w12
```

Run the first from the plugin folder. `FH2_ENGINE_EXPORT=/path/to/fh2_engine_upgrade_details.json`
adds the checks on a real export, and `FH2_GAMEDB=/path/to/gamedbRC.slt` runs both phases
on a real database after the swap rows are added. The database file is only ever opened read-only.
