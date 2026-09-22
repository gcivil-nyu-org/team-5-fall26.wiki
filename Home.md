# High-Level Analysis

## High-Level Context Diagram

<div align="center">
  <img width="800" alt="High-Level Context Diagram" src="https://github.com/user-attachments/assets/822f8d95-cccb-4586-a24d-d97eb5c2efd0" />
</div>

## User Personas

### User

In our program, users are people who want to discover and participate in events in New York City. Users can use natural-language prompts to discover relevant events, or using filters such as date, category, borough, and budget to explore events. They can also view event details in different formats, save favorite events, organize personal event plans, as well as connect and communicate with other users interested in similar events.

### Event Holder

Event Holders are organizers or individuals responsible for hosting events in New York City. They can create, edit, and manage event listings, including event descriptions, dates, locations, and ticketing links. They can also view attendee interest and communicate important updates or announcements to users following their events.

### Administrator

Administrators are responsible for overseeing the platform and maintaining the quality and security of its content and users. They can monitor public event data ingestion pipelines, review reported content, moderate comments, posts, and images, and manage user accounts that repeatedly violate platform guidelines or publish spam.

## Epics

### Account Registration & Management - User & Event Holder & Administrator

Users and Event Holders can create accounts using a unique email and password, while Administrator accounts are created through an authorized administrative process. 

Users can choose a display name and a unique handle to identify themselves. 

Registered users can log in, reset their passwords, and manage their profiles according to their roles.

#### User Stories

* As a user, I want to create an account using my email and password so that I can access the platform.

* As a user, I want to choose a display name and a unique handle so that other users can identify and find me.

* As an event holder, I want to create an organizer account using my email and password so that I can manage my event listings and community engagement.

* As an administrator, I want to create or provision administrator accounts so that administrative access is restricted to authorized personnel.

* As a user, I want to log into my account using my email and password so that I can access my saved events and personal plans.

* As an event holder, I want to log into my account using my email and password so that I can manage my event listings and community engagement.

* As an administrator, I want to log into my account using my email and password so that I can manage the platform.

* As a user or event holder, I want to reset my password through my registered email so that I can regain access to my account.

* As a user, I want to edit my profile information so that I can keep my account up to date.

* As an event holder, I want to edit my organizer profile so that users can view accurate information.

#### Acceptance Criteria

* Users and Event Holders can register with a unique email and valid password.

* Display names do not need to be unique, while handles must be unique.

* Users can log in using their registered email and password.

* After successful login, users are directed to the appropriate role-specific dashboard.

* Invalid login credentials result in a secure error message.

* Users and Event Holders can reset their passwords through their registered email.

* Users can search for other users using their unique handles.

* Users and Event Holders can update their profile information.

* Each account can only access functionality authorized for its role.

* Unauthorized users cannot access administrative functions.

#### Definition of Done

* Design Reviewed
* Code completed

  * Code is written in a standard format
  * All functions and classes are documented using docstrings
  * Code is committed and pushed to its own branch
  * Code is merged into the main branch through a pull request
* Tested

  * Unit tested
  * Integration tested
  * 95% code coverage
  * All tests pass
* Zero known defects
* Acceptance tested
* Live on production servers


### Event Discovery, Search, and AI Exploration - User

Users can discover and search for NYC events using filters such as custom date ranges, categories, boroughs, and budget. Users can also use natural-language prompts to generate structured filters and view event details through list, calendar, and map views.

### Personal Planning - User

Users can save favorite events and organize them into custom, re-orderable personal event plans. Users can update or remove events from their personal plans as their schedules change.

### Social Connection - User

Users can connect and communicate with other users who are interested in attending the same or similar events. Users can control their visibility through privacy settings and communicate through connection requests and messages.

### Event Management & Engagement - Event Holder

Event Holders can create, edit, update, and remove event listings. They can also view attendee interest and publish event updates or announcements to users tracking their events.

### System Moderation and Content Oversight - Admin

Administrators can monitor public event data ingestion pipelines from NYC OpenData sources, review reported content, moderate inappropriate posts, comments, and images, and manage user accounts that repeatedly violate platform guidelines.
