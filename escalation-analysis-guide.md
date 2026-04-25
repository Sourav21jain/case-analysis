# Escalation Analysis Guide

## How to Use This Template

This guide explains how to effectively analyze Salesforce escalations using the dual-temperature approach: **Customer Sentiment** (emotional temperature) and **Urgency/Priority** (business temperature).

---

## Getting Started

### Step 1: Gather Information
Before filling out the template, collect:
1. Complete Salesforce case history
2. All customer comments and internal notes
3. Account information and history
4. Related cases or patterns
5. SLA commitments and current status

### Step 2: Read All Comments Chronologically
- Start from the first comment
- Track how sentiment evolves over time
- Note specific language and tone shifts
- Identify unmet expectations or broken promises

### Step 3: Assess Both Temperatures Independently
- **Sentiment**: How does the customer FEEL?
- **Urgency**: What's the actual BUSINESS IMPACT?

These don't always align! Examples:
- High urgency, low sentiment: Professional tone, production down
- Low urgency, high sentiment: Angry about minor issue due to poor handling
- Both high: Critical issue + angry customer = highest priority

---

## Analyzing Customer Sentiment

### What to Look For

**1. Language Patterns**
- **Angry**: ALL CAPS, exclamation marks!!!, profanity, threats
- **Frustrated**: Repetition of same points, "I've said this before...", "still waiting..."
- **Concerned**: Questions, seeking reassurance, "worried about..."
- **Neutral**: Factual, brief, business-like
- **Satisfied**: Gratitude, acknowledgment of effort

