# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  


[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
 
![brave_96fH1mCJcW](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/1290d272-6321-4ba2-88d0-21c1bb4f0bf4)


### UML: Class Diagram
![devenv_YK2BFZfnA4](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/e1841a78-f802-4570-ab78-56f362c72a32)


## Testing

![VsDebugConsole_YIWhcJmfyz](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/b30d666f-ec0f-4ad8-a213-2e420b0a3da3)

![VsDebugConsole_ftq5OOqq1a](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/03156ff6-619f-4562-a1c5-b79a1bd8d988)

![VsDebugConsole_C0hdanOR94](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/8dfc4e6b-463a-4d13-8035-386f3b07eaf9)

![VsDebugConsole_A0xTl339y5](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/9e7255ac-1851-40a5-9a6f-d6467b36d189)

![VsDebugConsole_a8T6CY7KNu](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/b51daf8f-78f3-4523-9f21-fd1d82ad3445)

![VsDebugConsole_2rAWWa6Ihl](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/c05a0a93-2529-4d62-8ebf-a44825a4450f)

![VsDebugConsole_8cFQR3HJTQ](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/8f48b021-d9e5-464a-b3dd-3a4d1c7e479c)

![VsDebugConsole_n1LZULw4XR](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/537ad82a-2cb5-4885-a4be-104c7f9fab89)

Testing v2:

adding message post

![VsDebugConsole_DWYNp0N9J5](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/90e582bc-878e-420e-85af-7a1b51205f9e)

adding photopost

![VsDebugConsole_58IYwtsmuH](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/30509b75-c3ea-4fb7-bc3d-9d6c1f3ec5ed)

displaying all posts

![VsDebugConsole_DCUu5awPNo](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/afc0b0f8-242b-4ce4-947f-fbf34f50b59b)

displaying posts by user

![VsDebugConsole_VPFLe375FV](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/5711ed58-daa1-4d39-8941-e7e2073be083)

displaying posts by user

![VsDebugConsole_abIqADeM8d](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/573a48a9-1c2e-4ad4-b7c3-48e64d686f0e)

displaying posts by date/time

![VsDebugConsole_owosJIhnUF](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/55fa71d5-112a-41c7-a1d6-d12cab8464eb)

finding post by id

![VsDebugConsole_pCbxrp5qeJ](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/6b23a396-7378-4f3f-b1a0-8324b75ef364)

removing chosen post

![VsDebugConsole_mmRjB4a4jI](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/15b748cc-e2ce-471a-b3c5-5e0f8fd3f069)

commenting on posts

![VsDebugConsole_0poVwsTsw9](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/ab66cda7-07cb-4606-a616-c795d945d891)

liking and disliking posts

![VsDebugConsole_oumdlwUqS3](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/57784e40-3866-4b07-ac8b-1b9f02ff255f)



### Black Box Testing
*NONE*

## Evaluation
The requirements for this app have been met and to a high standard, I overall feel like the program turned out very good, however I would have liked to add a few more features such as, rich text formatting to allow the users to add features such as bold, italics, bullet points etc to improve readability and to make posts look more visually appealing. I would also like to add emoji support as reactions to make posts more interactive for the users, I would have also liked to add comment deletion if the commenter or the poster wanted to remove a certain comment. I would also like to add a trending topic section which shows the posts with the most comments and likes. Finally I would also like to add notifications for post owners to be notified when someone likes or comments on their post.
