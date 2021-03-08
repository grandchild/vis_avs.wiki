* Current slowdown for _mig - flounder - velvet ice.avs_ (from WA2 newpicks) @ 1332x662px resolution:

     **19.6fps** (gcc) vs. **22.3fps** (original)

* But our DDM is a bit faster than the one in original AVS! 🥳 😑
* _Fixed_ ~`r_defs.h`:`BLEND4` fails in the ASM version. it's `#if 0`ed for now but it makes things quite a bit slower.~