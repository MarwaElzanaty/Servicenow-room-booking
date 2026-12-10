# Room Booking — ServiceNow Scoped Application

A custom ServiceNow application for managing meeting room reservations, organizing room availability, and validating booking requests.

## Overview

Room Booking is a scoped application developed using ServiceNow Studio. It provides a structured way for employees to view meeting rooms and submit reservation requests while allowing administrators to manage rooms and bookings.

The application demonstrates practical use of ServiceNow platform capabilities, including custom tables, reference fields, Client Scripts, UI Policies, and server-side scripting.

## Key Features

- Meeting room management.
- Room reservation records.
- Reference relationships between rooms, users, and bookings.
- Client-side validation of booking start and end times.
- Dynamic form behavior based on booking status.
- Cancellation reason visibility and mandatory validation.
- Booking conflict prevention through server-side validation.
- Booking status management.
- Booking confirmation notifications.

*Feature availability and testing status are documented separately as implementation and verification are completed.*

## Technology Stack

| Technology | Usage |
|---|---|
| ServiceNow Platform | Application platform |
| ServiceNow Studio | Scoped application development |
| JavaScript | Client-side and server-side scripting |
| GlideRecord | Database record operations |
| Client Scripts | Form validation |
| UI Policies | Dynamic form behavior |
| Business Rules | Server-side business logic |
| Notifications | Email notification configuration |
| Access Control Lists (ACLs) | Application security |

## Application Data Model

### 1. Meeting Room

Stores meeting room information.

| Field | Type | Description |
|---|---|---|
| Name | String | Room name |
| Location | String | Room location |
| Capacity | Integer | Maximum room capacity |
| Active | True/False | Room availability status |

### 2. Room Booking

Stores meeting room reservation requests.

| Field | Type | Description |
|---|---|---|
| Room | Reference | Related Meeting Room |
| Requested By | Reference | User requesting the booking |
| Start Time | Date/Time | Booking start time |
| End Time | Date/Time | Booking end time |
| Purpose | String | Reason for the meeting |
| Status | Choice | Pending, Confirmed, or Cancelled |
| Cancellation Reason | String | Reason for cancellation |

## Business Logic

### Booking Time Validation

The application validates that the booking end time is later than its start time.

### Overlapping Booking Prevention

The intended server-side conflict validation checks whether another non-cancelled booking exists for the same room.

The overlap condition is:

`Existing.Start < New.End AND Existing.End > New.Start`

The current booking record must be excluded when updating an existing reservation.

### Cancellation Handling

When a booking status is changed to Cancelled, the cancellation reason field is displayed and made mandatory through a UI Policy.

### Booking Confirmation

Booking confirmation and notification behavior are handled through the application's server-side automation and notification configuration.

## Security and Access Control

The application defines two roles:

- **Admin:** Responsible for managing rooms and bookings.
- **User:** Intended for employees who create and manage their own reservations.

Record-level access restrictions should ensure that regular users cannot access or modify other users' bookings.

## Testing Scenarios

The following scenarios are used to validate the application:

| Scenario | Expected Result |
|---|---|
| Create a valid booking | Booking is accepted |
| Create an overlapping booking | Booking is rejected |
| Set End Time before Start Time | Validation error is displayed |
| Change status to Cancelled | Cancellation Reason becomes visible |
| Leave Cancellation Reason empty | Form
