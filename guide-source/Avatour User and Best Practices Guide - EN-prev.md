# Avatour User and Best Practices Guide

## 1. For All Avatour Users {#for-all-avatour-users}

If you are new to Avatour, the following resources provide a helpful introduction to the platform and its capabilities:

1. [Avatour How it Works video](https://avatour.com/how-it-works)  
A short overview of Avatour’s main features and how the platform enables immersive remote collaboration.
2. [FAQs](https://avatour.com/faqs)  
Answers to frequently asked questions.
3. [Glossary](https://avatour.com/glossary)  
Definitions of key Avatour terms and concepts frequently used.
4. Website  
Have a look especially at [Avatour Features](https://avatour.com/features) along with the dedicated Use Cases and Industries sections to learn how Avatour can support your specific needs.

> **360° and 2D video:** Avatour is built for 360° video, but 2D video is fully supported too – live and recorded. You can run meetings with a standard camera such as a smartphone, upload 2D videos from any camera, and use the collaboration and AI features with them. Only a few features that are specific to 360° video, such as Point-of-View (POV) indicators, don't apply to 2D video.

## 2. Avatour User Types  {#avatour-user-types}

### 2.1 Meeting Attendees (No Account required)
Users can join the meeting without registering for an Avatour account. Exception: If the host has ticked the meeting setting "Authentication required" (see also 4.2.1 Settings for Workspaces and Meetings) - for example, to allow only internal employees to join via Single Sign-On (SSO) — the calendar invitation will indicate that participants must log in to authenticate.

Users access the meeting as follows:

- Receive a meeting link from the host.
- Enter a meeting password if the host has enabled one.
- Participants can join without an Avatour account unless the meeting is restricted and requires login to authenticate.

#### 2.1.1 Participant 

- Can join and interact fully (webcam, microphone, chat, and Present functionality).
- Maximum of 20 interactive participants per meeting.

#### 2.1.2 Spectator

- Can view the meeting and participate via chat only.
- Cannot share video, use a microphone, present, play/pause Assets, or capture Snapshots.
- Maximum of 10 Spectators per meeting.
- Together with Participants, a meeting can host up to 30 attendees.
- Spectators need a spectator meeting link (see also 4.2.1 Settings for Workspaces and Meetings)

### 2.2 Registered Users

Registered Users have an Avatour account. Accounts are created in one of the following ways:

- **Admin-invited:** During onboarding, Avatour sets up a **dedicated tenant** for the organization and creates one or more **Admin accounts**. Admins can then **invite users** within the organization and assign them to **groups**, which define their platform role (Guest, Host, or Admin). Invited users receive a **signup link** to complete account setup and set a password.  
- **Host-invited:** Hosts can add users as **Editor collaborators** to a Workspace. This consumes a **Host license** and ensures the user has Host-level access.  
- **SSO auto-provisioning (Enterprise/Business tier only):** Accounts can be automatically created by the IdP. By default, SSO-provisioned accounts are added to the **Guest group**, unless overridden via **SAML group mappings**. Admins can still invite users and assign group membership directly even when SSO is enabled.

**Summary:**  

Registered users and their group membership can be managed in multiple ways:

- **Admin management:** An Admin in the Avatour console can create users and assign them to groups, which define their platform role (Guest, Host, or Admin).  
- **SSO provisioning:** For Enterprise or Business tier customers with SSO enabled, the IdP can automatically provision accounts and assign group membership, which defines the user’s platform role.  
- **Host-invited users:** Hosts can invite other users as Editor collaborators to specific Workspaces. Assigning the Editor collaborator role consumes a Host license.

**Recommended Best Practice (Enterprise Customers):**  
For organizations expecting a large number of users who need access to Avatour, it is recommended to **integrate Single Sign-On (SSO)** and manage users and group memberships from the **IdP**. This approach streamlines account provisioning, group assignment, and license management, reducing administrative overhead and ensuring consistent access control.

#### 2.2.1 Guest Users

- Added to the **Guest group**.  
- Can **view Assets** within Workspaces where they have been added as **Viewer collaborators**.  
- Cannot create workspaces, host meetings or upload content.  
- SSO-provisioned Guest accounts **authenticate via the IdP**; no Avatour-managed password is required.

---

#### 2.2.2 Licensed Users (Web Console Access)

##### Host Users (Group: Host)

- Can create/ manage Workspaces, invite collaborators to a workspace, **host live meetings**, upload **Quick Captures**.  
- Has access to the **Host Dashboard** and the **Avatour 360° Camera App** on supported 360° cameras.  
- Can use the **Avatour Camera Control App** for iOS and Android to control a Pano X V2 remotely, or to capture and upload with an Insta360 (see section 5.4).  

##### Admin Users (Group: Admin)

- Includes all Host capabilities plus full account administration.

**Additional Admin privileges include:**

**Account Management**  

- Create new users and assign them to groups.
- Reset passwords when managed by Avatour (not applicable when SSO is enabled). 
- Upgrade Guest users to Host.  
- Deactivate users (Admin accounts must first be converted to Host before deletion).  
- Transfer assets from one Host user to another during deletion.

**Settings**  

- Configure **organization-wide security settings** for assets, workspaces and meetings hosted on the platform (e.g., whether a Host must be present to start a meeting, whether faces should be blurred on all videos uploaded to the platform).  
- Enable or disable **AI features** or **recording**.  
- Apply company branding consistently across the platform if a **custom domain** is configured.
  

**Assets & Analytics** 
 
- View all Assets uploaded by any user in the organization.  
- Review platform usage across the organization.

---

#### 2.2.3 Workspace Collaborator Permissions

Workspace permissions define what a user can do **within a specific Workspace**. These are separate from platform-level group membership (Guest, Host, Admin).

- **Editor collaborator:** Users with this permission can:
    - Manage Assets (upload, remove, blur faces, generate summaries)  
    - Manage meeting settings (enable/disable recording, allow or remove participants)  
    - Schedule and host live meetings  
    - Generate reports based on predefined templates  
    - Add or remove collaborators from the Workspace  

- **Viewer collaborator:** Users with this permission have read-only access to Workspace Assets. They **cannot modify Assets, manage meetings, or manage collaborators**, but they **can create Notes on Assets**. 
  
## 3. For Remote Meeting Participants and Workspace Visitors {#for-remote-meeting-participants-and-workspace-visitors}

Avatour allows users to collaborate in two primary ways:

- **Join an Avatour meeting (Synchronous Collaboration):**  
  You may receive a **calendar invitation** to join an Avatour meeting. During the meeting, participants can conduct a **live remote site visit** or synchronously review assets together.

- **Visit a Workspace (Asynchronous Collaboration):**  
  You may also be invited as a **collaborator to a Workspace** to review assets **asynchronously** (on your own schedule).

### 3.1 How to Join an Avatour Meeting and Visit an Avatour Workspace {#how-to-join-an-avatour-meeting-and-visit-an-avatour-workspace}
#### 3.1.1 Any "Flat Screen" Device with a Web Browser {#any-flat-screen}
You can join an Avatour meeting from **any desktop or laptop computer, smartphone, or tablet** using a web browser.  

##### Joining an Avatour Meeting

> **Note:** Joining an Avatour meeting requires that you **grant microphone permissions**. Please accept any permission prompts from your browser.

1. **Via calendar invitation (recommended):**  
    - You will typically receive a **calendar invitation** with a **direct join link** (for example: `https://avatour.live/join?s=xxxxx`).  
    - Clicking the link will automatically populate the **5-character meeting code** and take you to the meeting.
    - **Authentication required:** Some meetings are restricted to registered users. In this case, the invitation will indicate that you need to **log in to access the meeting**.  
    - **Password-protected meetings:** Some meetings may require a password. In that case, the invitation will include the password you must enter to join.

2. **Via meeting code:**  
    - If the host shares a **5-character meeting code** separately, go to [https://avatour.live/join](https://avatour.live/join), enter your **name** and the **meeting code**, and join the meeting.  
    - If the meeting is **password-protected**, enter the password provided by the host.  
    - If the meeting requires **authentication**, you will need to **log in with your Avatour account** before joining.

> **Tip 1:** If your camera or microphone does not work, it may be in use by another application (for example Microsoft Teams or Zoom). Close any apps that might be using your camera or microphone, then leave and rejoin the Avatour meeting.  

> **Tip 2:** If you are still unable to join the meeting, run this test: [https://avatour.live/test](https://avatour.live/test).  
> The test can identify whether your **corporate firewall or network** is blocking access, and will provide information to guide discussions with your IT team.  

> **Tip 3:** You don't need an app to join an Avatour meeting – join in your web browser instead. The **Avatour Camera Control App** for iOS and Android is for camera operators: use it to control a Pano X V2 remotely, or to capture and upload with an Insta360 (see section 5.4).

##### Visiting an Avatour Workspace (without joining an Avatour Meeting)

You can access a Workspace in the following ways:

- **Public Workspace:**  
  If the Workspace is public, the link can be accessed directly — no login required.

- **Restricted Workspace:**  
  If the Workspace is restricted, you must be added as a **collaborator** with either **Editor** or **Viewer** permissions.

    1. When you are added as a collaborator, you will receive an **email notification** with a link to the Workspace.
    2. Click the link in the email to open the Workspace. If you are not already logged in, you will be prompted to **log in or complete signup**.
    3. Once logged in, the Workspace will open automatically.

  Alternatively, you can log in at [https://avatour.live/login](https://avatour.live/login) and access the Workspace from your **list of Workspaces**.

#### 3.1.2 VR Headset {#vr-headset}
You can join a meeting and visit a workspace from a range of compatible Meta and Pico headsets. To do this: 

1. Install our Avatour app from your respective VR store app: [How to install Avatour VR app](https://avatour.com/support/which-vr-headsets-can-i-use-with-avatour)
2. Load our app and input the meeting code or select a Workspace to join a meeting. For more information on how to use our VR app, see our Knowledge Base article [here](https://avatour.com/support/what-features-are-available-to-vr-guests).

### 3.2 Meeting and Workspace Collaboration Tools {#meeting-tools}

Avatour allows collaboration in two main contexts:

1. **Meetings (synchronous):** Collaborate in real-time with other participants, including live site visits or reviewing recorded assets together.  
2. **Workspaces (asynchronous):** Review and interact with assets on your own schedule, 24/7.

The **collaboration tools are mostly similar** between meetings and workspaces, with some differences due to the synchronous vs asynchronous context.

#### 3.2.1 Interface Layout

The Avatour interface is organized around three main areas:

- **Left panel** – Workspace assets and supporting tools  
- **Center canvas** – Main viewing area for live video, assets and the workspace dashboard  
- **Right panel** – Contextual information, such as participants, meetings, or chat  

Most interactions are initiated from the **bottom menu**.  
Clicking a menu option opens a **side panel** on the left or right side of the screen, while the **center canvas** remains the primary viewing area.

---
#### 3.2.2 Meeting View Example

Here is an example of a view in an Avatour Meeting:

![Avatour Meeting UI with Assets Panel, blank Canvas and Participants Panel](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-assets-blank-participants.png)  
*Avatour Meeting with Assets Panel (left), Canvas (center), and Participants Panel (right)*

---

#### 3.2.3 Workspace View Example

Here is an example of a Workspace view:

![Avatour Workspace with Assets Panel, blank Canvas and Meetings Panel](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-assets-blank-meetings.png)  
*Avatour Workspace with Assets Panel (left), Canvas (center), and Meetings Panel (right)*

---

#### 3.2.4 Bottom Menu Overview

The bottom menu provides access to the main interface controls and panels:

**Meeting Bottom Menu**  

![Avatour Meeting Bottom Menu](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-bottom-menu.png)  
*Avatour Meeting Bottom Menu*

- **Assets** – Review workspace files, including recorded videos, images, snapshots, and PDFs. 
- **Chat** – Send messages to all meeting participants.  
- **Camera** – Turn your webcam on or off.  
- **Microphone** – Mute or unmute yourself.  
- **Present** – Present an asset, desktop, or webcam feed (see Present section below).  
- **Host Tools** (hosts only):  
    - **Lock Focus** – Lock the view for all participants.  
    - **Mute All** – Mute all participants.  
- **Enable Full Screen** – Make the meeting tab full screen.  
- **Exit Meeting** – Leave the meeting.  
- **Start Recording** – Use this button to start and stop recording manually during a meeting. Alternatively, meetings can be recorded automatically if **auto-start recording** is enabled in the workspace settings. In both cases, recordings are saved to the workspace assets.
- **Map** – Open or close the map panel to see the camera movement for assets with a GPS track. Clicking a location jumps to the exact point in the video. The map updates live as the video plays. Notes are also shown on the map.
- **Participants** – Open or close the participants panel.  
- **Meeting Info** – View the meeting code, meeting link, and access related tutorials.  

![Avatour Meeting Info](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-info-side-pane.png)  
*Avatour Meeting Info Side Pane*

- **Settings** – Adjust language, audio, and video settings. For live 360° video meetings, use **Show Bitrate** to monitor connectivity stats.

> Tip: Send the meeting link or add it to a calendar item to invite participants.

---

##### Present Menu

The **Present** option in the meeting bottom menu allows you to share content with all participants.

- **Camera** – Share your device camera (laptop, smartphone etc.). This can also be used during a live 360° video meeting to overlay a secondary view for close-ups or specific details. When sharing a smartphone camera (front or back) remote meeting participants can use the smartphone zoom and also switch on and off the torch.
- **Desktop** – Share your desktop screen with all participants.  
- **Asset** – Present an asset from the workspace. Selecting an asset opens the **Asset toolbar**, which provides playback controls and collaboration tools specific to the asset being presented.

##### Asset and Live 360° Toolbars in Meetings

When presenting an asset in a meeting, the **Asset Toolbar** appears above the canvas. Here are the tools and menu items available when <u>presenting an Asset in a Meeting</u> - explained from left to right.

![Avatour Menu while Presenting an Asset in a Meeting](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting.png) *Avatour Menu when presenting an Asset in a Meeting*

When a live 360° video is streaming into a meeting, this menu shows at the bottom of the canvas.

<img src="https://res.cloudinary.com/avatour/image/upload/c_fill,g_auto,w_600,h_120/avatour-screenshot-live360video-menu-meeting_cguwzb.png" alt="Avatour Menu with Live 360° Video in a Meeting" style="width:50%; display:block; border:1px solid #DDE5EA; border-radius:6px; margin:20px 0 4px;"> *Avatour Menu with Live 360° Video in a Meeting*

Here is a description of all the elements shown in the menus above.

- **Video Timeline / Progress Bar** – Shows video progress with notes and key topics extracted from audio. Click a note or topic to jump to that moment and open the note. Includes **Play / Pause** controls.   
- **Snapshot** – Capture a 360° or 2D image from the asset or a live stream. During a live 360° video meeting there is the option to take a "SuperFreeze" 360° snapshot. That is a higher resolution snapshot (6k) for which the live stream is paused to use the camera for a few seconds to take that snapshot. The camera operator also needs to allow a SuperFreeze snapshot.  
- **Spotlight** – Highlight a specific area for all participants during live sessions.  
- **Show/Hide Point-of-View (POV)** – Display where each participant is looking in the 360° video.  
- **Notes** – Create notes anchored to specific moments and positions in an asset or during a live video stream. (N.B.: When in a live stream an asset = snapshot will automatically be created to capture the note) 

>**Notes** are in essence conversations enabling collaboration directly in an asset giving the complete visual context. Each note has an author and can be categorized (Observation, Issue, Action, Recommendation), tracked by status (Open → In Progress → Resolved), allocated to an Assignee, and shared via direct links. If the asset has a GPS track notes are also showing the GPS coordinates. Notes can also be moved to another position (drag the note icon around to change the position) and moved in the timeline (move forward or backward in the timeline). You can also attach a file to a response in a note. Notes can be created (1) by clicking on the note icon in the menu at the bottom of the screen (the cursor will change and you can now create the note in the asset or live stream) and (2) with the help of AI based on spoken information in an asset.

  ![Avatour Note and Notes Filter](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-notes-and-filters.png) *Avatour Notes and Notes Filters*

>**AI generated Notes: Voice Commands** – These are automatically generated with explicit voice commands like “insert note,” “take a note,” or “make a note” when recording the asset. These notes then appear on the timeline and need to be **positioned and finalized** by the user. AI will also help with positioning the note by trying to find the object(s) mentioned.

  ![Avatour Notes - Voice Command Generated](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-notes-voice-command-generated.png) *Avatour Notes - Voice Command Generated*

>**AI Generated Notes: Implicit Verbal Evidence** – These are automatically generated when the recording detects mentions in the audio track of the video which sound like issues which need to be captured for follow up. AI Generated Notes first need to be approved by the note owner (see Workspace Dashboard below). Once approved these are similar to Voice Command Notes as they appear on the timeline and need to be **positioned and finalized** by the user. AI will also help with positioning the note by trying to find the object(s) mentioned.

- **Notes and Summary Panel** – Opens a side panel that displays all notes, key topics, and an executive summary for the asset. Clicking an item brings you to that moment in the video.  

  ![Avatour Asset Executive Summary](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-exec-summary.png) *Avatour Executive Summary while presenting an Asset in a Meeting*

  ![Avatour Topics](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-topics.png) *Avatour Topics while presenting an Asset in a Meeting*

  From the **side panel**, you can **print an asset report** or **download it as TXT or CSV file**. Reports can include several elements which you can **choose before exporting**. 

  ![Avatour Asset Report Print Menus](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-print-menus.png)  
    *Avatour Asset Report Print / Download Menus*  

  ![Avatour Print Asset Report Element Selection](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-element-selection.png)  
    *Avatour Asset Report Element Selection Menu*

- **Share Link** – Share a link to a specific note or scene in the asset.  
- **Closed Captions (CC)** – Display on-screen text transcription during video playback.

##### Asset Toolbar (Workspace)

When reviewing an asset in a workspace, the toolbar is similar but optimized for individual use:

![Avatour Menu while Presenting an Asset outside a meeting, e.g. when visiting a workspace](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-workspace.png) *Avatour Menu when presenting an Asset in a Workspace*

- **Video Timeline / Progress Bar** – Shows video progress with notes and key topics extracted from the audio track. Click anywhere on the timeline to scrub through the video. Click a note or topic to jump to that moment and open the note. Includes **Play / Pause** controls.  
- **Snapshot, Notes, Notes and Summary Panel Panel, Share Link, Closed Captions**  
- Not available: **Spotlight, POV** (these require live participants)  
- Additional controls:
    - **10-second steps** – Skip forward/backward  
    - **Playback Speed** – Adjust speed (0.5×–2×)  
    - **Trim Video** – Trim beginning or end of the asset


## 4. For Host and Admin Users - Avatour Web Console {#for-host-and-admin-users-avatour-web-console}

When you log in to your Avatour User Account, you will access the **Web Console**.  

### 4.1 Web Console - Overview Main Menu {#web-console-overview-main-menu}

On the left side, you will see the following menu items:

![Avatour Web Console - Main Menu](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu.png) *Avatour Web Console - Main Menu*

- **Workspaces** – Organize your content efficiently. Each workspace contains **Assets**, **Collaborators**, **Meetings**, and **Settings**.  
- **Assets** – Access and manage all your assets (videos, images, PDFs). Admins can view all account assets, and shared assets are visible to all users.  
- **Profile** – Manage your language, password and two-factor authentication (2FA).  
- **Analytics** – Track session activity, workspace usage, and ROI metrics.  
- **Settings** *(Admin only)* – Configure workspace, meeting, and asset defaults across the organization. Admins can also customize branding (logo, colors, backgrounds).  
- **Account** *(Admin only)* – Manage registered users and 360° cameras.  
- **Device Login** – Enter the code displayed on your 360° camera to pair it with your account. See also below 5.3 Account.
- **Tutorials** – Access guided tutorials and this User and Best Practices Guide 
- **Sign out** – Log out of the console.

> Sections like Profile, Device Login, Tutorials, and Sign out are self-explanatory and do not have detailed subsections.

---

### 4.2 Web Console - Details by Menu Item (with images) {#web-console-details-by-menu-item}

#### 4.2.1 Workspaces

Workspaces are flexible organizational units that let you manage assets, collaborators, and meetings in one place. You can create a new workspace with the **New Workspace** button in the upper right corner.

![Avatour Web Console - Main Menu Item Workspaces](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspaces.png) *Avatour Web Console - Main Menu Item Workspaces*

Click the bell icon to see a summary of workspace activity over the last 7 days.

![Avatour Web Console - Workspace Recent Activities](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspace-recent-activities.png) *Workspace Recent Activities*

Inside a workspace:

![Avatour Workspace with Assets Panel, Dashboard and Meetings Panel](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-dashboard.png) *Workspace with Assets (left), Workspace Dashboard (center), Meetings (right)*

In the center you see the workspace dashboard giving you an overview of all notes in the assets allocated to that workspace with several drop down menus to select by various notes attributes. Here you can also accept or delete the notes suggested by AI. You can also export all notes from this view.

In the bottom menus you will find:

- **Assets** – Manage files allocated to this workspace and add new ones.  
- **Collaborators** – 
  Control access to workspaces by 
    - **Viewer** – Can view assets. Invitation creates a Guest user if needed.  
    - **Editor** – Full workspace control, same rights as Host. Invitation upgrades user to Host if needed.  
> Multiple users can access a workspace simultaneously without a meeting. Public workspaces and meeting access settings provide alternative access.  
- **Report** – Generate a report using an Inspection Template on selected workspace assets. Responses are generated by AI based on the audio track(s) in the video(s) selected and can be edited.  

![Avatour Workspace Report and Asset Selection](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-selection-and-workspace-report.png) *Workspace Report and Asset Selection*

- **Map** – Display GPS-enabled asset locations on a map as described above for meetings. 
- **Meetings** – Organize meetings in the workspace with the following options: 
    - **Start Meeting** – Start an ad hoc meeting. The button will show **Join Meeting** when a meeting is alreay in progress.
    - **Copy Meeting Link** – Copy the meeting link to your internal clipboard and add it whereever needed (e.g. in an invitation of the calendar system of your choice, or in an email).
    - **Invite with External Calendar** – Use Microsoft Teams, Microsoft 365, Outlook, Google or Apple calendar systems for sending your invitations.
    - **Add** – Generate an invitation with Avatour. However, changes to the calendar item might not properly update. Better to invite with the above options **Copy Meeting Link** and **Invite with External Calendar**.
- **Settings** – Configure workspace and meeting defaults:

![Avatour Settings - Workspace View](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-settings.png) *Workspace Settings*

**Workspace Settings**

- **Report Template** – Select an Inspection Template for AI generated reporting. You can upload those in Account (see below).  
- **Enable Notifications** – Daily digest emails for note status changes.  

![Email Notifications - Example](https://res.cloudinary.com/avatour/image/upload/c_crop,h_600,w_600,x_170,y_60/avatour-screenshot-email-notification.png) *Email Notifications Example*

- **Public Workspace** – Anyone with the link can view assets directly.

**Meeting Settings**
  
* **Authentication required** – Participants must sign in.  
* **Allow guest access** – Permit non-registered users to view assets. 
* **Auto-Start Recording / Manual Start** – Choose if meetings auto-record or are started manually. 
* **Require host** – Host must admit participants; meeting ends when host leaves.
* **Allow spectator access** – Join without mic or camera; communicate via chat. When enabled a spectator meeting link is shown.
* **Password protected meetings** – Require a password for joining.
* **Show Travel-Savings Question** – Ask participants if the meeting reduced travel.

> Settings can be combined (e.g., no host required but password protected).

---

#### 4.2.2 Assets

Manage all 360°/2D videos (MP4, MOV, and Insta360 INSV), pictures (PNG, JPEG / JPG, HEIC, GIF, BMP, TIFF, and Insta360 INSP) and PDFs. Upload/download assets, allocate to workspaces, share with other users, rename, print/download reports, activate face blur, and AI summarization. Insta360 files are stitched automatically in the cloud, and can also be uploaded directly from the Avatour Camera Control App (see section 5.4.4).

![Avatour Web Console - Main Menu Item Assets](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets.png) *Main Menu Item Assets*

You can also generate the HTML code to enable a public embed of an asset, e.g. on your website. Simply click the "Enable public embed" check box and then click save to get the code.

![Avatour Web Console - Main Menu Item Assets](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets-embed-code.png) *Main Menu Item Assets*

#### 4.2.3 Settings

Admin Users have access to this menu to manage **Settings centrally for the entire Avatour platform for ALL workspaces. Changes in those settings will be applied from the time of change (e.g. to newly created workspaces and not to existing workspaces)**. Each setting can be ticked or unticked to become the default setting across the entire platform. Each setting can also be locked, meaning that the default setting can not be changed by other users of the platform. We also offer custom domains and custom branding.

![Avatour Web Console - Main Menu Item Settings](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-1-of-2?_v_2026-10-31.png)

![Avatour Web Console - Main Menu Item Settings](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-2-of-2.png) *Settings Section*

#### 4.2.4 Account

Here you can see details of your account and manage registered user accounts (Host, Admin, Guest) including their workspace access as well as upload inspection templates to generate workspace reports (see above).

![Avatour Web Console - Main Menu Item Account](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-1-of-3.png) *Account Overview - Upper sections*

![Avatour Web Console - Main Menu Item Account](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-2-of-3.png) *Account Overview - Workspace Access Management*

![Avatour Web Console - Main Menu Item Account](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-3-of-3.png) *Account Overview - Lower sections*

#### 4.2.5 Analytics

Provides insights into meetings, workspace usage, and ROI metrics.

![Avatour Web Console - Main Menu Item Analytics (1 of 3)](https://res.cloudinary.com/avatour/image/upload/v1794224327/avatour-screenshot-main-menu-analytics-1-of-3.png) *Analytics - Live Meetings and Workspace Engagement*

![Avatour Web Console - Main Menu Item Analytics (2 of 3)](https://res.cloudinary.com/avatour/image/upload/v1794402103/avatour-screenshot-main-menu-analytics-2-of-3.png) *Workspace Activity and Viewed Assets*

![Avatour Web Console - Main Menu Item Analytics (3 of 3)](https://res.cloudinary.com/avatour/image/upload/v1794384113/avatour-screenshot-main-menu-analytics-3-of-3.png) *Savings and Device License Usage* 

## 5. Onsite - How to Use the Avatour Turnkey Kit {#onsite-how-to-use-the-avatour-turnkey-kit}

### 5.1 Getting Started
Here you will find a very comprehensice online guide for your first steps with the Avatour Turnkey Kit: [Quick Start Guide – Avatour Turnkey Kit 3.1 (Pilot PanoX V2 setup)](https://avatour.com/quickstart-panox-v2)

And here is also the picture with instructions you will find inside the lid of the 3.1 kit case.
![Picture inside the lid of the Avatour Kit case](https://res.cloudinary.com/avatour/image/upload/avatour-turnkey-kit-3.1-inside-lid-picture.png) *Picture inside the lid of the Avatour Kit case* 

Follow the guide and instructions to unpack, assemble, and power on your camera.

---

### 5.2 Useful Tips

#### External Battery – Longer Live Meetings & Improved Thermals 

The camera's internal battery lasts 30-45 minutes. There will be an alert when the battery is running low. With an external battery you can extend the operating time and even make it infinite as you can swap batteries during operation.

- **If your kit includes a Ulanzi battery:** Attach it between the tripod base and the extendable stick, then connect the battery to the camera via USB-C.  

- **If your kit includes a Telesin battery stick:** Mount the camera directly onto the Telesin extendable battery stick and connect it via USB-C.  

Using the external battery:

1. Extends total battery life from 30-45 minutes (camera battery only) to 2-3 hours.  
2. Adds stability to the camera setup.  
3. Helps prevent potential overheating.  

**Important Notes:** 
> We recommend always using the external battery from the start, especially for live meetings. 
> 
> You can use any external battery but the above battery solutions integrate nicely with the 360° cam. 
> 
> You can also connect the 360° cam directly to the mains but this will limit mobility.

#### Audio Considerations for Live Meetings and Recordings

- **Noisy environments:** 
  Use the Shokz headphones included in your kit for clear audio capture.  
    - **Power On/Off:** Hold the “+” button for 3 seconds (blue LED = on, red LED = off).  
    - **Bluetooth Pairing Mode:** While the headset is off, hold the “+” button for 5 seconds (LED flashes blue/red).  
    - **Volume:** Use the “+” and “-” buttons.  

- **Quieter environments / multiple participants near camera:** 
  Use the NoxGear clip-on speaker. It’s not as high fidelity as conference speakers (e.g., Jabra Speak), but is easy to clip onto your shirt and captures nearby voices effectively.  
    - **Power On/Off:** Hold the Play/Pause button for 2 seconds.  
    - **Bluetooth Pairing Mode:** Automatically enters pairing mode when powered on (LED flashes blue/red; solid blue when paired).  
    - **Volume:** Use the “+” and “-” buttons.  

- **Using your own device:** If you prefer an alternative (e.g., a conference speaker or personal headset), you can pair it via the camera: Settings → Bluetooth.

**Important Notes:** 
> When an audio device has successfully connected you will hear a confirmation message and you will see in the upper part of the camera screen an icon for an audio headset.
> 
> Stay well within the range of the bluetooth connection as otherwise you risk to lose the audio connection. 

#### Connectivity
**Before you start:** Ensure internet connection via:

- **Local WiFi** (preferred)
- **Mobile Network** (if outside WiFi range)

**Recommended bandwidth:** 10 Mbps uplink/downlink for full 360° streaming (~5 Mbps). Lower bandwidth (1–2 Mbps) only works when standing still.

##### Test Network Speed
- **Single-location test:** Any speed checker you normally use (e.g., [Speedtest](https://www.speedtest.net)) to verify both upload  bandwidth.   
- **Walking test across site:** From the camera: Settings → Network → Connection Test. Walk through the entire space to confirm coverage and bandwidth.

##### Local WiFi
- Highly recommended for stable connections.  
- If IT requires whitelisting, find MAC address: Settings → About → WiFi Address.

##### Mobile Network
**Option A: Kit-provided hotspot & SIM**  

- Attach GlocalMe hotspot to Telesin battery stick (magnet).  
- Ensures no interference and maintains connection if moving away from camera.  
- Troubleshooting:
    - Confirm pre-installed SIM (not Cloud SIM).  
    - Enable 5G in SIM Card Manager.  
    - Verify correct APN for your region ([APN setup guide](https://avatour.com/support/how-do-i-change-the-apn-on-my-glocalme-hotspot)).

**Option B: Personal hotspot / SIM**
- Use your own smartphone or dedicated hotspot.  

**Important Notes:**  
> Keep hotspot off while connected to WiFi; enable only when out of range. The camera's OS dynamically switches between WiFi networks based on signal strength and may inadvertently switch to the hotspot even when WiFi is available.

> Always keep the hotspot in a direct  line to the 360° camera, e.g. do not put the hotspot in your trousers' back pocket as your own body will be in the way.

> Mobile networks may throttle bandwidth unexpectedly. Check with your carrier on data plan limits, or contact Avatour support if using our hotspot and SIM.
 
> In some cases 4G / LTE networks might give a better signal than 5G networks. Always test both.

##### Low Bandwidth Situations
- Pre-record location videos for later playback ([recording guide](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).  
- Share a smartphone camera stream to supplement low-bandwidth areas (0.1–0.3 Mbps upload).

##### No Connectivity
- Only pre-recorded video can be used ([recording guide](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).

#### Other Onsite Participants – Best Practices

When multiple participants join a live Avatour meeting from the same location as the 360° camera, careful management of **audio and bandwidth** is crucial:  

- Each smartphone, tablet, or laptop connected onsite consumes network bandwidth and can negatively impact the 360° camera feed.  
- Multiple microphones and speakers in the same space can cause **audio feedback**, making the meeting experience unpleasant for all participants.

To address these challenges, follow these **best practices**:

- **Use wired or wireless headphones:** Preferably with noise-canceling to prevent echo and feedback.  
- **On-Site Mode:** Join the meeting in On-Site mode when physically present near the 360° camera as this mode is optimized for onsite use:
    - Mutes the participant’s mic and speaker by default.
    - Does **not** send the participant’s camera feed.
    - Does **not** display the 360° camera feed in the participant’s browser.
    - Conserves network bandwidth, ensuring the 360° camera has maximum available upload for the live stream.
    - Useful when a user wants to share specific details; you **can share back your camera** for targeted views.
- **Mute when not actively speaking:** Prevents unwanted audio feedback and distractions.
- **Use a separate network if possible:** Have your smartphone connected to a different network than the camera’s network to reduce interference.

Following these guidelines ensures a smooth, high-quality live tour for both onsite and remote participants.

### 5.3 Avatour 360° Camera App {#avatour-360-camera-app}

The Avatour 360° Camera App runs on the Pano X V2 itself. You can also control the camera from your phone with the Avatour Camera Control App (see section 5.4.2), but uploads still happen here, in the Gallery on the camera.

Here are (1) the Top Level, (2) Settings and (3) Network Settings menus.

![Avatour 360° Camera App - Three Menus](https://res.cloudinary.com/avatour/image/upload/v1795447938/avatour-screenshot-cam-app-3-menu-screens.png) *Avatour 360° Camera App - 3 Menus*

**Quick Capture** - For convenient offline 360° video recording onto the SD storage card in the 360 cam. - For a detailed description see [How do you record and upload 360 videos with the Avatour App?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app). We recommend using an external audio device (connected via bluetooth). N.B. You can also change the video degree from 360° to 270°, 180° and standard 2D videos and pictures, e.g. for focus or blanking out confidential areas - simply change the modes in the bottom right corner once in the QC screen (*only possible however with a 4k resolution chosen in Settings for Quick Capture - see below*)

**Live Meeting** - For live 360° Video Conferencing. You will see your workspaces and clicking on one will initiate the live video stream from the 360° camera. Before you can join the meeting with your 360° cam you need to connect an audio device via bluetooth. For a detailed description see [How to start a Live Capture meeting with your Pilot camera?](https://avatour.com/support/how-to-start-a-live-capture-meeting-with-your-pilot-camera)

When hosting a Live Capture meeting with your 360 camera, you will have similar meeting tools available to when participating in the meeting with a browser. Here is an overview of the different screens you will have access to during a live meeting. Simply swipe to the side to change the views.

![Avatour 360° Camera App - Three Menus](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-screens.png) *Avatour 360° Camera App - 5 Screens during Live Meeting*

When you tap the screen you will have access to some settings of which most already have been described above. Here is another overview.

![Avatour 360° Camera App - Settings during Live Meetings](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-settings-screens.png) *Avatour 360° Camera App - Settings during Live Meetings*

Optimize Motion is mainly for when viewers are using VR headsets in order to reduce potential risk of motion sickness and visual jitter. Direction Lock and changing the video angle is described above.

**Gallery** - Find here all your 360° videos and pictures ready for upload to the Avatour Web Console - no additional manual steps like stitching or file format conversions are needed. You can upload and delete assets in bulk - touch "Select" at the top of the screen. Before uploading you can choose several processing steps like "Blur faces", generate "AI summarization" and optimize the audio signal "Enhance Speech". You can even choose a workspace to allocate the asset to - it will of course also be in the general asset section in the Web Console.

**Settings** - Within Settings, you have the following options:

- **Network**: This option allows you to change which WiFi network the camera is connected to or run a network connection test to view your streaming throughput
- **Bluetooth Audio**: Connect here any bluetooth audio device for Live Meetings (obligated) and Quick Capture (highly recommended). The camera's built in microphone and loudspeaker are not very strong.
- **Live Capture**: Adjust your Live Capture settings depending on available bandwidth, guest’s VR sensitivity, or if your camera’s protective lenses are installed:

    - **Target Frame Rate (optional)**: Adjust the frame rate for your Live Capture video between 15 fps, 24 fps, and 30 fps. Higher frame rates produce a smoother video, but will require more upload bandwidth. Default: 15 fps
    - **Target Bitrate**: Enables you to increase or decrease the maximum streaming bitrate for your Live Capture. You can set your target bitrate between 1 Mbps and 10 Mbps. Higher bitrates will result in higher video resolution, but will require more upload bandwidth. Default: 5 Mbps
    - **Optimize Motion**: This will decrease the video frame rate, generating less load on your network's upload bandwidth, and increase your streaming bitrate. In addition, this option helps to reduce motion sickness for VR participants. Default: Off
    - **Direction Lock**: This will "lock" the 360° no matter how you move the 360° cam. If you want the 360° video to move with the camera movement, e.g. you want to "point" with the front lens to something the set Direction Lock to No. Then the camera will behave like a traditional camera and it might be more useful for guided tours. Default: Yes
    - **Initial Orientation**: When you set Direction Lock to No then you can choose which lens (front or back) should be the initial orientation when you start the live video. Default: Looking at Operator as this is the most natural way to start a live meeting (= back lens). Quick Capture is different (front lens is Initial Orientation by default - see below).

- **Quick Capture**: Adjust your Quick Capture settings depending on your preferred video frame rate, available bandwidth for recorded video uploads and other preferences. Map related features as explained above (e.g. map view, notes in a map) are possible when a GPS signal is received and the location setting in the native camera settings is enabled (should be by default). The location / GPS icon in the top right corner of the Quick Capture screen should be green. It might take some moments to receive the GPS signal and establish the connection.
    - **Resolution**: Here you can change the resolution. *(The 6k resolutions are experimental and need a manual stitching step in the Gallery before upload to the Avatour Web Console.)*
        - **4k** - This is the standard and maintains a good balance between video quality and file size.
        - **6k @ 30 fps** *(requires an additional stitching step in the Gallery)*
        - **6k @ 10 fps** *(requires an additional stitching step in the Gallery)* - This is useful if you want to keep file size lower than with the 30 fps when smooth motion is less important.
        - For other resolutions you can also use the native camera apps, also on the PanoX V2, for details see [How do you record and upload 360 videos with the Avatour App?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)
    - **Target Frame Rate** *(only available for 4k resolution)* - Adjust the frame rate for your Quick Capture video recordings between 15 fps, 24 fps, and 30 fps. Higher frame rates produce a smoother video, but will increase video file size and upload time. Recommended: 30 fps
    - **Target Bitrate** *(only available for 4k resolution)* Set the target bitrate for Quick Capture uploads between 5 Mbps and 20 Mbps. Lower bitrates increase upload speeds, but will decrease video quality. Recommended: 20 Mbps
    - **Direction Lock**: Same as above under Live Capture. The default Initial Orientation is always the front lens for Quick Capture.

  > See also our [Avatour 360° Video File Size Calculator](https://avatour.com/support/avatour-360deg-video-file-size-calculator) for further advice on the above settings and video file sizes. To prevent running out of data storage there will be an alert so that you can stop recording and free up storage (e.g. by uploading videos from the Gallery to the Avatour Web Console Assets).

- **Tutorial**: Call up the short tutorial for camera operators.

- **Startup / Homescreen**: Here you can set Avatour as your default home screen when you switch on the cam. (N.B.: Please only choose Avatour or Launcher2 from the options shown).

![Avatour 360° Camera App - Account Login](https://res.cloudinary.com/avatour/image/upload/v1795508708/avatour-screenshot-cam-app-3-startup-screens) *Avatour 360° Camera App - Startup / Homescreen Selection*

- **About**: View the device serial number and software version. Here you can also check for software updates. If requested for a software update, please allow the update in settings.

**Account / Login** - For login with your Avatour host or admin account. When you are logged out the menu items Live Meeting and Login will be grayed out. Click on Login to show the 6-digit code, then go to the Device section in the Web Console on your laptop and enter the code there (see also above Device Login in 4.1). You can also scan the barcode with your smartphone which takes you to the Device section on the smartphone where you can then add the 6-digit code as well (requires that you are logged in on your smartphone).

![Avatour 360° Camera App - Account Login](https://res.cloudinary.com/avatour/image/upload/v1795448535/avatour-screenshot-cam-app-3-login-screens) *Avatour 360° Camera App - Account Login*

**Handsfree** - Here you can connect your smartphone via bluetooth to the 360° cam and do Quick Captures and start/stop a Live Meeting from your smartphone. Currently we only support Chrome on Android phones for the connection page (avatour.live/remote...). Enter the pairing PIN on your smartphone and click Connect. Follow the instructions on your phone to pair the camera. 

![Avatour 360° Camera App - Account Login](https://res.cloudinary.com/avatour/image/upload/v1795452577/avatour-screenshot-cam-app-1-plus-3-handsfree-screens.png) *Avatour 360° Camera App - Handsfree Screens on cam and smartphone*

After successfully having paired the 360° cam with your smartphone you will see the above two screens on the right on your smartphone which allow you to use Quick Capture and start / stop a Live Meeting from your smartphone.

This is for use cases in which e.g. you want to operate the 360° cam remotely when mounted on a helmet. For the different mounting options see also [What are the various mounting options for the 360° camera?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)

> **Tip:** You can also use the Avatour Camera Control App on iOS and Android as a remote control for the Pano X V2 (see section 5.4.2).

### 5.4 Avatour Camera Control App (iOS and Android) {#avatour-camera-control-app}
 
The Avatour Camera Control App connects your phone or tablet to a 360° camera. What you can do depends on the camera:
 
|  | Pano X V2 | Insta360 X4, X4 Air, X5, X6 |
| --- | --- | --- |
| What the app is for | Remote control (handsfree) | Quick Capture and upload |
| Quick Capture | Start and stop video recordings | Photos and video |
| Live meetings | Start and end live meetings | Not available |
| Upload to Avatour | From the **Gallery** in the Avatour 360° Camera App on the camera itself (see section 5.3) | From the Camera Control App (see section 5.4.4) |
| Connection to your phone | Bluetooth | Bluetooth to find the camera, then the camera's WiFi |

#### 5.4.1 Getting Started {#camera-control-app-getting-started}
 
**You need:**
 
- An Avatour account
- A phone or tablet with the Avatour Camera Control App installed
- A supported 360° camera: Pano X V2, or Insta360 X4, X4 Air, X5 or X6
 
**Sign in:**
 
1. Open the app and enter your Avatour email and password.
2. If two-factor authentication (2FA) is required, enter the 6-digit code from your authenticator app.
 
**The home screen has three tiles:**
 
- **Camera:** control a Pano X V2 remotely, or connect an Insta360 for Quick Capture. The tile shows whether a camera is connected.
- **Gallery:** view, rename, upload and delete files from your Insta360 or your phone (see section 5.4.4).
- **Account:** see your name, email, company, tier and app version, or sign out.
 
![Avatour Camera Control App - Home screen, camera selection, Gallery and Account](https://res.cloudinary.com/avatour/image/upload/v1798818759/avatour-screenshot-mobile-app-home-camera-gallery-and-account-screens_cydlnn.png) *From left: the home screen, the camera selection screen, the Gallery and the Account screen*

#### 5.4.2 Pano X V2: Remote Control for Quick Capture and Live Meetings {#camera-control-app-pano-x-v2}
 
With a Pano X V2, your phone works as a remote control for the camera – for example when the camera is mounted on a helmet or a stand (see [What are the various mounting options for the 360° camera?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)). You can start and stop Quick Capture video recordings, and start and end live meetings. Taking photos from the app will follow in a later version.
 
> **Important:** Your recordings stay on the camera. Upload them from the **Gallery** in the Avatour 360° Camera App on the camera itself (see section 5.3).
 
**Connect the Pano X V2**

The app connects to the Pano X V2 via Bluetooth. Switch on Bluetooth on your phone and stay within a few metres of the camera.

1. Turn on the camera.
2. In the app, tap **Camera**, then **Pano X V2**.
3. Tap **Scan QR code** and scan the QR code shown on the camera, or enter the 6-digit PIN and tap **Connect**.
 
A details card appears briefly when the camera connects. It shows the device name and ID, the battery level and the connected audio device. To see the card again, tap the camera icon. To end the connection, tap **Disconnect** on the card.
 
**Record (Quick Capture)**
 
1. Tap **CAPTURE**.
2. Choose a lens mode: **360**, **270**, **180** or **2D**. The narrower modes let you focus on one area or keep confidential areas out of the picture. They only work if the Quick Capture resolution on the camera is set to **4k** (see section 5.3).
3. Tap the record button. A timer shows how long you have been recording. To mute or unmute the headset microphone, tap the Bluetooth icon.
4. To stop, tap the button again. **Asset saved to gallery** confirms that the recording was saved in the Gallery on the camera.
 
![Avatour Camera Control App - Pano X V2 pairing and Quick Capture](https://res.cloudinary.com/avatour/image/upload/v1798818779/avatour-screenshot-mobile-app-pano-x-v2-pairing-and-quick-capture_z9ipx0.png) *From left: pairing the Pano X V2, the details card once connected, choosing the lens mode, and a recording in progress*
 
**Host a Live Meeting**

Before you start, make sure that:

- the camera is signed in to your Avatour account (see section 5.3, Account / Login)
- a Bluetooth headset or speaker is connected to the camera (see section 5.2, Audio Considerations)
- you have the meeting code of the workspace you want to stream to
 
1. Tap **LIVE**.
2. Enter the 5-character meeting code of the workspace you want to stream to. You'll find it in the meeting link (`https://avatour.live/join?s=xxxxx`) or under **Meeting Info** in the meeting (see section 3.2.4).
3. Tap **Start meeting**. While the meeting is running, the app shows **Live meeting** and the name of the workspace.
4. To end the meeting, tap **End meeting**. **Live meeting ended** confirms that the meeting has ended.
 
![Avatour Camera Control App - Pano X V2 live meeting](https://res.cloudinary.com/avatour/image/upload/v1798818799/avatour-screenshot-mobile-app-pano-x-v2-live-meeting_fza7z8.png) *From left: the meeting code field, a meeting code entered and ready to start, a live meeting in progress, and the meeting ended*

> **Note:** If a meeting can't start, the app shows a message explaining why.

#### 5.4.3 Insta360: Quick Capture {#camera-control-app-insta360-quick-capture}
 
With an Insta360, you record 360° photos and videos with the app and then upload them to Avatour (see section 5.4.4). Live meetings are not available with Insta360 cameras in the app.
 
**Before you start**
 
> **Camera settings:** In the Insta360 app or on the camera, set a video mode of 4K, 5.7K, 5.7K+ or higher. Do not use loop modes, which split a capture into multiple segments.
 
- Charge the camera and check that a memory card is inserted.
- We recommend an external microphone, especially if you want to use **AI summarization**. Clear audio gives better results (see section 6.5).
 
**Connect the Insta360**

The app finds the Insta360 via Bluetooth and then connects to the camera's own WiFi. Switch on Bluetooth and WiFi on your phone. While your phone is on the camera's WiFi, it has no internet connection – the app asks you to switch networks when you upload (see section 5.4.4).
 
1. Turn on the camera and keep it close to your phone.
2. In the app, tap **Camera**, then **Insta360**.
3. Wait while the app starts the camera's WiFi and joins it. You don't need to change any WiFi settings yourself.
 
A details card appears briefly when the camera connects. It shows battery and charging, SD card space, model, serial number and firmware – check it before you start a long capture. To see the card again, tap the camera icon on the capture screen. To end the connection, tap **Disconnect** on the card.
 
**Take photos and videos**
 
1. Drag the live preview with your finger to look around in 360°.
2. Choose **PHOTO** or **VIDEO**.
3. Tap the shutter button. For video, a timer shows how long you have been recording.
4. To stop a video, tap the button again.
 
A confirmation appears after each photo.
 
![Avatour Camera Control App - Insta360 Quick Capture](https://res.cloudinary.com/avatour/image/upload/v1798818740/avatour-screenshot-mobile-app-insta360-quick-capture_tgkbkk.png) *From left: joining the camera's network, the details card once connected, the live preview and a recording in progress*
 
> **Note:** Insta360 recordings are currently always full 360°. Narrower viewing angles (270°, 180° or 2D), as on the Pano X V2, are not yet available for Insta360 cameras.
 
> **Tip:** The app warns you when the camera's SD card is at least 75% full. Upload your files and delete the ones you no longer need before you continue.

#### 5.4.4 Insta360: Gallery and Upload {#camera-control-app-insta360-gallery-and-upload}
 
While an Insta360 is connected, the **Gallery** shows the files on the camera's SD card. You can also upload photos and videos from your phone's own gallery: tap **Include photos and videos from this device**, then select and upload them in the same way.
 
- **Single file:** tap it, then choose **Upload** or **Delete**, or tap the pencil icon to rename it.
- **Several files:** tap **Select**, choose the files, then tap the upload or delete icon.
- **Refresh the list:** pull down.
 
> **Note:** Renaming sets the title of the asset in Avatour. The original file name stays the same.
 
> **Important:** **Delete** removes the file from the Insta360 or phone you are viewing. Make sure the file is uploaded first.
 
**After you tap Upload:**
 
1. Choose your processing options. Your organization's settings control which ones you see.
    - **Blur faces** hides faces.
    - **Enhance speech** makes voices in a video clearer.
    - **AI summarization** creates a summary and key topics from the audio in a video.
2. Tap **Next**, then add the files to any workspaces you own or can edit, or skip this step.
3. Tap **Upload**. If the app asks you to change networks, connect to a WiFi network that can reach Avatour, or use mobile data.
4. The app copies each file from the camera to your phone, then uploads it. Keep the app open until a checkmark appears on each file.
 
![Avatour Camera Control App - Insta360 Gallery and upload](https://res.cloudinary.com/avatour/image/upload/v1798818819/avatour-screenshot-mobile-app-insta360-gallery-and-upload_k9dghf.png) *From left: selecting files in the Gallery, the processing options, adding the files to workspaces, and a file being copied from the camera before upload*
 
> **Note:** After a successful upload, the copy on your phone is deleted automatically. The original stays on the Insta360's SD card until you delete it.
 
> **Important:** 360° files can be very large, so use a good WiFi connection. Uploading over LTE or 5G can use up your data plan.
 
> **Note:** Insta360 files (.insv and .insp) are stitched in the cloud and exported at the highest resolution. You can then find them under **Assets** in the Web Console (see section 4.2.2).

## 6. Best Practice Advice {#best-practice-advice}

### 6.1 First (informal) Uses and Getting Familiar

For your first uses and getting familiar with the Avatour Web Console and the Avatour Turnkey Kit we recommend the following steps:

1. Take the kit home and play with it with family and friends using your home internet connection.
2. Take the kit to the office and connect to a corporate network (corporate issues might evolve, e.g. corporate firewalls - but you know from step one that Avatour is working and this is a topic to sort out by your IT team with the help of Avatour).
3. Start to use Avatour onsite (outside your office) at the meeting location to which remote participants would usually need to travel to. More connectivity topics might evolve. Avatour to help in cooperation with your IT team.
4. Start using with internal and external remote participants.

### 6.2 Before a 360° Video Live Meeting

- We recommend to do a recorded 360° video tour before any live tour if time allows for three reasons: (1) Have a fallback solution for the live tour, (2) have something for documentation and later review (on top of the recorded live tour) and (3) start to create a library of 360° videos of all your sites which can be helpful for many use cases. 
- All kit components charged for at least 90 minutes before the live meeting. We recommend to have all devices on continuous charge when not in use. Like that all devices will always be ready, also for unplanned ad hoc meetings.
- Have the kit fully assembled (1. tripod base + 2. Ulanzi battery / Telesin extendable stick + 3. 360° cam).
- Confirm a Workspace is created for hosting a live meeting and include all relevant Assets.
- Invite all participants to the meeting through your Workspace. This creates an invite on all participants calendars, and includes the meeting invite link.
- Pair and connect your bluetooth headphones or speaker you plan to use for your tour to the camera.
- All onsite smartphone users should connect from a different network than the camera’s network. This will reduce the load on the camera’s network bandwidth.
- If you are alone as a camera operator, take a smartphone with you in the case you want to smartphone camera-share and show fine details.
- Confirm the 360 camera can connect to your local WiFi.
- Prior to an Avatour meeting, plan out the route you will take through the facility. Do a test Avatour meeting with the camera, and check that all areas have bitrates above 1 Mbps bandwidth. This can be seen on the camera screen itself, or as a remote participant by going to Settings and activating Show Bitrate.
- If you notice some areas have little to no bandwidth, it is best to take images or a recording. These can then be presented during the meeting for remote participants to review. You can follow the guide above that explains our Quick Capture for offline recording and uploading videos/images.
- If you have remote participants joining the meeting who have not used Avatour before, provide them with a short summary of the platform, its functionality (360 live video, assets, snapshots, annotations, spotlight) and the meeting tools.
- You can start in another video conferencing solution (e.g. Teams, Zoom, Google Meet) but before moving over to Avatour, completely close the other video conference application. In some cases, these other applications will prioritize your device’s microphone/speakers/webcam, causing them to be disabled for Avatour. Additionally, do NOT run Avatour AND another video conference at the same time as this will reduce available bandwidth.
- If you are planning to use the 360 camera in a high temperature environment, it’s recommended to use the cooling module (Pilot Pano only). This will help reduce the chances of the camera overheating and shutting down automatically.

### 6.3 When Operating the Cam Onsite for a 360° Video Live Meeting

- When operating the camera, make sure that you **walk slowly** and **stop frequently setting the cam down on its tripod**. This helps with (1) video quality as you produce less video data by not moving the camera around unnecessarily and (2) reduces any potential video downtime when the camera’s network connection switches between WiFi Access Points (APs).
- Hold the camera out in front of you, and above eye level. This allows all remote participants to see the majority of your surrounding area.
- For instances where the camera needs to remain stable, use the tripod stand and extend the camera to the correct height, best to eye-level.
- Always connect the camera to your local WiFi network where possible. For areas without WiFi access, use the provided or your own hotspot. Always keep the hotspot switched off when not in use indoors as otherwise the 360° cam could connect to the hotspot which we do not want indoors. Always keep the hotspot in a direct  line to the 360° camera, e.g. do not put the hotspot in your trousers' back pocket as your own body will be in the way.
- When the camera bitrate starts to drop below 2 Mbps, walk slower or stop completely until the signal stabilizes again. This usually happens when you change from one WiFi Access Point to another. 
- If you know the connectivity and video will drop when moving to a specific location (Example: moving from an indoor production area to an outdoor area), let the remote participants know in advance.
- If needing to show something in high detail or small writing, you can go very close with the 360° cam and you can also use your own or an onsite participant's smartphone to join the meeting and present your / their phone’s (back-facing) camera.
- If possible we recommend that one additional person is onsite to help with the above described smartphone camera share as this often proves to be helpful / needed.
- Ideally onsite smartphone users should join the meeting (1) in onsite mode and (2) on a different network from that the camera is using to not take away crucial upload bandwidth from the 360° cam.
- All onsite participants joining from their smartphone should be muted, unless actively speaking.

### 6.4 When Operating the Cam Onsite for Quick Capture (offline 360° video recording)

- The non-connectivity related advice above in general also apply to offline recording (e.g. go slowly).
- Always use an external bluetooth audio headset.
- Check that GPS is working when required.
- Anticipate what viewers will want to see, e.g. details, go very close with the 360° cam and wait for a few moments.
- Set the camera down and point to things you want to highlight. If you set Direction Lock to No you can even point to something with the 360° cam (e.g. using the front lens).  
- If you record for an AI-generated report, see the next section.
- Recording with an Insta360? Use the Avatour Camera Control App to capture and upload (see sections 5.4.3 and 5.4.4).

### 6.5 Getting the Best Results from AI Reports {#ai-best-practice}

Have the end in mind: your report. Think of your walkthrough as a prompt made of audio and video – the clearer and better structured it is, the better the AI can generate your **asset report** (executive summary, summary by locations, notes, topics, transcription) and, if you use an inspection template, your **workspace report**.

**Before the walkthrough**

- Always use an external Bluetooth audio device – a clear audio signal is crucial for AI processing.
- Plan the route you want to walk.
- If you want a workspace report, upload your **inspection template** (under Account) and select it as **Report Template** in the Workspace settings. Get familiar with its sections and questions.

**During the walkthrough**

- Mention general information (e.g. site name, site size, date of inspection) at the beginning of the walkthrough.
- Name each site section (e.g. room, area, level) when you enter it, and say when you leave it. Visit one section after the other. If you return to a section later, say that you are back in it – otherwise the AI might assign your comments to the wrong section.
- Comment on things while you are in the right section and while they are in view, so your comments are anchored at the right moment in the timeline – and, if the AI can detect the object, even at the right position in the video.
- Describe issues and required actions clearly. The AI detects such mentions and creates **AI Generated Notes (Implicit Verbal Evidence)** from them.
- Name the concrete object you are commenting on while it is in view – the AI uses this to position the note at that object in the video.
- To make sure a note is created at a specific point, use a voice command ("make a note", "take a note" or "insert note") to create a **Voice Command Note**.
- If you use an inspection template, refer to its sections and questions and use the same terminology, so the AI can match your comments to them.
- Measurements cannot be taken from the video: measure with a suitable device and read the values out loud, including units.
- Speak loud and clear, pause briefly between items and avoid side conversations – everything said becomes part of the transcription.

**After the walkthrough**

- When uploading from the Gallery (on the Pano X V2 or in the Avatour Camera Control App), select **AI summarization** and **Enhance Speech**.
- Approve the AI Generated Notes in the **Workspace Dashboard**, then position and finalize them together with your Voice Command Notes.
- Check the summaries and the workspace report and edit where needed. AI outputs are drafts for your review.

The more support you give the AI during the walkthrough, the less editing your final report will need.



