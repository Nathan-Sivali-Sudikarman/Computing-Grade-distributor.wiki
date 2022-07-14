# Overview

This is a grade distributor python code that helps you turn csv files of your student's grades into emails. 

The email is split into two portions: The overview and the individual questions.

The overview gives the student a general overview of how well they did in the individual component and in the paper as a whole. *Note that in this code, we assume a linear addition of marks, i.e. each component is not weighted)*

The output for the overview looks something like this:

![image](https://user-images.githubusercontent.com/109229874/178936953-533b2766-2476-4c1b-9a71-445be48bb6b4.png)

The individual questions component will take the csv file and convey the teacher's comments to the student by showing what the teacher thinks the student managed to achieve or failed to achieve in their task.

![image](https://user-images.githubusercontent.com/109229874/178937359-62bcaa28-7e92-4312-8792-fcf13a1fd380.png)

# Prerequisites

Before you get started on the grade distributor, ensure that you have [pywhatkit](https://github.com/Ankit404butfound/PyWhatKit/wiki) installed in your python environment. 

To utilise the e-mail function, you need to enable [2 factor authentication and app password](https://support.google.com/accounts/answer/185833?hl=en) on the e-mail account that you are planning to use.

![image](https://user-images.githubusercontent.com/109229874/178935011-ed19552c-2f8f-4560-ad02-835d17f457a3.png)

Under the page where you select passwords, select "mail" and choose the device that you are on.

<img width="478" alt="image" src="https://user-images.githubusercontent.com/109229874/178935510-28784bcc-e62d-47d7-b891-4236c69cb1d1.png">

**Write down the password that is given in the yellow box as shown. We will need that to log into your email to send the scores**
