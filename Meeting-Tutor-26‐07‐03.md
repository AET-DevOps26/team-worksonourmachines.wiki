# WorksOnOurMachine - Weekly Meeting

## General Info

| Field       | Details |
|-------------|---------|
| Date        | 03.07.26    |
| Time        | 14:00    |
| Location    | DevOps Lecture Building |
| Note-taker  | Julian Wilke |

### Attendance

| Name               | Role/Ownership | Present ✅ / ❌  |
|--------------------|----------------|----------------|
| Julian Wilke       | Client Owner   |   ✅             |
| Amritanshu Sikdar  | Server Owner   |     ✅           |
| Hristina Ivanova   | GenAI Lead     |       ✅         |
| Tobias Klingenberg | Tutor          |         ✅       |

---

  
🎯 Meeting Goals  
  
What we want to accomplish in this meeting. Keep it to 2–4 concrete items.

- [ ] Intro Weekly Meetings
- [ ] Status Updates
- [ ] Next Steps from previous meeting
    - [x] K8 merging @hrisi
    - [x] Azure @adi
    - [x] define APIs
    - [ ] Observability @adi
    - [ ] Security @everyone in their part
        - [x] Julian
        - [ ] Adi
        - [ ] Hrisi
    - [ ] "long term goal": in 2-3 (tbd) weeks, we need to have all flows ready implemented -> ASAP ~31.7~ **17.7.**
    - [x] Swagger UI @Julian
    - [ ] PoC AI flow -> we need to align on this in todays meeting I think.
- [ ] Next Steps (Deadline PR created 07. EoD)
    - [ ] Observability
    - [ ] Servers + DB
    - [ ] Azure Merging
    - [ ] AI PoC: Rewrite Readme
    - [ ] AI impl: UML change, API addition, Python controller incl. data fetching, Prompt
    - [ ] Documentation: is everything documented
    - [ ] Tests: Unit testing (Integration testing in next meeting)
    - [ ] marketplace UI
    - [ ] Chat UI
- [ ] Questions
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
| Julian Wilke       | my progress 🟢 overall 🟡/🔴 | merged shad/cn + app shell; opened + merged: student UI, mock server, modules UI, apis; opened: security, api-ui, tutors UI; much PR review | A lot of time for the project (mind. 2h/day + WE)                 | marketplace UI, chat UI                            |
| Amritanshu Sikdar | 🟢 | Made Azure setup production ready (hardening). Researched on production way for Spring Boot Microservices. | Heavy research overhead on the best way to do it. Very time consuming. Finally resolved to using the basic Docker documentation as a fool-proof method. | Eventually implement the same ideology for the K8s hardening. Implement microservices server research. |
| Hristina Ivanova  | 🟡 | AI  POC, architectures issue | IMO we fail to prioritize tasks for finishing the project, and focus first on extra nice tasks, leading to the team not moving forward with anything and spending extra time. This also conflicts with my personal way of work.  | finish with the AI component, add tests |


🗒️ Notes  
  
Hristina: Already spending 10+ hours a week on this 3ects project (more than I even spend on my practical), This course is not my first priority, neither is having a 1.0. I am not able to keep up with all of the extra tasks as of right now and would like to discuss this further. How do we proceed in the next 2 weeks, as we all have differing goals and views for this. The uneven workload, comes mainly from this imo.

---

  
**Next meeting:** 10.07.2026, 14:00