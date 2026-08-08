# AI Project Health Manager

A portfolio case study showing how I use generative AI to support a
large-scale technical implementation project.

The project simulates a **700-vehicle fleet technology deployment across
40 locations**, including GPS devices, windshield-mounted cameras,
software activation, legacy equipment removal, QC, and stakeholder
coordination.

> **Goal:** Use AI to help a Project Manager identify risks earlier,
> understand project health faster, and focus attention on the issues
> that require action.

------------------------------------------------------------------------

## Project at a Glance

  Area             Scope
  ---------------- -------------------------------------
  Vehicles         700 semi-trucks
  Locations        40
  Vehicle Types    4 configurations
  Site POCs        2--3 per location
  Deployment       After-hours
  Small Sites      Work begins after 5 PM
  Large Sites      Work begins after 12 AM
  Technology       GPS, camera, telematics software
  QC Requirement   100% hardware + software validation

All project data is fictional or sanitized for portfolio use.

## Business Problem

The customer needs to replace legacy fleet technology across 700
vehicles without disrupting daily operations.

Each truck must go through:

``` text
Legacy Hardware Removal
        ↓
GPS Installation
        ↓
Camera Installation
        ↓
Software Activation
        ↓
GPS / Camera Validation
        ↓
Quality Control
        ↓
Safety Approval
        ↓
Vehicle Complete
```

The challenge is that a vehicle is not complete just because the
hardware is installed.

## Definition of Complete

A vehicle is only considered complete when all requirements are met:

``` text
Hardware Installed
+ Software Activated
+ GPS Reporting
+ Camera Online
+ QC Passed
+ Documentation Complete
= COMPLETE
```

This prevents installation counts from giving a misleading picture of
project progress.

## Why AI?

A PM on a project this size may be reviewing:

-   Vehicle installation data
-   Site schedules
-   Daily field reports
-   Software activation status
-   QC results
-   Risks
-   Issues
-   Technician resources
-   Stakeholder updates

The purpose of the AI Project Health Manager is to analyze these data
sources together and answer one main question:

## What needs my attention?

## What the AI Looks For

The AI analyzes the project for:

-   Schedule risk
-   Vehicle availability problems
-   Software activation delays
-   QC trends
-   Configuration-specific failures
-   Installation throughput changes
-   Open dependencies
-   Repeated site issues
-   Resource constraints
-   Emerging project risks

Each finding should include:

``` text
Risk
Evidence
Potential Impact
Recommended PM Action
```

The AI provides analysis. **The Project Manager makes the decision.**

## Sample AI Findings

### Vehicle Availability Risk

Two locations have repeated problems getting enough vehicles staged for
installation.

**Potential impact:** Reduced nightly throughput and schedule delays.

**PM response:** Confirm vehicle availability before the deployment
window and escalate repeated misses to site leadership.

### Software Activation Backlog

Hardware installation begins moving faster than device provisioning and
software activation.

``` text
Hardware Complete
      ↓
Activation Backlog
      ↓
QC Delay
      ↓
Vehicle Release Delay
```

**PM response:** Escalate activation capacity before the backlog affects
the deployment schedule.

### QC Trend

One vehicle configuration has a higher first-pass QC failure rate than
the others.

**PM response:** Review the installation SOP, identify common failure
points, retrain technicians if needed, and audit the first installations
after corrective action.

## AI + PM Workflow

``` text
PROJECT DATA
     ↓
AI ANALYSIS
     ↓
RISKS + TRENDS
     ↓
PM VALIDATION
     ↓
PM DECISION
     ↓
TEAM ACTION
     ↓
MEASURE RESULTS
```

This is a **human-in-the-loop workflow**. AI helps identify potential
problems faster, but it does not make final project decisions.

## Example Use Cases

### Daily Project Health

> What needs my attention today?

The AI reviews schedule, installation, activation, QC, and issue data
and prioritizes the biggest risks.

### Schedule Risk

> Which locations are likely to miss their planned completion dates?

The AI compares remaining vehicles, available deployment windows, and
current installation throughput.

### Quality Analysis

> Are QC problems concentrated by vehicle type, location, or technician
> team?

The AI looks for patterns across the quality data.

### Executive Status

> Create a concise executive project update showing health, major risks,
> business impact, and decisions needed.

The same project data can then be communicated differently depending on
the audience.

## PM Value

The goal is not to automate Project Management. The goal is to reduce
the amount of time the PM spends manually searching through project
information.

AI can help the PM spend more time on:

-   Removing blockers
-   Managing stakeholders
-   Making decisions
-   Managing risk
-   Supporting technical teams
-   Communicating project status
-   Keeping the project moving

## Project Data

The sample dataset includes:

-   700 vehicle records
-   40 deployment locations
-   Four vehicle configurations
-   Installation schedules
-   Vehicle availability
-   Hardware installation status
-   Software activation status
-   GPS status
-   Camera status
-   QC results
-   Risk register
-   Issue log
-   Daily deployment reports
-   Project health dashboard

## Repository Structure

``` text
01-ai-project-health-manager/
│
├── README.md
├── ai-system-instructions.md
├── project-charter.md
│
├── data/
│   └── AI_Project_Health_Manager_Dataset.xlsx
│
├── prompts/
│   ├── daily-health-check.md
│   ├── schedule-risk-analysis.md
│   ├── quality-analysis.md
│   ├── executive-status.md
│   └── recovery-plan.md
│
├── outputs/
│   ├── project-health-report.md
│   ├── risk-analysis.md
│   ├── recovery-plan.md
│   └── executive-status.md
│
└── screenshots/
```

## Responsible AI

### Data Privacy

All project information used in this portfolio is fictional or
sanitized. Confidential company, customer, employee, financial, or
operational data should only be used with approved enterprise AI
systems.

### Human Validation

AI findings should be checked against the source data before becoming
part of a project decision.

### Evidence-Based Analysis

The AI should explain what information supports its conclusions. If the
data does not support a conclusion, it should say so.

### AI Can Be Wrong

AI can misunderstand data, miss context, or generate incorrect
conclusions. The Project Manager remains responsible for validating
findings and making decisions.

## Key Takeaway

Large technical projects usually do not suffer from a lack of
information.

The challenge is figuring out:

**What matters? What changed? What is connected? What requires action?**

That is where I see the value of AI in Project Management.

> **Less time searching for problems. More time solving them.**
