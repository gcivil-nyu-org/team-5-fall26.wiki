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

## Epic

### <u>Account Registration & Management - User & Event Holder & Administrator</u>

Users and Event Holders can create accounts using a unique email and password, while Administrator accounts are created through an authorized administrative process. 

Users/event holders can choose a display name and a unique handle to identify themselves. 

Registered users can log in, reset their passwords, and manage their profiles according to their roles.

#### User Stories

* As a user, I want to create an account using my email and password so that I can access the platform.

* As a user, I want to choose a display name and a unique handle so that other users can identify and find me.

* As a user, I want to log into my account using my email and password so that I can access my saved events and personal plans.

* As a user, I want to edit my profile information so that I can keep my account up to date.

* As an event holder, I want to create a business account using my email and password so that I can manage my event listings and community engagement.

* As an event holder, I want to log into my account using my email and password so that I can manage my event listings and community engagement.

* As an event holder, I want to edit my organizer profile so that users can view accurate information.

* As a user or event holder, I want to reset my password through my registered email so that I can regain access to my account.

* As an administrator, I want to create or provision administrator accounts so that administrative access is restricted to authorized personnel.

* As an administrator, I want to log into my account using my email and password so that I can manage the platform.

### <u>Event Discovery, Search, and AI Exploration - User</u>

Users can discover and search for NYC events using filters such as custom date ranges, categories, boroughs, and budget. Users can also use natural-language prompts to generate structured filters and view event details through list, calendar, and map views.

#### User Stories

* As a user, I want to filter events by custom date ranges, categories, NYC boroughs, and budget so I can find relevant activities quickly.

* As a user, I want to use natural-language text prompts (e.g., "What art events are happening in Brooklyn this weekend?") to generate structured filters automatically.

* As a user, I want to view event details—including times, descriptions, and external links—across list, calendar, and map views.

### <u>Personal Planning - User</u>

Users can save favorite events and organize them into custom, re-orderable personal event plans. Users can update or remove events from their personal plans as their schedules change.

#### User Stories

* As a user, I want to save favorite events and organize them into custom, re-orderable personal event plans (e.g., "My NYC Weekend").

* As a user, I want to update or delete items within my personal plans as my schedule changes.

* As a user, I want to connect and communicate with other users who are interested in attending the same or similar events together.

### <u>Social Connection - User</u>

Users can connect and communicate with other users who are interested in attending the same or similar events. Users can control their visibility through privacy settings and communicate through connection requests and messages.

#### User Stories

* As a user, I want to connect and communicate with other users who are interested in attending the same or similar events together.

### <u>Event Management & Engagement - Event Holder</u>

Event Holders can create, edit, update, and remove event listings. They can also view attendee interest and publish event updates or announcements to users tracking their events.

#### User Stories

* As an event holder, I want to create, edit, and update event listings—including descriptions, dates, locations, and ticketing links—to keep attendees informed.

* As an event holder, I want to view attendee interest and engage with the community by publishing any relevant updates about my events.

### <u>System Moderation and Content Oversight - Admin</u>

Administrators can monitor public event data ingestion pipelines from NYC OpenData sources, review reported content, moderate inappropriate posts, comments, and images, and manage user accounts that repeatedly violate platform guidelines.

#### User Stories

* As an administrator, I want to monitor and manage public event data ingestion pipelines from NYC OpenData sources.

* As an administrator, I want to review reported comments, posts, or images flagged by users and take appropriate moderation actions.

* As an administrator, I want to manage user accounts and restrict access for accounts repeatedly violating platform guidelines or publishing spam.