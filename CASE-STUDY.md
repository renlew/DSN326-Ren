## Case Study Outline
**What this is:** the seven things a hiring reader needs to find in your case study. A criteria list, not a template — the order below is a safe default, and two other students have your ticket, so a case study that reads like a filled-in form will read exactly like theirs.

**When you write it:** Week 7. The document that leaves with you.

**Who it's for:** a hiring manager with forty portfolios and eleven minutes. The sprint package is for your team; this is for them.

**What is not negotiable:** evidence leads, the title names a problem, the fiction is disclosed once near the top, and the closing section is honest about what you'd need before this could ship. Everything else is yours.

## Two rules that do most of the work
The title names the problem.

The title names the problem
Gets read	Gets skipped
Cutting checkout surprise in a restaurant ordering flow	Heard Guest Redesign
Making late tickets findable on a kitchen display	Reimagining the Kitchen Experience
Getting allergy information from the guest to the cook	A Case Study in Food Safety UX
The last section says what you'd need before shipping. Almost nobody writes it, which is why it works.

Seven parts

**1. The problem**
Two out of two testers weren't able to complete any of the tasks assigned buring the interview. The participants involved were present for both interviews and were unsuccessful each time. They stated that some of the tasks were partially able to be completed but the full task wasn't due to the current scope of the app and the ask itself. The participants noted that they could technically make voids but weren't able to set times and dates. Other asks weren't able to be completed because the functionality wasn't present for this part of the app.

**2. What you were handed**

The ticket: HEARD-163
What was wrong with it: There is nothing wrong with the ticket's scope. 
Three gaps, closed:
-The missing number: The number of self reported voids on line are uncounted for. This has been noticed in 1 to 3 locations per month. We understand that the number of voids in a shift or day aren't accurate due to failed self-reporting by employees.
-The solution disguised as a problem: The ticket asks for stats on the number of accidental, self-reported voids. When logging a ticket, user's aren't prompted to input input identifiable information to document void. This partly acknowledges that the voids aren't being logged properly but a solution hasn't been created.
-The constraint: A void is unrecoverable with tag, .rail-ticket--danger. A dialogue box is presented as a dialogue box and recoverable actions have an undo button but no dialogue box. This rules out Toast feedback from voids because Toasts aren't on the line. Adding a control to void tickets and/or a new backend service for logging voids.


**3. The evidence**

The forum dig: 

My forum dig was for the complaints about the POS and KDS systems. I found the most information on Reddit and Toast.

| Complaint | Number of Complaints |

| Cluttered interface | 10 |

| Incorrect charges for customers | 3 |

| Incorrect ticket count | 3 |

| Out of date interface | 5 |

| Slow UX during a rush | 12 |

| Disjointed FOH and BOH interface | 15 |

 
Complaints
Reddit - r/saasbuild (10/13/26)

"most systems i've used feel like they were built by someone who's never actually worked a dinner rush. the interface is cluttered with tiny buttons you can't hit when your hands are damp from the bar, and god forbid you need to split a check eight ways while a line's forming at the host stand

the integration between modules is always the weak point. inventory won't talk to the menu in real time so you're 86ing items verbally like it's 1995, and the reporting spits out numbers that don't match what front of house actually rang in"

https://www.reddit.com/r/saasbuild/comments/1x513eu/what_problems_do_restaurant_owners_actually_face/Links to an external site.

 

Toast - Joe D. (2/27/26)

"I just switched our restaurant to KDS screens in our quick service restaurant and was so excited about production item counts and how they could create massive efficiencies for our kitchen. Unfortunately we cannot rely on production item counts to update or be correct on a regular basis. Our workflow is all tickets come in from the register HELD by utilizing course pacing. All orders are then selected by the Expediter KDS  and fired at once (busy times this can mean 10 tickets being fired while 10 tickets are held). We have the setting for only counting fired tickets vs fired and held tickets."

https://community.toasttab.com/t5/restaurant-operations/kds-production-item-count-lag/m-p/18243/page/2Links to an external site.

 

Reddit - r/SquarePOS-Users (07/26)

"Since implementation in January, we've experienced recurring issues nearly every week. Some examples:

Customers being charged twice by Square Customer Service team, requiring manual refunds to be processed on my part
Menu synchronization issues between locations and between online ordering and dining room
Holiday menus that appeared configured correctly but failed on our busiest day because items suddenly showed as "not configured."
Receipt printers randomly printing pages of gibberish.
Credit card authorization receipts failing to print consistently.
Online ordering and integration issues.
Numerous software bugs and configuration problems requiring repeated calls to support."
https://www.reddit.com/r/SquarePOS_Users/comments/1uq46bt/restaurant_owners_considering_square_pos_heres_my/Links to an external site.

 

