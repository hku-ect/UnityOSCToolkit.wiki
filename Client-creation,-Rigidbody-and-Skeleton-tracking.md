This guide assumes you have successfully imported the OSCToolkit into your project. If you have not done this, see the previous guide on [Importing into your project](https://github.com/hku-ect/UnityOSCToolkit/wiki/Importing-into-your-own-project).

## Creating a Client

OSC Data sent by the *NatNet2OSCBridge* needs to be received in Unity. To make this possible, we have a *Component* called **Optitrack OSC Client**. In order to set this up, do the following:

 * Create an empty gameobject in your scene
 * Select it, click Add Component, and add the *Optitrack OSC Client*
 * Edit the component settings to reflect:
   * The default *osc receive port* should be **6200**
   * Scale default should be **1**
   * Make sure **flip X** is *checked*
   * Make sure the **live data** checkbox reflects your setup. It should be **on** if:
     * You have a *live* motion capture setup (not pre-recorded) being sent

## Tracking a Rigidbody

When tracking Rigidbodies in Unity, it's important to remember that we *configure which objects we track* and *link this to objects we have in our scenes/assets*. This means **the component that tracks rigidbodies is *not* on the object it is applied to**. To set this up:

 * Either create an empty gameobject, or use the client gameobject (from the previous step)
 * Add a *Optritrack Rigidbody* component
 * Edit the component settings to reflect:
   * The *name* should be the exact name (case sensitive) that is sent from Motive (**important: don't use spaces!**)
   * The *prefab* should be an object *from your scene* **or** *from your project folder*, to set it:
     * Find the object in your hierarchy / project window, and *drag & drop* it on the *prefab* field
     <br>*the difference between the two is: a **scene** object will be **moved** to the tracked position, whilst an **project asset** will be **created** at the tracked position*

    * The last two checkboxes control if *objects should disappear when they are **momentarily missing** from mocap data, or **not present** in the mocap recording at all*. They are on by default, which means if an object is not seen by the motion capture system, it's also not seen in the Unity scene.

## Tracking a Skeleton

When tracking a skeleton the setup is slightly different, because we are *replacing Unity's standard animation system with OSC data*. This means we replace an existing component, which is *on the character we would like to track*. To set this up:

 * Add a rigged character model to your scene.
 * Select it, and check that it has an *Animator* component.
 * Add an *Optitrack Skeleton Animator* component.
 * Edit the component settings to reflect:
    * The *Skeleton Asset Name* should be the exact name (case sensitive) that is sent from Motive (**important: don't use spaces!**)
    * The *Avatar* should be the same avatar that is active on the *Animator Component*. The easiest way to set it is:
      * Click on the *Avatar field* of the *Animator Component*, which will select the avatar in your *Project Window*
      * **Drag & Drop** the avatar from your *Project Window* to the *Avatar field* of your *Optitrack Skeleton Animator*
    * **don't forget** to Remove the *Animator* component (right click its name -> Remove Component)