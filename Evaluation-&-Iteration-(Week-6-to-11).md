The share zone app went through a total of 4 iterations. During the iteration process, our team conducted three user tests and one interview to understand user needs better, understand how our features affect user emotions and evaluate our prototype. The process of iterating and assessing the software is illustrated below.

## First evaluation (week6)
From reading the literature, we concluded that the most significant issues in account sharing are security and management issues. To understand real-life people's experiences with sharing accounts, we interviewed 16 users. 

The following issues were summarised: 1. users have a high level of trust in their partner in a sharing relationship, but their trust in their partner decreases after a breakup, which bothers users who have shared their account passwords directly; 2. users do not have a sense of ending account sharing, which may lead to account security issues arise; 3. Users have to share their accounts individually each time they share them and cannot do so in a unified manner, which users find cumbersome. Based on these issues, our team felt that there was a need to provide users with a good and secure account management program. 

To protect users' accounts, they could log in to the software they wanted to share their accounts directly through the shared zone, replacing the account and password sharing method. And to better monitor accounts, we have added a tracking system to share zone that allows users to see who is using their account. In addition, we have taken the advice and added a time limit to the original end-of-sharing feature. The time limit is set when an account is shared with someone else and will automatically end the sharing when the time is up, eliminating the embarrassment of the user having to end the sharing of their account actively.

As the literature and interviews have been analysed in detail in the domain research section, we will not go into too much detail and data in this section.

## The first version of the low-fidelity prototype (week7)
With the first evaluation, we designed the share zone function. In this version, our focus was more on how to protect user rights and account security.

On the main page, in addition to some basic information, you will find the account library, where you can see your or your partner's shared accounts and switch between libraries by clicking on the buttons below. You can add or subtract accounts in your library and see how they are used. In addition, if you find someone using your account without permission, you can use the kick button to force them to disconnect. In your partner's library, you can request access from your partner.

