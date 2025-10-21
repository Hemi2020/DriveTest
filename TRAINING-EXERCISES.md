# IMDS Simulator Training Exercises

## Quick Reference Guide

### Command Shortcuts
- **M** - Main Menu
- **H** - Help
- **C** - Clear
- **Q** - Quit/Back

### Main Menu Options
- **012** - Job Control Numbers
- **022** - Status & Positioning
- **023** - Maintenance Queries
- **051** - Inspection Documentation
- **099** - System Information

---

## Exercise 1: Basic Navigation (15 minutes)

**Objective**: Familiarize yourself with the IMDS interface

### Tasks:
1. Open the IMDS simulator
2. Navigate to each main menu option
3. Return to main menu using the 'M' command
4. Use the HELP button to review available commands
5. Practice using BACK and CLEAR buttons

### Competency Check:
- [ ] Can navigate all main menu options
- [ ] Can return to main menu from any screen
- [ ] Understands purpose of each function button

---

## Exercise 2: Creating Your First JCN (20 minutes)

**Objective**: Learn proper JCN creation procedures

### Scenario:
You're performing a walk-around inspection on F-16C tail number 86-0001. You notice fuel leaking from the left wing fuel tank. This is a grounding discrepancy that must be documented immediately.

### Tasks:
1. Navigate to JCN Operations (012)
2. Select Create New JCN (1)
3. Enter the following information:
   ```
   TAIL:86-0001,WUC:28100,DISC:FUEL LEAK LEFT WING TANK,PRI:1,SYM:X
   ```
4. Record the generated JCN number
5. View the created JCN to verify details

### Questions:
1. What JCN number was generated?
2. What is the ETIC (estimated completion date)?
3. Why did you select Priority 1?
4. Why did you use Symbol X?

### Competency Check:
- [ ] Can create a JCN with complete information
- [ ] Understands proper priority assignment
- [ ] Knows when to use Symbol X vs. Symbol -
- [ ] Can verify JCN was created correctly

---

## Exercise 3: Status Board Management (25 minutes)

**Objective**: Learn to monitor and update aircraft status

### Part A: Reading the Status Board
1. Navigate to Status and Positioning (022)
2. View All Aircraft (3)
3. Identify how many aircraft are:
   - Fully Mission Capable (FMC): _____
   - Partially Mission Capable (PMC): _____
   - Not Mission Capable (NMC): _____

### Part B: Understanding Status Impact
Review each aircraft and answer:

**Aircraft 86-0001:**
- Current status: _____
- Flying hours: _____
- Would you schedule this for a mission? Why or why not?

**Aircraft 90-0567:**
- Current status: _____
- What might be preventing this aircraft from flying?
- How would you determine what needs to be fixed?

### Questions:
1. What's the difference between FMC and PMC?
2. If you need 5 aircraft for tomorrow's mission and only 3 are FMC, what should you investigate?
3. Why is tracking aircraft status important?

### Competency Check:
- [ ] Can read and interpret status boards
- [ ] Understands status code meanings
- [ ] Can make mission planning decisions based on status

---

## Exercise 4: Maintenance Queries (30 minutes)

**Objective**: Learn to research maintenance history

### Scenario:
Aircraft 90-0567 has been NMC for several days. Your supervisor wants to know the maintenance history to understand why it's taking so long to fix.

### Tasks:
1. Navigate to Maintenance Queries (023)
2. Query by Tail Number (1)
3. Enter: `90-0567`
4. Document all open JCNs for this aircraft

### Information to Record:

**JCN #1:**
- JCN Number: _____
- WUC: _____
- Discrepancy: _____
- Priority: _____
- When Discovered: _____

### Additional Queries:
1. Query all JCNs with Priority 1
2. Find all landing gear discrepancies (WUC: 23xxx)
3. Query maintenance from the past 7 days

### Questions:
1. How many total open JCNs did you find?
2. Which JCNs are Priority 1?
3. Based on the discrepancies, why is this aircraft NMC?
4. What should be worked first and why?

### Competency Check:
- [ ] Can query maintenance data multiple ways
- [ ] Can interpret query results
- [ ] Can prioritize maintenance actions
- [ ] Understands relationship between JCNs and aircraft status

