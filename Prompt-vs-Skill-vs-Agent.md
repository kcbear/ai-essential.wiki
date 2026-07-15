Ai tooling

What’s difference between prompt and skill

<html><head></head><body><p>The difference is easiest to think of this way:</p><ul><li><p><strong>Prompt = instructions you give the AI for a specific task.</strong></p></li><li><p><strong>Skill = a reusable capability that packages prompts, logic, tools, and sometimes code into something the AI can invoke repeatedly.</strong></p></li></ul><p>Here's a comparison:</p>
Prompt | Skill
-- | --
Plain text instructions | A reusable function or workflow
Used once (or modified each time) | Built once, used many times
Tells the AI what to do | Gives the AI a new capability
Usually just natural language | May include prompts, code, APIs, validation, and decision logic
Example: "Summarize this PDF." | Example: "PDF Summarizer" skill that extracts text, summarizes, generates action items, and creates a report

<h3>Example</h3><p><strong>Using only a prompt</strong></p><blockquote><p>"Read this meeting transcript, summarize it, list action items, and draft a follow-up email."</p></blockquote><p>Every time you need this, you send the same prompt (or a variation).</p><hr><p><strong>Using a skill</strong></p><p>You create a <strong>Meeting Assistant</strong> skill that:</p><ol><li><p>Accepts a transcript.</p></li><li><p>Extracts attendees.</p></li><li><p>Summarizes discussion.</p></li><li><p>Identifies action items.</p></li><li><p>Assigns owners.</p></li><li><p>Drafts a follow-up email.</p></li><li><p>Exports the result to a document.</p></li></ol><p>Then you simply say:</p><blockquote><p>"Run the Meeting Assistant on this transcript."</p></blockquote><p>The skill already knows the workflow.</p><h3>Analogy</h3><ul><li><p><strong>Prompt</strong> = Giving a chef a recipe every time you order.</p></li><li><p><strong>Skill</strong> = Hiring a chef who's already trained to make that recipe perfectly whenever you ask.</p></li></ul><h3>In AI tooling platforms</h3><p>Many AI platforms (such as OpenAI, Anthropic, Microsoft Copilot Studio, and others) use skills or similar concepts (agents, tools, actions, workflows) to extend what the model can do.</p><p>A skill might include:</p><ul><li><p>A system prompt</p></li><li><p>Decision logic</p></li><li><p>API calls</p></li><li><p>Access to databases</p></li><li><p>Code execution</p></li><li><p>File handling</p></li><li><p>Error handling</p></li><li><p>Output formatting</p></li></ul><p>The prompt is just one component inside the skill.</p><h3>Rule of thumb</h3><ul><li><p>If you're experimenting or doing a one-off task, use a <strong>prompt</strong>.</p></li><li><p>If you find yourself copying the same prompt repeatedly or need consistent behavior, turn it into a <strong>skill</strong>.</p></li></ul><p>In other words, <strong>a prompt tells the AI what to do once; a skill teaches the AI how to perform that job repeatedly and reliably.</strong></p></body></html>

If I am setting criteria and template for the result, should this be a prompt or skill or both?

It depends on how much you're standardizing the process.

### If you're only defining the output...

Use a **prompt**.

For example:

> "Evaluate this proposal using the following criteria: cost, risk, timeline, and business value. Score each from 1–5 and return the results using this Markdown table..."

Here, the prompt contains:

* The evaluation criteria
* The scoring rules
* The output template

That's perfectly fine if you're going to paste or reuse the prompt.

### If you're creating a repeatable process...

Use **both**.

A skill might contain:

* The core instructions (system prompt)
* Your evaluation criteria
* The output template
* Validation (e.g., ensure every criterion is scored)
* Additional logic (e.g., calculate an overall score or call external tools)

Then you only need to provide the input each time.

For example:

**Skill:** "Project Evaluator"

Input:

> Project proposal

Output (always):

* Executive summary
* Scoring table
* Strengths
* Risks
* Recommendation
* Next actions

The user no longer needs to restate the criteria or template.

### A practical guideline

* If you're working by yourself and just want consistent responses, a **well-crafted prompt** is often enough.
* If you're building something for a team, automating a workflow, or expect to use it frequently, package that prompt into a **skill** so everyone gets consistent results.

A good way to think about it is:

