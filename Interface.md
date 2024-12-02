# Overview
The interface for the GroupEats application is designed to be user-friendly and intuitive, allowing users to easily manage their groups, preferences, and events. Below is a detailed description of the key components and their functionalities.

## Components

### User Profile and Preferences
During the first use of GroupEats, the user will be prompted to input their name, email address and password. Their email and password will then be used to log in.

<details>
<summary>Register</summary>
<img src="https://github.com/user-attachments/assets/e8e8cf27-384e-4ce2-a734-0de6a2147132" alt="Register" />
</details>


<details>
<summary style="color: blue; font-weight: bold;">Login</summary>
<img src="https://github.com/user-attachments/assets/922221c9-ffc1-46e1-a540-6443f70e6d19" alt="Login" />
</details>

The user is then brought to the GroupEats home page from which they can navigate to create a group, change their dining preferences, or view groups they of which they are already a member.

<details>
<summary style="color: blue; font-weight: bold;">Home</summary>
<img src="https://github.com/user-attachments/assets/d6f2d4bf-9b4d-41f4-bb54-10054f20a794" alt="Home" />
</details>

Let's take a look at the preferences the user can modify and how they do it. We allow the user to change their cuisine preference (what they want to eat), the address they'd like to eat near, how much they would like to spend and how far they are willing to travel, and when they are available. Clicking on any of these options drops down a menu where the user can click or input what they like.


<details>
<summary="color: blue; font-weight: bold;">Preferences selection from Home</summary>
<img src="https://github.com/user-attachments/assets/c935ef27-6fad-4c28-a3f4-8787658fe7fa" alt="Preferences" />
</details>

<details>
<summary="color: blue; font-weight: bold;">Preferences</summary>
<img src="https://github.com/user-attachments/assets/09b459dd-a0ae-48d6-8321-8053f8dc33f5" alt="Preferences" />
</details>

<details>
<summary="color: blue; font-weight: bold;">Cuisine</summary>
<img src="https://github.com/user-attachments/assets/2edc3491-1d83-4094-822c-0338bea2f91b" alt="Cuisine" />
</details>


<details>
<summary="color: blue; font-weight: bold;">Location</summary>
<img src="https://github.com/user-attachments/assets/c9ea5509-5efc-4c57-ac82-1fbf85a716e8" alt="Location" />
</details>


<details>
<summary="color: blue; font-weight: bold;">Price and Distance</summary>
<img src="https://github.com/user-attachments/assets/f643d61e-5eec-4eb8-8898-060b876d5d58" alt="Price and Distance" />
</details>


<details>
<summary="color: blue; font-weight: bold;">Schedule</summary>
<img src="https://github.com/user-attachments/assets/57bad501-50f3-409b-a9f6-3c8f996c73f2" alt="Schedule" />
</details>

Once the user saves their preferences, they will automatically be imported and displayed in the group page of any group they are a member of. Of course personal information such as physical address will not be displayed, group location selection will be protected and handled behind the scenes. That being said, the next thing the user will want to do is join or create a group! Let's start with creating one.

### Create Group

This process is extremely simple and starts back at the home page.


<details>
<summary="color: blue; font-weight: bold;">Create Group selection from Home</summary>
<img src="https://github.com/user-attachments/assets/33ffc212-05d6-4f33-b774-e30ff4ecd95c" alt="Create Group selection from Home" />
</details>

Once there, the user simply enters a group name, and it gets created!

<details>
<summary>Create Group</summary>
<img src="https://github.com/user-attachments/assets/b26412c5-eeeb-4d9e-b1d8-4b1c935077d3" alt="Create Group" />
</details>

Once this is completed the user can view that group in their My Groups page.


### My Groups
This page is where the user can see all of the groups they are a member of. The easiest way to get here is through the Home page, but it can also be accessed from My Preferences and the Create Group pages. In the My Groups page, each group has information displayed including the name, group ID, date created, and join code.

<details>
<summary>My Groups</summary>
<img src="https://github.com/user-attachments/assets/9a325177-3cca-40d3-aa4a-11c9582b02a1" alt="My Groups" />
</details>

From here the user can navigate back to create a new group, change their preferences, or join a new group. We'll get to joining a group later. Right now we want to look at a group page, and we can do that by simply clicking on the group card. Once the user has done that a page similar to this will appear.

### Group Page
A significant amount of information is shown on this page, and it has some extra capabilities. Information such as the group name, ID, and join code is again displayed at the top, followed by the group's combined preferences. In the example group we can see that all the members have selected Italian, all but one is OK with Mexican, and there's a smattering of other types of cuisine. The group's central location will not be displayed in the final version.


<details>
<summary>Group Page</summary>
<img src="https://github.com/user-attachments/assets/66aea24d-f24d-4f84-b5cb-f94c8fb1d442" alt="Group Page" />
</details>

Next is the capability to invite new members. This is as easy as entering the individual's email address and clicking Send Invite. After that the user who was invited will see the invitation to join in their My Groups page.

<details>
<summary>Join group from My Groups</summary>
<img src="https://github.com/user-attachments/assets/f294c418-d78b-4dc3-af95-0d394a83b8e2" alt="Join group from My Groups" />
</details>

All of this is followed by a list of the group members with a few details about each including name, email address, and cuisine preferences. 

The group availability section displays a grid the weekly availability of the combined group members. Each day is split into Morning, Afternoon and Evening. Only times in which all members are available are shown, and the next available time is singled out in the Next Group Availability section.

### Create Event

<details>
<summary>Automatic Event</summary>
<img src="https://github.com/user-attachments/assets/a39d429d-1e6b-4cb8-8672-2398e3d3aa6e" alt="Join group from My Groups" />
</details>


There are two ways to create a Group Event. Upon clicking the Create Event - Automatic button an event will be created that includes the day, time and restaurant. This event creates a notification that all group members will see at the top of any page they are currently visiting. The Automatic Event provides the ability to easily create an event with zero input from the group aside from selecting their individual preferences. 



<details>
<summary>Manual Event</summary>
<img src="https://github.com/user-attachments/assets/ca4c6800-2438-47f2-b255-5dc8da4173b5" alt="Group Event" />
</details>

When the Create Event - Manual button is selected, the user will be taken to a page that functions as a manual search for restaurants that meet the group selection criteria. The criteria includes any preference any group member has selected, a generally close proximity to the central location, and the group's availability. The user can change cuisine preferences and select any date and time that matches group availability


