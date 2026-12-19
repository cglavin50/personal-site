# 3Blue1Brown "What If" Experiment

_prefix:_ I use the term "AI" rather generally within this write up. I am referring to transformer-based LLMs, that are used to generate text (including code). I use the terms AI and LLMs interchangeably here.

This is a write-up to go through inspired by the [3Blue1Brown video "There's never been a better time to go into math"](https://www.youtube.com/watch?v=LKrwhjOI8Nc)

I want to breakdown the different categories of "What do Software Engineers Do", and what happens as AI beats us every step of the way?

I'm trying to keep this writeup intentionally vague, software engineering is a vast role with many specialties. I am hoping to avoid breaking this down for DevOps, SRE, Systems, etc etc - and instead focus on the root "SWE" role.

## Initial Breakdown

### What do Software Engineers Do

As a whole, I summarize software engineering as building systems (tools/services) that operate on code. This can be broken down into:

1. Writing Code
2. Reading/reviewing code
3. Designing systems (putting code together, creating/designing architecture)
   1. I believe there is a technical side to this (traditional systems design), as well as a business side to this (understanding business needs and creating a technical architecture to match the business needs and growth)
4. Gathering requirements and identify solutions (in an algorithmic way)
   1. Oftentimes management/people will come to you with a problem, but it is up to the engineer to identify/define exactly what the problem is, draw scope around it, and gather requirements for a "solution" (or decide not to solve it)

These responsibilities are ordered - I believe they reflect the existing order that AI has been used within the SWE domain.

### Why is Software Engineering Valuable?

1. Create solutions (products) for a given problem
   1. Software engineering/coding allows us to create tools that people can use to solve their problems
2. Define what technology can do (pushing the limits of computing)
   1. Restricted to more theoretical (I guess), but software engineering allows us to implement theory and push the limits of technology as a whole. You need code for computing
3. Develop critical thinking + reasoning skills
   1. By going through the process of building these systems, you are forced to think critically about a problem - which is rewarding in of itself
4. Automation
   1. Allows people to scale processes that are typically done by hand

**personal/editing note: automation + definition is weak**

### Where does the money come from

Highest level, funding towards software engineering comes from both private and public sources. I think we can break it down a bit more than that, and group it into a couple more distinct revenue streams:

1. Industry (employment paying you to build _their_ product/service)
2. Research (paying to push the limits and invent new things)
   1. Academic + Private, think the many AI labs going on right now
3. Community funding
   1. Thinking open-source, funded by both general public and corporations
4. Government-funding
   1. Typically going into education to help improve quality of computer science curriculum. Government (I think) cares about producing a populace that can solve problems and create systems that operate on code.

## How does this change with AI

In this section, I'll go through the 4 identified roles of a software engineer - and what happens when an AI becomes better than humans.

I **am not** engaging in a discussion as to if these points are true - rather attempting to draw conclusions as to what happens **if** AI is provably better than humans each step of the way.

### Writing Code

I would break this section up into 2 stages:

1. "Slop": AI can write the correct code for a very bounded problem, but struggles with software engineering principles (KISS, DRY, YAGNI, SOLID, etc). This results in a bloated, unmaintainable codebase that will crumble over time.
   1. If this is the case - engineers still need to know how to write code. Software Engineering principles cannot be learned until you've attempted to maintain a codebase over time, something that only happens by writing code. Lisanne Bainbridge's "Ironies of Automation" touches upon this paradox well, and is worth a read.
2. "Perfect code": AI can write code completely autonomously, and maintain a codebase over a long period of time.

For the sake of this experiment, let's assume that AI is writing "perfect code", and humans aren't needed for any code generation. Furthermore, let's assume that this is happening near instantaneously - no waiting around for a prompt to resolve.

#### How does this impact other skills

In this case, all the other skills just become more important:

- Read the code
  - While not writing the code, engineers still need to understand the current state of the system.
    - Without that understanding, they won't be able to evaluate and create a mapping from current state --> goal state of the given system. Tangibly, an engineer must understand the current state of the system so they can prioritize feature requests, bugs, and "tech debt" (used liberally to refer to any non public-facing work).
- Design Systems
  - Engineers will still need to design their system architecture, evaluate how code should be deployed, and communicate the need for internal/non public-facing work to upstream management
- Gather Requirements
  - Ultimately, even if the code is written for them engineers will still be doing the same loop: receive upstream ask, gather requirements, identity/plan a solution, and implement it
  - The implementation step will be cut severely short, but the previous steps (gathering requirements and planning a solution) will become more prevalent than ever. Engineers who can take an ask, bound the problem, then identify and communicate a solution are still needed for any business to operate

#### How does this change the "value" created by software engineering?

1. Create solutions (products) for a given problem
   - Software Engineers will likely increase in velocity, as the implementation loop will be cut severely short. However, the profession/trade will still be needed in order to create/guide a system that can solve problems presented by others.
2. Define what technology can do (pushing the limits of computing)
   - Researchers will still need to brainstorm, hypothesize, and experiment to push the limits. AI may be able to improve this as well, but I'm not qualified enough to speak on that domain.
3. Develop critical thinking + reasoning skills
   - Even if AI replaces the need to write code/syntax, the level of thinking done simply shifts upward. While it may not scratch the exact "coding itch" that many fell in love with, architecting systems, designing solutions, and evaluating systems still requires critical thinking + reasoning skills.
4. Automation
   - Engineers will still be needed to pick what to automate, and how to put the pieces together. Writing bash scripts by hand may go away, but software engineers are still needed to turn a problem into an algorithmic/repeated solution
     In summary - the velocity of engineers will go up, but all these "benefits" of software engineering is here to stay.

#### How does this impact finances

By cutting the coding out of the loop, I believe that software engineers will be able to convert problems into solutions faster.

1. Industry (employment paying you to build _their_ product/service)
   - Engineers will be able to tackle more work, faster. This will decrease demand, but not remove it
2. Research (paying to push the limits and invent new things)
   - Same as above
3. Community funding (open-source)
   - Interesting to track this here - will people still pay for open-source?
   - This one may go away, if writing perfect code is super easy corporations may turn towards developing in-house solutions with their new increase in velocity
4. Government-funding
   - The government is still interested in producing talent that can build solutions, understand technology, and solve problems. I don't think government funding (ex: into academia) would signifciantly drop

As velocity goes up, the amount of engineers needed to solve a problem goes down. Or, perhaps the increase in velocity will simply result in more software being written and demand for bespoke tooling will go up.

### Reading Code

Given the definition of writing above, I would scope this to AI being able to read, understand, and explain the code **perfectly**. Presumably through a chat-interface, AI would be able to explain the current state of the codebase to any non-technical user.

#### How does this impact other skills

- Design Systems
  - If the software engineer can easily get updates and gain a perfect understanding of the codebase, then they can focus on designing the system the hosts/deploys it.
  - At this point, the software engineer becomes more focused on business needs - now that writing+reading code is perfectly automated, it is up to the engineer to take business needs and design/update the system to best suite those needs.
    - This is similar to a solution architect role, as now engineers become purely focused on "higher-level" problem solving.
- Gather Requirements
  - Same as before, the engineer still needs to interface with management/business, take in requests, understand + scope them, and identify a solution.
  - If engineers aren't spending their time reading code, they can focus on communicating solutions and timelines with non-technical team members

#### How does this change the "value" created by software engineering?

I'm going to skim over this section, because I think it's largely the same as the writing code section. As engineers spend less time writing + reading code, they can focus on higher-level problem solving: gathering requirements (from management, users, etc), scoping a problem, identifying a solution, and designing a system to can solve this problem at scale.

Engineers are still focused on solving problems, so critical thinking and reasoning skills are being developer with their technical understanding of computer systems.

#### How does this impact finances

With reading/understanding the codebase automated, the time it takes engineers to "solve a problem" (from first input/ask, to deploying a solution) is much faster.

I believe this causes the same impact as before - however now that time reading/understanding time is being cut out, we will see a huge increase in velocity.

### Designing Systems
