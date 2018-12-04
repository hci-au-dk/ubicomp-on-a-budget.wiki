## Location model
**Henrik: Under development**

This is location model to be used for naming webstrates that are associated with locations and installations in Ada and Hopper. The naming scheme ensures that we can easily identify and locate specific webstrates in the increasing messy landscape of our prototypes.

The model follows the hierarchy of the real world in the sense that an object is in a room, which is on a building, which is in a neighbourhood, in a city, in a regions, in a country, continent, planet, solar system, galaxy -- you get the point. We assume that a specific room, e.g. ada-123 is fixed and cannot be in another building. We also assume that an object, e.g. a tablet, cannot be in two locations at once. In principle, every entity should be associated with an information substrate (e.g. webstrate). Therefor, a given webstrate following this model refers to a specific location entity or device. This allow us to identify and develop place-specific applications.

This invites a simple naming scheme and hierarchy:

* building
    * connector
        * devices
    * floor-1
        * connector
            * devices
        * room-1
            * devices
        * room-2
            * devices
    * floor-2
        * devices
        * connector
            * devices
        * room-1
            * devices
        * room-2
            * devices
...

For the prototypes, we have adopted an additional distinction (based on popular request and proxemics). We add the postfix _public_ and _private_ to webstrates to indicate if they should be viewed and accessible from the outside or inside of a room. 

**Please refer to the following convention when making new webstrates for the place-specific prototypes** 

## Map of Ada
* ada-public
    * ada-stairs
    * ada-0
    * ada-1
        * ada1-hallway
        * ada-123-public
        * ada-123-private
        * ada-129-public
        * ada-129-private
            * [CMA whiteboard](https://proxemics.cs.au.dk/cmaboard/)
    * ada-2
    * ada-3

## Map of Hopper
* hopper
    * hopper-stairs
    * hopper0
    * hopper-1
        * hopper-118-private
        * hopper-118-public
    * hopper-2
    * hopper-3





   


 