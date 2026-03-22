# 1. Architecture & Data
## 1.1. Deployment Diagram
<img width="991" height="395" alt="Diagrama de despliegue - Akima drawio (1)" src="https://github.com/user-attachments/assets/278021ba-620d-4813-b707-fa8aac69e1f6" />

[Link Draw.io](https://app.diagrams.net/5efd9aee-5af2-43db-968b-357406b19ece)

## 1.2. Component Diagram
<img alt="image" src="https://github.com/user-attachments/assets/63825dc4-27d0-42f2-b736-4777baa3791c" />

[Link Miro](https://miro.com/welcomeonboard/U3J3aUQxRUNDbGJiMm4rSnlYcnk1ZVJ2ZlFvSWxrZDRlcG1UMm5sWi93VVlnakFXcEx1LzFoVm9KUmFaVlFxUE1WQWFEQ3JJZWNNL2FLVEFZcTlNU1FLMHlxd2ZLYXNITHMweXhoR2pUWklZYUdsWXg1c2diVEh6amM2QXpPRlFQdGo1ZEV3bUdPQWRZUHQzSGl6V2NBPT0hdjE=?share_link_id=803804956915)

*App descriptions*

`product` 

Manages the Akima product catalog. Allows creating, editing and displaying
products with their color variants, images, size guides and manufacturing
guides. Also handles set composition and the system's base color catalog.

`account` 

Manages system users, both customers and employees. Covers registration,
authentication and personal information editing. Also handles role
assignment and the display of products assigned to each employee.

`order` 

Manages the full purchase flow of Akima. Covers the shopping cart, order
creation, payment proof upload and confirmation, order status tracking
and financial transaction records.

`production`

Manages the manufacturing process and supply inventory of Akima. Records
available materials, tracks supply usage per
product variant, manages the inventory assigned to each employee and
documents the manufacturing process for each item.



## 1.3. Data Model
<img alt="Diagrama en blanco (1)" src="https://github.com/user-attachments/assets/299e7463-9ae7-40a9-8be4-d8f58ab97b95" />

[Link Lucidchart](https://lucid.app/lucidchart/0feade96-84c5-465e-93a3-e8e4e2fe4ca4/edit?viewport_loc=-4272%2C854%2C4963%2C1692%2C0_0&invitationId=inv_ffe05e01-e284-4f6c-a984-fc1ad6eefc98)

# 2. Mockups
### Home:
<br><img width="283" height="349" alt="image" src="https://github.com/user-attachments/assets/701ddc17-6140-4e32-b6e4-e8882db40cec" />
<br><img width="284" height="160" alt="image" src="https://github.com/user-attachments/assets/304b2d9d-d8bb-4599-bbb3-74852c657e6f" />

### Customer:
<br><img width="334" height="323" alt="image" src="https://github.com/user-attachments/assets/16036b53-ca4c-4e46-91e3-b6298c10810b" /> 
<img alt="image" src="https://github.com/user-attachments/assets/02a6eb18-b4e2-4386-a0ce-868f1dc0e1ee" />

### Employee:
<br><img width="500" alt="image" src="https://github.com/user-attachments/assets/e2845aa6-0dc7-4742-9059-d4d98101e315" />
<br><img width="500" alt="image" src="https://github.com/user-attachments/assets/c89e5362-fe48-4334-ac25-217f3ca7612e" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/efd92c03-67a1-4bd1-91cd-2f0f22bc989c" />

### Administrator:
<br><img width="500" alt="image" src="https://github.com/user-attachments/assets/4f3bd39b-8e40-42f6-821b-8e6605faee83" />
<br><img width="500" alt="image" src="https://github.com/user-attachments/assets/e52c8141-7d37-42a4-9562-c3900e047c3c" />
<br><img width="500" alt="image" src="https://github.com/user-attachments/assets/43403340-c6f7-45d0-bce5-7db47405ad05" />


# 4. Video
https://youtu.be/X_S-iBmO2LI?si=1TNVBEhHfHaZHHQm

# 5. Feedback

**1. Defining the Problem in the Pitch:** Avoid framing the problem as the absence of the proposed solution. The problem should be described objectively, focusing on the current situation and its impacts, without anticipating the solution.

**2. Numerical Value Format:** Unnecessary decimal places in monetary or numerical values (e.g., .00 or ,00) should be removed, leaving only whole numbers to maintain consistency and clarity in the presentation.

**3. Data Processing Policy:** A data processing policy must be defined and documented that specifies how user information is collected, stored, used, and protected, in accordance with best practices and current regulations.

**4. Component Diagram Correction:** The component diagram must be adjusted to comply with standard UML notation, specifically regarding the correct representation of components.