---

## Exercise 5: Inspection Documentation (25 minutes)

**Objective**: Learn proper inspection documentation

### Scenario:
You've been assigned to perform a preflight inspection on aircraft 88-0234 before tomorrow's training mission.

### Tasks:
1. Navigate to Inspection Documentation (051)
2. Create Preflight Inspection (1)
3. Enter your inspection data:
   ```
   TAIL:88-0234,INSPECTOR:[Your Rank and Name]
   ```
4. Review inspection records to verify creation

### During your inspection, you find:
- Low tire pressure on nose gear
- Hydraulic fluid level low
- Navigation light appears dim

### Additional Tasks:
1. Create JCNs for each discrepancy found
2. Determine appropriate priority for each
3. Decide which discrepancies are grounding

**Discrepancy 1 - Low Tire Pressure:**
- WUC: 32100
- Priority: _____ (You decide)
- Symbol: _____ (You decide)
- Justification: _____

**Discrepancy 2 - Hydraulic Fluid Low:**
- WUC: 29100
- Priority: _____ (You decide)
- Symbol: _____ (You decide)
- Justification: _____

**Discrepancy 3 - Dim Navigation Light:**
- WUC: 42100
- Priority: _____ (You decide)
- Symbol: _____ (You decide)
- Justification: _____

### Questions:
1. Which discrepancies would prevent the aircraft from flying?
2. Can this aircraft still make tomorrow's mission?
3. What's the difference between a preflight and postflight inspection?
4. Who is responsible for correcting discrepancies you find?

### Competency Check:
- [ ] Can document inspections properly
- [ ] Can identify grounding vs. non-grounding discrepancies
- [ ] Can create appropriate JCNs from inspection findings
- [ ] Understands inspection accountability

---

## Exercise 6: Complex Scenario (45 minutes)

**Objective**: Integrate all IMDS skills

### Scenario:
You're the Production Superintendent for 555 AMU. It's Monday morning at 0700. You have a wing staff meeting at 0900 where you must brief aircraft status. You also have maintenance actions that need attention.

### Your Morning Workflow:

**Step 1: Status Assessment (10 minutes)**
1. Check all aircraft status
2. Count FMC, PMC, NMC aircraft
3. Identify why PMC/NMC aircraft are down

**Step 2: Priority Review (10 minutes)**
1. List all open JCNs
2. Identify any Priority 1 actions
3. Check ETIC dates for overdue items
4. Determine which need immediate attention

**Step 3: New Discrepancy (10 minutes)**
A crew chief reports that aircraft 86-0001 has a fuel smell in the cockpit and won't start.

Create appropriate JCN:
- Determine correct WUC
- Assign proper priority
- Choose correct symbol
- Set realistic ETIC

**Step 4: Status Update (5 minutes)**
Based on the new discrepancy, update aircraft 86-0001's status if needed.

**Step 5: Brief Preparation (10 minutes)**
Prepare a status brief including:
- Total aircraft assigned
- FMC count
- PMC count with reasons
- NMC count with reasons
- Critical actions being worked
- Estimated return to service dates

### Written Brief Format:
```
AIRCRAFT STATUS BRIEF
As of: [Date/Time]

TOTAL AIRCRAFT: _____
FMC: _____ (____%)
PMC: _____ (____%)
NMC: _____ (____%)

CRITICAL ACTIONS:
1. [JCN] - [Tail] - [Discrepancy] - [Status]
2. [JCN] - [Tail] - [Discrepancy] - [Status]

AIRCRAFT DOWN MORE THAN 3 DAYS:
[List aircraft and reason]

EXPECTED CHANGES NEXT 24 HOURS:
[Predicted status changes]
```

### Questions:
1. What's your biggest maintenance challenge right now?
2. If the wing needs 6 FMC aircraft for a deployment in 2 days, can you provide them?
3. What actions would you take to improve the situation?
4. How would you prioritize the work?

### Competency Check:
- [ ] Can assess overall fleet health
- [ ] Can prioritize competing maintenance demands
- [ ] Can brief leadership clearly and concisely
- [ ] Understands impact of maintenance on operations

