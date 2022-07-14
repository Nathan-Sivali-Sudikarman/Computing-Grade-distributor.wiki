To get the code running to what you want, you need to change a few things.

# Picking the right files

## The overview file

![image](https://user-images.githubusercontent.com/109229874/178949685-d4f96d93-732a-422c-9cf2-7c79755ff930.png)

To pick the overview file, you simply have to change the parameter under the ```with open("filename")``` function call under the ```OPENS THE OVERVIEW FILE``` section.

## The individual question files

Scroll down to the section titled ```CREATING DICTS FOR EACH QUESTION (USER INPUT REQUIRED!!)```. It is located around 2/3 of the way down.

![image](https://user-images.githubusercontent.com/109229874/178950294-d8a85971-d318-4c39-956b-3467be84adfa.png)

To pick the individual question files, either edit the parameter in the ```addquestion()``` function, or add in your own ```addquestion()``` function with the csv file name as a paramter.

## Setting up the e-mail

Scroll down to the very end of the program, you should see a line of code that looks like this:

![image](https://user-images.githubusercontent.com/109229874/178950899-fe30bb02-b983-4487-85ea-655051530093.png)


Under the ```send_hmail()``` function, change the email address to the email that you are planning to use, and the password to the *app password that you have gotten under the prerequisites section*

# Running the code

With that done, you should be able to run the code and get your results distributed :). All the best!
