# WorksOnOurMachine - Weekly Meeting

## General Info

| Field       | Details |
|-------------|---------|
| Date        | 12.06.26    |
| Time        | 14:00    |
| Location    | DevOps Lecture Building |
| Facilitator | TODO    |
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
- [ ] Info: Julian won't participate in next weeks meeting
- [ ] Next Steps from lasts meeting (I - Julian - would like to introduce this category)
     - [ ] Azure Setup: Terraform to create one VM on Azure, Ansible to create an application user and install Docker (both from local computer); docker compose drauf laufen lassen (Azure and K8 are independent) @Adi
     - [ ] Fill in the issues for first 3 epics @Adi
     - [ ] Put k8 on Rancher @Hrisi
- [ ] Next Steps
    - [ ] meeting to align on marketplace APIs -> postponed one week after next meeting
- [ ] Questions
    - [ ] How do we get PR review times down?
    - [ ] Can we get the lg-... key for Logos
    - [ ] LM studio dependency -> is this a problem? Should we have a local running one in a container as backup for easy setup? How in Azure?
    - [ ] How long do we keep Azure running, when do we start it?

---

  
🚦 Status Updates  
  
A **traffic light system** so teammates get a quick understanding of each team's situation:  
  
- 🔴 **very bad** - big problem / need help urgently  
- 🟡 **not ideal** - some resolvable issues, might need help  
- 🟢 **all great** - no problems, ideal circumstances  
  
Each team fills in one row. Keep entries concise — bullet points are fine.

| Team              | Overall  | Progress (since last meeting) | Challenges / Problems | Next Steps (until next meeting) |
|-------------------|----------|-------------------------------|-----------------------|---------------------------------|
| Julian Wilke       | 🟢/🟡 | make api docker bugfix; keycloak cli import merged; keycloak hardening; dependency-cruiser & knip | Very long PR review times | Frontend shad/cn, marketplace |
| Amritanshu Sikdar | 🟢 | Azure VM Setup is now up and running. | Which regions are usable? Which exact resources are usable? | Clean up the codebase -> Create PR. Add documentation with exact commands and steps to run it / shut it down. |
| Hristina Ivanova  | 🟢/🟡| Set up LMStudio, Logging for AI | Need some help with Rancher for the K8s deployment | Finish K8s deployment on WE, continue with issues for AI|

  
  
🗒️ Notes

From Amritanshu:
- It would be nice if we keep the communication related to an issue / PR, WITHIN the respective the issue / PR. Artemis has no way of linking comments made on Artemis, so it's almost impossible to track the communication.
- Regarding PR reviews: Even when I had a XXL PR (hundreds of lines, heck even thousand+), the review took very very long. Now another PR from @Julian being 1200+ lines of changes, is a huge hassle to go through in details and it gravely affects review quality. Review Speed vs. Review Depth / Quality trade-off.

---

  
**Next meeting:** 19.06.2026, 14:00