* **Prompt = the recipe.**
* **Skill = the recipe plus the kitchen setup, tools, quality checks, and serving instructions.**

In many AI systems, the **criteria and output template actually live inside the skill as part of its prompt or instructions**. So it's not an either/or choice—a skill often *contains* a prompt, along with any additional logic or integrations needed to make the process reliable.


How about if documents or knowledge is supplied? 

<html><head></head><body><p>When documents or knowledge are involved, the distinction becomes clearer:</p><h3>Option 1: Prompt + documents (good for ad hoc work)</h3><p>You provide:</p><ul><li><p>A prompt</p></li><li><p>One or more documents</p></li></ul><p>For example:</p><p><strong>Prompt</strong></p><blockquote><p>"Using the attached policy manual, evaluate this proposal against the compliance criteria and return the results in the template below."</p></blockquote><p><strong>Documents</strong></p><ul><li><p>Policy Manual.pdf</p></li><li><p>Evaluation Framework.docx</p></li></ul><p>The AI reads those documents for that session only.</p><hr><h3>Option 2: Skill + built-in knowledge (best for repeatable work)</h3><p>The skill is configured with:</p><ul><li><p>Your instructions</p></li><li><p>Evaluation criteria</p></li><li><p>Output template</p></li><li><p>Reference documents or knowledge base</p></li><li><p>Any tools or APIs it needs</p></li></ul><p>Then users simply provide the item to evaluate.</p><p>For example:</p><p><strong>Compliance Review Skill</strong></p><ul><li><p>Knows your company policy manual</p></li><li><p>Knows the scoring rubric</p></li><li><p>Knows the report template</p></li><li><p>Always follows the same process</p></li></ul><p>User:</p><blockquote><p>"Review Proposal A."</p></blockquote><p>The user doesn't need to upload the policy manual or explain the format every time.</p><hr><h3>A useful mental model</h3><p>Think of a skill as having four layers:</p><ol><li><p><strong>Instructions</strong> – What role should the AI play?</p></li><li><p><strong>Knowledge</strong> – What documents, manuals, or reference material should it use?</p></li><li><p><strong>Process</strong> – What steps should it follow?</p></li><li><p><strong>Output</strong> – What format should the results take?</p></li></ol><p>For example:</p>
Component | Example
-- | --
Instructions | "You are a procurement evaluator."
Knowledge | Procurement policy, contract templates, past decisions
Process | Assess → Score → Explain → Recommend
Output | Executive summary + scoring table + recommendations

<p>The user only supplies the new proposal.</p><h3>When to choose which</h3><ul><li><p>If the reference documents change often or are unique to each task, keep them <strong>outside the skill</strong> and upload them with your prompt.</p></li><li><p>If the documents are stable and should always be consulted (e.g., company policies, SOPs, product manuals, style guides), put them <strong>inside the skill as its knowledge base</strong>.</p></li></ul><p>A common enterprise pattern is:</p><ul><li><p><strong>Prompt</strong> = the specific request for this task.</p></li><li><p><strong>Knowledge</strong> = the reference documents.</p></li><li><p><strong>Skill</strong> = the reusable package that combines the instructions, knowledge, workflow, and output format.</p></li></ul><p>This approach keeps each request short while ensuring consistent use of the same trusted reference material.</p></body></html>

Any best practices for writing reusable prompts, skills? Indicates your examples belongs to which category 

<html><head></head><body><p>Yes. The biggest mistake people make is mixing task-specific instructions with reusable rules. The easiest way to decide whether something belongs in a prompt or a skill is to ask: Will this stay the same across many uses?</p><p>If the answer is yes, put it in the skill. If the answer is no, keep it in the prompt.</p><h3>A Practical Framework</h3>
Element | Belongs in
-- | --
Role/persona | Skill (e.g., “You are a procurement analyst”)
Reference knowledge | Skill (e.g., policy manuals, SOPs, style guides)
Evaluation criteria | Skill if stable; Prompt if it changes by project
Process steps | Skill (e.g., analyze → score → explain → recommend)
Output template | Skill if standard; Prompt if customized each time
Task objective | Prompt (e.g., “Review Proposal A”)
Input data | Prompt (e.g., proposal text, transcript, spreadsheet)
Task-specific constraints | Prompt (e.g., “focus on cost risk this time”)

