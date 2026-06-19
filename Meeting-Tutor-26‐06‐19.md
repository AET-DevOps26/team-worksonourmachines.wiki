# WorksOnOurMachine - Weekly Meeting

## General Info

| Field       | Details |
|-------------|---------|
| Date        | 19.06.26    |
| Time        | 14:00    |
| Location    | DevOps Lecture Building |
| Facilitator | TODO    |
| Note-taker  | TODO |

### Attendance

| Name               | Role/Ownership | Present ✅ / ❌  |
|--------------------|----------------|----------------|
| Julian Wilke       | Client Owner   |   ❌             |
| Amritanshu Sikdar  | Server Owner   |     ✅           |
| Hristina Ivanova   | GenAI Lead     |       ✅         |
| Tobias Klingenberg | Tutor          |         ✅       |

---

  
🎯 Meeting Goals  
  
What we want to accomplish in this meeting. Keep it to 2–4 concrete items.

- [ ] Intro Weekly Meetings
- [ ] Status Updates
- [ ] Next Steps
- [ ] Questions
    - [ ] Please discuss how to handle secrets in Azure, K8 (and locally) -> in K8 storing them in values might expose them to the others (Julian) -> K8s secrets, on the vm,
    - [ ] Do we investigate the pipeline time? -> It shouldnt run for this long, so we should look at it together in our next meeting
    - [ ] How do we fill the Marketplace data and who is responsible? -> fill out type spec for the data
- [ ] **(add any meeting-specific goals here)**

---

  
🚦 Status Updates  
  
A **traffic light system** so teammates get a quick understanding of each team's situation:  
  
- 🔴 **very bad** - big problem / need help urgently  
- 🟡 **not ideal** - some resolvable issues, might need help  
- 🟢 **all great** - no problems, ideal circumstances  
  
Each team fills in one row. Keep entries concise — bullet points are fine.

| Team              | Overall  | Progress (since last meeting) | Challenges / Problems | Next Steps (until next meeting) |
|-------------------|----------|-------------------------------|-----------------------|---------------------------------|
| Julian Wilke      | 🟢/🟡 | PRs got merged, shad/cn initialized, Wireframe suggestion                          | needed to resolve some Podman issues (can't handle nested env statements)                  | Epic 3 -> UI for marketplace                            |
| Amritanshu Sikdar | 🟢/🟡 | Reviewed jumbo PRs, finalized Azure PR | Mostly manageable                  | Need to start server implementation and the EPICs                            |
| Hristina Ivanova  | 🟢/🟡 | LLM Pr got merged, Rancher deployment works now | Pipeline takes almost 20 minutes to run | Continue with LLM issues |

  
  
🗒️ Notes  
  
Free-form notes, decisions, links, screenshots.

---

  
**Next meeting:** 26.06.2026, 14:00