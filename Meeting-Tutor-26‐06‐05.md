# WorksOnOurMachine - Weekly Meeting

## General Info

| Field       | Details |
|-------------|---------|
| Date        | 05.06.26    |
| Time        | 14:00    |
| Location    | DevOps Lecture Building |
| Facilitator | TODO    |
| Note-taker  | Julian Wilke |

### Attendance

| Name               | Role/Ownership | Present ✅ / ❌  |
|--------------------|----------------|----------------|
| Julian Wilke       | Client Owner   | ✅               |
| Amritanshu Sikdar  | Server Owner   |   ✅             |
| Hristina Ivanova   | GenAI Lead     |      ❌          |
| Tobias Klingenberg | Tutor          |     ✅           |

---

  
🎯 Meeting Goals  
  
What we want to accomplish in this meeting. Keep it to 2–4 concrete items.

- [ ] Intro Weekly Meetings
- [ ] Status Updates
- [ ] Next Steps
    - [ ] Azure Setup: Terraform to create one VM on Azure, Ansible to create an application user and install Docker (both from local computer); docker compose drauf laufen lassen (Azure and K8 are independent) @Adi
    - [ ] Fill in the issues for first 3 epics @Adi
    - [ ] Put k8 on Rancher @Hrisi
- [ ] Questions
    - [ ] comments -> mostly only the non obvious functions and critical sections
    - [ ] how to connect PR best to issue -> @Adi is checking auto connection
- [ ] Finish of epic 1
    - Define shared ID, timestamp, pagination, filtering, and error response conventions.
    - Add baseline health checks and request logging for all server microservices.
    - Add local test data seed setup for students, tutors, modules, topics, and communication entities.


---

  
🚦 Status Updates  
  
A **traffic light system** so teammates get a quick understanding of each team's situation:  
  
- 🔴 **very bad** - big problem / need help urgently  
- 🟡 **not ideal** - some resolvable issues, might need help  
- 🟢 **all great** - no problems, ideal circumstances  
  
Each team fills in one row. Keep entries concise — bullet points are fine.

| Team              | Overall  | Progress (since last meeting) | Challenges / Problems | Next Steps (until next meeting) |
|-------------------|----------|-------------------------------|-----------------------|---------------------------------|
| Julian Wilke       | 🟢 | backlog, reverse-proxy, keycloak (WIP), documentation, CI | keycloak new approach with open-id | finish keycloak, UI                            |
| Amritanshu Sikdar | 🟢 | Keycloak up and running with a local working setup. | PR Review took a bit too longer than expected. Maybe future reviews could include a code change suggestion. | API-driven development as mentioned in the lecture today. Refine the backlog. |
| Hristina Ivanova  | 🟢 | Set up ollama locally with a chat endpoint, k8s deployment is set up locally, pods run locally | Waiting for rancher to be available so that I can create the PR | Continue with Helm/Rancher deployment and including it in the pipeline, continue with issues from epic 5 |

  
  
🗒️ Notes  
  
Free-form notes, decisions, links, screenshots.

---

  
**Next meeting:** 12.06.2026, 14:00