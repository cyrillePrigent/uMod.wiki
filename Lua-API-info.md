# Chronology of callback function

* Warmup process
1. et_InitGame
2. et_RunFrame with gamestate = 1
3. et_ShutdownGame

* Round process
1. et_InitGame
2. et_RunFrame with gamestate = 0

* End of round process
1. et_RunFrame with gamestate = 3
2. et_ShutdownGame

# Entity Fieldnames

* sess.latchPlayerType

Class | Value
----- | -----
Soldier | 0
Medic | 1
Engineer | 2
Field Ops | 3
Cover Ops | 4

* sess.latchPlayerWeapon

Weapon | Value
----- | -----
Luger | 2
MP40 | 3
Panzerfaust | 5
Flametrower | 6
Colt | 7
Thomson | 8
Sten | 10
Luger Silented | 14
K43 | 23
M1 Garand | 24
M1 Garand scope | 25
MG42 | 31
K43 scope | 32
FG42 | 33
Mortar | 35
Colt silented | 41