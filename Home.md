# Formbar
Formbar is a classroom management tool that allows students rich and automated interaction. The core of the Formbar is access to a LED light bar or online virtual bar where information about the class can be displayed. This is normally the answer to a teacher prompt, but it Good/Bad/Neutral, one of four selections, or a short essay.

## Features
**Students:**
- Thumbspanel (/tutd)

The Thumbspanel, as stated above, accesses a LED light bar or online virtual bar to display a set of multiple selections. Depending of which mode the teacher sets the Thumbspanel to, the students can submit three different types of responses.

**_Thumbs:_**
The thumbs option gives students three different responses to the teacher's question, Up, Down and Wiggle. Students are able to change or remove their choice at any time.
_(This option only works if Thumbs mode is selected in the Teacher Control Panel.)_

**_Letters:_**
Similar to Thumbs, students can submit up to four different responses to a teacher's question using different letters, A, B, C and D. The different colors are represented by their respective colors in order, red, blue, yellow and green.
_(This option only works if Letters mode is selected in the Teacher Control Panel.)_

_**Essay:**_
Using the Thumbspanel, students can submit a written respose to the teacher in a small textbox. After submitting, the teacher can view the responses made by students in the Teacher Control Panel.
_(This option only works if Essay mode is selected in the Teacher Control Panel.)_

- Chat (/chat)

The chat feature allows students to interact with each other through messages. The chat also logs whenever a student joins or leaves the chat, notifies others to join a Fighter match, and shows if a message has been deleted. Users can also hover over others' names and view their profiles. The teacher can remove permissions to talk in the chatroom or delete all messages through the Control Panel.

- Help! (/help)

If students are having a problem with work, or they need assistance with something, they can write a response and submit it through the "Help" option. Once they have submitted their ticket, a sound will notify the teacher, and they can view the message through the Teacher Control Panel. This option can also be accessed through the Thumbspanel.

- Request Bathroom Break (/break)

If students need to take a break to go to the bathroom, they can select the "Request Bathroom Break" option and request one from the teacher. After the teacher accepts it, student will be excluded until their break is ended by them or the teacher. While the student is excluded, the student will not be able to participate in surveys or use other features. This option can also be accessed through the Thumbspanel.

- What Are We Doing? (/wawd)

.

**Formbar:**
- Background Music (/bgm) and Sound Effects (/sfx)

The Background Music and Sound Effects page both share the same functions. Users can open the page and go through a list of music or sounds to play. The song or sound selected by a user will play once until it has ended. In the BGM page, you can see which song is being played or stop the current track from playing. Teachers can enable and disable permissions for both BGM and SFX use from the Control Panel at any time.

- Advanced Homepage (/advanced)

The Advanced Homepage is a compact version of the standard Formbar menu that includes all features. There are separate versions for students and teachers. The teacher version has access to features like SFX, BGM, and changing the text and color of the Virtual Bar. Students have access to Thumbs options, and the chat. Both have access to pinning the Virtual Bar on top of the page they are on. Both users can also navigate the homepage with multiple dropdown menus with other features like Help Tickets, Bathroom Pass and games. There is also a dropdown menu for teachers.

- Quick Panel (/quickpanel)

The Quick Panel is a page where you can easily access the most-used features. There are separate versions for students and teachers. The teacher version shows small lists of Thumbspanel modes, help tickets, and users. The student version shows the Thumbspanel poll mode and its options, along with the help and bathroom requests. Both versions also have access to the chat. This can be set as a user's default homepage.

- Set Default Homepage (/setdefault)

Takes you to three different options for the default Formbar homepage. Users can set it as Standard, Advanced, or Quick Panel.

- VirtualBar (/virtualbar)

Shows a virtual on-screen version of the LED light bar. Shows the Thumbspanel answers submitted by students.

**Games:**

- 

.

**Teacher:**

- Teacher Controls (/controlpanel)

.

- User Accounts (/users)

.

- Lesson (/lesson)

Unavailable

- Help Tickets (/needshelp)

.

- API Debug (/debug)

.

## Setup
How to setup and run on windows-

start formbarSetup_windows.bat. 
once completed run formbarStart_Windows.bat. copy the long string of random letters.
close that file and go to formapp>key.py. right click and hit edit with notepad++
in if key = '', copy the string of random letters and hit CTRL+S. this saves the string of random letters as the key. run key.py
now go back to formbarStart_Windows.bat. 
you have successfully started the formbar. now go to your localhost or type in the ip




How to setup and run on linux- 

open the formbar folder in terminal.
type into the terminal "sh formbarSetup_Linux.sh"
let the file run its course. then type in the command "sh formbarStart_Linx.sh".
copy the long string of letters using CTRL + SHIFT + CTRL
next you go to formapp/key.py 
in key.py, in line 5 remove the '' and paste in the long string of letters from earlier with CTRL + V
save the file and go back to the formbar folder
now type in "sh formbarStart_Linux.sh" 
you have now successfully set up and run the formbar. 
## Usage

## Development
