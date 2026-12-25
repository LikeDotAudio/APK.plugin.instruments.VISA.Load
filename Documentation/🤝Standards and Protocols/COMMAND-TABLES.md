# Command tables

A script made this list from the `.komand` files: 146 entries.
Do not edit by hand.


## `6060B/6060B.komand` — 6060B


### set (55)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Rcl` | `*RCL <value>` | integer | yes |
| `Set_Sav` | `*SAV <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Chan` | `CHAN <value>` | numeric | yes |
| `Set_Current_Level` | `CURR <value>` | numeric |  |
| `Set_Transient_Level_A` | `CURR:LEV <value>` | numeric |  |
| `Set_Curr_Lev_Trig` | `CURR:LEV:TRIG <value>` | numeric | yes |
| `Set_Curr_Prot_Del` | `CURR:PROT:DEL <value>` | numeric | yes |
| `Set_Curr_Prot_Lev` | `CURR:PROT:LEV <value>` | numeric | yes |
| `Set_Curr_Prot_Stat` | `CURR:PROT:STAT <value>` | bool | yes |
| `Set_Curr_Prot_Stat_OFF` | `CURR:PROT:STAT OFF` |  | yes |
| `Set_Curr_Prot_Stat_ON` | `CURR:PROT:STAT ON` |  | yes |
| `Set_Current_Range` | `CURR:RANG <value>` | numeric |  |
| `Set_Current_Slew` | `CURR:SLEW <value>` | numeric |  |
| `Set_Transient_Level_B` | `CURR:TLEV <value>` | numeric |  |
| `Set_Inp` | `INP <state>` | bool |  |
| `Set_Inp_OFF` | `INP OFF` |  | yes |
| `Set_Inp_ON` | `INP ON` |  | yes |
| `Set_Inp_Shor_Stat` | `INP:SHOR:STAT <value>` | bool | yes |
| `Set_Inp_Shor_Stat_OFF` | `INP:SHOR:STAT OFF` |  | yes |
| `Set_Inp_Shor_Stat_ON` | `INP:SHOR:STAT ON` |  | yes |
| `Set_Mode` | `MODE:<value>` | enum |  |
| `Set_Mode_CURR` | `MODE:CURR` |  | yes |
| `Set_Mode_RES` | `MODE:RES` |  | yes |
| `Set_Mode_VOLT` | `MODE:VOLT` |  | yes |
| `Set_Port0` | `PORT0 <value>` | unknown | yes |
| `Set_Resistance_Level` | `RES <value>` | numeric |  |
| `Set_Res_Lev_Trig` | `RES:LEV:TRIG <value>` | numeric | yes |
| `Set_Resistance_Range` | `RES:RANG <value>` | numeric |  |
| `Set_Res_Tlev` | `RES:TLEV <value>` | numeric | yes |
| `Set_Stat_Chan_Enab` | `STAT:CHAN:ENAB <value>` | integer | yes |
| `Set_Stat_Csum_Enab` | `STAT:CSUM:ENAB <value>` | integer | yes |
| `Set_Stat_Oper_Enab` | `STAT:OPER:ENAB <value>` | integer | yes |
| `Set_Stat_Oper_Ntr` | `STAT:OPER:NTR <value>` | integer | yes |
| `Set_Stat_Oper_Ptr` | `STAT:OPER:PTR <value>` | integer | yes |
| `Set_Stat_Ques_Enab` | `STAT:QUES:ENAB <value>` | integer | yes |
| `Set_Transient_Duty` | `TRAN:DCYC <value>` | numeric |  |
| `Set_Transient_Freq` | `TRAN:FREQ <value>` | numeric |  |
| `Set_Transient_Mode` | `TRAN:MODE <mode>` | enum |  |
| `Set_Transient_Mode_CONT` | `TRAN:MODE CONT` |  | yes |
| `Set_Transient_Mode_PULS` | `TRAN:MODE PULS` |  | yes |
| `Set_Transient_Mode_TOGG` | `TRAN:MODE TOGG` |  | yes |
| `Set_Tran_Stat` | `TRAN:STAT <value>` | bool |  |
| `Set_Tran_Stat_OFF` | `TRAN:STAT OFF` |  | yes |
| `Set_Tran_Stat_ON` | `TRAN:STAT ON` |  | yes |
| `Set_Tran_Twid` | `TRAN:TWID <value>` | numeric | yes |
| `Set_Trig_Sour` | `TRIG:SOUR <value>` | enum | yes |
| `Set_Trig_Sour_BUS` | `TRIG:SOUR BUS` |  | yes |
| `Set_Trig_Sour_EXT` | `TRIG:SOUR EXT` |  | yes |
| `Set_Trig_Sour_HOLD` | `TRIG:SOUR HOLD` |  | yes |
| `Set_Trig_Tim` | `TRIG:TIM <value>` | numeric | yes |
| `Set_Voltage_Level` | `VOLT <value>` | numeric |  |
| `Set_Volt_Lev_Trig` | `VOLT:LEV:TRIG <value>` | numeric | yes |
| `Set_Voltage_Range` | `VOLT:RANG <value>` | numeric |  |

