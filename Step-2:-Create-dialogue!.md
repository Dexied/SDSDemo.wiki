First, open the place where you want to add dialog! For the example I will use my Actor, when interacting with it we will open a dialog!

![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

This is my Actor that we will be interacting with:

![image](https://github.com/user-attachments/assets/3bc28cf9-89b0-497e-9ead-ce22b78441fa)

In the demo project I already made a simple interaction system, so my Actor already has an Event Interact

![image](https://github.com/user-attachments/assets/11c6ac48-50d0-4d31-b688-1b9f4231437d)

![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

Let's add a dialog here, to do that call **CreateDialogueWidget** and write it to the variable

![image](https://github.com/user-attachments/assets/d227b629-bbc5-4b45-967d-1b248868358a)

![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

**DialogueWidgetClass** - This is a widget that is inherited from SDSDialogueUserWidget, I have already created several dialog templates, you can choose one of them! How to create your dialogue widget template I will tell you in the next step!

![image](https://github.com/user-attachments/assets/81fa1139-fa0a-41af-947f-900a4157e5a9)

![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

**DialogueMessages** - This is an array of structures that hold all the information of your messages that you want to display on the screen! Normally each DialogueMessage is a separate string, but you can use just one element in the array if you want!

![image](https://github.com/user-attachments/assets/ecd7836a-7644-4190-b076-3fc39192ec9b)


You can change the displayed messages during the game using these functions:

![image](https://github.com/user-attachments/assets/94a6fad6-9519-483a-95ba-37190fe3d3a4)


Let's write something in here:

![image](https://github.com/user-attachments/assets/c2bdf43c-2acf-4c7c-a432-ede5f0771be8)


![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

**DialogueAnswers** - These are your answers (buttons) that the player will choose! Use a different AnswerTag for each answer choice so that we can then determine which answer the player chose!

![image](https://github.com/user-attachments/assets/7d19eabe-59a7-4674-a064-2914171c820c)


You can also add or delete your answers during the game!

![image](https://github.com/user-attachments/assets/2422b000-e898-4ad8-95d4-56762415100e)


![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

