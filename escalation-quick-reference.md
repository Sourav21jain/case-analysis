# Escalation Analysis Quick Reference Card

## 🌡️ Temperature Assessment (60-Second Method)

### Step 1: Read Latest Comment - What's the TONE?

| If you see... | Sentiment = |
|---------------|-------------|
| Threats, ALL CAPS, "unacceptable", "cancel" | 🔴 **ANGRY** |
| "Still waiting", "repeatedly told", "disappointed" | 🟠 **FRUSTRATED** |
| "Urgent", "worried", "need help ASAP" | 🟡 **CONCERNED** |
| Factual, brief, business-like | ⚪ **NEUTRAL** |
| "Thank you", "appreciate", understanding | 🟢 **SATISFIED** |

### Step 2: Assess Business Impact - What's BROKEN?

| If this is true... | Urgency = |
|-------------------|-----------|
| Production down, revenue stopped, customers can't work | 🔥 **HOT** |
| Major disruption, workarounds exist, SLA at risk | ⚠️ **WARM** |
| Limited impact, small group affected | 📋 **MODERATE** |
| No immediate impact, future need | ❄️ **COOL** |

### Step 3: Cross-Reference Priority

|  | Hot 🔥 | Warm ⚠️ | Moderate 📋 | Cool ❄️ |
|---|---|---|---|---|
| **Angry 🔴** | P0 | P1 | P1 | P2 |
| **Frustrated 🟠** | P1 | P1 | P2 | P2 |
| **Concerned 🟡** | P1 | P2 | P2 | P3 |
| **Neutral ⚪** | P2 | P2 | P3 | P3 |
| **Satisfied 🟢** | P2 | P3 | P3 | P3 |

---

## ⏰ Response Time Targets

- **P0 (Critical)**: < 2 hours
- **P1 (High)**: < 4 hours  
- **P2 (Medium)**: < 24 hours
- **P3 (Standard)**: Per SLA

---

## 🚨 Immediate Escalation Triggers

**Involve Executive Leadership If**:
- ☐ Customer mentions legal action, lawsuit, regulatory complaint
- ☐ Customer threatens to go to social media/press
- ☐ Customer demands to speak to CEO/executive
- ☐ Account value > $500K and threatening to cancel
- ☐ SLA breach on critical account
- ☐ Security/data breach involved
- ☐ Regulatory/compliance violation

**Action**: Call within 1 hour, don't email.

---

## 📊 Sentiment Keywords Cheat Sheet

### 🔴 Angry
`unacceptable` `furious` `disgusted` `appalled` `cancel` `lawsuit` `social media` `worst` `never again` `breach of contract` `refund` `incompetent`

### 🟠 Frustrated  
`disappointed` `still waiting` `repeatedly` `keep telling` `no response` `ignored` `fed up` `multiple times` `broken promise` `unprofessional`

### 🟡 Concerned
`worried` `concerning` `need help` `urgent` `ASAP` `important` `please advise` `time-sensitive` `critical deadline`

### 🔥 Urgency (Hot)
`production down` `system outage` `can't work` `losing money` `customers affected` `emergency` `crisis` `immediate` `business stopped`

---

## 📝 5-Minute Analysis Checklist

**Must Answer**:
1. ☐ What is the customer's emotional state RIGHT NOW?
2. ☐ What is the actual business impact in $$$ or users?
3. ☐ How long has this been going on?
4. ☐ What commitments were made and missed?
5. ☐ Is sentiment getting worse or better?
6. ☐ Who needs to be involved based on priority?
7. ☐ What's my immediate action in next 2 hours?

---

## 🎯 First Response Template

```
Hi [Name],

I understand [specific issue] is [business impact]. 
I recognize your [emotion - frustration/concern].

I'm [Your Name], and I'm personally overseeing this as 
your single point of contact.

What we're doing RIGHT NOW:
• [Specific action 1]
• [Specific action 2]

I will update you by [SPECIFIC TIME] with [WHAT INFO].

My direct line: [Phone]

[Your Name]
```

**Send within**: 
- P0: 2 hours
- P1: 4 hours
- P2: 24 hours

---

## 🔍 Red Flags in Comment History

