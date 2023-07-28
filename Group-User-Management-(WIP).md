# Groups
## Specific Field Requirements
* **Name:** Name of the group. This must be unique with respect to ALL other groups.
* **Users:** The users of the group. At any given time, at least ONE of these users must have the role of `Owner`. 

## Management Details
* System administrators will have read/write access to ALL groups through the Admin Panel, regardless of their membership.
* If the sole owner of a group decides to remove themselves, they must promote another member to `Owner` before doing so. (In the screenshot below, "Admin" - the only owner of the group - attempts to demote themselves to a member)

<img width="1676" alt="Owner Demotion" src="https://github.com/mitre/heimdall2/assets/38306648/3444338a-1787-4bb2-a3d0-b1ed273165f9">


***
# Users
## Management Details
* System administrators will have read/write access to ALL users. 
* In the event a user is forcibly removed from the system (i.e. through API or by a system administrator), groups that belonged solely to the user will have their ownership transferred to the default system administrator. If a system administrator is not specified in `.env`, ownership will be transferred to the earliest-created administrator. 

