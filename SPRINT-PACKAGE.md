## Sprint Package
What this is: the handoff document a product team plans real work from — eight sections, each one below with a worked example.

When you write it: Week 7.

What you submit: the package, four to six pages, as part of the Week 7 Studio.

A case study proves you can think. A sprint package proves you can work on a team. Almost no junior portfolio has one.

Two readers, one document
Dev wants to know what problem this solves, what it's worth, and what he's committing to.

Nate wants to know what to build, what the edge cases are, and where it breaks.

Write for both. Some sections are for Dev and some for Nate. That's fine. Just don't bury Nate's answer inside Dev's section.

The examples below are built on HEARD-198, the demo ticket nobody can pick. Copy the shape and the level of specificity. None of it is your answer.

Eight sections. Each one earns its place — a real spec has no section that exists to look thorough.

**0. Header** 

Status | Draft / In review / Ready for sprint planning
Recommendation | Ship / hold / ship behind a flag to Service accounts — because voids need to be accounted for. What would change my mind: ship creates inconsistencies to user's workflow.
Author, date | Ren Lewis, 12/9/2026
Reviewers |	Marisol (design), Dev (product), Nate (engineering)
Links |	Figma file · repo · live build


**1. The problem and the measure**

Servers don't need to log into a device to void a food item. The number of total voids, and the reasoning for them, per day aren't documented thoroughly. Only 1 to 3 voids per location a month are self-reported. User's aren't prompted to self report so they don't, leading to a further lack of information in determining accidental versus intentional voids.

Measure: account for the number of accidental voids made by servers.
Baseline: zero of two.
Week 6 Results: zero of two.
Production Proxy: track the number of modified orders and account for other factors other than voids.
Hoow'd we instrument it: monitor the requests to change or update an order in any way.


**2. Options considered**

A. Add a void button and input window to the Expo Station. Allows line to make voids when necessary. Interrupts the line's workflow.
B. Add a void button, void window, and ID input window to the Server Station. alreadyy has keyboard functionality. Not portable - servers can only make changes at a stationary device.
C. Add a void button, void window, and ID input window to the Floor device. The device is handheld and portable. No keyboard functionaility but that be added to aid the workflow.

Option C was the final choice.

**3. User stories with acceptance criteria**

As a server using a handheld, I want to ensure my voids are accounted for.  

Acceptance criteria: When a server is prompted to void a food item from an order, the server will need to find the table, pick the order, remove the food specific food item from the pop up window and confirm, then input employee ID and confirm the update.

**4. Flows and spec**

| Element | Token | Component | Notes |
| Empty | --line-neutral-50 | --surface-inverse | Blank input field |
| Loading | n/a | n/a | Nothing to load |
| Error | --red-50 | --feedback-error-subtle | Input error |
| Offline | --line-neutral-700 |   --interactive-disabled | Disabled becuse offline |
| Hover | --line-primary-400 | --interactive-hover | Hover over input field |

| | Primary | Secondary |
| Viewport | 48px  | 48px |
| Density mode | Service | Service |
| What changes | No change for Service | No change for Service |
| Breakpoint | No breakpoint in Service | No breakpoint in Service |


| ID | Where | String | Notes |
| confirm.title | Confirm header, Table number | Ensure user's name is assigned to the table | User's name will be next to section and cover |
| confirm.body | Confirm meals are fired, held, or or need voiding | Click void to be taken to void page | Fired and Held don't need action |
| confirm.primary | Confirm button  | n/a | n/a |
| confirm.secondary | Confirm button  | n/a | n/a |
| confirm.empty | Confirm input field | Confirm input field is empty before employee ID is entered | n/a |

**5. Configuration**

| Setings | Default | If off | If on |
|Void food item | On | try nanother device / contact management about issue, may be technical | Continue using device |
|Inputting employee ID | On | try nanother device / contact management about issue, may be technical | Continue using device |
|Confirm button | On |  try nanother device / contact management about issue, may be technical | Continue using device |

**6. Edge cases and failure modes**

-What happens when the network drops mid-action: Retry the action on the same device. If same result, try another device.

-What happens when the data is missing or stale: If missing, an error wil be thrown to tell the user to go backand input information. If stale, the device will time out the actions and state that the user needs to redo it.

-What happens at the extremes - zero items, forty items, a 60-character item name: There will be an error message stating the issue at hand. For instance, if the input information doesn't have aenough characters, an error wll be thrown.

-What happens when two things change at once: Nothing.

-What happens when the person walks away and comes back: Devices goes to sleep, user will need to swipe to unlock device.

**7. Accessibility**



**8. Rollout, open questions, and cuts**

Rollout: The rollout will be done with one store over the course of a 2 weeks. This is to see how it effects the server's workflow and gives us time to find any errors within the process. If successful, we can rollout the function to a region, then to all restaurants.

Events to instrument: Keyboard functionality needs to be added to handheld devices so servers can input their employee ID when prompted.

Data handling: Personal data s present when a user inputs their employee ID to make a void. Although employee IDs aren't confidential, the ID links to a specific employee so the information can't be used by anyone other than that employee.

Open questions: What's cheap is adding keyboard functionality to handheld devices. What carries real cost is having the users input their employee ID when making a void. This adds additional development and testing work for the dev team and takes time to rollout for the physical locations. Nothing can be cut from the process of making a void so if any functionality is removed then it would have tp be a whole function of making the void.
