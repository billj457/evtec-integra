connectors:
  ### ----------------------------------------------------------------------------
  ### ENCLOSURE BULKHEAD INTERFACES (REARRANGED MX150 PINOUTS)
  ### ----------------------------------------------------------------------------
  BATTERY_INTERFACE_BLACK_A:
    type: Molex MX150 12-Pin Sealed Battery Box Interface (Key A Black)
    pincount: 12
    pins: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
    pinlabels:
      - BMS_PERM_12V      # Pin 1: BMS Mini Master Perm +12V Feed
      - BMS_GND           # Pin 2: BMS Mini Master Logic Ground
      - J1772_PROX        # Pin 3: J1772 Proximity Detection (PP)
      - J1772_PILOT       # Pin 4: J1772 Control Pilot Signal (CP)
      - THERM_1_SIG       # Pin 5: Coolant Thermistor 1 (+) (Moved from Grey Pin 7)
      - THERM_1_GND       # Pin 6: Coolant Thermistor 1 (-) (Moved from Grey Pin 8)
      - CAN3_H            # Pin 7: Vehicle CAN3 High
      - CAN3_L            # Pin 8: Vehicle CAN3 Low 
      - THERM_2_SIG       # Pin 9: Coolant Thermistor 2 (+) (Moved from Grey Pin 9)
      - THERM_2_GND       # Pin 10: Coolant Thermistor 2 (-) (Moved from Grey Pin 10)
      - BMS_WAKE          # Pin 11: BMS-VCU Wake (Moved from Grey Pin 11)
      - SPARE             # Pin 12: Open

  BATTERY_INTERFACE_GREY_C:
    type: Molex MX150 12-Pin Sealed Contactor Box Interface (Key C Grey)
    pincount: 12
    pins: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
    pinlabels:
      - COIL_12V_COMMON   # Pin 1: Switched +12V, common to all coils (Trunk Switched fuse F1); split inside box
      - POS_CONTACTOR_LS  # Pin 2: Positive Contactor Low-Side Trigger (Original)
      - SPARE_3           # Pin 3: Open (was Negative Contactor +12V)
      - NEG_CONTACTOR_LS  # Pin 4: Negative Contactor Low-Side Trigger (Original)
      - PRECHARGE_LS      # Pin 5: Precharge Relay Low-Side Trigger (Original)
      - SPARE_6           # Pin 6: Open (was Precharge Relay +12V)
      - IVTS_PERM_12V     # Pin 7: IVT-S Shunt Constant +12V Feed
      - IVTS_CAN3_H       # Pin 8: IVT-S Shunt CAN3 High
      - IVTS_GND          # Pin 9: IVT-S Shunt Logic Ground
      - IVTS_CAN3_L       # Pin 10: IVT-S Shunt CAN3 Low
      - HVIL_Out          # Pin 11: HVIL Loop Out to Vehicle (Moved from Black Pin 6)
      - HVIL_In           # Pin 12: HVIL Loop In from Vehicle (Moved from Black Pin 12)

  ### ----------------------------------------------------------------------------
  ### INTERFACE LEAD CRIMPS & EXTERNAL SPLICES
  ### ----------------------------------------------------------------------------

  S_PRECHARGE_RELAY:
    type: Splice
    show_name: false
    pincount: 2
    pins: [1, 2]
    pinlabels:
      - PRECHARGE_12V
      - PRECHARGE_LS

  S_COIL_12V:
    style: simple
    type: Splice
    show_name: false
    pincount: 1
    pins: [1]
    pinlabels: [COIL_12V]

  S_THERMISTORS_1:
    type: Splice
    show_name: false
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]

  S_THERMISTORS_2:
    type: Splice
    show_name: false
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]

  S_IVTS:
    type: Splice
    show_name: false
    pincount: 4
    pins: [1,2,3,4]
    pinlabels: [12V, CAN3_H, GND, CAN3_L]

  S_HVIL_1:
    type: Splice
    show_name: false
    pincount: 2
    pins: [1,2]
    pinlabels: [HVIL_JUMPER_1, HVIL_JUMPER_2]

  S_HVIL_2:
    style: simple
    type: Splice
    show_name: false
    pincount: 1
    pins: [1]
    pinlabels: [HVIL_JUMPER]

  ### ----------------------------------------------------------------------------
  ### INTERNAL BATTERY BOX COMPONENTS
  ### ----------------------------------------------------------------------------

  INT_BMS_MINI_MASTER:
    type: AEM BMS Mini Master Logic Header
    pincount: 9
    pins: [1, 2, 3, 4, 5, 6, 7, 8, 9]
    pinlabels: [BATT_12V, GND, CAN_H, CAN_L, IPO, IMO, PROX, PILOT, WAKE_OUT]

  INT_BMS_SATELLITEx6:
    type: AEM BMS Satellite Logic Header
    pincount: 30
    pins: [B14, B15]
    pinlabels: [IPI, IMI]

  INT_PACIFICA_THERMISTORS:
    type: Battery Pack Thermistor Sensors
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]

  ### ----------------------------------------------------------------------------
  ### INTERNAL CONTACTOR BOX COMPONENTS
  ### ----------------------------------------------------------------------------
  INT_POS_CONTACTOR:
    type: Kilovac EV200AAANA
    pincount: 2
    pins: [1, 2]
    pinlabels: [POS_CONTACTOR_12V, POS_CONTACTOR_LS]

  INT_NEG_CONTACTOR:
    type: Kilovac EV200AAANA
    pincount: 2
    pins: [1, 2]
    pinlabels: [NEG_CONTACTOR_12V, NEG_CONTACTOR_LS]
  
  INT_POS_CONTACTOR_LEAD:
    pincount: 2
    pins: [1, 2]
    pinlabels: [POS_CONTACTOR_12V, POS_CONTACTOR_LS]

  INT_NEG_CONTACTOR_LEAD:
    pincount: 2
    pins: [1, 2]
    pinlabels: [NEG_CONTACTOR_12V, NEG_CONTACTOR_LS]

  INT_PRECHARGE_RELAY:
    type: Omron G5LE-1A4-DC12
    pincount: 2
    pins: [1, 2]
    pinlabels: [PRECHARGE_12V, PRECHARGE_LS]

  INT_IVTS_SHUNT:
    type: Isabellenhuette IVT-S-1K-U3-I-CAN1-12/24 (Molex 560123-0400)
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [12V, CAN3_H, GND, CAN3_L]

  INT_MSD_HVIL:
    type: Manual Service Disconnect (MSD)
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [HVIL_A_IN, HVIL_A_OUT, HVIL_B_IN, HVIL_B_OUT]

  ### ----------------------------------------------------------------------------
  ### EXTERNAL VEHICLE DESTINATIONS
  ### ----------------------------------------------------------------------------
  FUSED_REAR_TRUNK:
    type: Rear Trunk Constant 12V Fused Block (CH3 3A, BMS + IVT-S)
    pincount: 1
    pins: [1]
    pinlabels: [BATT_PACK_12V]

  GROUND_REAR_BUS:
    type: Rear Trunk Ground Bus (Block 3)
    pincount: 1
    pins: [1]
    pinlabels: [BATT_PACK_GND]

  TRUNK_SWITCHED_FUSES:
    type: Trunk Switched Fuse Block (master_12v FUSED_TRUNK_SWITCHED)
    pincount: 1
    pins: [F1]
    pinlabels: [CONTACTOR_COILS_12V]

  EXT_CAN3_TELEMETRY:
    type: Vehicle CAN3 Network Bus (VCU / CD-5 Dash)
    pincount: 2
    pins: [1, 2]
    pinlabels: [CAN3_H, CAN3_L]

  EXT_VCU275_CONTROL:
    type: AEM VCU275 Contactor Control and Sensor Interface
    pincount: 8
    pins: [1, 2, 3, 4, 5, 6, 7, 8]
    pinlabels: [POS_CONTACTOR_LS, NEG_CONTACTOR_LS, PRECHARGE_LS, THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND, BMS_WAKE]

  EXT_J1772_CHARGE_PORT:
    type: J1772 AC Inlet Port
    pincount: 2
    pins: [1, 2]
    pinlabels: [PP_PROXIMITY, CP_PILOT]

  EXT_HVIL_SAFETY_LOOP:
    type: Vehicle Master HVIL Loop Circuit
    pincount: 2
    pins: [1, 2]
    pinlabels: [HVIL_IN, HVIL_OUT]

