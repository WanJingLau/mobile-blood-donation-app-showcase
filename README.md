# VBantu Blood Donation 2002

VBantu is a native Android app for blood donors and donation-centre organisers in Malaysia. Donors can find urgent requests and book appointments. Organisers can post the blood groups their centre needs and scan a donor’s QR code to confirm attendance.

## From an urgent request to a completed appointment

1. **Find a centre.** The donor opens an urgent request or a blood-bank listing to see the centre, contact information, and requested blood groups.
2. **Book a visit.** The donor selects a date and time, completes the booking form, and submits it. VBantu saves the appointment, shows a confirmation screen, and sends the details by email.
3. **Record attendance.** At the centre, the organiser opens the appointment and scans the QR code from the donor’s profile. The organiser confirms the visit and records the donation amount. The completed entry appears in the donor’s history.

| Feature | Donor | Organiser |
| --- | --- | --- |
| Requests and appointments | Browse requests, book a visit, and see upcoming and completed appointments. | Create urgent requests for a centre, review appointments, and confirm attendance. |
| Community | Share photos and captions, like posts, leave comments, and view the yearly donor ranking. | Share centre updates and participate in the same feed. |
| Profile and rewards | Display a donor QR code, update profile details, and redeem points for vouchers. | Maintain the organiser profile and access the appointment scanner. |

## Screenshots

The project report captures both sides of the booking process. The organiser’s view below has donor names covered.

| Find an urgent request | Choose appointment details | Receive confirmation |
| --- | --- | --- |
| <img src="assets/screenshots/home.png" width="210" alt="Home screen with urgent blood requests and a donation-centre listing"> | <img src="assets/screenshots/booking-fields.png" width="210" alt="Booking form excerpt with centre, date, time, and blood group fields"> | <img src="assets/screenshots/booking-confirmation.png" width="210" alt="Confirmation that the booking was received and details will follow by email"> |

| Donor’s appointment history | Organiser’s appointments |
| --- | --- |
| <img src="assets/screenshots/donation-history.png" width="210" alt="Donor history showing an expired appointment and two completed visits"> | <img src="assets/screenshots/organiser-appointments.png" width="210" alt="Organiser list with ongoing and completed visits and a link to each appointment"> |

| Create a community post | View the yearly donor ranking |
| --- | --- |
| <img src="assets/screenshots/community-post.png" width="210" alt="New post screen with a caption field and image picker"> | <img src="assets/screenshots/donor-ranking.png" width="210" alt="Yearly donor leaderboard ranked by recorded donation volume"> |

## How the app works

The Android client uses **Java**, XML layouts, and three main navigation tabs: Home, Community, and Profile. The account role determines which actions appear. For example, the donor’s booking action and the organiser’s request form both start from Home.

### Frontend flow

```mermaid
flowchart TD
    login["Sign in"] --> role{"Account role"}
    role -->|Donor| discover["Browse requests and donation centres"]
    discover --> book["Choose a centre, date, and time"]
    book --> history["Booking confirmation and appointment history"]
    role -->|Organiser| request["Create an urgent blood request"]
    role -->|Organiser| appointments["Open a donor appointment"]
    appointments --> scan["Scan donor QR and confirm attendance"]
    role -->|Either role| feed["Community posts and yearly rankings"]
```

### Backend and storage flow

VBantu keeps appointment and reward records on the device in **Room**, backed by SQLite. It uses **Firebase Realtime Database** and **Firebase Storage** for the shared community feed. The yearly ranking is calculated from completed appointment records.

```mermaid
flowchart TD
    screens["Donor and organiser screens"] --> vm["Android ViewModels"]
    vm --> repo["Repositories and data access objects"]
    repo --> local[("Room: accounts, requests, appointments and rewards")]
    local -->|Completed appointments| ranking["Yearly donor ranking"]
    booking["Booking form"] -->|Appointment details| mail["Email confirmation via JavaMail"]
    post["Community post form"] -->|Upload photo| storage["Firebase Storage"]
    storage -->|Image URL| post
    post -->|Save caption and image reference| cloud["Firebase Realtime Database"]
    cloud -->|Posts, likes and comments| community["Community feed"]
```

## Project and report

- The group designed a single app around two roles so donors can arrange visits and organisers can record attendance at their centres.
- The final report documents the interface, storage architecture, implementation, and individual reflections. [Read the VBantu project report (PDF)](https://drive.google.com/file/d/1p9gfeggn7GkFOt5gbMnF7AxBWJ2FHMnl/view?usp=sharing)


---

Showcase text and flowcharts © 2026 Lau Wan Jing. All rights reserved.
