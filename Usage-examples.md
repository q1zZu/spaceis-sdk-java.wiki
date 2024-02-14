
# License

**Getting license**
```java
// Response class with license data.
final SpaceIsResponse<License> licenseResponse = spaceIsSdkClient.getLicense();

// Class with license informations.
final License license = licenseResponse.getData();
```

# Daily reward

**Getting daily reward**
```java
// Response class with daily reward data.
final SpaceIsResponse<DailyReward> dailyRewardResponse = spaceIsSdkClient.getDailyReward();

// Class with daily reward informations.
final DailyReward dailyReward = dailyRewardResponse.getData();
```

**Redeeming daily reward**
```java
// Redeeming daily reward for specified nickname.
spaceIsSdkClient.redeemDailyReward("playerNickname", "recaptchaToken");
```

# Subpage

**Getting subpage**
```java
// Response class with subpage data.
final SpaceIsResponse<Subpage> subpageResponse = spaceIsSdkClient.getSubpage("slug");

// Class with subpage informations.
final Subpage subpage = subpageResponse.getData();
```

