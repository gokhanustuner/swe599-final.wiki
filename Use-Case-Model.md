# Introduction

In this document, we aim to have the actors and goals of the system, brief-format use cases, fully-dressed format use cases, and some Use-Case diagrams. All use cases are intended to be written in _Essential, and Black-Box Style_, which provides a UI-independent and avoids a system-internals elaboration approach. Using these techniques, we intend to elicitate most of the functional requirements and clear ambiguities. After the emergence of the final form of our use cases, I am planning to benefit from each use case to create our feature tests, as they correspond to end-to-end scenarios.

# Actors and Goals

| Actor  | Goal |
| ------------- | ------------- |
| Application User  | Register to system<br>Login to System<br>Logout from System<br>Create Enterprise<br>Create Policies<br>Create Enrollment Tokens<br>Enroll Devices<br>Manage Devices<br>View Devices' Attributes|
| Device User  | Use Google Device Policy<br>Complete enrollment process<br>Use her/his device in work profile|
| Android Management API | Provide features to manage Android Devices|
| Email Service | Send enrollment tokens to Device Users|

# Brief Format Use Cases
## Register to System
A person without an account visits the system. She/He enters her/his email and password. The system validates the person's entries and creates a User.

## Authenticate User
An Application User visits the system and enters her/his credentials, which are email and password. The system validates the credentials of the User and the User is authenticated.

## Logout User
An Application User requests for logging out. Then the system clears her/his session data stored in the system.

## Create Enterprise
An Application User goes to the "Create Enterprise" page, enters the "enterprise display name" and the Contact Info containing fields contact email, data protection officer, data protection officer email, data protection officer phone, eu representative name, eu representative email, eu representative phone. Application User submits the Enterprise info and the system sends a request to the Android Management API to create an Enterprise. The system records the unique name of the Enterprise.

## Create Policy
An Application User goes to the "Create Policy" page. User enters the values into the policy fields explained in the following link; [https://developers.google.com/android/management/reference/rest/v1/enterprises.policies](https://developers.google.com/android/management/reference/rest/v1/enterprises.policies)

Application User selects whether the Policy is the default policy that will be applied to newly enrolled devices. Application User submits the Policy info and the system sends a request to the Android Management API to create a Policy that belongs to the Enterprise, which the Application User created. The system records the unique name of the Policy.

## Create Enrollment Token
An Application User goes to the "Enroll Device" page. User selects the Policy that will be enrolled to the enrolled device. Application user enters the Device User that will be notified via email that contains the Enrollment Token. The Enrollment Token is created for Personally-Owned devices.

# Fully-Dressed Format Use Cases
| **Use Case UC1: Enroll Device**  |
| ------------- |
| **Scope:** MDM<br><br>**Application Level:** user goal<br><br>**Primary Actor:** Application User<br><br>**Stakeholders and Interests:**<br>- _Device User:_ Wants easy access to enrollment tokens, complete its device's enrollment via Android Device Policy application, no errors regarding the enrollment tokens.<br>- _Android Management API:_ Wants to provide the relevant API layer for the implentation of device management features.<br>- _Email Service:_ Wants to send enrollment tokens as email to the device users.<br><br>**Preconditions:**<br>- Application User is identified and authenticated<br>- Application User created Enterpirse<br>- Application User created Policies and set default one<br>- Device User installed Google Device Policy application<br><br>**Success Guarantee (or Postconditions):** Application User created the Enrollment Token and sent it to the Device User successfully. Device User entered the Enrollment Token to the Google Device Policy application and it has been successfully accepted. Application User began to view enrolled device's attributes.<br><br>**Main Success Scenario (or Basic Flow):**<br>1. Application User creates an Enrollment Token containing a Policy for a specific Device User.<br>2. System sends request to the enterprises.enrollmentTokens.create endpoint of Android Management API.<br>3. System stores the Enrollment Token and its status.<br>4. Email Service sends an email containing the Enrollment Token to the Device User.<br>5. Device User takes the Enrollment Token and manually enters it to Android Device Policy application in order to create a Work Profile.<br>6. Android Management API notifies the System regarding the Enrollment's completion.<br>7. System updates the Enrollment Token's status.<br>8. Application User views the newly enrolled device's details.<br><br>**Extensions (or Alternative Flows)**<br>// Some alternative flows, such as failure scenarios, may be declared.<br><br>**Special Requirements:**<br>// Some non-functional requirements supporting to carry out the functional requirements below will be noted...<br><br>**Open Issues:**<br>// No open issues so far|