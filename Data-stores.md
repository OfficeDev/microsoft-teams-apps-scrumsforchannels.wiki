The app uses the following data store:

**Azure Storage Account**
- [Table] Stores the information of scrum configured in teams.
- [Table] Stores information of scrum card.
- [Table] Stores updated scrum details.

All these resources are created in Azure subscription. None are hosted directly by Microsoft.

# [](/wiki/Datastore#storage-account)Storage account

## [](/wiki/Datastore#configurationinfo-table)Scrum Table
The **Scrum** table stores the conversation state like conversation id, team members, scrum activity status, etc. The table has following rows:

 Attribute | Comment |
|--|--|
|PartitionKey|Represents Azure Active Directory group Id in which app is installed|
|RowKey| Represents combination of ThreadConversationId_TeamId|
|ThreadConversationId|Conversation ID of the team chat that started the scrum|
|ScrumTeamConfigId|Unique identifier of scrum configuration details|
|ScrumStartActivityId| Activity ID of scrum card|
|CreatedOn| Current DateTime in UTC|
|ScrumStartCardResponseId| Adaptive card response id to update the card after submitting scrum status |
|ScrumId|Represents the unique id of each scrum|
|TeamId|Unique Id of the team in which app is installed|
|ChannelName|Channel Name in which scrum card is posted|
|UserPrincipalNames|UserPrincipalNames of members in a team|
|IsCompleted|Represents status indicating whether scrum is completed or active|
|AADGroupID| Azure Active Directory group Id in which app is installed|
|MembersActivityIdMap| Deserialized JSON of user mapping corresponding to their activity id. {“guid”:”member AadObjectId”}|

### ScrumConfiguration table

The **ScrumConfiguration** table stores the conversation state like conversation id, members in group chat, scrum activity status, etc. The table has following rows :

 Attribute | Comment |
|--|--|
|PartitionKey| Represents Azure Active Directory group id where app is installed|
|RowKey| Represents the unique identifier for scrum configuration|
|ScrumConfigurationId| Represents the unique identifier for scrum configuration   |
|ChannelId| Unique Channel Id in which scrum card is posted|
|ChannelName| Channel Name in which scrum card is posted|
|TeamId| Unique identifier of team in which app is installed|
|StartTime|Time at which scrum is started |
|StartTimeUTCHour|UTC hour of user specific start time|
|TimeZone| Represents timezone|
|IsActive|Status of scrum indicating whether scrum is active|
|UserPrincipalNames|User principal names of members of scrum, separated by comma(,) |
|CreatedOn|Scrum creation time|
|CreatedBy|Name of the creator|
|TeamName|Name of configured team in channel|
|AADGroupID|Azure active directory group id in which app is installed|
|ServiceURL|Service URL of activity|

### ScrumStatus table

The **ScrumStatus** table stores the conversation state like conversation id, members in group chat, scrum activity status, etc. The table has following rows :

 Attribute | Comment |
|--|--|
|PartitionKey| Represents the combination of SummaryCardId_Username|
|RowKey| Represents Azure Active Directory group id|
|YesterdayTaskDescription| Yesterday task Description updated by user.|
|TodayTaskDescription|Today task Description updated by user.|
|BlockerDescription| Blocker description entered by user.|
|CreatedOn| Current DateTime(UTC) at which card is updated|
|ScrumStartCardResponseId| Adaptive card response id to update the card after submitting scrum status |
|MembersActivityIdMap| Deserialized JSON of user mapping corresponding to their activity id. {“Guid”:”activityId”}|
|Username|Name of user who updated the card|
|UserAadObjectId|Azure Active Directory object id of user who updated the card|