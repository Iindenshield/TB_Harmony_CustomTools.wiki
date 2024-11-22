## How it works
###### DISCLAIMER: I won't explain the process of building an arm.

1. Create three drawing layers: Upper_Arm-guide, Lower_Arm-guide and Hand-guide. Group them under arm_guides-G
2. On each layer, create an ellipses that is going to represent the corrsponding joint (e.g. Lower_Arm-guide's ellipses represents the elbow joint)
3. Draw the arm following the guides (useful tutorial by Fabio Gioffre: [Perfect Arm Joints in Harmony 22](https://www.youtube.com/watch?v=m_hs9519r2U)) and store each part on separate drawing layers: Upper_Arm, Lower_Arm and Hand

> Expected arm's structure:
```
Top
├── arm_guides-G
│   ├── Hand-guide
│   ├── Lower_Arm-guide 
│   └── Upper_Arm-guide
├── Hand
├── Lower_Arm
└── Upper_Arm
```

## Implementation

## Code analysis