### ==============================================================================
### CABLE DEFINITIONS (ORIGINAL WIRE COLORS & GAUGES PRESERVED)
### ==============================================================================
cables:
  C_INT_BMS_HARNESS:
    wirecount: 7
    gauge: 20 AWG
    colors: [RD, BK, WHBN, WHBK, GNWH, GNYE, RDWH]

  C_INT_ISOSPI_HARNESS:
    wirecount: 2
    gauge: 20 AWG
    colors: [WH, BN]

  C_INT_THERMISTOR_HARNESS:
    wirecount: 4
    gauge: 20 AWG
    colors: [GNWH, GNYE, WHBN, WH]

  C_INT_THERMISTOR_JUMPER:
    wirecount: 4
    gauge: 20 AWG
    colors: [BU, WHBU, RD, WHRD]

  C_INT_THERMISTOR_LEAD:
    wirecount: 4
    gauge: 20 AWG
    colors: [BU, BU, RD, RD]

  C_INT_IVTS_HARNESS:
    wirecount: 4
    gauge: 20 AWG
    colors: [WHRD, BUBK, GNBK, PK]

  C_INT_IVTS_LEAD:
    wirecount: 4
    gauge: 20 AWG
    colors: [RD, YE, BK, GN]

  C_INT_HVIL_HARNESS:
    wirecount: 2
    gauge: 20 AWG
    colors: [GN, YE]

  C_INT_HVIL_JUMPER_1:
    wirecount: 2
    gauge: 20 AWG
    colors: [GN, GNYE]

  C_INT_HVIL_JUMPER_2:
    wirecount: 2
    gauge: 20 AWG
    colors: [GN, GNYE]

  C_INT_POS_CONTACTOR_LEAD:
    category: Internal Contactor Leads
    wirecount: 2
    gauge: 20 AWG
    colors: [RD, BK]

  C_INT_NEG_CONTACTOR_LEAD:
    category: Internal Contactor Leads
    wirecount: 2
    gauge: 20 AWG
    colors: [RD, BK]

  C_INT_PRECHARGE_RELAY_LEAD:
    category: Internal Contactor Leads
    wirecount: 2
    gauge: 20 AWG
    colors: [RD, BK]

  C_INT_CONTACTOR_HARNESS:
    category: Internal Contactor Control
    wirecount: 4
    gauge: 20 AWG
    colors: [RD, BK, BU, WHBU]
    notes: "RD = common coil +12V to splice; BK / BU / WHBU = pos / neg / precharge low-side."

  C_INT_COIL_12V_JUMPER:
    category: Internal Coil +12V Split
    wirecount: 3
    gauge: 20 AWG
    colors: [RD, GNWH, RD]
    notes: "Splice to positive contactor, negative contactor and precharge relay +12V."


  C_EXT_CONT_12V_CONTROL:
    category: External Power & Contactor Coil Supply
    wirecount: 3
    gauge: 18 AWG
    colors: [RD, BK, RD]

  C_EXT_VCU_HARNESS:
    category: External VCU275 Interface
    wirecount: 8
    gauge: 20 AWG
    colors: [BK, BKBU, BKWH, GN, BK, BU, BK, WH]

  C_EXT_J1772_CHARGE_PORT:
    category: External J1772 Inlet
    wirecount: 2
    gauge: 20 AWG
    colors: [WHBN, WH]

  C_EXT_HVIL_LOOP:
    category: Vehicle Safety Loop Trunk
    wirecount: 2
    gauge: 20 AWG
    colors: [WH, WH]

  C_EXT_CAN3:
    category: Vehicle CAN3 Telemetry Trunk
    wirecount: 4
    gauge: 22 AWG
    colors: [GN, YE, GN, YE]

