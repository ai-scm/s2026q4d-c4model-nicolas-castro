# ACME Dailies – C4 Model

Acme Corp wants to improve the discipline and follow-up of its Scrum daily stand-ups. The goal is a system integrated with Microsoft Teams that sends a scheduled reminder to each team member, collects their daily status through predefined fields, detects who did not report, flags anyone who reports the same topic three days in a row (a possible blocker), and publishes the reports in a Teams channel visible to the whole team.

The diagrams go from general to specific. **C1 (Context)** shows the user interacting only through Teams, which acts as the user interface, so no custom frontend is needed. **C2 (Containers)** splits the system into a Python backend (Daily API) that handles the business logic and a NoSQL database that stores people and dailies. **C3 (Components)** details that backend as a serverless design on AWS: **EventBridge Scheduler** triggers the jobs at fixed times; the **Notifier Sender** Lambda sends the report card to each member; the **Saver Reports** Lambda receives each submitted report from Teams and stores it; and the **Publisher** Lambda runs at closing time to validate missing reports, detect repeated topics, and post the summary to the channel. **DynamoDB** was chosen because it is serverless, has no fixed cost, and fits Lambda without extra networking. Lambda and EventBridge were chosen because the workload is small and event-driven, so the solution stays simple and practically free to run.

![C1 - Context](images/c1.png)
![C2 - Containers](images/c2.png)
![C3 - Components](images/c3.png)