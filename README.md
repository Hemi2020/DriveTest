# IMDS Training Simulator

## Overview

This is a fully functional **Integrated Maintenance Data System (IMDS) Training Simulator** designed for educating Air Force 2A5X2 Aerospace Maintenance students and technicians. The simulator provides a realistic, risk-free environment to learn and practice IMDS operations without affecting real maintenance data.

## Features

### Core IMDS Functions

#### 1. Job Control Number (JCN) Operations (Option 012)
- **Create New JCN**: Document new maintenance discrepancies
- **View Existing JCN**: Display complete JCN details
- **List All Open JCNs**: Show all active maintenance actions
- **Close JCN**: Mark maintenance actions as complete
- **Add Corrective Action**: Document repair actions taken

#### 2. Status and Positioning (Option 022)
- **View Aircraft Status**: Check individual aircraft mission capability
- **Update Aircraft Status**: Change status codes (FMC/PMC/NMC)
- **View All Aircraft**: Display comprehensive status board
- **Filter by Status**: Sort aircraft by mission capability

#### 3. Maintenance Queries (Option 023)
- **Query by Tail Number**: Find all maintenance for specific aircraft
- **Query by JCN**: Locate specific job control numbers
- **Query by WUC**: Search by Work Unit Code
- **Query by Date Range**: Historical maintenance lookups
- **Aircraft History**: Complete maintenance timeline

#### 4. Inspection Documentation (Option 051)
- **Preflight Inspections**: Document pre-mission checks
- **Postflight Inspections**: Record post-mission findings
- **Phase Inspections**: Track scheduled maintenance
- **View Inspection Records**: Review inspection history
- **Complete Inspections**: Close out inspection events

#### 5. System Information (Option 099)
- View system status and database statistics
- Training environment verification

## Getting Started

### Opening the Simulator

1. Locate the `imds-simulator.html` file
2. Open it in any modern web browser:
   - Google Chrome (recommended)
   - Mozilla Firefox
   - Microsoft Edge
   - Safari

### User Interface

The simulator features an authentic terminal-style interface with:
- **Green-on-black display** (classic IMDS appearance)
- **Command-line input field**
- **Navigation buttons**: ENTER, CLEAR, BACK, HELP
- **Real-time date/time display**
- **Session information header**

### Navigation

1. **Menu Selection**: Enter the option number and press ENTER
2. **Global Commands**:
   - `M` or `MENU` - Return to main menu
   - `H` or `HELP` - Display help information
   - `C` or `CLEAR` - Clear the screen
   - `Q` or `QUIT` - Exit current operation
3. **Buttons**:
   - `ENTER` - Submit input
   - `CLEAR` - Clear screen and input
   - `BACK` - Return to previous screen
   - `HELP` - Show help guide

## Training Scenarios

### Scenario 1: Creating a New JCN

**Objective**: Document a hydraulic leak on aircraft 86-0001

1. From main menu, enter: `012` (JCN Operations)
2. Select: `1` (Create New JCN)
3. Enter JCN data in format:
   ```
   TAIL:86-0001,WUC:23400,DISC:LEFT MAIN GEAR HYDRAULIC LEAK,PRI:1,SYM:X
   ```
4. Review the generated JCN number
5. Note: Priority 1 = Emergency, Symbol X = Cannot fly

**Learning Points**:
- Proper data entry format
- Understanding priority levels
- Importance of accurate WUC codes
- Symbol significance (X = grounding discrepancy)

### Scenario 2: Checking Aircraft Status

**Objective**: Determine mission capability of the fleet

1. From main menu, enter: `022` (Status and Positioning)
2. Select: `3` (View All Aircraft)
3. Review the status board
4. Identify aircraft by status code:
   - **FMC** (Fully Mission Capable) - Ready for all missions
   - **PMC** (Partially Mission Capable) - Limited capability
   - **NMC** (Not Mission Capable) - Cannot perform missions

**Learning Points**:
- Reading status boards
- Understanding mission capability codes
- Tracking aircraft availability
- Resource management

### Scenario 3: Viewing Maintenance History

**Objective**: Research previous maintenance on an aircraft

1. From main menu, enter: `023` (Maintenance Queries)
2. Select: `1` (Query by Tail Number)
3. Enter tail number: `90-0567`
4. Review all associated JCNs and maintenance actions

**Learning Points**:
- Historical data research
- Recurring problem identification
- Maintenance trend analysis

### Scenario 4: Documenting an Inspection

**Objective**: Create a preflight inspection record

1. From main menu, enter: `051` (Inspection Documentation)
2. Select: `1` (Create Preflight Inspection)
3. Enter inspection data:
   ```
   TAIL:86-0001,INSPECTOR:SSgt Smith
   ```
4. Verify inspection was created

**Learning Points**:
- Inspection documentation requirements
- Proper inspector attribution
- Accountability and traceability

## Sample Data Provided

### Aircraft Inventory

