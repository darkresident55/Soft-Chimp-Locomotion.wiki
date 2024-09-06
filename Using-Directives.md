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

## Turn Off Gravity
`private void OnTriggerEnter(Collider other)`
`{`
    `if (other.CompareTag("Body"))`
    `{`
        `chimpRigidBody.useGravity = false;`
        `motionSettings.inWaterOrSpace = true;`
    `}`
`}`

## Turn On Gravity
`private void OnTriggerExit(Collider other)`
`{`
    `if (other.CompareTag("Body"))`
    `{`
        `chimpRigidBody.useGravity = true;`
        `motionSettings.inWaterOrSpace = false;`
    `}`
`}`