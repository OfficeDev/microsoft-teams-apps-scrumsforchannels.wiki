Some of the best practices to follow when using Scrums for Channels are:
- Schedule scrums at least 15 minutes in advance. This ensures that the scheduler has sufficient time to schedule and start the scrum. The scheduler service runs every 30 mins to schedule scrums for the next 30 mins.
- Install the app in a team of not more than 100 members. 
- Ensure that everyone who needs to participate in the scrum is already part of the team before the scrum begins. Team members added during an active scrum will not be able to contribute to the scrum.
- Note that if an existing team member is removed from a scrum team during an active scrum, they can still contribute to the active scrum or end it. The user will not be a part of the scrum from the next iteration onward.
- Set up scrums in the correct team channels. Remember that Scrums for Channels can run multiple scrums within the same or different channels within a team for different team members.
- Remember to schedule the scrum in advance. The app does not have a command to start a scrum and users cannot start a scrum explicitly. The scheduled scrums are auto-started by the app based on the specified time and timezone.
- If enabled by the app installer, remember that data for the last 30 days is exported on the last day of the month to its respective channel under the folder name "Scrum Status" for future access.

Here is a detailed example scenario:
- Say that Cara is a Project lead in Contoso Technologies and leads multiple teams that are spread across multiple locations and time zones. She uses the Scrums for Channels app in Microsoft Teams to conduct scrums and enable all her team members to share their daily work updates easily.
- Once Cara installs the app, she opens the settings screen using the command ‘Open settings’ which allows her to configure a scrum
- She selects the required team members, the start time of the scrum, the time zone in which the scrum will be initiated, and the channel for scrum updates. She can choose to configure multiple scrums if required by selecting different team members
- The app auto starts a scrum as per the schedule and sends an adaptive card with scrum details in the channel as configured and notifies all the associated team members.
- The adaptive card displays scrum summary details like the number of people who contributed to the scrum, the status of the scrum, and the number of team members that are blocked.
- All the team members will be able to update their details and see what others in the team have posted through action buttons on the adaptive card. On every update, the card is refreshed to reflect the current scrum status
- Anyone in the team can end a scrum at a given point in time. Once a scrum ends, the card is refreshed, reflecting the scrum status as Closed
- The app initiates the scrum again the next day at the scheduled time. If the previous scrum is still active, it will mark that as Closed before starting a new scrum