<h3>Best Practices for Reusable Prompts</h3><p>A reusable prompt should contain only the information that changes per use. Keep it short and focused.</p><h3>Template: Reusable Prompt</h3><p>Task</p><p>Review the attached proposal for Project X.</p><p>Objective</p><p>Determine whether it should be approved for Q4 funding.</p><p>Special focus</p><p>Pay extra attention to vendor dependency and implementation timeline.</p><p>Input</p><p>Proposal document attached.</p><h3>Best Practices for Skills</h3><p>A skill should contain the stable operating system for the task:</p><ul><li><p>Role: Who the AI is.</p></li><li><p>Knowledge: What documents and references it should use.</p></li><li><p>Process: The exact steps it should follow.</p></li><li><p>Criteria: How it should evaluate or score.</p></li><li><p>Output: The standard report format.</p></li><li><p>Guardrails: What it should not do and how to handle missing information.</p></li></ul><h3>Template: Skill Instructions</h3><p>Role</p><p>You are a Procurement Review Assistant.</p><p>Knowledge</p><p>Use the procurement policy manual, vendor risk framework, and contract standards as the source of truth.</p><p>Process</p><ul><li><p>Summarize the proposal.</p></li><li><p>Evaluate against procurement criteria.</p></li><li><p>Score each criterion from 1–5.</p></li><li><p>Identify risks and missing information.</p></li><li><p>Provide a recommendation with rationale.</p></li></ul><p>Output Format</p><ul><li><p>Executive summary</p></li><li><p>Scoring table</p></li><li><p>Key strengths</p></li><li><p>Risks and gaps</p></li><li><p>Recommendation</p></li></ul><p>Guardrails</p><ul><li><p>Cite the relevant policy section when making a compliance judgment.</p></li><li><p>If information is missing, state assumptions explicitly.</p></li><li><p>Do not invent facts not present in the proposal or reference documents.</p></li></ul><h3>Example: What Goes Where</h3><p>Skill (built once)</p><ul><li><p>You are a Procurement Review Assistant.</p></li><li><p>Use Procurement Policy v3.2 and Vendor Risk Framework as the source of truth.</p></li><li><p>Evaluate cost, risk, strategic fit, implementation complexity, and compliance.</p></li><li><p>Score each criterion 1–5.</p></li><li><p>Return the standard report format.</p></li><li><p>Cite policy references and identify missing information.</p></li></ul><p>Prompt (changes every time)</p><ul><li><p>Review Proposal A for the CRM migration project.</p></li><li><p>The goal is to decide whether it should be funded this quarter.</p></li><li><p>Pay extra attention to data migration risk and timeline feasibility.</p></li><li><p>The proposal document is attached.</p></li></ul><p>A good design rule is the 80/20 rule:</p><ul><li><p>80% stable instructions → Skill</p></li><li><p>20% changing context → Prompt</p></li></ul><p>This separation makes your AI solutions easier to maintain, more consistent, and more scalable across a team or organization.</p></body></html>


Example of SOP

<html><head></head><body><p>An <strong>SOP (Standard Operating Procedure)</strong> is a good example of knowledge that usually belongs in a <strong>skill</strong>, because it defines a repeatable way of doing work.</p><p>Example:</p><h2>SOP: Customer Complaint Handling Procedure</h2><h3>Purpose</h3><p>Provide a consistent process for handling customer complaints and ensuring timely resolution.</p><h3>Scope</h3><p>Applies to all customer service representatives handling complaints received via email, phone, or web forms.</p><h3>Roles</h3><ul><li><p><strong>Customer Service Agent</strong>: Record complaint details, communicate with customer, attempt resolution.</p></li><li><p><strong>Supervisor</strong>: Review escalated complaints and approve exceptions.</p></li><li><p><strong>Quality Team</strong>: Monitor compliance with this SOP.</p></li></ul><h3>Procedure</h3><h4>Step 1 — Capture Complaint</h4><p>Collect:</p><ul><li><p>Customer name and contact details</p></li><li><p>Complaint category</p></li><li><p>Date received</p></li><li><p>Description of issue</p></li><li><p>Supporting evidence</p></li></ul><h4>Step 2 — Classify Severity</h4>
Level | Criteria | Response Time
-- | -- | --
Critical | Safety issue, legal risk, major service outage | 4 hours
High | Significant customer impact | 1 business day
Medium | Service dissatisfaction | 3 business days
Low | General feedback | 5 business days

