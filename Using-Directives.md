# Coding Stuff

Here are Some Basics of the Soft Chimp Motion
`using SoftChimpMotion;`

# To Teleport The Chimp To Another Area

**First, Disable The Locomotion Movement
`MotionSettings.Instance.locomotionEnabledState = MotionSettings.LocomotionState.Disabled;`

## Then Move Chimp To New Location
`GameObjectNameHere.position = TeleportationObjectNameHere.position;`

## And then Enable Locomotion Movement
`MotionSettings.Instance.locomotionEnabledState = MotionSettings.LocomotionState.Enabled;`


# To Turn Off Gravity In the Chimp

## First, Grab the Chimps Locomotion and Rigidbody by Calling There Components
`YourPublicObjectNameForRigidBody = GameObject.Find("Chimp").GetComponent<Rigidbody>();`
`YourPublicObjectNameForThePlayer = GameObject.Find("Chimp").GetComponent<SoftChimpMotion.MotionSettings>();`

# Toggle the Gravity Using the Collision or By Using Other References Or Triggers

# Turn Off Gravity

## Call the Collision Exit
`private void OnTriggerExit(Collider other)`

## Use these to Disable the Locomotion Gravity
`chimpRigidBody.useGravity = false;`

`motionSettings.inWaterOrSpace = true;`
# This Will Disable the Bool Here
![image](https://github.com/user-attachments/assets/c6fb6354-b0f9-411b-b21f-08f86d57dea5)

# Turn On Gravity

## Call the Collision Enter
`private void OnTriggerEnter(Collider other)`

## Use these to Enable the Locomotion Gravity
`chimpRigidBody.useGravity = true;`

`motionSettings.inWaterOrSpace = false;`
# This Will Enable the Bool Here
![image](https://github.com/user-attachments/assets/a0c7b3d4-574a-450c-b4e1-03f08b1fe52d)

# Change Movement Profile ( V9.6 and Up )
_Just Use the Movement Switcher that Comes with the Movement lol_
