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