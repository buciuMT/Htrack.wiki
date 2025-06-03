 - user stories (minim 10), backlog creation **[aici](https://github.com/buciuMT/Htrack/wiki/UserStories)**
 - diagrame (d. ex. diagrame UML, workflow)
 - source control cu git (branch creation, merge/rebase, pull requests, minim 10 commits)
 - teste automate
 - raportare bug si rezolvare cu pull request: Issues **[#1](https://github.com/buciuMT/Htrack/issues/1)**, **[#3](https://github.com/buciuMT/Htrack/issues/3)**, **[#4](https://github.com/buciuMT/Htrack/issues/4)**
 - comentarii cod si respectarea code standards
 - design patterns:
     - pattern-ul "Model-View-Controller":
       - Model - Clasa User (m_user.go)
       - View - (UserViewModel.kt)
       - Control - (c_user.go)
     - pattern-ul Singleton  
       - Instanțierea Bazei De Date
     - pattern-ul Factory
        - Pentru a crea instanțe de notificări (Notificare) în funcție de tipul specificat:
             - NotificareAbonare
             - NotificareAnulareAbonament
     - pattern-ul Observer
        - Permite ca, de fiecare dată când un mesaj este trimis, să fie generată o notificare corespunzătoare fără ca funcția care trimite mesajul să se ocupe direct de acest proces.

<img width="271" alt="image" src="https://github.com/user-attachments/assets/77e416f9-1a0b-46ef-aac9-4a35fa9413e6" />

<img width="512" alt="image" src="https://github.com/user-attachments/assets/cf43525f-04c9-42c4-89c8-d66447ada8c7" />

<img width="351" alt="image" src="https://github.com/user-attachments/assets/d4df8191-6ac5-4689-8f39-71f4d1021b9f" />


 - prompt engineering: documentarea folosirii toolurilor de AI in timpul dezvoltarii software (d. ex. GitHub Copilot, chatGPT, Microsoft Copilot)