![image](https://user-images.githubusercontent.com/112049978/196176869-90bd8130-9175-4951-a521-b2e03a3e1600.png)

Figure 14 low-fi main page

![image](https://user-images.githubusercontent.com/112049978/196176909-8f686384-ed15-4966-bea4-ab5b9a2b0a19.png)

Figure 15 low-fi apply account

Users can jump to the management page by clicking on the share management button at the bottom of the screen. On this page, you can confirm sharing requests from your partner and set a time limit for sharing, which will automatically stop when it expires. In addition, the sharing account can also be managed on this page.

![image](https://user-images.githubusercontent.com/112049978/196176948-77f71063-ac1b-40b3-a14d-294c59d82454.png)

Figure 16 sharing management

## Second evaluation (week8)
Based on the feedback we received on stand-up this week, we realised that we were separating the software's practicality from the users' emotions. We had focused too much on securing the user's account and neglected the sense of the personal impact that the prototype design brought to the user's emotions. Since we were targeting couples more than any other application, we needed to focus on user emotions. For this reason, we conducted a user test and the second round of interviews.

![image](https://user-images.githubusercontent.com/90772267/196170056-e86fec22-37e7-4a72-8a92-49382fd25569.jpg)

In this evaluation, six participants (four females and two males) were recruited for the following user tests:
* Let users complete two tasks respectively and observe their reactions: Add an account; Apply for the use of partner's accounts
* Let users briefly describe their experience
* Let users evaluate end sharing function
* Let users assess the supervision feature (can see who is using the account)
* Do you have any suggestions for our application? Or what functionality would you like us to add?

The data collected is as follows.
* We observed six users did the first task more smoothly and in less time. However, when doing the second task, four users did not find the interface to apply to use their account in the first place. It shows that there are still some problems with the interface design and that users need to spend more time understanding the construction of the interface to use this software.

* The average user rating for this program is: usability - 4; ease of use - 4. 67% of the users reported that the interface's consistency and standards were not consistent with other software and that it took some time to learn how to use it. However, the logic still makes sense and is possible to learn. Five users commented that 'the design of unifying all the accounts I want to share is great and saves me a lot of time and effort'.

* All users agreed that the ability to end sharing was necessary because they wanted the power to choose to end sharing with others. However, four respondents also said that the kick button and time set were too cold-blooded and were less inclined to use such features. And if they were in the middle of a relationship, they might not bother using our software because of these two features. 'These features feel like a distrust of our relationship', said the user, 'I would use the software to show that I am in a relationship, then, of course, I would like to share my account with my partner all the time because I trust him. I'm not sure how long I should set up sharing. It depends on how long our relationship can last.' Other users expressed, 'It feels like when you use the platform, you are preventing a breakup, and the fact that you set a valid time for the link to expire afterwards has the implication of defending yourself against the other person. 'I don't want to be unshared by the other person in the middle of sharing, so I should remove the feature of setting a sharing time.' 'I feel like if I were set to only share for a while when my partner and I were still a couple, I would get angry and feel like people didn't trust me.'

Some interviewees also said that this feature could be set to be less obtrusive, as it is a feature that is underused and has to be prevented from being touched by mistake.

* Four interviewees said they would not want to track their partner's use of their account because it offended their privacy. Two respondents initially favoured this feature because they wanted to see how their account was being used. However, when asked if they would like to be able to see how their account is being used, they showed distress and reluctance.

* Here are the suggestions provided by the participants:
> * a.	I think we can add some romantic elements, such as recording the movies we have seen together, the music we have listened to, and recording some of our daily moods. I feel that this will increase our memories and enhance our relationship. It would be great if the app had such a feature where we could share some content of interest and record our shared experiences and memories, just like QQ Music generates annual reports.
> * The structure of the whole app is clear and easy to understand. However, some of the buttons can be confusing. For example, I'm not quite sure what the first two icons in the top right corner mean, as it looks like both the exclamation mark and the bell mean notifications.
> * I would prefer to have the icons of those sites in My Library instead of their text names. Because I think I am more sensitive to icons, and I know which platform it is when I see it after using it more, and images are more visual than words.
> * I think the app should have some romantic theme colours, like pink, light blue and so on, because it is for couples, after all.
> * The shared content could be designed to stand out and be prominent.
> * The frames on the interface could be rounded and not too sharp. The colours of the pages can be warm and welcoming.

For the second interview, we designed questions based on the feedback we received from the user test and interviewed 12 participants. By analysing the data, we found that users were more concerned about privacy than the security of their accounts. Five participants said they did not want a tracking system in the interviews. During the user test, one participant suggested that we could include the ability to share music and videos to enhance the relationship. Our group found this suggestion so interesting that we also surveyed in the interview. The results showed that 67% of the interviewees said they would use this feature but would like to make it more interesting.

By combining the user test with the interviews, we found that users have a high level of trust in their partners. As a result, they would reject some of the transitional protection features in the program, which they saw as questioning their faith in each other. In response, we decided to set the function to end sharing in a less prominent place. We also decided to remove the ability to show each other's online statuses, as users felt this feature invaded their privacy. Finally, we intend to add content sharing so that users can repost exciting content they have viewed in other apps to their dedicated couples' space, increasing interaction and thus enhancing their relationship with their partner.

## The second version of the low-fidelity prototype (week8)
Unlike the original low-fidelity prototype, the new low-fidelity prototype was increased to three pages, home page, memory page and user page, and jumped through the navigation bar.

![image](https://user-images.githubusercontent.com/112049978/196178036-472c65db-0b1c-4444-a3b9-922be21323f4.png)

Figure 17 low-fi prototype 2

On the home page, the display of personal information has been streamlined, and the layout has been adjusted. We have displayed the software icon to give the user a more visual overview of their accounts. The name and avatar of the user's partner are also displayed on this page. As the user was confused by the switching of the libraries, we have demonstrated the user's and partner's accounts in one library in this prototype. If the user wants to add an account to the library, they can do so by clicking on the 'add sharing account' button. If the user needs to use other software, click on the 'use' button in the library.

![image](https://user-images.githubusercontent.com/112049978/196178095-a47572dd-6d3f-40ca-8878-efb7225c04c8.png)

Figure 18 home page

When the use button is pressed, the user is automatically redirected to the appropriate software. You can then share your favourite content on the memory page via the share button below for your partner to enjoy. You can also leave comments when sharing.

![image](https://user-images.githubusercontent.com/112049978/196178142-e4170236-00e5-417b-810f-de988a06357f.png)

Figure 19 sharing content

On the memory page, you can see the content shared by both partners and leave comments. The content shared is sorted chronologically.

![image](https://user-images.githubusercontent.com/112049978/196178174-9e1b73a0-d7c6-46da-b87f-1cec3ea09cff.png)

Figure 20 Memory page

We have moved the ability to end account sharing from the home page to the user page and allowed users to confirm in two steps. We have also added the ability to 'update all sharing account passwords' on this page to make it easier for users to manage their accounts in one place.

![image](https://user-images.githubusercontent.com/112049978/196178242-8e391562-7df2-4eb6-91d3-1291f9150690.png)

Figure 21 user page

![image](https://user-images.githubusercontent.com/112049978/196178267-3259aeaf-614c-486c-840a-676c3f1b3477.png)

Figure 22 change password

## Mid-fidelity prototype (week9)
We enriched the prototype's content and thoroughly presented the application's interaction in the mid-fidelity prototype. We have taken advice from user testing when designing this prototype, chosen brighter and gentler colours, and used rounded corners to give the interface a softer look. Firstly, users can add their partners when logging in and registering, as shown in the image.

![image](https://user-images.githubusercontent.com/112049978/196178410-444d1146-fce8-4c3c-bfca-ebe0ad955157.png)

Figure 23 log in

The home page layout remains the same as in the low-fidelity prototype. Once you have clicked on the Add account button, you can add the software to the account library by entering the password of the corresponding software in the pop-up window so that you do not have to enter it again when using your account.

![image](https://user-images.githubusercontent.com/112049978/196178518-693ea139-7601-43fb-bb85-4715eb0cb23a.png)

Figure 24 home page

The content sharing and memory page are also unchanged.

![image](https://user-images.githubusercontent.com/112049978/196178594-e7809136-f855-4c47-af34-67f08be68bc1.png)

Figure 25 memory page

In the user interface, we have placed the button to end the shared relationship in the left pull-down menu bar. It is so that the button is not too noticeable and prevents users from touching it by mistake.

![image](https://user-images.githubusercontent.com/112049978/196178635-9e0da1f0-6e50-4d45-8ef3-fc40e6910c95.png)

Figure 26 old version user page

![image](https://user-images.githubusercontent.com/112049978/196178695-67658066-a094-41a1-8c52-1b0cc09030a3.png)

Figure 27 new user page

## Third evaluation (week9)
In this user test, we found five testers to participate. The following were tested:
1.	Let the testers complete three tasks: add an account to the library, use their partner's account and share content, and end account sharing.
2.	Ask the testers to compare and contrast the differences between how they shared their accounts and how they used the shared zone to share their accounts.
3.	Rate and evaluate the account-sharing feature. (1-5 points)
4.	Rate and evaluate the content-sharing feature. (1-5 marks)
5.	Rate and evaluate the end-of-sharing feature. (1-5 marks)
6.	The requirement of changing passwords for all accounts with one click.

Through observation, it was found that users completed all three tasks without any guidance. All users said they loved share zone as an app that made sharing their accounts safer and faster. They found the original sharing method cumbersome, with one user saying, 'I usually share via SMS verification code and every time my girlfriend argues with me because I don't see the verification code message in time. But this app will help me solve this problem, which makes me happy.'

For the account-sharing feature, it received a full rating. However, users' ratings were mixed on the feature of sharing content (average score of 3). Some users felt that the function was no different from the sharing function on other social media apps. It was not particularly interactive and would probably not be used. However, one user thought sharing things on other social apps could easily be covered by the chat and that it would still be nice to have a sharing area. So we thought it would be interesting to improve this feature. We thought it possible to generate a poster full of memories based on what two people have shared.

The average user score for feature-to-end account sharing was 4 out of 5. Most users suggested not naming the feature 'break up', which they felt had a suggestive connotation.

Finally, four users indicated that they did not want the ability to change all their passwords with one click and that they did not think this feature was highly used. Three of these users said they would prefer to change their passwords individually. However, one user liked this feature and found it convenient for account management. However, given that this is not technically possible, we have decided to remove this feature.

## High-Fidelity Prototype (week10-11)
The high-fidelity prototype has already been described in detail above, so this section focuses on the iterative part.

On the home page, the following improvements have been made. The original account library was relatively compact in terms of elements, but this has been redesigned so that the information is more clearly displayed and the buttons have more space to avoid touching by mistake. The navigation bar at the bottom of the screen has also been re-coloured, reducing the amount of colour in the software and making the interface simpler and softer.

![image](https://user-images.githubusercontent.com/112049978/196179588-462a4684-0a4e-45b0-96d8-c3c4e62b2d4f.png)

Figure 28 home page

On the memory page, we added the ability to create a memoir to make the sharing function more exciting and enhance the relationship between partners. In addition, we have arranged the date and the text of the person who shared it to avoid any reading difficulties for the user.

![image](https://user-images.githubusercontent.com/112049978/196179628-8b4af76d-d5b5-48bc-9140-77e4e390857a.png)

Figure 29 memory page

On the user page, we have removed the button to update all passwords. In addition, we have improved the end-sharing function based on the suggestions given by users by putting this button in the secondary menu in the menu bar and changing the name to make it sound more formal and serious.

![image](https://user-images.githubusercontent.com/112049978/196179665-0cf2dd0d-0950-4728-a134-d43867acc6c3.png)

Figure 30 user page

![image](https://user-images.githubusercontent.com/112049978/196179695-d9de299f-54ed-4aa6-b7da-f6182924e816.png)
![image](https://user-images.githubusercontent.com/112049978/196179708-6531dc78-f293-4162-8c5f-a996ef286232.png)

Figure 31 end sharing

## Fourth evaluation (week10-11)
We designed a special prototype in which the user could observe how the partner's software interface would change according to their actions so that the user could better understand how the program worked, as in Figure 32. we invited six participants to help us with the test. The following tests were conducted:

1.	Have the tester use the prototype and complete these tasks: add an account, share content, generate a memoir and end sharing. And have the user observe the changes that will occur on their partner's phone.
2.	Whether the user can understand how the prototype works clearly. (1-5 marks)
3.	Ask the user to describe how they feel about using the shared zone.
4.	Rate and evaluate the account-sharing function. (1-5 marks)
5.	Rate and consider the sharing of content. (1-5 marks)
6.	Rate and evaluate the end of sharing. (1-5 marks)
7.	Ask users whether the shared zone will impact them and their partners.
8.	Do you think our app will keep your account safe? Please describe your thoughts. (1-5 marks)
9.	Do you think our app violates your privacy? Please describe your thoughts. (1-5 marks)

![image](https://user-images.githubusercontent.com/112049978/196180946-42842939-a7c3-4fc1-9d88-e159ce79bdcd.png)

Figure 32 two screen user test

Analysation of these questions:

1. All six testers could complete the task quickly without outside help and also observed changes in their partner's mobile phone.

2. The rating was 4.7 out of 5. Users said the operation was easy to understand, except for the memory page jump icon, which they could not understand without using it.

3. Users rated the usability highly and thought the shared zone was an excellent program to improve their sharing account's efficiency and record their time with their partners.

4. The rating was 4.8 out of 5. Two users thought the add account button was too repetitive and could be reduced by one.

5. The rating is 4.5 out of 5. Users indicated that they would like to see more interaction added to this interface, such as the ability to click 'like' what the other person shares. Another user suggested that a check-back-later button could be added to prevent missing each other's messages because they are busy. In addition, one user thought it would be better to generate memoirs only on specific days to make them more meaningful. Some users also said that a nurturing system could be included, similar to planting a tree, where the tree gets taller as more things are shared between partners.

6. The rating is 4.7 out of 5. Users thought it would be perfect to have this feature in the secondary menu bar so that they could have the power to use it and not always see it at regular times. Most users are happy with our 24-hour waiting period, which they feel prevents them from taking impulsive actions and makes them more deliberate. Some users also indicated that a button to skip these 24 hours could be added, as they did not want to wait.

7. Users said that the shared zone would help them to keep track of their lives and help them to get to know their partners better while also making account sharing easier. They, therefore, agree that the shared zone can positively impact their relationship.

8. The rating is 5 out of 5. Users felt that as long as our software system is secure, their account is secure. Some users indicated that a statement could be included in the registration that they could be compensated if their information was compromised due to share zone.

9. With a rating of 4.7, two users indicated that they would like to be able to separate their browsing data from their partner's so that they could be more protective of each other's privacy.

Overall, users are delighted with the shared zone. Suggestions were mainly focused on the memory interface and privacy protection, and we will implement these requirements in future plans.

## Refining the high-fidelity prototype (plan)
Based on user testing, we found that users would like to see more interesting interactions on the memory page and would like to store the browsing data separately from their partners' data. However, our user testing was conducted with a small group of users, so we intend to conduct extensive user research first to find out if more users have these needs. If they do, we will design and refine a high-fidelity prototype and then use this for user testing.