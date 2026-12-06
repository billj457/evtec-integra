# ==============================================================================
# EVTEC INTEGRA RESTOMOD - PACIFICA BATTERY BOX BULKHEAD SUB-HARNESS
# Vehicle: 1996 JDM Honda Integra DB6 Sedan
# Battery Enclosure Interface: Dual Molex MX150 Sealed Combined Interfaces
# ==============================================================================

connectors:
  # ----------------------------------------------------------------------------
  # COMBINED BATTERY INTERFACES (CASE WALL AND MATING PLUG)
  # ----------------------------------------------------------------------------
  BATTERY_INTERFACE_BLACK_A:
    type: Molex MX150 12-Pin Sealed Battery Interface (Key A Black)
    pincount: 12
    pins: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
    pinlabels:
      - BMS_PERM_12V      # Pin 1: BMS Mini Master Perm +12V Feed
      - BMS_GND           # Pin 2: BMS Mini Master Logic Ground
      - LEM_H             # Pin 3: LEM High
      - LEM_L             # Pin 4: LEM Low
      - LEM_GND           # Pin 5: LEM Ground
      - HVIL_Out          # Pin 6: HVIL Loop Out to Vehicle
      - CAN3_H            # Pin 7: Vehicle CAN3 High (VCU / CD-5 Dash)
      - CAN3_L            # Pin 8: Vehicle CAN3 Low (VCU / CD-5 Dash)
      - J1772_PROX        # Pin 9: J1772 Proximity Detection (PP)
      - J1772_PILOT       # Pin 10: J1772 Control Pilot Signal (CP)
      - LEM_5V            # Pin 11: LEM Sensor +5V Supply (VCU A30)
      - HVIL_In           # Pin 12: HVIL Loop In from Vehicle

  BATTERY_INTERFACE_GREY_C:
    type: Molex MX150 12-Pin Sealed Battery Interface (Key C Grey)
    pincount: 11
    pins: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]
    pinlabels: 
      - POS_CONTACTOR_12V   # Pin 1: Switched +12V Coil Supply (Rear PDM Ch 6)
      - POS_CONTACTOR_LS    # Pin 2: Positive Contactor Low-Side Trigger
      - NEG_CONTACTOR_12V   # Pin 3: Switched +12V Coil Supply (Rear PDM Ch 6)
      - NEG_CONTACTOR_LS    # Pin 4: Negative Contactor Low-Side Trigger
      - PRECHARGE_12V       # Pin 5: Switched +12V Coil Supply (Rear PDM Ch 6)
      - PRECHARGE_LS        # Pin 6: Precharge Relay Low-Side Trigger
      - THERM_1_SIG         # Pin 7: Thermistor 1
      - THERM_1_GND         # Pin 8: Thermistor 1
      - THERM_2_SIG         # Pin 9: Thermistor 2
      - THERM_2_GND         # Pin 10: Thermistor 2
      - BMS_WAKE            # Pin 11: BMS-VCU Wake

  # ----------------------------------------------------------------------------
  # INTERFACE LEAD CRIMPS
  # ----------------------------------------------------------------------------
  S_CONTACTORS:
    type: Splice        # Shows in the BOM as "Splice"
    show_name: false    # Hides the "S_CONTACTORS" label for a cleaner look
    pincount: 6
    pins: [1, 2, 3, 4, 5, 6]
    pinlabels: 
      - NEG_CONTACTOR_LS    # Pin 4: Negative Contactor Low-Side Trigger
      - POS_CONTACTOR_12V   # Pin 1: Switched +12V Coil Supply (Rear PDM Ch 6)
      - NEG_CONTACTOR_12V   # Pin 3: Switched +12V Coil Supply (Rear PDM Ch 6)
      - PRECHARGE_12V       # Pin 5: Switched +12V Coil Supply (Rear PDM Ch 6)
      - PRECHARGE_LS        # Pin 6: Precharge Relay Low-Side Trigger
      - POS_CONTACTOR_LS    # Pin 2: Positive Contactor Low-Side Trigger

  S_THERMISTORS:
    type: Splice        # Shows in the BOM as "Splice"
    show_name: false    # Hides the "S_THERMISTORS" label for a cleaner look
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
  
  S_LEM:
    type: Splice        # Shows in the BOM as "Splice"
    show_name: false    # Hides the "S_LEM" label for a cleaner look
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [LEM_5V, LEM_H, LEM_GND, LEM_L]
  
  S_HVIL:
    style: simple
    type: Splice        # Shows in the BOM as "Splice"
    show_name: false    # Hides the "S_HVIL" label for a cleaner look
    pincount: 1
    pins: [1]
    pinlabels: [HVIL_JUMPER]

  # ----------------------------------------------------------------------------
  # INTERNAL BATTERY PACK COMPONENTS
  # ----------------------------------------------------------------------------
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

  INT_PACIFICA_CONTACTORS:
    type: Kilovac EV200AAANA
    pincount: 6
    pins: [1, 2, 3, 4, 5, 6]
    pinlabels: [NEG_CONTACTOR_LS, POS_CONTACTOR_12V, NEG_CONTACTOR_12V, PRECHARGE_12V, PRECHARGE_LS, POS_CONTACTOR_LS]

  INT_LEM_CURRENT_SENSOR:
    type: LEM DHAB S/118 Dual-Range Current Sensor
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [5V, HIGH_OUT, GND, LOW_OUT]

  INT_MSD_HVIL:
    type: Manual Service Disconnect (MSD)
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [HVIL_A_IN, HVIL_A_OUT, HVIL_B_IN, HVIL_B_OUT]

  INT_PACIFICA_THERMISTORS:
    type: Battery Pack Thermistor Sensors
    pincount: 4
    pins: [1, 2, 3, 4]
    pinlabels: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]

  # ----------------------------------------------------------------------------
  # EXTERNAL VEHICLE DESTINATIONS
  # ----------------------------------------------------------------------------
  FUSED_REAR_TRUNK:
    type: Rear Trunk Fused Block
    pincount: 1
    pins: [1]
    pinlabels: [BMS_PERM_12V]

  GROUND_REAR_BUS:
    type: Rear Trunk Ground Bus
    pincount: 1
    pins: [1]
    pinlabels: [BMS_GND]

  REAR_KEYBOX_PDM:
    type: Rear Keybox PDM Contactor Control
    pincount: 3
    pins: [1, 2, 3]
    pinlabels: [POS_CONTACTOR_12V, NEG_CONTACTOR_12V, PRECHARGE_12V]

  EXT_CAN3_TELEMETRY:
    type: Vehicle CAN3 Network Bus (VCU / CD-5 Dash)
    pincount: 2
    pins: [1, 2]
    pinlabels: [CAN3_H, CAN3_L]

  EXT_VCU275_CONTROL:
    type: AEM VCU275 Contactor Control and Sensor Interface
    pincount: 12
    pins: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
    pinlabels: [POS_CONTACTOR_LS, NEG_CONTACTOR_LS, PRECHARGE_LS, LEM_5V_A30, LEM_HIGH_A11, LEM_GND_A23, LEM_LOW_A14, THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND, BMS_WAKE]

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