### do (40)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  |  |
| `Reset_Device` | `*RST` |  |  |
| `Trigger` | `*TRG` |  |  |
| `Trigger_Immediate` | `*TRG` |  |  |
| `Do_Abor` | `ABOR` |  | yes |
| `Do_Calib_Init` | `CAL:INIT` |  | yes |
| `Do_Calib_Lev_High` | `CAL:LEV:HIGH` |  | yes |
| `Do_Calib_Lev_Low` | `CAL:LEV:LOW` |  | yes |
| `Do_Calib_Meas` | `CAL:MEAS` |  | yes |
| `Do_Calib_Meas_High` | `CAL:MEAS:HIGH` |  | yes |
| `Do_Calib_Meas_Low` | `CAL:MEAS:LOW` |  | yes |
| `Do_Calib_Mode` | `CAL:MODE` |  | yes |
| `Do_Calib_Sav` | `CAL:SAV` |  | yes |
| `Do_Calib_Tlev` | `CAL:TLEV` |  | yes |
| `Do_Curr_Lev_Trig` | `CURR:LEV:TRIG` |  | yes |
| `Do_Curr_Prot` | `CURR:PROT` |  | yes |
| `Do_Curr_Prot_Del` | `CURR:PROT:DEL` |  | yes |
| `Do_Curr_Prot_Lev` | `CURR:PROT:LEV` |  | yes |
| `Do_Curr_Prot_Stat` | `CURR:PROT:STAT` |  | yes |
| `Do_Curr_Trig` | `CURR:TRIG` |  | yes |
| `Do_Diag_Calib` | `DIAG:CAL` |  | yes |
| `Input_OFF` | `INP OFF` |  |  |
| `Input_ON` | `INP ON` |  |  |
| `Clear_Protection` | `INP:PROT:CLE` |  |  |
| `Do_Input_Prot_Cle` | `INP:PROT:CLE` |  | yes |
| `Do_Input_Short` | `INPUT:SHORT` |  | yes |
| `Set_Mode_Current` | `MODE:CURR` |  |  |
| `Set_Mode_Resistance` | `MODE:RES` |  |  |
| `Set_Mode_Voltage` | `MODE:VOLT` |  |  |
| `Do_Res_Tlev` | `RES:TLEV` |  | yes |
| `Do_Res_Trig` | `RES:TRIG` |  | yes |
| `Transient_OFF` | `TRAN:STAT OFF` |  |  |
| `Transient_ON` | `TRAN:STAT ON` |  |  |
| `Do_Tran_Togg` | `TRAN:TOGG` |  | yes |
| `Do_Tran_Twid` | `TRAN:TWID` |  | yes |
| `Do_Trig_Imm` | `TRIG:IMM` |  | yes |
| `Do_Trig_Sour` | `TRIG:SOUR` |  | yes |
| `Do_Volt_Slew` | `VOLT:SLEW` |  | yes |
| `Do_Volt_Tlev` | `VOLT:TLEV` |  | yes |
| `Do_Volt_Trig` | `VOLT:TRIG` |  | yes |

### rig (1)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Setup_Transient_Profile` | `:CURR:LEV <level_a>;:CURR:TLEV <level_b>;:TRAN:DCYC <duty>;:TRAN:FREQ <freq>` | numeric | yes |