<h4>Step 3 — Investigate</h4><ul><li><p>Review customer history</p></li><li><p>Check relevant records</p></li><li><p>Identify root cause</p></li><li><p>Determine corrective action</p></li></ul><h4>Step 4 — Respond</h4><p>Response must include:</p><ul><li><p>Acknowledgement of the issue</p></li><li><p>Explanation of findings</p></li><li><p>Resolution offered</p></li><li><p>Next steps</p></li></ul><h4>Step 5 — Close and Record</h4><p>Update the case management system with:</p><ul><li><p>Resolution outcome</p></li><li><p>Root cause</p></li><li><p>Follow-up actions</p></li><li><p>Customer confirmation</p></li></ul><h3>Quality Rules</h3><ul><li><p>Do not promise compensation without approval.</p></li><li><p>Do not disclose internal investigation details.</p></li><li><p>Escalate legal threats immediately.</p></li></ul><hr><h2>How this becomes a Skill</h2><p><strong>Skill: Customer Complaint Resolution Assistant</strong></p><p><strong>Knowledge</strong></p><ul><li><p>Customer Complaint SOP (above)</p></li><li><p>Compensation policy</p></li><li><p>Escalation matrix</p></li><li><p>Product troubleshooting guides</p></li></ul><p><strong>Instructions</strong></p><blockquote><p>Follow the Customer Complaint SOP. Classify each complaint, determine severity, recommend actions, draft a customer response, and identify escalation requirements.</p></blockquote><p><strong>Input Prompt</strong></p><blockquote><p>"Handle this complaint: [customer complaint details]"</p></blockquote><p><strong>Output</strong></p><pre><code>Complaint Summary:
Severity:
Applicable SOP Steps:
Recommended Action:
Draft Customer Response:
Escalation Required:
</code></pre><hr><p>The SOP itself is <strong>not the skill</strong>. The SOP is the <strong>knowledge/process source</strong> that the skill uses.</p><p>A useful mapping:</p><ul><li><p><strong>SOP</strong> → "How the organisation does the work"</p></li><li><p><strong>Skill</strong> → "How the AI performs that work using the SOP"</p></li><li><p><strong>Prompt</strong> → "What specific case you want the AI to handle now"</p></li></ul><p>So in an enterprise AI setup, a typical pattern is:</p><p><strong>Skill: Customer Service Assistant</strong><br>+<br><strong>Knowledge: Customer Service SOPs, policies, FAQs</strong><br>+<br><strong>Prompt: Handle this specific customer case</strong>.</p></body></html>


Should a skill orchestrates with other skills 

Yes, a skill **can orchestrate other skills**, and this is often a good design pattern for more complex AI systems. However, whether it *should* depends on the complexity and ownership boundaries.

Think of it like software architecture:

* A **simple skill** does one job well.
* An **orchestrator skill** coordinates multiple specialised skills.

## Example: Procurement Review Workflow

Instead of one large "Procurement Assistant" skill doing everything:

```
Procurement Review Skill (Orchestrator)
        |
        ├── Document Extraction Skill
        |
        ├── Compliance Checking Skill
        |
        ├── Risk Assessment Skill
        |
        ├── Financial Analysis Skill
        |
        └── Report Generation Skill
```

The orchestrator decides:

1. What information is needed.
2. Which skill should handle each part.
3. How to combine the outputs.
4. What final response format to produce.

---

## When orchestration is useful

Use an orchestrator skill when:

### 1. The workflow has distinct expertise areas

Example:

**Loan Approval Assistant**

* Identity Verification Skill
* Credit Assessment Skill
* Fraud Detection Skill
* Policy Compliance Skill
* Decision Summary Skill

Each skill can evolve independently.

---

### 2. Different teams own different knowledge

Example:

```
HR Assistant Skill
    |
    ├── Recruitment Skill (Recruitment team owns)
    ├── Payroll Skill (Finance owns)
    ├── Leave Policy Skill (HR owns)
    └── IT Access Skill (IT owns)
```

You avoid one giant skill containing every company rule.

---

### 3. You need reuse

A **Risk Assessment Skill** might be reused by:

* Procurement
* Vendor onboarding
* Project approval
* Investment review

---

## When not to orchestrate

Avoid creating many tiny skills if the workflow is simple.

For example:

