
<img width="958" height="722" alt="image" src="https://github.com/user-attachments/assets/fa5503e4-850d-4625-b5db-be8821af6639" />


## Class Relationships:

Library "1" <>---- "0..*" Book
Library "1" <>---- "0..*" User
Member "1" <>---- "0..*" Book
Dashboard "1" --> "1" Library
LibrarianDashboard "1" --> "1" Library
viewbooks "1" --> "1" Member