### ==============================================================================
### CONNECTIONS & SIGNAL ROUTING
### ==============================================================================
connections:
  ### --- Internal Battery Box Connections (Black MX150 Key A) ---
  - - BATTERY_INTERFACE_BLACK_A: [BMS_PERM_12V, BMS_GND, J1772_PROX, J1772_PILOT, CAN3_H, CAN3_L, BMS_WAKE]
    - C_INT_BMS_HARNESS: [1, 2, 3, 4, 5, 6, 7]
    - INT_BMS_MINI_MASTER: [BATT_12V, GND, PROX, PILOT, CAN_H, CAN_L, WAKE_OUT]
  
  - - INT_BMS_MINI_MASTER: [IPO, IMO]
    - C_INT_ISOSPI_HARNESS: [1, 2]
    - INT_BMS_SATELLITEx6: [IPI, IMI]
  
  - - BATTERY_INTERFACE_BLACK_A: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
    - C_INT_THERMISTOR_HARNESS: [1, 2, 3, 4]
    - S_THERMISTORS_1: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
  
  - - S_THERMISTORS_1: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
    - C_INT_THERMISTOR_JUMPER: [1, 2, 3, 4]
    - S_THERMISTORS_2: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
  
  - - S_THERMISTORS_2: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
    - C_INT_THERMISTOR_LEAD: [1, 2, 3, 4]
    - INT_PACIFICA_THERMISTORS: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]

  ### --- Internal Contactor Box Connections (Grey MX150 Key C) ---
  - - BATTERY_INTERFACE_GREY_C: [COIL_12V_COMMON]
    - C_INT_CONTACTOR_HARNESS: [1]
    - S_COIL_12V: [COIL_12V]

  - - S_COIL_12V: [COIL_12V]
    - C_INT_COIL_12V_JUMPER: [1]
    - INT_POS_CONTACTOR_LEAD: [POS_CONTACTOR_12V]

  - - S_COIL_12V: [COIL_12V]
    - C_INT_COIL_12V_JUMPER: [2]
    - INT_NEG_CONTACTOR_LEAD: [NEG_CONTACTOR_12V]

  - - S_COIL_12V: [COIL_12V]
    - C_INT_COIL_12V_JUMPER: [3]
    - S_PRECHARGE_RELAY: [PRECHARGE_12V]

  - - BATTERY_INTERFACE_GREY_C: [POS_CONTACTOR_LS]
    - C_INT_CONTACTOR_HARNESS: [2]
    - INT_POS_CONTACTOR_LEAD: [POS_CONTACTOR_LS]

  - - BATTERY_INTERFACE_GREY_C: [NEG_CONTACTOR_LS]
    - C_INT_CONTACTOR_HARNESS: [3]
    - INT_NEG_CONTACTOR_LEAD: [NEG_CONTACTOR_LS]

  - - BATTERY_INTERFACE_GREY_C: [PRECHARGE_LS]
    - C_INT_CONTACTOR_HARNESS: [4]
    - S_PRECHARGE_RELAY: [PRECHARGE_LS]

  - - INT_POS_CONTACTOR_LEAD: [POS_CONTACTOR_12V, POS_CONTACTOR_LS]
    - C_INT_POS_CONTACTOR_LEAD: [1, 2]
    - INT_POS_CONTACTOR: [POS_CONTACTOR_12V, POS_CONTACTOR_LS]

  - - INT_NEG_CONTACTOR_LEAD: [NEG_CONTACTOR_12V, NEG_CONTACTOR_LS]
    - C_INT_NEG_CONTACTOR_LEAD: [1, 2]
    - INT_NEG_CONTACTOR: [NEG_CONTACTOR_12V, NEG_CONTACTOR_LS]
  
  - - S_PRECHARGE_RELAY: [PRECHARGE_12V, PRECHARGE_LS]
    - C_INT_PRECHARGE_RELAY_LEAD: [1, 2]
    - INT_PRECHARGE_RELAY: [PRECHARGE_12V, PRECHARGE_LS]
  -
    - BATTERY_INTERFACE_GREY_C: [IVTS_PERM_12V, IVTS_CAN3_H, IVTS_GND, IVTS_CAN3_L]
    - C_INT_IVTS_HARNESS: [1, 2, 3, 4]
    - INT_IVTS_SHUNT: [12V, CAN3_H, GND, CAN3_L]
  -
    - BATTERY_INTERFACE_GREY_C: [HVIL_Out, HVIL_In]
    - C_INT_HVIL_HARNESS: [1, 2]
    - S_HVIL_1: [HVIL_JUMPER_1, HVIL_JUMPER_2]
  -
    - S_HVIL_1: [HVIL_JUMPER_1, HVIL_JUMPER_2]
    - C_INT_HVIL_JUMPER_1: [1,2]
    - INT_MSD_HVIL: [HVIL_A_IN, HVIL_B_OUT]
  -
    - INT_MSD_HVIL: [HVIL_A_OUT]
    - C_INT_HVIL_JUMPER_2: [1]
    - S_HVIL_2: [HVIL_JUMPER]
  -
    - INT_MSD_HVIL: [HVIL_B_IN]
    - C_INT_HVIL_JUMPER_2: [2]
    - S_HVIL_2: [HVIL_JUMPER]

  ### --- External Power, Ground & Contactor Coil Supply ---
  - - FUSED_REAR_TRUNK: [BATT_PACK_12V]
    - C_EXT_CONT_12V_CONTROL: [1]
    - BATTERY_INTERFACE_BLACK_A: [BMS_PERM_12V]
  
  - - FUSED_REAR_TRUNK: [BATT_PACK_12V]
    - C_EXT_CONT_12V_CONTROL: [1]
    - BATTERY_INTERFACE_GREY_C: [IVTS_PERM_12V]
  
  - - GROUND_REAR_BUS: [BATT_PACK_GND]
    - C_EXT_CONT_12V_CONTROL: [2]
    - BATTERY_INTERFACE_BLACK_A: [BMS_GND]
  
  - - GROUND_REAR_BUS: [BATT_PACK_GND]
    - C_EXT_CONT_12V_CONTROL: [2]
    - BATTERY_INTERFACE_GREY_C: [IVTS_GND]
  -
    - TRUNK_SWITCHED_FUSES: [CONTACTOR_COILS_12V]
    - C_EXT_CONT_12V_CONTROL: [3]
    - BATTERY_INTERFACE_GREY_C: [COIL_12V_COMMON]

  ### --- External VCU275 Control & Sensors ---
  -
    - EXT_VCU275_CONTROL: [POS_CONTACTOR_LS, NEG_CONTACTOR_LS, PRECHARGE_LS]
    - C_EXT_VCU_HARNESS: [1, 2, 3]
    - BATTERY_INTERFACE_GREY_C: [POS_CONTACTOR_LS, NEG_CONTACTOR_LS, PRECHARGE_LS]
  -
    - EXT_VCU275_CONTROL: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
    - C_EXT_VCU_HARNESS: [4, 5, 6, 7]
    - BATTERY_INTERFACE_BLACK_A: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
  -
    - EXT_VCU275_CONTROL: [BMS_WAKE]
    - C_EXT_VCU_HARNESS: [8]
    - BATTERY_INTERFACE_BLACK_A: [BMS_WAKE]

  ### --- External J1772, HVIL & CAN3 Trunks ---
  -
    - EXT_J1772_CHARGE_PORT: [PP_PROXIMITY, CP_PILOT]
    - C_EXT_J1772_CHARGE_PORT: [1, 2]
    - BATTERY_INTERFACE_BLACK_A: [J1772_PROX, J1772_PILOT]
  -
    - EXT_HVIL_SAFETY_LOOP: [HVIL_IN, HVIL_OUT]
    - C_EXT_HVIL_LOOP: [1, 2]
    - BATTERY_INTERFACE_GREY_C: [HVIL_Out, HVIL_In]
  -
    - EXT_CAN3_TELEMETRY: [CAN3_H, CAN3_L]
    - C_EXT_CAN3: [1, 2]
    - BATTERY_INTERFACE_BLACK_A: [CAN3_H, CAN3_L]
  -
    - EXT_CAN3_TELEMETRY: [CAN3_H, CAN3_L]
    - C_EXT_CAN3: [3, 4]
    - BATTERY_INTERFACE_GREY_C: [IVTS_CAN3_H, IVTS_CAN3_L]