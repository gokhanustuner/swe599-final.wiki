# Functional Requirements
1. **System** shall only support **Android Device Management**.
1. **System** shall have **Application Users**.
1. **Application User** shall have an email unique in the system, and password.
1. **Application User** shall have exactly one **Enterprise**.
1. **Application User** shall be able to create **Enterprise**.
1. **Application User** shall be able to update **Contact Info** of the **Enterprise**.
1. **Application User** shall be able view the **Enterprise**.
1. **Application User** shall be able delete the **Enterprise**.
1. When the **Application User** deletes the **Enterprise**, all assets related to the **Enterprise** shall be deleted.
1. An **Enterprise** shall have zero or more **Policies**.
1. **Application User** shall be able to create **Policy**.
1. **Application User** shall be able to update **Policy**.
1. **Application User** shall be able to delete **Policy**.
1. **Application User** shall be able to apply **Policies** to **Devices**.
1. A **Policy** shall be applied to one or more **Devices**.
1. A **Device** shall be able to have exactly one **Policy** at any given time.
1. **Application User** shall be able to change the **Policy** of any **Device**.
1. **Application User** shall create a default **Policy**.
1. Default **Policy** shall be applied to **Devices** enrolled.
1. **Application User** shall be able to create **Enrollment Tokens**.
1. **Application User** shall be able to share **Enrollment Tokens** with **Device Users** via email.
1. **Device Users** shall be able to complete the **Enrollment** via **Android Device Management** application.
1. **Device User** shall have one or more **Devices**.
1. **Enterprise** shall have zero or more **Devices**.
1. **Application User** shall be able to list **Devices** in **Device Inventory**.
1. **Application User** shall be able to see **Device** details.
1. **Application User** shall be able to delete **Device**.