**🚩 Pattern Recognition**:
- Same question asked 3+ times = **NOT BEING HEARD**
- Comments getting shorter/terser = **LOSING PATIENCE**
- Time between comments decreasing = **ESCALATING URGENCY**
- Started asking questions, now making demands = **TRUST BREAKDOWN**
- CC'ing new people (legal, execs) = **WIDENING SCOPE**

**Action**: Address the PATTERN, not just the question.

---

## 💡 De-escalation Playbook

### For P0 Escalations:
1. **0-2 hours**: Executive calls customer
2. **Hour 1**: War room with technical + account team
3. **Every 2 hours**: Update customer (even if "no change")
4. **Resolution**: Root cause analysis + prevention plan
5. **Post-resolution**: Business review, service credits discussion

### For P1 Escalations:
1. **0-4 hours**: Manager calls customer  
2. **Hour 2**: Technical team assigned, action plan created
3. **Daily**: Update customer with progress
4. **Resolution**: Follow-up call to confirm satisfaction
5. **Post-resolution**: Case study on what went wrong

---

## 🎓 Common Mistakes to Avoid

❌ **"We're working on it"** → ✅ **"John is analyzing logs now, will have root cause by 3pm"**

❌ **"This is a priority"** → ✅ **"I'm meeting with engineering team at 2pm to escalate"**

❌ **"Soon"** → ✅ **"By 5pm EST today"**

❌ **"We apologize for the inconvenience"** → ✅ **"I apologize that this is costing you revenue"**

❌ **"Can you try..."** → ✅ **"I tested this on my end, here's what I found"**

❌ **Generic template response** → ✅ **Reference specific details from THEIR comments**

---

## 📞 Who to Call When

| Priority | Call | Within | Purpose |
|----------|------|--------|---------|
| P0 | VP/C-level | 1 hour | Customer call |
| P0 | Account team | 30 min | Context & history |
| P0 | Technical lead | 15 min | War room |
| P1 | Director/Manager | 2 hours | Customer call |
| P1 | Senior engineer | 1 hour | Technical resolution |
| P2 | Account CSM | 4 hours | Coordination |
| P2 | Support lead | 2 hours | Assignment |

---

## 🔄 Update Frequency

| Priority | Update Customer | Update Leadership |
|----------|----------------|-------------------|
| P0 | Every 2-4 hours | Every update |
| P1 | Daily | Daily summary |
| P2 | Every 2-3 days | Weekly rollup |
| P3 | Per SLA | Monthly metrics |

**Golden Rule**: Update BEFORE they ask for one.

---

## 📈 Success Metrics

**You did it right if**:
- ✅ Customer thanked you for handling
- ✅ Sentiment improved (angry → neutral or better)
- ✅ No re-escalation within 30 days
- ✅ Account renewed/didn't churn
- ✅ Customer became reference/advocate

**Warning signs**:
- ⚠️ Customer still asking for updates
- ⚠️ Same issue escalated again
- ⚠️ Customer asking for different point of contact
- ⚠️ Legal/procurement now involved

---

## 🆘 When You're Stuck

**Escalate to your manager if**:
- You don't have technical knowledge to assess urgency
- Customer is asking for compensation/credits
- Legal implications involved
- You've made a commitment you can't keep
- Customer explicitly asked for your manager
- You're emotionally affected and need support

**Remember**: Better to over-escalate than miss a critical case.

---

## 💼 Account Value Context

| Annual Contract Value | Risk Level | Executive Involvement |
|----------------------|------------|---------------------|
| $1M+ | Critical | C-level within 2 hours |
| $500K - $1M | High | VP within 4 hours |
| $100K - $500K | Medium | Director within 8 hours |
| < $100K | Standard | Manager as needed |

**But**: Even small accounts can become reputation/legal risks. Assess all factors.

---

## 🎯 The One Thing to Remember

> **The customer's perception IS the reality.**
> 
> If they feel ignored, they ARE being ignored.  
> If they feel this is critical, it IS critical.  
> If they feel you don't care, you DON'T care.
>
> Your job is to change that perception with ACTION and COMMUNICATION.

---

## 📋 60-Second Action Plan

1. **Read all comments** (30 sec)
2. **Rate sentiment + urgency** (10 sec)
3. **Determine priority** (5 sec)
4. **Identify who to call** (5 sec)
5. **Draft immediate response** (10 sec)
6. **TAKE ACTION** (NOW!)

---

*Print this and keep at your desk. Review before analyzing any escalation.*

**Last Updated**: 2026-04-25
