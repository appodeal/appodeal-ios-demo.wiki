Our SDK provides the transfer of user data for better ad targeting and higher eCPM. All parameters are optional and can be defined partially.

To obtain reference to the user settings, please call this before Appodeal initialization.

|   |   |   |
|---|---|---|
| +(void)setUserVkId: | NSString | user vk ID |
| +(void)setUserFacebookId | NSString | user Facebook ID |
| +(void)setUserEmail | NSString | user email |
| +(void)setUserBirthday | NSDate | user birthday |
| +(void)setUserAge | NSUInteger | user age |
| +(void)setUserGender | AppodealUserGender | user geneder |
| +(void)setUserOccupation | AppodealUserOccupation | user ocupation |
| +(void)setUserRelationship | AppodealUserRelationship | user relationship | 
| +(void)setUserAlcoholAttitude | AppodealUserAlcoholAttitude | user alcohol altitude |
| +(void)setUserSmokingAttitude | AppodealUserSmokingAttitude | user smoking altitude |
| +(void)setUserInterests | NSString | user interests |

```swift
    Appodeal.setUserAge(20)
    Appodeal.setUserAlcoholAttitude(AppodealUserAlcoholAttitude.Neutral)
    Appodeal.setUserBirthday(NSDate())
    Appodeal.setUserEmail("example@email.com")
    Appodeal.setUserFacebookId("FACEBOOK_ID")
    Appodeal.setUserGender(AppodealUserGender.Male)
    Appodeal.setUserInterests("cars, games")
    Appodeal.setUserOccupation(AppodealUserOccupation.University)
    Appodeal.setUserRelationship(AppodealUserRelationship.Dating)
    Appodeal.setUserSmokingAttitude(AppodealUserSmokingAttitude.Negative)
    Appodeal.setUserVkId("VK_ID")
```