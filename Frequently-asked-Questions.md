
Q: I tried to run `rply_bias_sky130nm/sim/RPLY_BIAS; make all`, but simulation complains about missing files

A: The layout parasitic views are not committed to git, so `cd sun_tr_sky130nm/work; make ip lpeall` should fix it.