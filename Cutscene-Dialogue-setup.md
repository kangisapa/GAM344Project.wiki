The script to setup dialogue is located on the CutsceneUI object

<img width="217" height="226" alt="image" src="https://github.com/user-attachments/assets/66124b50-0b87-48f6-a3b0-6f1bf24fceff" />

in order to create a new line of dialogue for the cutscene, navigate to the script attached to the CutsceneUI

<img width="335" height="273" alt="image" src="https://github.com/user-attachments/assets/c258e95e-5e66-47f7-bd12-b0c6a3a8f538" />

under "Cutscene Line" click the "+" button and a new element should appear.

<img width="331" height="185" alt="image" src="https://github.com/user-attachments/assets/7ca886bf-645f-4033-81d5-0825f34ed0dd" />

there are a few things to input for the cutscene line, first and foremost the actual dialogue the character is saying; which goes in dialogue. you can write whatever you'd like in this field. for our example we will be writing "hello"

<img width="325" height="186" alt="image" src="https://github.com/user-attachments/assets/0a5ae442-12cd-43a5-97dd-2f1c12edf95d" />

the next field(s) to fill out are the "p1" (person1) and "p2"(person2) fields. these fields only accept a static sprite, and show what the people in the scene look like, as well as whatever emotions they might be feeling at the moment. 
to fill out these fields navigate to whichever folder you have placed your character sprites in and simply drag and drop them into whichever field you want them to be in.
<img width="2559" height="1355" alt="image" src="https://github.com/user-attachments/assets/897859da-c1d3-41bc-9c1c-15e33f9a1226" />

"p1" (person1) and "p2" (person2) correspond to the white rectangle image on the left, and right respectively

the next field(s) to fill out are the dialogue speed, and if the line is a dialogue choice or not. the Dialogue speed is how fast the line of will be typed/spoken, and if it is left unchanged from 0 it will be set at runtime to whatever number is in the "Base Talk Speed" field below the "Cutscene Line" section. base Talk speed automatically defaults to 0.01. 
when setting a dialogue speed it is important to note that it is measured in seconds, so if you set the speed to 2 then each letter in the dialogue line will have a 2 second delay between being typed.

<img width="340" height="365" alt="image" src="https://github.com/user-attachments/assets/85ceae79-3e9a-4455-803f-4299e0983e72" />

next, check the box that says "Is Choice" if you want the line to be a dialogue choice.

<img width="334" height="167" alt="image" src="https://github.com/user-attachments/assets/0d790135-1e63-4753-9d60-0a62d2573b44" />

if the box is ticked on then when you get to the line that is meant to be a choice then 3 boxes should appear on the screen with the options that effect the panic button

<img width="1927" height="913" alt="image" src="https://github.com/user-attachments/assets/ae6141ef-b7e9-4e98-99ae-56f85943a7c2" />

finally the last field to be filled out right under the "Is Choice" checkbox is a dropdown labeled "Whos Talking" which has the options of:
personA
personB
None

personA correspond to the left most white box/sprite, and personB corresponds to the right. choosing this determines which sprite is considered to be talking and in the foreground. ones that are not selected are in the background and thus has some transparency. 

**IMPORTANT NOTE**
do not change how these fields are filled out.

<img width="328" height="89" alt="image" src="https://github.com/user-attachments/assets/3bb3b560-b528-4274-ad4a-dbcea30a9299" />

if you are creating a completely new scene and using the "cutsceneUI" as a prefab make sure you fill these fields as seen in the image above.
it shouldn't break too much if you dont but things may not be exactly how you want them.


# Additional Functionality added 6/2/2026 (Font Change)
Right under the "Whos Talking" dropdown, is yet another dropdown. This one however, contains a list of different font types corresponding to the default options on a TMpro text box.
<img width="397" height="39" alt="image" src="https://github.com/user-attachments/assets/9def8ee8-85f6-47d0-a3eb-c279658dcd43" />

<img width="417" height="343" alt="Screenshot 2026-06-02 192941" src="https://github.com/user-attachments/assets/a61bc7df-0bde-4e7d-ab64-c2e8562a2399" />

choosing any of these options will change the line typed in the "Dialogue" section to be the users desired font style when it is typed out during the games runtime. Alternatively if you choose "None" in the dropdown it will set the font style to be typed out as the default font style.