| Tail Number | MDS   | Status | Location | Org     | Hours  | Landings |
|-------------|-------|--------|----------|---------|--------|----------|
| 86-0001     | F-16C | FMC    | SPOT 12  | 555 AMU | 1245.5 | 856      |
| 88-0234     | F-16C | PMC    | SPOT 15  | 555 AMU | 2341.2 | 1523     |
| 90-0567     | F-16C | NMC    | SPOT 08  | 556 AMU | 3456.8 | 2145     |

### Open JCNs

| JCN      | Tail    | WUC   | Discrepancy                     | Priority | Symbol | Status |
|----------|---------|-------|---------------------------------|----------|--------|--------|
| 23100001 | 86-0001 | 23400 | LEFT MAIN LANDING GEAR LEAK     | 1        | X      | OPEN   |
| 23100002 | 90-0567 | 11000 | ENGINE VIBRATION EXCESSIVE      | 1        | X      | OPEN   |
| 23100003 | 88-0234 | 42100 | NAVIGATION LIGHT INOP           | 3        | -      | OPEN   |

### Inspection Records

| Type      | Tail    | Date       | Inspector     | Status      | Discrepancies |
|-----------|---------|------------|---------------|-------------|---------------|
| PREFLIGHT | 86-0001 | 2025-10-21 | SSgt Davis    | COMPLETE    | 0             |
| PHASE     | 88-0234 | 2025-10-18 | TSgt Martinez | IN-PROGRESS | 1             |

## Important Terms and Concepts

### Work Unit Code (WUC)
5-digit codes identifying specific aircraft systems:
- **11000** - Engine
- **23400** - Landing gear hydraulics
- **42100** - Navigation lights
- **71000** - Electrical power
- **14000** - Fuel system

### Priority Codes
- **Priority 1** - Emergency: Grounding or safety issue, 3-day ETIC
- **Priority 2** - Urgent: Degraded capability, 5-day ETIC
- **Priority 3** - Routine: Minor issue, 7-day ETIC

### Status Symbols
- **X** - Cannot fly: Aircraft is grounded
- **-** - Can fly: Aircraft can perform missions with discrepancy

### Status Codes
- **FMC** - Fully Mission Capable: All systems operational
- **PMC** - Partially Mission Capable: Some systems degraded
- **NMC** - Not Mission Capable: Cannot perform assigned missions

### ETIC (Estimated Time in Commission)
Target date for completing maintenance action. Automatically calculated based on priority.

## Instructor Guide

### Recommended Training Progression

#### Week 1: System Familiarization
- Navigate the interface
- Understand menu structure
- Practice global commands
- Review sample data

#### Week 2: Job Control Numbers
- Create JCNs for various scenarios
- View and interpret JCN details
- Understand priority and symbol assignment
- Practice proper WUC selection

#### Week 3: Status Management
- Check aircraft status
- Interpret status codes
- Update aircraft positions
- Generate status reports

#### Week 4: Queries and Research
- Query by different parameters
- Analyze historical data
- Identify maintenance trends
- Cross-reference information

#### Week 5: Inspections
- Document various inspection types
- Complete inspection records
- Link inspections to JCNs
- Maintain inspection history

### Assessment Ideas

1. **Scenario-Based Testing**: Provide maintenance situations and have students document properly
2. **Timed Exercises**: Practice speed and accuracy under time pressure
3. **Error Recognition**: Show incorrect entries and have students identify problems
4. **Decision Making**: Present complex scenarios requiring priority judgment
5. **Data Analysis**: Query historical data to answer specific questions

### Common Student Mistakes to Address

1. **Incorrect WUC Selection**: Emphasize WUC memorization and reference use
2. **Wrong Priority Assignment**: Teach critical thinking about mission impact
3. **Incomplete Data Entry**: Stress importance of thorough documentation
4. **Symbol Confusion**: Clarify difference between X and - symbols
5. **Navigation Errors**: Practice menu navigation until automatic

## Technical Notes

### Data Storage
- All data is stored in browser localStorage
- Data persists between sessions
- Clear browser data to reset simulator
- No server connection required

### Browser Compatibility
- Requires JavaScript enabled
- Best viewed at 1024x768 or higher resolution
- Works offline once loaded
- No installation required

### Resetting the Simulator
To reset all data to default:
1. Open browser developer tools (F12)
2. Go to Application/Storage tab
3. Clear localStorage
4. Refresh the page

### Customization
Instructors can modify sample data by:
1. Opening browser console (F12)
2. Accessing localStorage variables:
   - `imds_aircraft` - Aircraft inventory
   - `imds_jcns` - Job control numbers
   - `imds_inspections` - Inspection records

## Support and Feedback

This simulator is designed for educational purposes only and does not connect to actual IMDS databases.

For questions, suggestions, or to report issues, contact your training administrator.

## Version History

**v2.0** (Current)
- Full JCN operations
- Status and positioning functions
- Maintenance query capabilities
- Inspection documentation
- Sample training data
- Terminal-style interface
- Context-sensitive help

## License

This training simulator is provided for educational use in Air Force maintenance training programs.

---

**FOR TRAINING USE ONLY - NOT CONNECTED TO ACTUAL IMDS**

Developed for 2A5X2 Aerospace Maintenance Training
