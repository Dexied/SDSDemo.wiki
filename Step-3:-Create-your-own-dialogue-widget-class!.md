**You can create your own widget and customize as you like!**

All examples are stored in the Plugins/SimpleDialogueSystem/Templates folder:

![image](https://github.com/user-attachments/assets/6d2f9c8c-1969-4c28-843f-fef7e7b666c2)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

If you look at the templates, you will see that the dialogue system consists of 3 widgets:

![image](https://github.com/user-attachments/assets/88eb8716-9c0b-4df9-b88b-e31a4786a27b)

1. DialogueUserWidget - the main dialog window, which will contain DialogueMessages and DialogueAnswers.
2. DialogueMessageUserWidget - is the text we display during a dialog.
3. DialogueAnswerUserWidget - is an answer (button) that the player can press during the dialog.

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

First, let's create three widgets and inherit them from our c++ widgets

![image](https://github.com/user-attachments/assets/fe4e2f6a-cfd3-43c9-97ea-0a4d8ab2e4ca)


1. from SDSDialogueUserWidget

![image](https://github.com/user-attachments/assets/4780685b-7beb-4805-af66-9c75bcb92252)
![image](https://github.com/user-attachments/assets/c9d421de-8efe-41bf-a381-35d0efda457f)


2. from SDSDialogueMessageUserWidget

![image](https://github.com/user-attachments/assets/49463eb2-362a-45e2-972e-07aa3fee3e45)
![image](https://github.com/user-attachments/assets/c3b22b69-5c32-4d62-b7da-2a925ede46ea)

3. from SDSDialogueAnswerUserWidget

![image](https://github.com/user-attachments/assets/f2521d0b-8ca1-444d-b997-526fb01bcbdb)
![image](https://github.com/user-attachments/assets/407f3b5f-1f64-4c2f-98b2-15007d4d5009)


You should get 3 widgets:

![image](https://github.com/user-attachments/assets/f2125749-5ef7-4cca-8819-f394c66879c1)


![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

**MAKE SURE YOU CREATE WIDGETS IN THE PROJECT FOLDER AND NOT IN THE PLUGIN FOLDER!!! IF YOU CREATE DIALOG WIDGETS IN THE PLUGIN FOLDER, THEY WILL DISAPPEAR AFTER THE NEXT PLUGIN UPDATE!**

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

First, let's customize the DialogueAnswer widget, open it:

![image](https://github.com/user-attachments/assets/b1d24a70-f5f8-4ea0-8102-ae087275f383)

Add the panels in this order:
* SizeBox
** Button
*** TextBlock

You can choose the elements right here:

![image](https://github.com/user-attachments/assets/28090e6d-59ca-4c84-837b-09567976bc0b)


It should look like this: 

![image](https://github.com/user-attachments/assets/d3c42f7b-143b-4f32-b71e-3a551514382e)

![image](https://github.com/user-attachments/assets/e0fcbe5b-273d-4525-b7e9-021cf0765c09)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

1. Select SizeBox and set the size as in the screenshot:

![image](https://github.com/user-attachments/assets/c1c9775c-5dc0-4eba-b053-6f4a7161e4ee)

![image](https://github.com/user-attachments/assets/175c32f8-903a-44a0-b089-22661882bf45)


2. Select Button and change BackgroundColor:

![image](https://github.com/user-attachments/assets/02a6896c-5215-4b24-afde-ccfb6d4c091d)

![image](https://github.com/user-attachments/assets/91371f4f-43d3-4c3e-ba04-a8d65a311b1a)



3. Select TextBlock and enable IsVariable option:

![image](https://github.com/user-attachments/assets/f4447ea8-d0fb-4a7a-a468-d2686bc40c15)

![image](https://github.com/user-attachments/assets/57e84165-a8b0-44b2-97fb-376526671e9a)


also change font size in TextBlock:

![image](https://github.com/user-attachments/assets/f85b7458-4af9-45f0-ae9f-e0630600972d)


![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Switch to the button and add the OnPressed event.

![image](https://github.com/user-attachments/assets/367fd3f5-3aa3-4a55-a79a-b9897b2501a9)

![image](https://github.com/user-attachments/assets/e9d8bb2e-a2a8-4022-b9e3-fc6f318fa2f3)

You'll get an event like this: 

![image](https://github.com/user-attachments/assets/d570058a-4d0a-4e97-9697-53bac18ffc4c)


Call the SelectDialogueAnswer function here:

![image](https://github.com/user-attachments/assets/9cee0205-a9c9-4e4f-a0a0-af4de385ea55)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

now find the **DialogueAnswer** variable in the empty space and call it:

![image](https://github.com/user-attachments/assets/56362ba7-f556-423c-b73f-d492515e8e90)


Now from this variable set the text of your TextBlock (in Event Construct): 

![image](https://github.com/user-attachments/assets/1883c6a3-88d6-4daf-ba61-c4be99c4fce2)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Now open your DialogueMessage widget:

![image](https://github.com/user-attachments/assets/882305b6-551c-4e9b-ae3d-dd25f6932ae3)


Add only the TextBlock element:

![image](https://github.com/user-attachments/assets/532d6961-4517-420c-92b6-af28bbc5313b)


Enable the IsVariable checkbox and change the font size:

![image](https://github.com/user-attachments/assets/e4c1954d-4422-4b64-aafd-de4017d430f5)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

You can use RichTextBlock instead of TextBlock to change the color of text in your dialog (for example, when you want to change the color of a single word in the text). More info about RichTextBlock here: [Rich Text Block UE Doc!](https://www.unrealengine.com/de/tech-blog/advanced-text-styling-with-rich-text-block)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Switch to Grapth:

![image](https://github.com/user-attachments/assets/530439c3-3cfa-4d74-8d33-41b20bd727e2)


Find and call the DialogueMessage variable:

![image](https://github.com/user-attachments/assets/d27292d4-7217-438b-a534-e480e95cdcd4)

![image](https://github.com/user-attachments/assets/b7c75bf2-3275-4b61-ab59-636ef6a5e1d5)


Set the text from the variable to your TextBlock:

![image](https://github.com/user-attachments/assets/7311a8e3-02b7-4dc8-9def-3a08b5f940d8)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Now we need to override **"On Mouse Button Down"** function, you can find it in the functions section:

![image](https://github.com/user-attachments/assets/96c19bfd-82e9-4b03-91da-c7c09bd1db68)

![image](https://github.com/user-attachments/assets/17e0def3-5e63-4228-8792-ca15694879f8)

Call the SelectDialogueMessage function here:

![image](https://github.com/user-attachments/assets/b09b3d50-18af-49db-97c3-ee75ff22aed9)


Compile and save!

![image](https://github.com/user-attachments/assets/6bcdd666-d3ca-42ea-8f67-271652eae3a3)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Now let's customize the main widget - open DialogueWidget:

![image](https://github.com/user-attachments/assets/6a60de1d-ceeb-4928-a549-d3ffa0b1bf21)

Add CanvasPanel! Then ScrollBox, and HorizontalBox to it:

![image](https://github.com/user-attachments/assets/9c1d1ee6-cde0-49c0-8a6a-a228c6c5c808)

ScrollBox: 

![image](https://github.com/user-attachments/assets/df6e2621-30a6-4674-a76d-a0f0d29e1546)

HorizontalBox:

![image](https://github.com/user-attachments/assets/1556a52a-36a4-4bda-8ebc-9829a5cd0b63)


Enable "IsVariable" option in ScrollBox and rename it to "ScrollBox_Messages":

![image](https://github.com/user-attachments/assets/8e6024d8-1f3a-43ae-8d61-a69e41bf0b4d)

Then enable "IsVariable" option in HorizontalBox and rename it to "Horizontalbox_Answers":

![image](https://github.com/user-attachments/assets/def7c2d3-4cc1-434c-ac73-7aa6dd1dddcc)


![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

You can add some DialogueMessage and DialogueAnswer elements to the ScrollBox and HorizontalBox to see how it would look during the game:

![image](https://github.com/user-attachments/assets/4bd9f0d4-6d98-4d9a-bc55-558d1ca6a17a)

![image](https://github.com/user-attachments/assets/7899edc5-f962-45da-ab4f-13477d3eff15)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Now open Graph:

![image](https://github.com/user-attachments/assets/03598b84-71ba-4e29-b48c-972a3a3b8f3c)


Override two Events here:

1. Event **OnDialogueMessagesChanged**

![image](https://github.com/user-attachments/assets/e3d6e862-f878-4b70-9196-c7446b066773)

![image](https://github.com/user-attachments/assets/df32d88c-236f-4c4d-a3f2-dc72becb9347)

Drag and Drop ScrollBox_Messages here:

![image](https://github.com/user-attachments/assets/6d246c19-1290-4e5f-aabe-6fe0177a7e13)


Clear old DialogueMessages, then create new DialogueMessages widgets and add them to the ScrollBox

![image](https://github.com/user-attachments/assets/1614fe97-fec4-474b-8870-3cb8c31c9a38)


2. Event **OnDialogueAnswersChanged**

![image](https://github.com/user-attachments/assets/5bcea0c8-f7b6-4863-a239-000e37883bd5)


Drag and Drop HorizontalBox_Answers here:

![image](https://github.com/user-attachments/assets/629b2429-0b3a-45b1-92dd-bb066d7dfd44)

Clear old answers, then create new DialogueAnswers widgets and add them to the HorizontalBox!

![image](https://github.com/user-attachments/assets/28ddd63f-dc1d-47e1-9aa3-1d433d25cd7b)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Don't forget to specify the widget classes in CreateDialogueMessageWidget and CreateDialogueAnswerWidget:

![image](https://github.com/user-attachments/assets/cc24b6cb-dba1-42c3-a27c-ee84f6b5ec8f)

![image](https://github.com/user-attachments/assets/9c666203-ce43-4f7b-ac91-9fd9bdd6cba2)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Call the DialogueMessages and DialogueAsnwers variables:

![image](https://github.com/user-attachments/assets/3757b8bc-ee59-457d-a1d3-566ae6951fee)

![image](https://github.com/user-attachments/assets/38cfa092-5fb1-4b95-b162-0258a5d30418)

![image](https://github.com/user-attachments/assets/519034a5-2352-4402-8db0-ca609afa5907)


Call Event OnDialogueMessagesChanged and Event OnDialogueAnswersChanged in Event Construct to have our Messages and Answers updated when a dialog is created!

![image](https://github.com/user-attachments/assets/217b37ad-67f7-4d61-83c7-b820d0c171ca)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Also override the OnMouseButtonDown function!

![image](https://github.com/user-attachments/assets/f2c3cfc1-d3e7-472b-9680-559098d6b688)

Call here “CallOnDialogueClickedDelegate”, this is to make our delegate triggered when the dialog is clicked! It's not necessary if you don't use this function, but it might come in handy!

![image](https://github.com/user-attachments/assets/c153b6ce-3a1b-4d4d-9b20-0505d9ce7929)


Compile and Save!

![image](https://github.com/user-attachments/assets/7403bfbf-59bb-4b9c-928f-6456e7960f36)

![line](https://github.com/user-attachments/assets/e83fee1d-e5f1-4245-a0b7-fd7187280555)

Now the only thing left to do is to test how it works! Let's open the Blueprint where we created the dialog during the interaction (from Step 2) and point to our newly created Dialogue Widget Class!

![image](https://github.com/user-attachments/assets/8e1cc1db-70da-4e77-9d83-1574bd430e20)

Everything's working!

![image](https://github.com/user-attachments/assets/0590e9dd-fbee-4ae2-b432-b054c191577e)
