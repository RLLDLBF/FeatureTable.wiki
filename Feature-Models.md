# Legend
![Legend](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/Legend.png)

# Basic Features

## Controller
### BackendRelated
- Description: Functions with this feature are related to the backend, such as transferring data between the backend. `Get` and `Post` are the two backend-related methods.
- Weight: Precondition

![BackendRelated](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/BackendRelated.png)

## DAO
### DataStorage
- Description: Functions with this feature include local or cloud storage of data. Only the functions that store data in the cloud database are considered suitable for microservice.
- Weight: 
  - Cloud.Database: 81.5%

![DataStorage](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/DataStorage.png)

## Service
### DataComputation
- Description: Functions with this feature are related to the computation of data, such as image rotation (calculation of pixel data), audio clips, etc. We should judge whether this function is time-consuming and space-consuming. Each contributes 50% to the correlation weight.
- Weight: 
  - Time: 50%
  - Space: 50%

![DataComputation](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/DataComputation.png)

# Service Type

### Notification
- Description: This feature refers to the feedback displayed in the form of pop-up windows, banners, etc. We need to determine the specific type of notification.
- Weight: 50%

![Notification](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/Notification.png)

### Preference
- Description: This feature represents user preference, such as language and fronts settings. We need to judge whether the `Preference` needs to satisfy consistency.
- Weight: 53.6%
  - Consistency:
    - Yes: 100%*Weight
    - No: 0%*Weight
    - Optional: 50%*Weight

![Preference](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/Preference.png)

### Search
- Description: This feature refers to information retrieval. We need to determine the search engine and database (SearchEngine/SearchDatabase).
- Weight: 83.3%

![Search](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/Search.png)

### Plugin
- Description: Functions with this feature can add new functions to the system, such as Extensions in Chrome Web Store. We need to judge whether the `Plugin` needs to satisfy consistency.
- Weight: 100%
  - Consistency:
    - Yes: 100%*Weight
    - No: 0%*Weight
    - Optional: 50%*Weight

![Plugin](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/Plugin.png)

### SoftwareDevelopment
- Description: Functions with this feature are related to software development, such as program running and debugging. We need to determine its IDE.
- Weight: 100%

![SoftwareDevelopment](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/SoftwareDevelopment.png)

# Consistency and Availability
### C&A
- Description: According to the CAP theorem, we should decide whether this function needs to satisfy consistency or availability. Consistency includes operation consistency and data consistency.

![C&A](https://github.com/RLLDLBF/FeatureTable/blob/main/FeatureModels/C%26A.png)
