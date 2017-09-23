Score format plugins allow MilliSim to read, write, and convert different score formats.

# Background

For a single score, there may be many ways to represent and store its information.

For example, when porting [CGSS](http://cinderella.idolmaster.jp/sl-stage/) (DereSute, デレステ) scores to [MLTD](https://millionlive.idolmaster.jp/theaterdays/) (MiriSita, ミリシタ), where the latter is the superset of the former, it is a good practice to support both. However there are differences:

- CGSS stores its scores in CSV texts; MLTD stores its scores in serialized `MonoBehavior`s.
- CGSS packs its scores into SQLite databases; MLTD packs its scores into Unity3D Asset Bundles.
- CGSS scores cannot be recovered to a editable state; MLTD scores can.

Moreover, since the original formats are game-targeted and game-exclusive, they are not user-friendly to community beatmap makers. Other simulators, like Deleste Simulator, have their own formats.

# Concepts

To solve these problems, score objects are abstracted to a 2-phase model.

Phase 1 is source phase. Scores in this phase are easily editable (by other tools) and usually store more information, such as [measure](https://en.wikipedia.org/wiki/Bar_(music)) information, tempo instructions, author information, etc.

Phase 2 is compiled phase. Scores in this phase are optimized for playing and usually not easily recoverable. Irrelevant information is dropped out. All exact timestamps are calculated. Compiled scores are "compiled" from source scores, as executables are compiled from source code.

MilliSim plays only compiled scores. However if a score format supports being read and write as a source score, it will be a great advantage, because it can then be converted into other formats using MilliSim.

# Plugin API

TODO
