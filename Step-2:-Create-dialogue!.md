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

**OnDialogueMessageClicked** - An event that will be triggered if the player clicks on the text! This isn't usually used, but you may need it!

![image](https://github.com/user-attachments/assets/dd3555b0-0d20-4750-b35e-1830bebfa283)

![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

**OnDialogueAnswerSelected** - An event that will trigger if the player chooses one of the answers!

![image](https://github.com/user-attachments/assets/1afea3d4-654f-4a7c-9b34-bae6796316c2)

As you can see, with AnswerTag we can now find out which answer the player has chosen!

![image](https://github.com/user-attachments/assets/d6e609b6-f1ef-4833-a0bd-85e7a498c106)



For example, let's make an additional text appear in the dialogue when an answer is selected:

![image](https://github.com/user-attachments/assets/8a229839-f599-4dda-b8ae-fdc66b11ae9d)


Or for example, that the dialog closes if we choose the second answer:

![image](https://github.com/user-attachments/assets/1c81911a-d32c-479b-8443-344010fb9661)

![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

**OnDialogueClicked** - Called if the player clicked in an empty area in the dialogue! You can use it to skip dialogs, for example!

![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

Almost there! Now we need to show our mouse cursor and set the focus while creating the dialog!

![image](https://github.com/user-attachments/assets/e3a7a0cc-8e52-4a5f-970e-b1ae0d0b1095)

You also need to hide the mouse cursor and remove the focus during dialog closing:

![image](https://github.com/user-attachments/assets/38427937-a345-45b3-aa14-dec9758b59e4)

![line](https://github.com/user-attachments/assets/a33492bf-6b7b-4a6f-8793-bdc34ae4a6cd)

![image](https://github.com/user-attachments/assets/c84a83f3-f72a-48e1-ba3e-d9c49bee2ab8)

![image](https://github.com/user-attachments/assets/b7c3d057-ec42-4803-a0fe-d14ee49877fb)
