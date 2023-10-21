# Assign weights to objectives
| **Objectives** | **Weights** |
|----------------|-------------|
| Power consumption | 8 |
| Ease of use | 7 |
| Maintenance | 6 |
| Cost | 9 | 

# Pugh Chart
| **Design Objectives** | **Weights** | **Design 1** | **Design 2** | **Design 3** | **Design 4** |
|------------|----------|-----------|-----------|-----------|-----------|
|**Power consumption**| 8 | + | -- | Datum | ++ |
|**Ease of use**| 7 | ++ | + | Datum | - |
|**Maintenance**| 6 | - | - | Datum | -- |
|**Cost**| 9 | + | 0 | Datum | - |
|Score (+)|  | 31 | 7 | 0 | 16 |
|Score (-)|  | 6 | 31 | 0 | -28 |
|**Total**|  | 25 | -24 | 0 | -12 |

# 5.1 Justifications
|**Design No.**|**Objective**|**Score Alloted**|**Justification for the Score**|
|--------|----------------|--------|-----------------------------------|
|**1**|**Power Consumption**| 8 | Consumes less energy due to involvement of 2 motors |
|     |**Ease of use**| 14 | Easy to use due to simple technology |
|     |**Maintenance**| -6 | Due to conveyer belt |
|     |**Cost**| 9 | No costly components are used and are easily available |
|**2**|**Power Consumption**| -16 | High power consumption due to multiple motors |
|     |**Ease of use**| 7 | Easy to use due to simple mechanism |
|     |**Maintenance**| -6 | Chain slat conveyer is not easy to maintain |
|     |**Cost**| -9 | Chain slat conveyer is costly |
|**3**|**Power Consumption**| 0 |
|     |**Ease of use**| 0 |
|     |**Maintenance**| 0 |
|     |**Cost**| 0 |
|**4**|**Power Consumption**| 16 | Less power due to involvement of a single motor |
|     |**Ease of use**| -7 | Has complicated mechanism |
|     |**Maintenance**| -12 | Parts used are not easily available |
|     |**Cost**| -9 | Roller conveyer is costly |

# 5.2 Selected Design
![Design 1](https://github.com/R-Division-2023-24-Odd/Repo-16/assets/147147988/14f8857b-6dd8-4ff0-bf5f-e1ac13b1a5f4)


# 5.3 Product Architecture
## Subsystem List
|**Sl No.**|**Subsystem**|
|----------|-------------|
| 1 | Handling |
| 2 | Processing |
| 4 | Indication |
| 5 | Disposing |

# 5.4 Function Clustering
![FUNCTION CLUSTERING](https://github.com/R-Division-2023-24-Odd/Repo-16/assets/147147988/50b86aca-c571-41ca-a9dc-a4c82d758725)

# 5.5 Interaction between Subsystems

|**Handling**|**Processing**|**Indication**|**Disposing**|
|------------|--------------|--------------|-------------|
|**Spatial**|
|**Data**|
|**Material**|

|**Processing**|**Handling**|**Indication**|**Disposing**|
|------------|--------------|--------------|-------------|
|**Spatial**|
|**Data**|
|**Material**|

|**Indication**|**Handling**|**Processing**|**Disposing**|
|------------|--------------|--------------|-------------|
|**Spatial**|
|**Data**|
|**Material**|

|**Disposing**|**Handling**|**Processing**|**Indication**|
|------------|--------------|--------------|-------------|
|**Spatial**|
|**Data**|
|**Material**|