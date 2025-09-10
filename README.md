# Blame-Game

Author: Jeffery John

Difficulty: Easy

Description:
Someone's commits seems to be preventing the program from working. Who is it?



Summary: 


I approached this challenge in a way that I had to figure out a user that make the incorrect changes, and it kind of reminded me of my time during my internship, where the software development team didnt know who in the team had made the commit changes 
on the source code. Which then make me remember a command i learned from a software dev, git log. 

------------------------------------------------------------------------------------------

(base) syariquesyahrizal@Syariques-MacBook-Pro drop-in % git log
commit 8cc3930896bb01ae046bc08c382bd30772918ff5 (HEAD -> master)
Author: picoCTF <ops@picoctf.com>
Date:   Sat Mar 9 21:09:06 2024 +0000

    important business work

commit 6dbd8d326a2f0c9fe7f0011c8e60448b9accc6ff
Author: picoCTF <ops@picoctf.com>
Date:   Sat Mar 9 21:09:06 2024 +0000

    important business work

commit 2e8970529c41058a68aae8bc04ef7a2d53ce0d8a
Author: picoCTF <ops@picoctf.com>
Date:   Sat Mar 9 21:09:06 2024 +0000

    important business work

commit 135020e8b96565248b604cb42ae54e256e8fc48a
Author: picoCTF <ops@picoctf.com>
Date:   Sat Mar 9 21:09:06 2024 +0000

    important business work
---------------------------------------------------------------------------------------------------------

Git log is a great tool for checking changes to a source code without hassle. It doesnt need to be involved blaming one another for a mistake they made, instead its seen as a way to find out what this person doesnt know, and how we can help that person
know, because its a learning process, that a competition. That's why I admired for the company i worked as they were heavy on helping each other and funny banter of blaning that person for a simple mistake. 


Now the file included that we needed to download is challenge.zip. The file that apepared after unzziping was drop-in, with an addiotnal file message.py. Instantly, I ran thorugh the terminal ensured I was in the right directory:

---------------------------------------------------------------------------------------------------------


(base) syariquesyahrizal@Syariques-MacBook-Pro ~ % cd Downloads/drop-in
(base) syariquesyahrizal@Syariques-MacBook-Pro drop-in % ls
message.py


------------------------------------------------------------------------------------------

Based from my previous learning of GIt log, and to find the flag, we need to figure out who made the commits on the file message.py, we simply write: 

------------------------------------------------------------------------------------------

(base) syariquesyahrizal@Syariques-MacBook-Pro drop-in % git log message.py
commit 9ae3e1bc67ad0143c611c5f65399b79850d20983
Author: picoCTF{@sk_th3_1nt3rn_b64c4705} <ops@picoctf.com>
Date:   Sat Mar 9 21:09:01 2024 +0000

    optimize file size of prod code

commit f3cec26cf7f80f91b5c3d1972f14dd4e9f97ec83
Author: picoCTF <ops@picoctf.com>
Date:   Sat Mar 9 21:09:01 2024 +0000

    create top secret project

------------------------------------------------------------------------------------------

The author that seems to have made the change is picoCTF{@sk_th3_1nt3rn_b64c4705}, which is the flag 
    
<img width="760" height="614" alt="Screenshot 2025-09-10 at 3 01 41 PM" src="https://github.com/user-attachments/assets/30034572-8e68-4c09-9269-815ff10d5328" />