❌ Over-engineered:

```
Email Summary Skill
   |
   ├── Sentence Extraction Skill
   ├── Keyword Skill
   ├── Formatting Skill
   └── Tone Adjustment Skill
```

A single well-designed skill is better.

---

## Good skill design principles

### 1. Give each skill a clear responsibility

Good:

> "Assess vendor cybersecurity risk"

Less good:

> "Do everything related to vendors"

---

### 2. Keep skills composable

A skill should have:

* Clear inputs
* Clear outputs
* Minimal assumptions

Example:

**Input**

```
Vendor questionnaire
```

**Output**

```
Risk score
Risk factors
Recommended controls
```

---

### 3. Put orchestration logic in the orchestrator

The sub-skills should not need to know the whole workflow.

Bad:

> Risk Skill decides whether to call Compliance Skill.

Good:

> Procurement Review Orchestrator decides when to call Risk and Compliance Skills.

---

### 4. Avoid circular dependencies

Avoid:

```
Skill A → Skill B → Skill A
```

It creates unpredictable behaviour.

---

A mature AI architecture often looks like this:

```
                 User Prompt
                      |
                      v
             Orchestrator Skill
                      |
     --------------------------------
     |              |               |
 Knowledge     Specialist      Tools/APIs
 Sources        Skills
     |
 Policies, SOPs, Manuals, Data
```

So the short answer:

**Yes, skills should orchestrate other skills when the workflow is complex, multi-domain, or requires reuse. But avoid turning every small step into a separate skill. A good skill boundary usually follows a distinct business capability or expertise area.**


If a skills orchestrates happen, why do we need agent?

<html><head></head><body><p>Great question. The distinction between <strong>skill orchestration</strong> and an <strong>agent</strong> is subtle because both can coordinate actions. The difference is mainly <strong>who is making decisions and how dynamic the workflow is</strong>.</p><p>A simple way to think about it:</p><ul><li><p><strong>Skill orchestration = predefined workflow</strong></p></li><li><p><strong>Agent = autonomous problem solver</strong></p></li></ul><h2>Skill orchestrator</h2><p>A skill orchestrator follows a designed process.</p><p>Example: <strong>Loan Application Review Skill</strong></p><p>Workflow:</p><pre><code>Loan Review Skill
        |
        ├── Extract Documents Skill
        ├── Credit Check Skill
        ├── Compliance Check Skill
        └── Generate Decision Report Skill
</code></pre><p>The sequence is mostly known in advance:</p><ol><li><p>Extract information</p></li><li><p>Check credit</p></li><li><p>Check compliance</p></li><li><p>Produce report</p></li></ol><p>The orchestrator is like a <strong>workflow engine</strong>.</p><hr><h2>Agent</h2><p>An agent has more autonomy. It can decide:</p><ul><li><p>What steps are needed</p></li><li><p>Which tools or skills to use</p></li><li><p>Whether more information is required</p></li><li><p>Whether its answer is good enough</p></li><li><p>How to recover from failure</p></li></ul><p>Example:</p><p><strong>Business Analyst Agent</strong></p><p>User:</p><blockquote><p>"Why did customer churn increase last quarter?"</p></blockquote><p>The agent might decide:</p><ol><li><p>Query CRM data</p></li><li><p>Analyse churn trends</p></li><li><p>Compare against product releases</p></li><li><p>Ask for missing regional data</p></li><li><p>Run a customer segmentation analysis</p></li><li><p>Create a report</p></li></ol><p>The path is not fixed beforehand.</p><hr><h2>Comparison</h2>
  | Skill Orchestrator | Agent
-- | -- | --
Workflow | Predefined | Dynamic
Decision-making | Limited | High
Goal | Execute a process | Achieve an objective
Control | Human-designed | AI-directed within guardrails
Best for | Repeatable operations | Complex investigations
Example | "Process expense claim" | "Find why expenses increased"

<hr><h2>How they work together</h2><p>In mature AI systems, they are often layered:</p><pre><code>                 User
                  |
                  v
               Agent
                  |
        ---------------------
        |         |          |
     Skill A   Skill B   Skill C
        |
   SOP + Knowledge + Tools
