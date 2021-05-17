# A template for Feature Cards

| [Feature name] |                                                                                    |
|----------------|------------------------------------------------------------------------------------|
| Description    | [A brief description of this feature]                                              |
| Type           | [Precondition | Computation | Data | Hybrid.TimeRelated | Hybrid.Openness | Other] |
| Weight         | [The  microservices weight of this feature]                                        |

# 12 Feature Cards
> Update Time: 2020.10.14

## Precondition

| BackendRelated |                                                                                                        |
|----------------|--------------------------------------------------------------------------------------------------------|
| Description    | Functions with this feature are related to the backend, such as transferring data between the backend. |
| Type           | Precondition                                                                                           |
| Weight         | Precondition                                                                                           |

## Computation

| DataComputation |                                                                                                                                           |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Description     | Functions with this feature are related to the computation of data, such as image rotation (calculation of pixel data), audio clips, etc. |
| Type            | Computation                                                                                                                               |
| Weight          | 100%                                                                                                                                      |

## Data

| Notification |                                                                                            |
|--------------|--------------------------------------------------------------------------------------------|
| Description  | This feature refers to the feedback displayed in the form of pop-up windows, banners, etc. |
| Type         | Data                                                                                       |
| Weight       | 50%                                                                                        |


| Appearance  |                                                                 |
|-------------|-----------------------------------------------------------------|
| Description | This feature refers to appearance modification of applications. |
| Type        | Data                                                            |
| Weight      | 20.6%                                                           |


| Preference  |                                                                                |
|-------------|--------------------------------------------------------------------------------|
| Description | This feature represents user preference, such as language and fronts settings. |
| Type        | Data                                                                           |
| Weight      | 53.6%                                                                          |


| InformationTransmission |                                                                                                  |
|-------------------------|--------------------------------------------------------------------------------------------------|
| Description             | Functions with this feature include transmission of files, data, and other types of information. |
| Type                    | Data                                                                                             |
| Weight                  | 99.0%                                                                                            |


| DataStorage |                                                                    |
|-------------|--------------------------------------------------------------------|
| Description | Functions with this feature include local or cloud storage of data. |
| Type        | Data                                                               |
| Weight      | 81.5%                                                              |

## Hybrid

### TimeRelated

| Search      |                                               |
|-------------|-----------------------------------------------|
| Description | This feature refers to information retrieval. |
| Type        | Hybrid.TimeRelated                            |
| Weight      | 83.3%                                         |


| Timeliness  |                                                                                     |
|-------------|-------------------------------------------------------------------------------------|
| Description | The execution process or result of functions with this feature is affected by time. |
| Type        | Hybrid.TimeRelated                                                                  |
| Weight      | 92%                                                                                 |


### Openness

| FunctionExtension |                                                                                                          |
|-------------------|----------------------------------------------------------------------------------------------------------|
| Description       | Functions with this feature can add new functions to the system, such as Extensions in Chrome Web Store. |
| Type              | Hybrid.Openness                                                                                          |
| Weight            | 100%                                                                                                     |


| SoftwareDevelopment |                                                                                                         |
|---------------------|---------------------------------------------------------------------------------------------------------|
| Description         | Functions with this feature are related to software development, such as program running and debugging. |
| Type                | Hybrid.Openness                                                                                         |
| Weight              | 100%                                                                                                    |


## Other

| HotKey      |                                                                                                         |
|-------------|---------------------------------------------------------------------------------------------------------|
| Description | Functions with this feature are related to shortcut keys, such as copy (Ctrl + c) and paste (Ctrl + v). |
| Type        | Other                                                                                                   |
| Weight      | 0%                                                                                                      |