In my search for a positive review, I didn't find a positive POS or KDS review that wasn't brand specific.

Reddit - r/Restaurant_Managers (2025)

"Toast is honestly your best bet. It's a really easy system to learn, navigate, and edit in the fly. The KDS with it is easy and seamless. Highly recommend it."

https://www.reddit.com/r/Restaurant_Managers/comments/1md6s1o/hi_restaurant_managers_was_curious_whats_a_good/Links to an external site.

 

What I'll look for in week 2 is how the FOH and BOH interfaces interact and change with one another. I'll especially look for discrepancies on the backend since I noticed that information get lost or misconstrued there.

The sessions: 

| Task | Wk 2 P1 | Wk 2 P2 | Wk 6 P1| Wk 6 P2 |
| Update guest's delivery address in the system immediately. | N / 10m | N / 13m | N / 35s | N / 20s|
| Party of 10 needs to be reduced to party of 7 for 11/28. | N / 2m | N / 5m | N / 21s | N / 16s |
| Need chicken enchiladas with no beans to-go by 4:58pm. | N / 5m | N / 6m | N / 30s | N / 28s |
| Table 2 needs 1 margarita pizza, no basil, and 3 grilled salmon by 12:10pm. | N / 1m | N / 1m | N / 12s | N / 12s |
| Extra side of rice to table 2 by 12:20pm. | N / 1m | N / 1m | N / 10s | N / 11s |


**4. The options**

| 1 Sentence | Create void option to prompt user to self identify when voiding orders or ingredients |

| What it costs the user | Slight additional effort. User will have to interact with 2-3 additional screens |

| What it costs the system including a sm/med/lg build size | On line, the build is large because an keyobard will have to be added in addition to the employee ID prompt. For servers, the build will be a medium because the additional windows follow a similar layout with minimal interactive function. |

| What it assumes | It assumes the user will have the time and necessary tools to input their user ID into the device. |

| What would kill it | It could kill productivity on the line due to cooks having to stop their flow to input ID. |

**5. What you decided and why**
Part 1: Pick a Direction
Hi Marisole,

My choice is to go with the server station because of known device functionality. The server station will have the option to use a keyboard which keeps my decision the same. The expo option wasn't viable because the need to disrupt the flow of the line by inputing an employee ID mid cooking action which isn't a reasonanble ask. It is also unknown if the device has keyboard functionalities. The floor option was only ruled out due to the unknown nature of keyboard functionality. The data doesn't tell me which options would be most obstructed by the need to input an employee ID and manually void food items.

Thanks,
Ren Lewis


Part 2: answer the Memo
Hi Marisole,

The question to be answered is what measures can be implemented to ensure voids, accidental or not, are accoutned for? With your input that the issue may not be what I think it is, I'll divert my attention to the floor layout I originally created. The issue I anticipated was that the floor device may not have the functionality for a keyboard but that may be the issue to resolve. With you out of office, I'll start the build for the floor workflow. I want to delve deeper into the possible functionality for the floor device by adding the void button, keyboard, and two additional windows. When you're back in office there will be something tangible for you to review.

Thanks,
Ren Lewis

**6. What happened**
The comparison, the confounds, the honest read.

| Task | Wk 2 P1 | Wk 2 P2 | Wk 6 P1| Wk 6 P2 |
| Update guest's delivery address in the system immediately. | N / 10m | N / 13m | N / 35s | N / 20s|
| Party of 10 needs to be reduced to party of 7 for 11/28. | N / 2m | N / 5m | N / 21s | N / 16s |
| Need chicken enchiladas with no beans to-go by 4:58pm. | N / 5m | N / 6m | N / 30s | N / 28s |
| Table 2 needs 1 margarita pizza, no basil, and 3 grilled salmon by 12:10pm. | N / 1m | N / 1m | N / 12s | N / 12s |
| Extra side of rice to table 2 by 12:20pm. | N / 1m | N / 1m | N / 10s | N / 11s |

Despite the large change in time per task, neither f the participants completed he tasks. The tasks themselve included sub-tasks that couldn't be completed from the screen present. The participants could technically complete a standard void but the quest would ask for a void to be completed for a certain date and time, which isn't possible for the current build. 

**7. What I'd need before shipping this**
The limits, named by you, first.:
-The employee needs and ID to complete the void.
-Voids can't be made for orders not on handheld.

The step-level data Heard doesn't currently capture: Voiding a food item on handheld.
Whether this was tried before and killed, and why: Unknown if tried before.
A real sample size: 2 participants.