# ==============================================================================
# CABLE DEFINITIONS
# ==============================================================================
cables:
  C_INT_BMS_HARNESS:
    wirecount: 7
    gauge: 20 AWG
    colors: [RD, BK, YEGN, YE, WHBN, WH, BU]

  C_INT_CONTACTOR_LEAD:
    category: Internal Contactor Leads
    wirecount: 6
    gauge: 20 AWG
    colors: [BK, RDWH, RDBK, RDBU, BKBU, BKWH]

  C_INT_CONTACTOR_HARNESS:
    category: Internal Contactor Control
    wirecount: 6
    gauge: 20 AWG
    colors: [RD, BK, GNWH, BU, WHBU, RD]

  C_INT_LEM_LEAD:
    category: Internal LEM Sensor Leads
    wirecount: 4
    gauge: 20 AWG
    colors: [RD, YEGN, BK, YEBN]

  C_INT_LEM_HARNESS:
    category: Internal Sensor Shielded
    wirecount: 4
    gauge: 20 AWG
    colors: [RDWH, WHBN, GNWH, WHBK]

  C_INT_HVIL_HARNESS:
    category: Internal Safety Loop
    wirecount: 2
    gauge: 20 AWG
    colors: [GNYE, GN]

  C_INT_HVIL_JUMPER:
    category: Internal Safety Loop Jumper
    wirecount: 2
    gauge: 20 AWG
    colors: [GN, GNYE]

  C_INT_THERMISTOR_LEAD:
    category: Internal Thermistor Sensor
    wirecount: 4
    gauge: 20 AWG
    colors: [RD, RD, BU, BU]

  C_INT_THERMISTOR_HARNESS:
    category: Internal Thermistor Sensor
    wirecount: 4
    gauge: 20 AWG
    colors: [WHRD, RD, WHBU, BU]

  C_INT_ISOSPI_HARNESS:
    category: Internal Isolated SPI Bus
    wirecount: 2
    gauge: 20 AWG
    colors: [WHBU, WH]

  C_EXT_VCU_HARNESS:
    category: Vehicle Communication Trunk
    wirecount: 12
    gauge: 20 AWG
    colors: [RD, BK, WH, BU, YE, GN, OG, WH, BU, YE, GN, VT]

  C_EXT_CONT_12V_CONTROL:
    category: Vehicle HV Safety and Logic Trunk
    wirecount: 5
    gauge: 20 AWG
    colors: [RD, BK, BU, YE, GN]

  C_EXT_J1772_CHARGE_PORT:
    category: Vehicle Charge Port Trunk
    wirecount: 2
    gauge: 20 AWG
    colors: [RD, BK]
  
  C_EXT_HVIL_LOOP:
    category: Vehicle Safety Loop Trunk
    wirecount: 2
    gauge: 20 AWG
    colors: [RD, BK]

  C_EXT_CAN3:
    category: Vehicle CAN3 Telemetry Trunk
    wirecount: 2
    gauge: 22 AWG
    colors: [GN, YE]

