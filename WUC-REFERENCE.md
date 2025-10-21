# Work Unit Code (WUC) Quick Reference

## Overview

Work Unit Codes (WUCs) are standardized 5-digit codes used to identify specific aircraft systems and components. Proper WUC selection is critical for accurate maintenance documentation and tracking.

## WUC Structure

**Format: XXXXX**
- First 2 digits: Major system
- Last 3 digits: Subsystem/component

Example: **23400**
- **23**: Landing Gear System
- **400**: Hydraulic Components

---

## Common WUC Codes for F-16

### 1XXXX - PROPULSION GROUP

#### 11XXX - Engines
- **11000** - Engine (General)
- **11100** - Compressor Section
- **11200** - Combustion Section
- **11300** - Turbine Section
- **11400** - Accessory Drives
- **11500** - Engine Mounts

#### 12XXX - Engine Fuel System
- **12000** - Fuel System (General)
- **12100** - Engine Fuel Pumps
- **12200** - Fuel Control Unit
- **12300** - Fuel Nozzles

#### 13XXX - Engine Exhaust
- **13000** - Exhaust System
- **13100** - Exhaust Nozzle
- **13200** - Afterburner Section

#### 14XXX - Engine Controls
- **14000** - Engine Controls (General)
- **14100** - Throttle System
- **14200** - Engine Monitoring

---

### 2XXXX - AIRFRAME GROUP

#### 23XXX - Landing Gear
- **23000** - Landing Gear (General)
- **23100** - Main Landing Gear
- **23200** - Nose Landing Gear
- **23300** - Gear Doors
- **23400** - Landing Gear Hydraulics
- **23500** - Gear Position Indicators
- **23600** - Emergency Extension System

#### 24XXX - Flight Controls
- **24000** - Flight Controls (General)
- **24100** - Ailerons
- **24200** - Rudder
- **24300** - Stabilator
- **24400** - Leading Edge Flaps
- **24500** - Trailing Edge Flaps

#### 25XXX - Flight Control Hydraulics
- **25000** - Flight Control Hydraulics
- **25100** - Hydraulic Actuators
- **25200** - Control Surfaces

#### 27XXX - Flight Control System
- **27000** - Flight Control Computer
- **27100** - Fly-by-Wire System
- **27200** - Control Sticks

#### 28XXX - Fuel System (Airframe)
- **28000** - Fuel System (General)
- **28100** - Fuel Tanks
- **28200** - Fuel Transfer System
- **28300** - Fuel Quantity System
- **28400** - External Fuel Tanks
- **28500** - Air Refueling System

#### 29XXX - Hydraulic System
- **29000** - Hydraulic System (General)
- **29100** - Hydraulic Pumps
- **29200** - Hydraulic Reservoirs
- **29300** - Hydraulic Lines
- **29400** - Hydraulic Fluid

#### 32XXX - Tires and Brakes
- **32000** - Wheels and Brakes (General)
- **32100** - Tires
- **32200** - Wheels
- **32300** - Brake System
- **32400** - Anti-skid System
- **32500** - Parking Brake

---

### 4XXXX - ELECTRICAL GROUP

#### 41XXX - Electrical Power Supply
- **41000** - Electrical System (General)
- **41100** - Generator
- **41200** - Battery
- **41300** - Power Distribution
- **41400** - Emergency Power

#### 42XXX - Lighting System
- **42000** - Lighting System (General)
- **42100** - Navigation Lights
- **42200** - Anti-collision Lights
- **42300** - Formation Lights
- **42400** - Landing Lights

#### 44XXX - Interior Lighting
- **44000** - Cockpit Lighting
- **44100** - Instrument Lights
- **44200** - Console Lights

#### 45XXX - Electrical Control
- **45000** - Circuit Breakers
- **45100** - Switches
- **45200** - Relays

---

### 5XXXX - AVIONICS GROUP

#### 51XXX - Flight Instruments
- **51000** - Flight Instruments (General)
- **51100** - Airspeed Indicator
- **51200** - Altimeter
- **51300** - Attitude Indicator
- **51400** - Heading Indicator

#### 52XXX - Autopilot
- **52000** - Autopilot System
- **52100** - Autopilot Computer

#### 55XXX - Radar System
- **55000** - Radar (General)
- **55100** - Radar Antenna
- **55200** - Radar Processor

#### 63XXX - Radio Communications
- **63000** - Communications (General)
- **63100** - UHF Radio
- **63200** - VHF Radio
- **63300** - IFF Transponder

#### 64XXX - Intercom System
- **64000** - Intercom
- **64100** - Audio Panel

#### 65XXX - Navigation Systems
- **65000** - Navigation (General)
- **65100** - INS (Inertial Navigation)
- **65200** - GPS
- **65300** - TACAN

---

### 7XXXX - WEAPONS/ARMAMENT

#### 71XXX - Gun System
- **71000** - Gun System (General)
- **71100** - Gun
- **71200** - Ammunition System

#### 72XXX - Bomb Racks
- **72000** - Stores (General)
- **72100** - Bomb Racks
- **72200** - Missile Launchers

#### 73XXX - Stores Management
- **73000** - Stores Management System

---

### 8XXXX - ENVIRONMENTAL SYSTEMS

#### 81XXX - Air Conditioning
- **81000** - Air Conditioning (General)
- **81100** - Environmental Control
- **81200** - Cabin Pressurization

#### 82XXX - Anti-ice/De-ice
- **82000** - Ice Protection
- **82100** - Engine Anti-ice
- **82200** - Windshield Anti-ice