</code></pre><p>The <strong>agent is the manager</strong>.<br>The <strong>skills are specialists</strong>.</p><p>Example:</p><p>User:</p><blockquote><p>"Prepare a supplier renewal recommendation."</p></blockquote><p>Agent decides:</p><ul><li><p>"I need contract analysis"</p></li><li><p>"I need risk assessment"</p></li><li><p>"I need financial comparison"</p></li></ul><p>It invokes:</p><pre><code>Contract Review Skill
Risk Assessment Skill
Financial Analysis Skill
Report Writing Skill
</code></pre><hr><h2>A useful analogy</h2><p>Think of a company:</p><ul><li><p><strong>Agent = Project manager</strong></p><ul><li><p>Understands the goal</p></li><li><p>Plans work</p></li><li><p>Assigns tasks</p></li><li><p>Adjusts when things change</p></li></ul></li><li><p><strong>Skill = Specialist employee</strong></p><ul><li><p>Has expertise</p></li><li><p>Follows procedures</p></li><li><p>Produces a specific output</p></li></ul></li><li><p><strong>SOP = Company policy/manual</strong></p><ul><li><p>Defines how work should be done</p></li></ul></li></ul><hr><h2>Design rule</h2><p>Use a <strong>skill</strong> when you can describe the workflow:</p><blockquote><p>"When X happens, do steps A → B → C."</p></blockquote><p>Use an <strong>agent</strong> when the workflow is unknown:</p><blockquote><p>"Achieve this goal; figure out the best way."</p></blockquote><p>Many enterprise AI solutions end up with:<br><strong>Agent (reasoning/orchestration) + Skills (capabilities) + Knowledge (ground truth) + Tools (actions).</strong></p></body></html>


If Ai models are different for each use, capturing as a skill orchestrated agent or just skill orchestration in a single skill is a better design 

<html><head></head><body><p>This is an excellent architecture question. The answer depends on <strong>whether the difference between AI models is a capability choice or just an implementation detail</strong>.</p><p>A good rule:</p><blockquote><p><strong>Do not create agents just because you have different models. Create agents when you need different decision-making behaviour.</strong></p></blockquote><p>Let's break it down.</p><hr><h2>Option 1 — Single skill orchestrating other skills (usually preferred)</h2><p>Use this when the workflow is known and model selection is part of the implementation.</p><p>Example:</p><p><strong>Skill: Contract Review</strong></p><pre><code>Contract Review Skill
        |
        ├── Clause Extraction Skill  → Model A (best at extraction)
        ├── Legal Reasoning Skill   → Model B (best at reasoning)
        └── Summary Skill           → Model C (best at writing)
</code></pre><p>The user does not need to know which model is used.</p><p>The skill designer decides:</p><ul><li><p>Which model is best for each step</p></li><li><p>Which prompt style to use</p></li><li><p>What validation is required</p></li></ul><p>This is often the cleanest enterprise design.</p><p><strong>Use when:</strong></p><ul><li><p>Workflow is predictable</p></li><li><p>Steps are repeatable</p></li><li><p>Outputs are structured</p></li><li><p>Governance matters</p></li></ul><hr><h2>Option 2 — Agent orchestrating skills (when decisions are dynamic)</h2><p>Use an agent when the system needs to decide <strong>how to solve the problem</strong>.</p><p>Example:</p><p>User:</p><blockquote><p>"Assess this acquisition opportunity."</p></blockquote><p>The agent decides:</p><pre><code>Acquisition Analysis Agent
          |
          ├── Financial Analysis Skill
          ├── Market Research Skill
          ├── Legal Review Skill
          ├── Risk Assessment Skill
          └── Investment Memo Skill
</code></pre><p>The agent may choose:</p><ul><li><p>Which skills to call</p></li><li><p>In what order</p></li><li><p>Whether more analysis is needed</p></li><li><p>Whether to ask the user questions</p></li></ul><p><strong>Use when:</strong></p><ul><li><p>The path is not known upfront</p></li><li><p>The problem is open-ended</p></li><li><p>Multiple strategies are possible</p></li></ul><hr><h2>Where do different AI models fit?</h2><p>A common mistake is:</p><blockquote><p>"Model A = Agent A, Model B = Agent B"</p></blockquote><p>Usually that is too low-level.</p><p>A better pattern:</p><pre><code>                Agent (optional)
                     |
              Business Skills
                     |
        --------------------------
        |            |            |
   Skill Prompt   Skill Prompt  Skill Prompt
        |            |            |
     Model A      Model B      Model C
