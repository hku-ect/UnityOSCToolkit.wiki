# Client creation, Rigidbody and Skeleton tracking

This guide assumes you have successfully imported the OSCToolkit into your project. If you have not done this, see the previous guide on [Importing into your project](https://github.com/hku-ect/UnityOSCToolkit/wiki/Importing-into-your-own-project).

## Creating a Client

OSC Data sent by the *NatNet2OSCBridge* needs to be received in Unity. To make this possible, we have a *Component* called **Optitrack OSC Client**. In order to set this up, do the following:

 * Create an empty gameobject in your scene
 * Select it, click Add Component, and add the *Optitrack OSC Client*
 * Edit the settings on the client to reflect:
   * Make sure **flip X** is *checked*
   * Make sure the **live data** checkbox reflects your setup. It should be **on** if:
     * You have a *live* motion capture setup (not pre-recorded) being sent

## Tracking a Rigidbdy