**2. Communication Behavior**
- Frequency of follow-ups (daily, multiple times per day = escalating)
- Length of messages (longer = more frustrated usually)
- Channel escalation (started with email, now calling + social media)
- Involvement of others (cc'ing managers, legal, etc.)

**3. Historical Context**
- First issue with your company? Or pattern of problems?
- Previous escalations resolved well or poorly?
- Relationship quality before this incident

### Sentiment Scoring Tips

**Angry** - Immediate executive attention required
- Explicit threats (cancel contract, legal action, social media)
- Demands to speak to CEO/executives
- Language like "worst experience", "never again", "unacceptable"

**Frustrated** - Manager-level attention needed
- Repeated issues not being addressed
- Broken promises or missed deadlines
- Feeling ignored or deprioritized

**Concerned** - Needs reassurance + clear plan
- Professional but worried tone
- Seeking updates and clarity
- Expressing business risk concerns

**Neutral** - Standard professional engagement
- Factual reporting of issues
- Business-like communication
- No emotional indicators

**Satisfied** - Despite the issue, relationship is intact
- Thanking team for efforts
- Understanding of challenges
- Positive past experience references

---

## Analyzing Business Urgency

### Impact Assessment Framework

**Hot (Critical)** - Drop everything
- Production/revenue-generating systems down
- Customer-facing services unavailable
- Data loss or security breach
- SLA already breached
- Regulatory/compliance violation
- Major revenue at risk (>$100K typically)

**Warm (High)** - Today's priority
- Significant business disruption (workarounds exist)
- Multiple users/departments affected
- SLA breach imminent (within 24 hours)
- High-value account ($50K-$100K at risk)
- Upcoming critical deadline

**Moderate** - This week's priority
- Limited business impact
- Small user group affected
- Workarounds available
- Standard SLA timeline
- Medium account value

**Cool (Low)** - Standard queue
- No immediate business impact
- Enhancement request or future need
- Single user affected
- Ample time to resolve

### Business Impact Calculation

**Questions to Answer**:
1. How many users can't work because of this?
2. What's the revenue impact per day/hour?
3. Is this affecting their customers (cascading impact)?
4. What's the contract value of this account?
5. Are there contractual penalties or SLA credits?
6. Is this affecting brand reputation publicly?

---

## Combining Temperatures into Action

### Priority Matrix

Use this matrix to determine response strategy:

```
                    URGENCY
            Low    Moderate   Warm    Hot
        ┌────────────────────────────────┐
    A   │  P3    │   P2    │  P1   │ P0  │
    n   ├────────────────────────────────┤
    g   │  P3    │   P2    │  P1   │ P0  │
    r   ├────────────────────────────────┤
S   y   │  P3    │   P2    │  P1   │ P0  │
E       ├────────────────────────────────┤
N   F   │  P3    │   P2    │  P2   │ P1  │
T   r   ├────────────────────────────────┤
I   u   │  P3    │   P2    │  P2   │ P1  │
M   s   ├────────────────────────────────┤
E   t   │  P3    │   P2    │  P2   │ P1  │
N   r   ├────────────────────────────────┤
T   a   │  P3    │   P3    │  P2   │ P2  │
    t   ├────────────────────────────────┤
    e   │  P3    │   P3    │  P2   │ P2  │
    d   ├────────────────────────────────┤
        │  P3    │   P3    │  P3   │ P2  │
    N   ├────────────────────────────────┤
    e   │  P3    │   P3    │  P3   │ P2  │
    u   ├────────────────────────────────┤
    t   │  P3    │   P3    │  P3   │ P2  │
    r   ├────────────────────────────────┤
    a   │  P3    │   P3    │  P3   │ P3  │
    l   ├────────────────────────────────┤
        │  P3    │   P3    │  P3   │ P3  │
    S   ├────────────────────────────────┤
    a   │  P3    │   P3    │  P3   │ P3  │
    t   └────────────────────────────────┘
```

**Key Insight**: An angry customer with a low-urgency issue needs different handling than a neutral customer with a critical issue.

---

## Comment Analysis Deep Dive

### What to Extract from Comments

**1. Explicit Requests**
- What exactly is the customer asking for?
- What timeline did they specify?
- What would constitute success for them?

**2. Implicit Needs**
- Are they asking for technical resolution or reassurance?
- Do they need communication or action?
- Is this about the issue or how it's been handled?

**3. Pattern Recognition**
Look for:
- **Repetition**: Same question asked multiple times = not being heard
- **Escalation**: Asking for managers, threatening action
- **Details**: Specific examples, screenshots, logs = engaged customer trying to help
- **Vagueness**: Generic complaints may indicate frustration with process, not technical issue

### Red Flags in Comments

🚩 **Immediate Escalation Triggers**:
- "I'm contacting my lawyer"
- "I'm posting this on social media"
- "I'm escalating to [executive name]"
- "I'm canceling our contract"
- "This is my final attempt before..."
- References to regulatory bodies (BBB, FTC, etc.)

🚩 **Sentiment Deterioration**:
- Started professional, now emotional
- Increasing frequency of follow-ups
- Shorter, more terse messages
- From questions to demands

🚩 **Trust Breakdown**:
- "I don't believe..."
- "You said before but..."
- "I've lost confidence..."
- Requesting everything in writing
- CC'ing legal/procurement

---

## Creating Effective Action Plans

### Immediate Actions (24 Hours)

**Must Include**:
1. **Acknowledgment**: Respond to customer acknowledging their concern
2. **Ownership**: Assign a single point of contact
3. **Timeline**: Give specific next update time (not "soon" or "working on it")
4. **Escalation**: Loop in appropriate stakeholders internally

**Template Response Structure**:
```
1. Acknowledge: "I understand this is impacting your [specific business operation]"
2. Empathize: "I recognize your frustration with [specific issue]"
3. Own: "I'm personally overseeing this and will be your single point of contact"
4. Action: "Here's what we're doing right now: [specific steps]"
5. Timeline: "I will update you by [specific date/time] with [specific information]"
6. Commitment: "I will not let this fall through the cracks"
```

### De-escalation Strategies

**For Angry Customers**:
- Executive outreach (VP or C-level if high-value account)
- Immediate call (don't email)
- Service credits or compensation consideration
- Fast-track resolution with dedicated resources

**For Frustrated Customers**:
- Manager-level call to rebuild trust
- Clear communication plan with frequent updates
- Demonstrate learning from their feedback
- Offer visibility into resolution progress

**For Concerned Customers**:
- Detailed action plan with milestones
- Regular status updates
- Technical deep-dive if requested
- Reassurance with data/evidence

---

## Common Pitfalls to Avoid

### Analysis Mistakes

❌ **Confusing sentiment with urgency**
- "Customer is angry" ≠ "Issue is critical"
- Assess business impact independently

❌ **Ignoring trends**
- One neutral comment doesn't mean customer isn't escalating
- Look at the trajectory, not just current state

❌ **Dismissing "unreasonable" customers**
- High emotion = high stakes for them
- Understand why they feel this way

❌ **Only reading the latest comment**
- Context is in the history
- Broken promises are often in previous threads

### Response Mistakes

❌ **Template responses to escalations**
- Personalize every response
- Reference specific details from their comments

❌ **Making promises you can't keep**
- Under-promise, over-deliver
- Be honest about constraints

❌ **Defensive or explaining why it's not your fault**
- Customer doesn't care whose fault it is
- Own the relationship

❌ **Asking customer to do work**
- Don't ask them to "try this" without trying it yourself first
- Don't request information already in the case

---

## Metrics to Track

### Escalation Health Metrics

Track these for continuous improvement:

1. **Time to Analysis**: How quickly was escalation assessed?
2. **Time to First Response**: After escalation, how fast did we respond?
3. **Sentiment Recovery Rate**: % of angry customers who became neutral/satisfied
4. **SLA Compliance**: Are we meeting escalation SLAs?
5. **Re-escalation Rate**: Do cases escalate again after initial resolution?
6. **Root Cause Categories**: What's causing most escalations?

### Quality Metrics

- **Analysis Accuracy**: Was initial assessment correct?
- **Resolution Time vs. Estimate**: Did we hit our committed timeline?
- **Customer Satisfaction Post-Resolution**: CSAT/NPS scores
- **Churn Prevention**: Did we save the account?

---

## Case Studies

### Example 1: High Sentiment, Low Urgency

**Scenario**: Customer is extremely angry about a typo in the UI that's been there for 6 months.

**Analysis**:
- Sentiment: Angry (they feel ignored, it's been reported before)
- Urgency: Cool (minor UI issue, no business impact)
- **Priority**: P2 (not the typo itself, but the relationship)

**Action**: 
- Manager calls to apologize for dropped ball
- Fix the typo immediately (low effort)
- Review why it wasn't fixed before
- Follow up after fix deployed

**Outcome**: Relationship restored, customer feels heard, minimal effort fix

---

### Example 2: Low Sentiment, High Urgency

**Scenario**: Professional, calm customer reports production database connection failing.

**Analysis**:
- Sentiment: Neutral (professional, factual)
- Urgency: Hot (production down, revenue impact)
- **Priority**: P0 (critical business impact)

**Action**:
- Immediate technical team assignment
- Frequent technical updates (every 30 min)
- Executive awareness but don't distract customer with calls
- Post-mortem and prevention plan

**Outcome**: Technical resolution, maintain professional relationship

---

### Example 3: High Sentiment, High Urgency

**Scenario**: Angry customer, production critical system down for 8 hours, feeling ignored.

**Analysis**:
- Sentiment: Angry (multiple unanswered escalations)
- Urgency: Hot (significant revenue loss)
- **Priority**: P0 (perfect storm)

**Action**:
- C-level immediate call
- War room with all hands
- Hourly updates minimum
- Service credits/compensation
- Dedicated support for 30 days post-resolution
- Executive business review scheduled

**Outcome**: Account saved, relationship rebuilt, process improvements identified

---

## Quick Decision Tree

```
Start: New Escalation Received
│
├─→ Is production/revenue impacted NOW?
│   ├─→ Yes → Urgency = Hot
│   └─→ No → Continue assessment
│
├─→ Check customer comments:
│   ├─→ Threats/demands/ALL CAPS? → Sentiment = Angry
│   ├─→ "Still waiting"/"repeatedly"? → Sentiment = Frustrated  
│   ├─→ Professional/factual? → Sentiment = Neutral
│   └─→ Understanding/patient? → Sentiment = Satisfied
│
├─→ Combine scores using Priority Matrix
│
├─→ Assign Priority (P0-P3)
│
├─→ Execute action plan:
│   ├─→ P0: Drop everything, executive involvement
│   ├─→ P1: Today's priority, manager involvement
│   ├─→ P2: This week, standard escalation process
│   └─→ P3: Normal queue
│
└─→ Document analysis in template
```

---

## Best Practices

### Do's ✅

✅ **Read every comment** - Don't skip the history
✅ **Assess objectively** - Use the framework, not gut feeling  
✅ **Document thoroughly** - Future you (or colleagues) will need this
✅ **Update regularly** - Temperature changes as situation evolves
✅ **Learn from patterns** - Track common root causes
✅ **Communicate proactively** - Update before they ask
✅ **Involve the right people** - Match stakeholder level to priority
✅ **Follow through** - Do what you say you'll do, when you say it

### Don'ts ❌

❌ **Don't assume** - Verify business impact with questions
❌ **Don't delay** - Analyze escalations within 1 hour of receipt
❌ **Don't sugarcoat** - Be honest about severity in internal docs
❌ **Don't over-promise** - Conservative timelines prevent re-escalation
❌ **Don't ignore emotion** - Sentiment impacts churn as much as resolution
❌ **Don't work in silos** - Share analysis with account team
❌ **Don't forget follow-up** - Circle back after resolution to confirm
❌ **Don't take it personally** - Stay professional, even with angry customers

---

## Templates for Common Scenarios

### Internal Escalation Summary (for leadership)

```
ESCALATION ALERT: [Case #]

Customer: [Name] ([Account Value])
Temperature: [Sentiment] / [Urgency]
Priority: [P0-P3]
Risk: [Churn/Revenue/Reputation]

Issue Summary: [2-3 sentences]

Root Cause: [What went wrong]

Immediate Actions:
1. [Action, Owner, Timeline]
2. [Action, Owner, Timeline]

Next Update: [Date/Time]

Ask: [What you need from leadership]
```

### Customer Update Template

```
Subject: [Case #] - Update on [Issue Description]

Hi [Customer Name],

I wanted to provide you with an update on [issue].

**Current Status**:
[Specific details on what's been done]

**What We've Learned**:
[Root cause or findings so far]

**Next Steps**:
1. [Specific action with timeline]
2. [Specific action with timeline]

**My Commitment**:
I will [specific commitment with date/time].

I understand [acknowledge their concern/impact], and I'm personally ensuring this gets the attention it deserves.

Please don't hesitate to reach out to me directly at [phone] if you have any questions or concerns.

[Your Name]
[Title]
[Contact Info]
```

---

## Continuous Improvement

### Weekly Review

Review all escalations from the week:
- What patterns emerged?
- Which root causes are recurring?
- How accurate were initial assessments?
- Did any cases re-escalate?
- What preventive actions can we take?

### Monthly Trends

- Escalation volume trending up or down?
- Which products/features generate most escalations?
- Are response times improving?
- Sentiment recovery rate trends
- Churn rate from escalated accounts

### Quarterly Actions

- Update template based on lessons learned
- Training for team on common scenarios
- Process improvements from root causes
- Celebrate wins (saved accounts, fast resolutions)

---

## Getting Help

If you're unsure about:
- **Severity assessment**: Consult with manager or account team
- **Technical urgency**: Loop in technical lead for impact assessment
- **Account risk**: Check with sales/CSM on relationship status
- **Legal/compliance**: Immediately involve legal team
- **Executive escalation**: When in doubt, escalate up - better safe than sorry

Remember: **It's better to over-escalate than to miss a critical situation.**

---

*Last Updated: 2026-04-25*
