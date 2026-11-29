# Project Readiness Radar

Industrial projects keep the plan, the supplier deliveries, the quantity estimates and the inspection records in different files, and nobody checks that they agree. This tool imports them, checks them against each other with fixed rules, shows the evidence for every problem it finds, and makes a person confirm each fact. Only the project director can authorize a stage or approve a schedule change. Every action is written to an audit log.

**The problem.** On industrial projects, the schedule, supplier deliveries, quantity estimates and inspection records live in separate files owned by different people. Nobody systematically checks that they agree until something goes wrong on site: a pump arrives after the crew needs it, a stage is declared ready while an inspection is still open, a steel estimate doesn't match the specification.

**What the app does.**
1. **Imports** exports from existing planning sheets (CSV/Excel). It does not replace the planner: it sits on top of it.
2. **Checks** consistency with explicit rules (no guessing):
   - R1: an activity starts before a required item is delivered
   - R2: an activity starts before its predecessor is finished
   - R3: a stage is declared ready with a required inspection still open
   - R4: if something slips, which later activities slip and by how much (dependency graph)
   - R5: an estimated quantity (e.g. steel) differs from the specified quantity beyond a tolerance
   - Data gaps: missing deliveries, missing requirements, cycles, bad dates, unit mismatches (reported separately, so gaps are never mistaken for a safe plan)
3. **Shows the evidence** for every alert: values, source documents, affected activities.
4. **Waits for a human.** The Field Engineer verifies facts (new delivery date, closed inspection, corrected quantity) or marks the alert as a false positive. Every decision needs a comment.
5. **Recalculates** after each confirmed fact. Risks that no longer hold close automatically; false positives stay suppressed until the facts change.
6. **Separates authority.** Only the Project Director can authorize a stage or approve a schedule change. The check lives in the code, not just the buttons.
7. **Records everything** in an append-only, hash-chained audit log, exportable as CSV/JSON, and can produce a draft verification record (PDF).

**Extras:** a What-if simulator (compare two mitigations; costs are editable assumptions), an AI explainer (only rephrases computed facts; falls back to a template), and a simulated offline mode for field updates.

## Conclusion
**Quality of the project**

The core works well. The rules are plain functions with no database inside, so they are easy to test, and every permission check is in one place(services.py). The tests pass on a real PostgreSQL database, and the audit log notices if an old entry is changed. The weak parts are around the core: the data is made up, there are two front ends and only the Streamlit one has every feature, and a few checks (what-if and the impact preview) exist only in the screens. We wrote part of the code with an AI assistant, so reading, testing and fixing it was a big part of the work.

**What the UML diagrams showed** 

Drawing the use cases made us check who can really do what. Comparing the diagrams with the code showed that what-if and the impact preview have no role check on the server, and that the administrator cannot do any project action, which is what I wanted. The sequence diagrams showed that every action follows the same path: check the role, change the data, write the audit entry, recalculate. That made the design much easier to explain. The class diagrams showed that deliveries, specifications and estimates are linked to requirements only by item name, with no foreign key, so one different spelling breaks the link.

**What can be improved** 

First, real data and a way to match item names (codes or aliases). Then several projects with access rights per project, and editing the data inside the app. The web app should get every feature of the Streamlit app with a better design, and the missing checks should move to the server. Smaller things: real date types in the database, password reset by email, HTTPS and a proper deployment, and importing Primavera or MS Project files.
nsive if you find out on site. We find out from the data."


