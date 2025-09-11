# Blame-Game

Author: Jeffery John

Difficulty: Easy

Description:
Someone's commits seems to be preventing the program from working. Who is it?



Summary: 


I approached this challenge by figuring out which user had made the incorrect changes. It reminded me of my internship, when the software development team once struggled to identify who had committed a change to the source code. That experience also reminded me of a useful command I learned from a developer: git log.

------------------------------------------------------------------------------------------


```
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
```

---------------------------------------------------------------------------------------------------------

git log is a great tool for reviewing changes to source code without hassle. It isn’t about blaming someone for a mistake; instead, it helps identify gaps in knowledge and creates opportunities to support team members. I really admired this mindset during my internship, where the company emphasized collaboration, learning, and even light-hearted banter when someone made a small mistake.

For this challenge, we were given a file called challenge.zip. After unzipping, it revealed a folder named drop-in that contained a single file, message.py. My first step was to navigate into the directory through the terminal to confirm the file was there.

---------------------------------------------------------------------------------------------------------

```
(base) syariquesyahrizal@Syariques-MacBook-Pro ~ % cd Downloads/drop-in
(base) syariquesyahrizal@Syariques-MacBook-Pro drop-in % ls
message.py

```
------------------------------------------------------------------------------------------

Based on my earlier learning with git log, I knew that to find the flag I needed to identify who had committed changes to the message.py file. To do this, I simply ran:

------------------------------------------------------------------------------------------
```
(base) syariquesyahrizal@Syariques-MacBook-Pro drop-in % git log message.py
commit 9ae3e1bc67ad0143c611c5f65399b79850d20983
Author: picoCTF{@sk_th3_1nt3rn_b64c4705} <ops@picoctf.com>
Date:   Sat Mar 9 21:09:01 2024 +0000

    optimize file size of prod code

commit f3cec26cf7f80f91b5c3d1972f14dd4e9f97ec83
Author: picoCTF <ops@picoctf.com>
Date:   Sat Mar 9 21:09:01 2024 +0000

    create top secret project
```
------------------------------------------------------------------------------------------

The commit history shows that the author who made the change is picoCTF{@sk_th3_1nt3rn_b64c4705}, which is also the flag.
    
<img width="760" height="614" alt="Screenshot 2025-09-10 at 3 01 41 PM" src="https://github.com/user-attachments/assets/30034572-8e68-4c09-9269-815ff10d5328" />




