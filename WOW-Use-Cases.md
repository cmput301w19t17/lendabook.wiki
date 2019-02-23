
|UC 01.01.01 | Advertise Company
---|---|
|Participating Actors | Advertiser, User
|Goal | Show an ad while the app is running
|Trigger | Upon starting the app and logging in
|Precondition | User starts the app, meets the targeted demographic
|Postcondition | The user will see an ad as they log in
|Basic Flow | 1) The user starts the app <br> 2) The user enters in valid login credentials and is redirected to the main page of the app <br> 3) Upon being redirected an ad will pop up showing the user an ad before showing the main page of the app
|Exception| 3) User does not meet any target demographic <br> 



|UC 01.02.01  | Modify Advertisement
---|---|
|Participating Actors | Advertiser
|Goal | Edit ad
|Trigger | Clicking on the button exclusive to advertisers only to redirect to advertiser page
|Precondition | Logged in to an advertiser account
|Postcondition | The ad will be changed according to the advertiser's need
|Basic Flow | 1) Log in to the advertiser account <br> 2) Click the advertiser menu button <br> 3) Navigate to the ad listing page <br> 4) Click an ad <br> 5) Edit details



|UC 01.03.01 | Add Advertisement
---|---|
|Participating Actors | Advertiser
|Goal | Adding an ad
|Trigger | Clicking on the button exclusive to advertisers only to redirect to advertiser page
|Precondition | Logged in to an advertiser account
|Postcondition | The new ad is added to the list of ads available for a user to see
|Basic Flow | 1) Log in to the advertiser account <br> 2) Touch the advertiser menu button <br> 3) Input picture, desired demographic, and donation amount <br> 4) Advertiser is redirected to pay site(Google Pay API) and upon completion the advertisement is added


|UC 01.04.01  | Choose Demographic
---|---|
|Participating Actors | Advertiser
|Goal | The ad is only shown to a certain demographic
|Trigger | Entering a demographic into the ad field
|Precondition | Logged in to an advertiser account
|Postcondition | The ad only appears to users specified
|Basic Flow | 1) Advertiser logs in to advertiser account <br> 2) Advertiser navigates to advertiser menu <br> 3) Advertiser navigates to "Add advertisement" menu <br> 4) Advertiser enters in desired age, gender, and/or location.


|UC 01.05.01  | View Statistics
---|---|
|Participating Actors | Advertiser
|Goal | Data on a current ad is displayed
|Trigger | Clicking on an ad
|Precondition | Logged in to an advertiser account, has ads already being displayed
|Postcondition | Details such as the view count and click count are displayed
|Basic Flow | 1) Advertiser logs in to advertiser account <br> 2) Advertiser navigates to advertiser menu <br> 3) Advertiser navigates to current ads <br> 4) Advertiser clicks an ad <br> 5) Information about the ad is displayed

|UC 01.06.01  | Delete Advertisement
---|---|
|Participating Actors | Advertiser
|Goal | Delete an ad from currently displayed ads
|Trigger | Clicking delete on an ad
|Precondition | Logged in as an advertiser, has ads already being displayed
|Postcondition | ad is deleted and will no longer be shown to users
|Basic Flow | 1) Advertiser logs in to advertiser account <br> 2) Advertiser navigates to advertiser menu <br> 3) Advertiser navigates to current ads <br> 4) Advertiser presses delete button on ad

|UC 01.06.01  | Pay for Advertisement
---|---|
|Participating Actors | Advertiser
|Goal | Pay for the advertisement
|Trigger | Clicking the confirm button when adding a new ad
|Precondition | Advertiser has enough money in wallet
|Postcondition | Transaction is successful
|Basic Flow | 1) Advertiser logs in to advertiser account <br> 2) Advertiser navigates to advertiser menu <br> 3) Advertiser navigates to add advertisement <br> 4) Advertiser enters in ad info, and upon hitting confirm is redirected to pay site <br> 5) Advertiser confirms payment and is brought back to the app with the ad ready to be displayed to users