---

## Exercise 7: Work Unit Codes (WUCs) (20 minutes)

**Objective**: Learn common WUC codes and proper selection

### Common WUC Reference:

**Airframe (2xxxx):**
- 23000 - Landing gear
- 23400 - Landing gear hydraulics
- 28000 - Fuel system
- 29000 - Hydraulic system

**Propulsion (1xxxx):**
- 11000 - Engine
- 12000 - Engine fuel system
- 14000 - Engine controls

**Electrical (4xxxx):**
- 42000 - Electrical system
- 42100 - Navigation lights
- 44000 - Interior lighting

### Practice:
Determine the correct WUC for each discrepancy:

1. "Right main landing gear won't extend" → WUC: _____
2. "Engine won't start, no fuel pressure" → WUC: _____
3. "All cockpit lights inoperative" → WUC: _____
4. "Fuel gauge reading incorrectly" → WUC: _____
5. "Nose gear tire flat" → WUC: _____
6. "Engine overheating during ground operations" → WUC: _____
7. "Hydraulic pump leaking" → WUC: _____
8. "Formation lights not working" → WUC: _____

### Competency Check:
- [ ] Understands WUC structure and organization
- [ ] Can select appropriate WUC for common discrepancies
- [ ] Knows where to find WUC references

---

## Exercise 8: Priority and Symbol Assignment (20 minutes)

**Objective**: Master priority and symbol decision-making

### Decision Matrix Practice:

For each scenario, determine Priority (1/2/3) and Symbol (X or -)

**Scenario 1:**
Discrepancy: "Oil streak on engine cowling"
- Can aircraft fly safely? _____
- Priority: _____ Why? _____
- Symbol: _____ Why? _____

**Scenario 2:**
Discrepancy: "Fire detection system failed self-test"
- Can aircraft fly safely? _____
- Priority: _____ Why? _____
- Symbol: _____ Why? _____

**Scenario 3:**
Discrepancy: "Left wing tip light cracked lens"
- Can aircraft fly safely? _____
- Priority: _____ Why? _____
- Symbol: _____ Why? _____

**Scenario 4:**
Discrepancy: "Flight control surfaces binding, difficult to move"
- Can aircraft fly safely? _____
- Priority: _____ Why? _____
- Symbol: _____ Why? _____

**Scenario 5:**
Discrepancy: "Radio intermittent, unclear transmissions"
- Can aircraft fly safely? _____
- Priority: _____ Why? _____
- Symbol: _____ Why? _____

### Guidelines to Remember:
- **Priority 1**: Safety of flight, mission critical, emergency
- **Priority 2**: Degraded capability, mission impact
- **Priority 3**: Cosmetic, minor issues, convenience items
- **Symbol X**: Aircraft cannot safely fly or perform mission
- **Symbol -**: Aircraft can fly with discrepancy (with approval)

### Competency Check:
- [ ] Can assess safety of flight impact
- [ ] Can assign appropriate priorities
- [ ] Can determine correct symbols
- [ ] Understands consequences of decisions

---

## Exercise 9: Troubleshooting Practice (30 minutes)

**Objective**: Use IMDS data to support troubleshooting

### Scenario:
Aircraft 88-0234 has had recurring electrical problems. Use the query functions to research the issue.

### Investigation Tasks:

1. **Query Historical Data:**
   - Find all electrical-related JCNs (WUC: 4xxxx)
   - Look for patterns or repeat failures
   - Check dates and frequency

2. **Analyze Findings:**
   - How many electrical JCNs in past 30 days? _____
   - Are they same system or different? _____
   - Were any repeat discrepancies? _____
   - What was done to fix them? _____

3. **Make Recommendations:**
   Based on your research, what would you recommend?
   - [ ] Replace component
   - [ ] Perform deeper inspection
   - [ ] Consult tech data
   - [ ] Contact engineering support
   - [ ] Other: _____

4. **Document Your Findings:**
   Create a maintenance trend report including:
   - Aircraft tail number
   - Date range researched
   - Number of related discrepancies
   - Brief description of pattern
   - Recommended actions

