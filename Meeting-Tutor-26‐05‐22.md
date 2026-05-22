# WorksOnOurMachine - Weekly Meeting

## General Info

| Field       | Details |
|-------------|---------|
| Date        | 22.05.26    |
| Time        | 14:00    |
| Location    | DevOps Lecture Building |
| Facilitator | TODO    |
| Note-taker  | Julian Wilke |

### Attendance

| Name               | Role/Ownership | Present ✅ / ❌  |
|--------------------|----------------|----------------|
| Julian Wilke       | Client Owner   |  ✅             |
| Amritanshu Sikdar  | Server Owner   |  ✅             |
| Hristina Ivanova   | GenAI Lead     |  ✅             |
| Tobias Klingenberg | Tutor          |  ✅             |

---

  
🎯 Meeting Goals  
  
What we want to accomplish in this meeting. Keep it to 2–4 concrete items.

- [ ] Intro Weekly Meetings
- [ ] Status Updates
- [ ] Next Steps
    - [ ] Backlog -> @Adi is creating it at WE
    - [ ] Keycloak -> @Adi is setting it up at WE
    - [ ] Hook up all APIs -> working communication -> @everyone
         - auto generate server via api npm commands from spec -> hook it up to the generate command
         - connect your API controllers to the auto generated code
    - [ ] CI deployment -> @Hrisi is starting
         - code quality checks: lint, (format; should be in lint), test
         - Rancher K8 deployment -> K8 configs -> PoC to run the apps on AET infra
         - how to deal with secrets
         - document what you have learned in the wiki
    - [ ] Deployment -> we will see whether to do it starting next week or after next meeting
    - [ ] Which reverse proxy -> @Julian is choosing one for the dev setup; Prod is done later on for K8s
- [ ] Questions
- [ ] How can we synchronize better -> how do we prevent needing to do everything on Thursdays
- [ ] How do we resolve dependabot updates

---

  
🚦 Status Updates  
  
A **traffic light system** so teammates get a quick understanding of each team's situation:  
  
- 🔴 **very bad** - big problem / need help urgently  
- 🟡 **not ideal** - some resolvable issues, might need help  
- 🟢 **all great** - no problems, ideal circumstances  
  
Each team fills in one row. Keep entries concise — bullet points are fine.

| Team              | Overall  | Progress (since last meeting) | Challenges / Problems | Next Steps (until next meeting) |
|-------------------|----------|-------------------------------|-----------------------|---------------------------------|
| Julian Wilke       | 🟢/🟡 | wiki synced, npm security (will just continue doing them), local dev setup, multi-stage client Docker done (mostly already done before last meeting) | Backlog, Keycloak, Time -> local setup took longer to improve, missing exact next steps as group | Keycloak integration, Communication with other services, Frontend mocks |
| Amritanshu Sikdar | 🟡 | Mostly readings and self-education on the topic. Couldn't achieve something tangible due to personal constraints.| Mostly administrative burden on the personal side. | Start implementing immediately all of the knowledge gathered in the past week. |
| Hristina Ivanova  | 🟢/🟡 | update umls since our last meeting, setup things (Dockerfile, tsp etc.) for GenAI component| Less knowledge about how whole setup works -> need to spend more time understanding the full picture | endpoint auto-generate, setup the local model, start implementation |

  
  
🗒️ Notes  
  
Free-form notes, decisions, links, screenshots.

---

  
**Next meeting:** 29.05.26, 14:00