</code></pre><p>The model is a <strong>resource used by the skill</strong>, not the reason for creating a new agent.</p><hr><h2>Example</h2><p>Imagine a customer service system:</p><h3>Bad design</h3><pre><code>GPT-5 Agent
Claude Agent
Gemini Agent
Small Model Agent
</code></pre><p>The architecture follows models, not business functions.</p><hr><h3>Better design</h3><pre><code>Customer Service Agent
          |
          ├── Intent Classification Skill
          |          |
          |       Fast Model
          |
          ├── Policy Lookup Skill
          |          |
          |       RAG Model
          |
          ├── Complaint Resolution Skill
          |          |
          |       Reasoning Model
          |
          └── Response Writing Skill
                     |
                  Language Model
</code></pre><p>The business capability stays stable even if models change.</p><hr><h2>Decision framework</h2>
Question | Choose
-- | --
Is the process fixed? | Skill orchestration
Are model differences only for performance/cost? | Skill orchestration
Does the AI decide the workflow? | Agent
Are there many possible paths? | Agent
Do you need autonomous planning? | Agent
Is governance and predictability critical? | Skill orchestration

<hr><p>For most enterprise use cases, a strong starting architecture is:</p><p><strong>One orchestrating skill → multiple specialised skills → each skill can use the most appropriate model.</strong></p><p>Add an <strong>agent layer only when the problem becomes too variable for a predefined workflow.</strong></p></body></html>

---

The use case here is interviewing the user what the requirements are, create PRD, ask user to review PRDas gate, implementation according to code template of provided, coding according to principles like SOLID, OWASP. write tests and ensure coverage is greater than 85%, evaluate code security, code review and consistent format. 


<html><head></head><body><p>For this use case, I would <strong>not start with a single giant skill</strong> and I would <strong>not make every step a separate agent</strong>. This is a good candidate for an <strong>agent + specialised skills architecture</strong> because the workflow has both:</p><ol><li><p><strong>A known lifecycle</strong> (requirements → PRD → approval → design → code → test → review), and</p></li><li><p><strong>Dynamic reasoning points</strong> (asking clarifying questions, deciding what information is missing, interpreting requirements, resolving trade-offs).</p></li></ol><p>A good design would look like this:</p><pre><code>                 Software Delivery Agent
                         |
        -----------------------------------------
        |             |            |             |
 Requirements     PRD Skill   Development   Quality
 Interview Skill              Skill         Assurance Skill
        |                         |             |
        |                         |             |
  User Context              Coding Skill   Testing Skill
  Discovery                 Security Skill Code Review Skill
                            OWASP Skill   Standards Skill
</code></pre><h2>Why an Agent is appropriate here</h2><p>The agent is valuable because it manages the conversation and gates.</p><p>Example:</p><p>User says:</p><blockquote><p>"I need a customer onboarding system."</p></blockquote><p>The agent decides:</p><ol><li><p>Requirements are incomplete → invoke <strong>Requirements Interview Skill</strong></p></li><li><p>Enough information gathered → generate PRD</p></li><li><p>User approval required → stop and request sign-off</p></li><li><p>Approved → invoke implementation workflow</p></li><li><p>Missing API details → ask user</p></li><li><p>Security concern found → route to security review</p></li></ol><p>The agent manages <strong>state, decisions, and progression</strong>.</p><hr><h1>Suggested Skill Boundaries</h1><h2>1. Requirements Discovery Skill</h2><p>Purpose:</p><blockquote><p>Extract business and technical requirements from the user.</p></blockquote><p>Responsibilities:</p><ul><li><p>Ask structured questions</p></li><li><p>Identify actors</p></li><li><p>Capture functional requirements</p></li><li><p>Capture non-functional requirements</p></li><li><p>Identify constraints</p></li><li><p>Detect ambiguity</p></li></ul><p>Output:</p><pre><code class="language-yaml">requirements:
  business_goal:
  users:
  features:
  constraints:
  assumptions:
  open_questions:
</code></pre><hr><h2>2. PRD Generation Skill</h2><p>Purpose:</p><blockquote><p>Convert requirements into a Product Requirements Document.</p></blockquote><p>Knowledge:</p><ul><li><p>Your PRD template</p></li><li><p>Product standards</p></li><li><p>Architecture guidelines</p></li></ul><p>Output:</p><pre><code>PRD
├── Problem Statement
├── Goals
├── User Stories
├── Functional Requirements
├── Non-functional Requirements
├── Acceptance Criteria
├── Risks
└── Open Questions
</code></pre><p>Important:<br>The agent should enforce:</p><pre><code>PRD Created
      |
      v
