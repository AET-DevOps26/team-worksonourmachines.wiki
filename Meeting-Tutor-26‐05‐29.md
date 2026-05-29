# WorksOnOurMachine - Weekly Meeting

## General Info

| Field       | Details |
|-------------|---------|
| Date        | 29.05.26    |
| Time        | 14:00    |
| Location    | DevOps Lecture Building |
| Facilitator | TODO    |
| Note-taker  | Julian Wilke |

### Attendance

| Name               | Role/Ownership | Present ✅ / ❌  |
|--------------------|----------------|----------------|
| Julian Wilke       | Client Owner   | ✅               |
| Amritanshu Sikdar  | Server Owner   | ✅               |
| Hristina Ivanova   | GenAI Lead     | ❌               |
| Tobias Klingenberg | Tutor          | ✅               |

---

  
🎯 Meeting Goals  
  
What we want to accomplish in this meeting. Keep it to 2–4 concrete items.

- [ ] Intro Weekly Meetings
- [ ] Status Updates
- [ ] Next Steps
  - [ ] Azure Setup: Terraform to create one VM on Azure, Ansible to create an application user and install Docker (both from local computer); docker compose drauf laufen lassen (Azure and K8 are independent) @Adi
  - [ ] K8s Setup: deploy to Rancher @Hrisi
  - [ ] fill in the first 3 epics with issues -> creeate tickets with rough todos @all
- [ ] Questions
  - [ ] Can we somehow clarify more exactly what is needed for the K8s deployment? The Artemis discussion was unclear to me... (Hristina) -> Artemis discussion was not for K8 but for Azure
- [ ] Miscellaneous
  - [ ] Let's remove the "on PR" in the CI -> @Julian
  - [ ] Communication: when ill/not able to do what was said -> write so others can plan -> blocked in project

---

  
🚦 Status Updates  
  
A **traffic light system** so teammates get a quick understanding of each team's situation:  
  
- 🔴 **very bad** - big problem / need help urgently  
- 🟡 **not ideal** - some resolvable issues, might need help  
- 🟢 **all great** - no problems, ideal circumstances  
  
Each team fills in one row. Keep entries concise — bullet points are fine.

| Team              | Overall  | Progress (since last meeting) | Challenges / Problems | Next Steps (until next meeting) |
|-------------------|----------|-------------------------------|-----------------------|---------------------------------|
| Julian Wilke       | 🟡 | NPM updates; pause as planned for others to catch up; but also blocked | completely blocked by missing keycloak and API communications | as last meeting (keycloak, API communication; after both starting with first UI mocks) |
| Amritanshu Sikdar | 🟡 | Keycloak implemented; Backlog created; Keycloak demo created; Postgres now uses `docker-compose`; Added persisted dummy data for initial working | Administrative issues blocking up my time; Need a meeting from the team to refine the Project Backlog | Start implementing the actual server with all the defined API Spec; Add sub-issues to the backlog and refine them together with the team |
| Hristina Ivanova  | 🟢 | add auto-generated endpoint for AI, add code quality checks for AI component, add ci pipeline | None                  | Look into K8s/ rancher TODOs, try setting up the local model with ollama |
  
  
🗒️ Notes  
  
From Amritanshu: Realised that the client-side development doesn't have to be blocked completely because of Keycloak. Things like designing the frontend, creating the scaffolds without API calls and other routing related stuff can definitely be done regardless. Anyway, not relevant anymore since Keycloak is now implemented into the project.

From Hristina: I have a presentation today from my practical course and won't be able to attend the lecture and the meeting. Also couldn't attend the K8s workshop sadly. As typically the prof gives us a deadline in the end of each lecture, we might need to adjust the next TODOs according to that.

---

  
**Next meeting:** 05.06.2026, 14:00