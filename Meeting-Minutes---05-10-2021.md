SUBJECT OF MEETING: Discussing task breakdown and assigning tasks to members

MEMBER PRESENT:
* Lei ZhoU | 27291515
* Anas Peerzada | 40040127
* Yuchen Huang | 40110757
* Matthias | 40066059
* Christian | 40120536
* Dushaani | 40086993
* Vrajesh | 40099091
* Hadi | 40096690


**TASK BREAKDOWN**

- FRONTEND:

1) 3 PAGES:
* Login/Logout/Register Page (Johnny)
* Question template page. (Anas and Vraj)
* Question browsing page (Hadi)

Data for Frontend:(Display this info for both Q and A)
(This will be the data displayed on the frontend and stored in the backend)

A) QUESTION TEMPLATE PAGE
* Title
* Content (Body)
* Username (for question asker and answerer)
* Answer count at the top of the page just above the question
* Date of question asked just above the question
* Vote count

B) Login/Logout/Register Page
* Not much info from backend to be displayed here, but we do need to communicate with the backend to authenticate login.  

C) Question List Page
* List of Question objects to be displayed on the page. Each Question object contains the information listed above


2) BACKEND:
* Database Set Up (Matthias and Dushaani)
* Login/Logout/Register page (communication with backend and database, and frontend) (Yuchen)
* Question Template Page Functionality (Hadi)
* Question List page functionality (fetch all questions and load them into Question List page) (Christian)
* DevOps (Matthias)

BACKEND NEEDS:
* API for user
* API for question