USER APPROVAL REQUIRED
      |
      v
Implementation Allowed
</code></pre><p>This is a <strong>human-in-the-loop gate</strong>.</p><hr><h2>3. Implementation Skill</h2><p>Purpose:</p><blockquote><p>Generate production-quality code.</p></blockquote><p>Knowledge:</p><ul><li><p>Code templates</p></li><li><p>Repository conventions</p></li><li><p>Framework standards</p></li><li><p>Architecture patterns</p></li></ul><p>Rules:</p><ul><li><p>SOLID principles</p></li><li><p>Design patterns</p></li><li><p>Error handling</p></li><li><p>Logging standards</p></li><li><p>API conventions</p></li></ul><p>Output:</p><pre><code>Implementation Plan
Code Changes
Architecture Decisions
Dependencies
</code></pre><hr><h2>4. Testing Skill</h2><p>Purpose:</p><blockquote><p>Ensure correctness.</p></blockquote><p>Responsibilities:</p><ul><li><p>Generate unit tests</p></li><li><p>Generate integration tests</p></li><li><p>Identify edge cases</p></li><li><p>Validate coverage</p></li></ul><p>Rules:</p><pre><code>Coverage &gt;= 85%
All critical paths tested
No failing tests
</code></pre><hr><h2>5. Security Review Skill</h2><p>Purpose:</p><blockquote><p>OWASP/security validation.</p></blockquote><p>Knowledge:</p><ul><li><p>OWASP Top 10</p></li><li><p>Internal security standards</p></li><li><p>Secure coding guidelines</p></li></ul><p>Checks:</p><ul><li><p>Injection</p></li><li><p>Authentication</p></li><li><p>Authorization</p></li><li><p>Data exposure</p></li><li><p>Secrets handling</p></li><li><p>Dependency vulnerabilities</p></li></ul><p>Output:</p><pre><code>Security Assessment

Critical:
High:
Medium:
Low:

Recommendation:
PASS / FAIL
</code></pre><hr><h2>6. Code Review Skill</h2><p>Purpose:</p><blockquote><p>Final engineering quality gate.</p></blockquote><p>Checks:</p><ul><li><p>Coding standards</p></li><li><p>Maintainability</p></li><li><p>SOLID adherence</p></li><li><p>Performance issues</p></li><li><p>Naming consistency</p></li><li><p>Documentation</p></li><li><p>Test quality</p></li></ul><hr><h1>Where do models fit?</h1><p>This workflow likely needs different models:</p>
Activity | Model characteristics
-- | --
User interview | Conversational + reasoning
PRD creation | Strong writing + structure
Code generation | Coding-specialised
Security review | Analytical/reasoning
Test generation | Coding + coverage reasoning
Code review | Critical reasoning

<p>Do <strong>not expose models as agents</strong>. Hide them behind skills.</p><p>Example:</p><pre><code>Implementation Skill
        |
        └── Coding Model
</code></pre><p>If tomorrow you replace the coding model, your architecture remains unchanged.</p><hr><h1>Recommended architecture</h1><pre><code>                  AI Software Engineer Agent
                              |
        ------------------------------------------------
        |              |              |                |
 Discovery       Documentation   Engineering      Quality
 Skills             Skills        Skills          Skills
        |              |              |                |
 Interview       PRD Writer     Code Gen       Test Generator
                                  Security      Code Reviewer
                                  OWASP
</code></pre><hr><h1>Key design principle</h1><p>The <strong>agent owns the lifecycle</strong>:</p><blockquote><p>"What should happen next?"</p></blockquote><p>The <strong>skills own expertise</strong>:</p><blockquote><p>"How do I perform this specific activity?"</p></blockquote><p>The <strong>knowledge base owns standards</strong>:</p><blockquote><p>"What rules and templates must be followed?"</p></blockquote><p>For your use case, an <strong>agent orchestrating specialised skills with human approval gates</strong> is the stronger design than a single mega-skill. It will scale better as you add more languages, frameworks, security standards, and delivery processes.</p></body></html>




