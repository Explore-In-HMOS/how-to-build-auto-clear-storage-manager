> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/how-to-build-auto-clear-storage-manager/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How to Build Auto Clear Storage Manager
This sample showcases how to implement an auto-clear logic for a database. It will automatically clear the oldest data as the set limit is reached.

# Preview
<div>
  <img src="screenshots/1.png" width="25%" />
  <img src="screenshots/2.png" width="25%" />
  <img src="screenshots/3.png" width="25%" />
</div>

# Use Cases
- Applications that want to limit how much storage the app uses.
- Applications that need a way to free up space automatically.

# Tech Stack
- **Language:** ArkTS
- **Framework**: HarmonyOS SDK 6.0.0(20)
- **Tools** DevEco Studio 6.1.1 Release
- **Libraries**:
  - **ArkData Kit:** `relationalStore` used for the demo's sandbox database.
  - **Ability Kit:** `common` used to access the necessary context.

# Directory Structure
```
entry/src/main/
├── ets/
│   ├── pages/
│   │   └── Index.ets             # Main UI to showcase the mechanism in action
│   └── storage/
│       ├── SampleDatabase.ets    # Sample database structure for the demo project
│       └── StorageManager.ets    # Storage manager that implements auto-clear logic
├── module.json5
```

# Constraints and Restrictions
## Supported Devices
- Huawei Watch 5/6
- Huawei Watch Kids X1

# LICENSE
**How to Build Auto Clear Storage Manager** is distributed under the terms of the **MIT License**.
See the [LICENSE](/LICENSE) for more information.
