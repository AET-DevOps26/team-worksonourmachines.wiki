# Tutor Meeting

## Workflow with Tutor

- What do you want to see from us in daily work
    - meeting notes, are you reading them, ...
    - on PRs?
- Do you want to have a summary update in this meeting always? -> no
- Shall all communication go through Artemis? -> the split between WA and Artemis we are doing currently is correct
- After merging the PRs, do you still want us to keep the stale branches or can we delete them? -> we can delete

## Deliverables

Review UML diagrams 
    -> remove contribute to community and replace with chatting
    -> component diagram: remove observabilty and swagger; rename frontent to UI; arrows in FE/BFF are fine; one swagger UI for all services is fine; rest looks nice
    -> class diagram: no change needed; not modeling communication between service is fine as they are "independent"

## Project Questions

- Do we need to provide a business model: how does it sustain itself/be paid -> no
- Must the microservice inter-communication happen in REST (so we just use the provided API) or is RPC still fine; same for communication between AI and microservice -> we can decide ourselves

## Organizational Questions

- When is the project presentation, how long is it and is there further information available about it (audience, requirements)? -> tutor does not know
- Does one need to pass both the project and the final exam to pass the whole course? -> tutor does not know
- For the oral exam (is this same as the presentation?) how much in depth do we need to know each others code? E.g. Do we need to know how the language, stack, setup work, or is it just about understanding what the other person did? -> mostly about knowing the own part and CI/CD and communication between our and the other services

_Maybe new questions arise during the lecture_