---

### 9XXXX - MISCELLANEOUS

#### 91XXX - Emergency Equipment
- **91000** - Emergency Equipment (General)
- **91100** - Ejection Seat
- **91200** - Canopy System
- **91300** - Oxygen System

#### 97XXX - Special Modifications
- **97000** - Modifications

---

## Quick Selection Guide

### By Symptom

**Won't Start:**
- No fuel pressure → 12000
- Engine won't turn → 11000
- Electrical issue → 41000

**Landing Problems:**
- Gear won't extend → 23000
- Gear position light → 23500
- Hydraulics → 23400
- Tire flat → 32100
- Brakes ineffective → 32300

**Fluid Leaks:**
- Fuel leak → 28000
- Hydraulic leak → 29000
- Oil leak → 11000

**Electrical Issues:**
- No power → 41000
- Lights out → 42000
- Circuit breaker → 45000

**Flight Control Issues:**
- Stick binding → 24000
- Surface damage → 25000
- Computer error → 27000

**Communication Problems:**
- Radio inop → 63000
- No intercom → 64000
- Nav system → 65000

---

## Tips for WUC Selection

### 1. Start Broad, Get Specific
If unsure of exact subsystem, use the general code (ending in 000):
- Landing gear problem, not sure which? Use **23000**
- Electrical issue, not sure where? Use **41000**

### 2. Use Technical Data
Always consult:
- Aircraft technical manuals
- Job guides
- Illustrated parts breakdown
- Maintenance Instructions

### 3. When in Doubt
- Ask a more experienced technician
- Consult technical support
- Check previous similar JCNs
- Review the Work Unit Code Manual

### 4. Be Consistent
The same type of discrepancy should always use the same WUC to enable trend analysis.

---

## Common Mistakes to Avoid

### ❌ Too General
**Wrong:** 20000 (Airframe - too broad)
**Right:** 23400 (Landing Gear Hydraulics - specific)

### ❌ Too Specific
**Wrong:** Using a sub-component code when the whole system is affected
**Right:** Use the system-level code

### ❌ Wrong System
**Wrong:** 11000 (Engine) for a fuel leak in the wing
**Right:** 28100 (Fuel Tanks)

### ❌ Mixing Systems
**Wrong:** Using avionics code for electrical issue
**Right:** Use electrical group code

---

## Practice Scenarios

### Scenario 1:
**Discrepancy:** "Nose landing gear tire is flat"
**Correct WUC:** 32100 (Tires)
**Why:** Specific to tire issue, not general landing gear

### Scenario 2:
**Discrepancy:** "Left engine will not start, no rotation"
**Correct WUC:** 11000 (Engine General)
**Why:** Engine won't run, cause unknown

### Scenario 3:
**Discrepancy:** "Radio transmission unclear and intermittent"
**Correct WUC:** 63100 (UHF Radio)
**Why:** Specific radio system affected

### Scenario 4:
**Discrepancy:** "Hydraulic fluid leaking from left main gear strut"
**Correct WUC:** 23400 (Landing Gear Hydraulics)
**Why:** Hydraulics specific to landing gear

### Scenario 5:
**Discrepancy:** "Ejection seat warning light illuminated"
**Correct WUC:** 91100 (Ejection Seat)
**Why:** Directly related to ejection seat system

---

## For Instructors

### Teaching Points:

1. **Start with Major Groups**
   - Have students memorize the first digit groups
   - 1=Propulsion, 2=Airframe, 4=Electrical, etc.

2. **Build Understanding**
   - Explain aircraft system organization
   - Show how codes relate to physical location
   - Connect codes to troubleshooting logic

3. **Use Real Examples**
   - Show actual JCNs with WUC codes
   - Discuss why specific codes were chosen
   - Review incorrect selections and impacts

4. **Emphasize Consistency**
   - Same problem = same code
   - Enables trend analysis
   - Critical for parts ordering

5. **Practice, Practice, Practice**
   - Regular drills on code selection
   - Scenario-based exercises
   - Peer review of selections

---

## Additional Resources

### Official References:
- TO 00-20-2: Maintenance Data Documentation
- TO 00-20-3: Maintenance Processing of Munitions
- Aircraft-specific WUC Manual
- IMDS User Manual

### Study Methods:
- Flashcards for common codes
- Quiz yourself daily
- Review historical JCNs
- Practice on simulator
- Shadow experienced technicians

---

## Quick Reference Card

**Print and laminate for easy reference:**

```
┌─────────────────────────────────────┐
│     F-16 WUC QUICK REFERENCE        │
├─────────────────────────────────────┤
│ 11000 - ENGINE                      │
│ 12000 - ENGINE FUEL                 │
│ 23000 - LANDING GEAR                │
│ 23400 - GEAR HYDRAULICS             │
│ 24000 - FLIGHT CONTROLS             │
│ 28000 - FUEL SYSTEM                 │
│ 29000 - HYDRAULICS                  │
│ 32000 - TIRES/BRAKES                │
│ 41000 - ELECTRICAL                  │
│ 42000 - LIGHTS                      │
│ 63000 - RADIOS                      │
│ 65000 - NAVIGATION                  │
│ 71000 - GUN                         │
│ 91000 - EMERGENCY EQUIP             │
└─────────────────────────────────────┘
```

---

**Remember: Accurate WUC selection ensures proper maintenance tracking, parts ordering, and safety. When in doubt, ask!**

**FOR TRAINING USE ONLY**