# ==============================================================================
# CONNECTIONS & SIGNAL ROUTING
# ==============================================================================
connections:
  # --- Internal Pack Connections to Combined Battery Interfaces ---
  - - BATTERY_INTERFACE_BLACK_A: [BMS_PERM_12V, BMS_GND, CAN3_H, CAN3_L, J1772_PROX, J1772_PILOT]
    - C_INT_BMS_HARNESS: [1, 2, 3, 4, 5, 6]
    - INT_BMS_MINI_MASTER: [BATT_12V, GND, CAN_H, CAN_L, PROX, PILOT]

  - - INT_BMS_MINI_MASTER: [IPO, IMO]
    - C_INT_ISOSPI_HARNESS: [1, 2]
    - INT_BMS_SATELLITEx6: [IPI, IMI]

  - - BATTERY_INTERFACE_BLACK_A: [LEM_5V, LEM_H, LEM_GND, LEM_L]
    - C_INT_LEM_HARNESS: [1, 2, 3, 4]
    - S_LEM: [LEM_5V, LEM_H, LEM_GND, LEM_L]

  - - S_LEM: [LEM_5V, LEM_H, LEM_GND, LEM_L]
    - C_INT_LEM_LEAD: [1, 2, 3, 4]
    - INT_LEM_CURRENT_SENSOR: [5V, HIGH_OUT, GND, LOW_OUT]

  - - BATTERY_INTERFACE_BLACK_A: [HVIL_Out, HVIL_In]
    - C_INT_HVIL_HARNESS: [1, 2]
    - INT_MSD_HVIL: [HVIL_A_IN, HVIL_B_OUT]

  - - INT_MSD_HVIL: [HVIL_A_OUT]  # Pin 2
    - C_INT_HVIL_JUMPER: [1]
    - S_HVIL: [HVIL_JUMPER]

  - - INT_MSD_HVIL: [HVIL_B_IN]  # Pin 3
    - C_INT_HVIL_JUMPER: [2]
    - S_HVIL: [HVIL_JUMPER]

  - - BATTERY_INTERFACE_GREY_C: [NEG_CONTACTOR_LS, POS_CONTACTOR_12V, NEG_CONTACTOR_12V, PRECHARGE_12V, PRECHARGE_LS, POS_CONTACTOR_LS]
    - C_INT_CONTACTOR_HARNESS: [4, 1, 3, 5, 6, 2]
    - S_CONTACTORS: [NEG_CONTACTOR_LS, POS_CONTACTOR_12V, NEG_CONTACTOR_12V, PRECHARGE_12V, PRECHARGE_LS, POS_CONTACTOR_LS]

  - - S_CONTACTORS: [NEG_CONTACTOR_LS, POS_CONTACTOR_12V, NEG_CONTACTOR_12V, PRECHARGE_12V, PRECHARGE_LS, POS_CONTACTOR_LS]
    - C_INT_CONTACTOR_LEAD: [1, 2, 3, 4, 5, 6]
    - INT_PACIFICA_CONTACTORS: [NEG_CONTACTOR_LS, POS_CONTACTOR_12V, NEG_CONTACTOR_12V, PRECHARGE_12V, PRECHARGE_LS, POS_CONTACTOR_LS]

  - - BATTERY_INTERFACE_GREY_C: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
    - C_INT_THERMISTOR_HARNESS: [1, 2, 3, 4]
    - S_THERMISTORS: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]

  - - S_THERMISTORS: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
    - C_INT_THERMISTOR_LEAD: [1, 2, 3, 4]
    - INT_PACIFICA_THERMISTORS: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]

  - - BATTERY_INTERFACE_GREY_C: [BMS_WAKE]
    - C_INT_BMS_HARNESS: [7]
    - INT_BMS_MINI_MASTER: [WAKE_OUT]

  - - FUSED_REAR_TRUNK: [BMS_PERM_12V]
    - C_EXT_CONT_12V_CONTROL: [1]
    - BATTERY_INTERFACE_BLACK_A: [BMS_PERM_12V]

  - - GROUND_REAR_BUS: [BMS_GND]
    - C_EXT_CONT_12V_CONTROL: [2]
    - BATTERY_INTERFACE_BLACK_A: [BMS_GND]

  - - REAR_KEYBOX_PDM: [POS_CONTACTOR_12V, NEG_CONTACTOR_12V, PRECHARGE_12V]
    - C_EXT_CONT_12V_CONTROL: [3, 4, 5]
    - BATTERY_INTERFACE_GREY_C: [POS_CONTACTOR_12V, NEG_CONTACTOR_12V, PRECHARGE_12V]

  - - EXT_VCU275_CONTROL: [POS_CONTACTOR_LS, NEG_CONTACTOR_LS, PRECHARGE_LS]
    - C_EXT_VCU_HARNESS: [1, 2, 3]
    - BATTERY_INTERFACE_GREY_C: [POS_CONTACTOR_LS, NEG_CONTACTOR_LS, PRECHARGE_LS]

  - - EXT_VCU275_CONTROL: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]
    - C_EXT_VCU_HARNESS: [8, 9, 10, 11]
    - BATTERY_INTERFACE_GREY_C: [THERM_1_SIG, THERM_1_GND, THERM_2_SIG, THERM_2_GND]

  - - EXT_VCU275_CONTROL: [BMS_WAKE]
    - C_EXT_VCU_HARNESS: [12]
    - BATTERY_INTERFACE_GREY_C: [BMS_WAKE]

  - - EXT_VCU275_CONTROL: [LEM_5V_A30, LEM_HIGH_A11, LEM_GND_A23, LEM_LOW_A14]
    - C_EXT_VCU_HARNESS: [4, 5, 6, 7]
    - BATTERY_INTERFACE_BLACK_A: [LEM_5V, LEM_H, LEM_GND, LEM_L]

  - - EXT_J1772_CHARGE_PORT: [PP_PROXIMITY, CP_PILOT]
    - C_EXT_J1772_CHARGE_PORT: [1, 2]
    - BATTERY_INTERFACE_BLACK_A: [J1772_PROX, J1772_PILOT]

  - - EXT_HVIL_SAFETY_LOOP: [HVIL_IN, HVIL_OUT]
    - C_EXT_HVIL_LOOP: [1, 2]
    - BATTERY_INTERFACE_BLACK_A: [HVIL_Out, HVIL_In]

  - - EXT_CAN3_TELEMETRY: [CAN3_H, CAN3_L]  
    - C_EXT_CAN3: [1, 2]
    - BATTERY_INTERFACE_BLACK_A: [CAN3_H, CAN3_L]