### nab (50)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Read_IDN` | `*IDN?` |  |  |
| `Get_Rdt` | `*RDT?` |  | yes |
| `Status_Byte` | `*STB?` |  |  |
| `Get_Chan` | `CHAN?` |  | yes |
| `Get_Curr_Lev_Trig` | `CURR:LEV:TRIG?` |  | yes |
| `Get_OCP_Config` | `:CURR:PROT:STAT?;:CURR:PROT:LEV?;:CURR:PROT:DEL?` |  | yes |
| `Get_Curr_Rang` | `CURR:RANG?` |  | yes |
| `Get_Curr_Slew` | `CURR:SLEW?` |  |  |
| `Get_Curr_Tlev` | `CURR:TLEV?` |  |  |
| `Get_Curr` | `CURR?` |  |  |
| `Get_Inp_Shor_Stat` | `INP:SHOR:STAT?` |  | yes |
| `Get_Inp_Stat` | `INP:STAT?` |  |  |
| `Get_Meas_All` | `MEAS:ALL?` |  | yes |
| `Get_Meas_Curr_Dc` | `MEAS:CURR:DC?` |  | yes |
| `Get_Meas_Curr` | `MEAS:CURR?` |  | yes |
| `Get_Meas_Pow_Dc` | `MEAS:POW:DC?` |  | yes |
| `Get_Meas_Pow` | `MEAS:POW?` |  | yes |
| `Get_Meas_Volt_Dc` | `MEAS:VOLT:DC?` |  | yes |
| `Get_Meas_Volt` | `MEAS:VOLT?` |  | yes |
| `Get_Mode` | `MODE?` |  |  |
| `Measure_All` | `MODE?;:MEAS:VOLT?;:MEAS:CURR?;:MEAS:POW?` |  |  |
| `Get_Res_Lev_Trig` | `RES:LEV:TRIG?` |  | yes |
| `Get_Res_Rang` | `RES:RANG?` |  | yes |
| `Get_Res_Tlev` | `RES:TLEV?` |  | yes |
| `Get_Res` | `RES?` |  |  |
| `Get_Stat_Channel_Cond` | `STAT:CHAN:COND?` |  | yes |
| `Get_Stat_Chan_Enab` | `STAT:CHAN:ENAB?` |  | yes |
| `Get_Stat_Chan_Even` | `STAT:CHAN:EVEN?` |  | yes |
| `Get_Stat_Csum_Enab` | `STAT:CSUM:ENAB?` |  | yes |
| `Get_Stat_Csum_Even` | `STAT:CSUM:EVEN?` |  | yes |
| `Get_Stat_Oper_Cond` | `STAT:OPER:COND?` |  | yes |
| `Get_Stat_Oper_Enab` | `STAT:OPER:ENAB?` |  | yes |
| `Get_Stat_Oper_Even` | `STAT:OPER:EVEN?` |  | yes |
| `Get_Stat_Oper_Ntr` | `STAT:OPER:NTR?` |  | yes |
| `Get_Stat_Oper_Ptr` | `STAT:OPER:PTR?` |  | yes |
| `Get_Stat_Ques_Cond` | `STAT:QUES:COND?` |  | yes |
| `Get_Stat_Ques_Enab` | `STAT:QUES:ENAB?` |  | yes |
| `Get_Stat_Ques_Even` | `STAT:QUES:EVEN?` |  | yes |
| `Error` | `SYST:ERR?` |  |  |
| `Get_Tran_Dcyc` | `TRAN:DCYC?` |  |  |
| `Get_Tran_Freq` | `TRAN:FREQ?` |  |  |
| `Get_Tran_Mode` | `TRAN:MODE?` |  |  |
| `Get_Tran_Stat` | `TRAN:STAT?` |  |  |
| `Get_Tran_Twid` | `TRAN:TWID?` |  | yes |
| `Get_Trig_Sour` | `TRIG:SOUR?` |  | yes |
| `Get_Trig_Tim` | `TRIG:TIM?` |  | yes |
| `Get_Volt_Lev_Trig` | `VOLT:LEV:TRIG?` |  | yes |
| `Get_Volt_Slew` | `VOLT:SLEW?` |  | yes |
| `Get_Volt_Tlev` | `VOLT:TLEV?` |  | yes |
| `Get_Volt` | `VOLT?` |  |  |