### Competency Check:
- [ ] Can research historical maintenance data
- [ ] Can identify maintenance trends
- [ ] Can make data-driven recommendations
- [ ] Understands value of maintenance tracking

---

## Exercise 10: Final Assessment (60 minutes)

**Objective**: Demonstrate comprehensive IMDS proficiency

### Comprehensive Scenario:

You're working the night shift as Production Controller. You receive multiple maintenance actions that need proper documentation and management.

**Situation 1 (0200):**
Security Forces reports aircraft 86-0001 in SPOT 12 has a red flashing light. You investigate and find a fire warning light illuminated on the external panel. Aircraft cannot be moved.

**Your Actions:**
1. Create JCN
2. Update aircraft status
3. Notify appropriate agencies (document in notes)

**Situation 2 (0315):**
Transient Alert calls reporting inbound aircraft 92-0888 (not in your database) has landing gear issue. They're declaring emergency. Aircraft lands safely but can't taxi—tow required.

**Your Actions:**
1. Add aircraft to your tracking
2. Create JCN for landing gear issue
3. Document arrival and circumstances

**Situation 3 (0445):**
Inspection dock calls reporting they found multiple discrepancies during phase inspection of aircraft 88-0234:
- Cracked main gear strut
- Hydraulic leak at pump
- Tire wear beyond limits

**Your Actions:**
1. Create separate JCN for each discrepancy
2. Assign priorities
3. Assign symbols
4. Update aircraft status

**Situation 4 (0530):**
Day shift Production Superintendent arrives and needs complete briefing on night's activities.

**Your Actions:**
1. Compile all actions taken
2. Create status summary
3. Highlight critical issues
4. Prepare turnover brief

### Deliverables:

1. **All JCNs created** (document numbers and details)
2. **Updated status board** (show all changes)
3. **Written turnover brief** (one page maximum)
4. **Priority actions list** (what day shift should work first)

### Grading Criteria:
- Proper JCN creation (40 points)
- Correct priority/symbol assignment (20 points)
- Accurate status updates (20 points)
- Clear communication (10 points)
- Professional documentation (10 points)

**Total: _____ / 100 points**

### Competency Check:
- [ ] Can manage multiple simultaneous maintenance actions
- [ ] Can prioritize effectively under pressure
- [ ] Can document thoroughly and accurately
- [ ] Can brief leadership clearly
- [ ] Demonstrates professional maintenance management

---

## Answer Key Notes

*Instructors: Many exercises have multiple correct answers depending on student reasoning. Focus on evaluating their thought process and justification rather than looking for specific answers. The goal is critical thinking, not memorization.*

### Suggested Grading Rubric:

**Excellent (90-100%):**
- Completes all tasks accurately
- Shows advanced understanding
- Provides detailed justification
- Demonstrates critical thinking

**Proficient (80-89%):**
- Completes most tasks correctly
- Shows solid understanding
- Provides adequate justification
- Demonstrates good judgment

**Developing (70-79%):**
- Completes some tasks correctly
- Shows basic understanding
- Provides limited justification
- Needs supervision

**Needs Improvement (<70%):**
- Struggles with basic tasks
- Shows gaps in understanding
- Cannot justify decisions
- Requires additional training

---

## Additional Resources

### Study Tips:
1. Practice navigation daily until automatic
2. Memorize common WUC codes
3. Understand priority decision-making
4. Learn to read status boards quickly
5. Practice documentation thoroughly

### Real-World Application:
- This simulator mirrors actual IMDS functions
- Commands and processes are authentic
- Data structure matches real system
- Skills transfer directly to operational IMDS

### Next Steps:
After completing these exercises, students should:
1. Shadow experienced maintenance personnel
2. Practice on actual IMDS (with supervision)
3. Review TO 00-20-2 (Maintenance Data Documentation)
4. Complete formal IMDS training courses
5. Obtain proper system access and credentials

---

**Remember: IMDS is the official record of all aircraft maintenance. Accuracy and attention to detail are critical for safety, accountability, and mission success.**

**FOR TRAINING USE ONLY**
