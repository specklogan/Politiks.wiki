## **What is a Land**
A land, also known as a claim, is a rectangular region of the area created by the player, they aren't limited to just the chunk they are in, so lands can be freeform, and cost as much, or as little, as a server owner wants them to.

## **What can Land Do?**
Some land types have what's called a **Production Value**, meaning every x amount of Minecraft days, they will calculate an output which will get stored into a virtual inventory, that a player can either directly pull from, or have it go to another virtual inventory, like a warehouse.

Land can also be claimed by opposing players, if a nation was at war with another nation, a battle can be started at a certain area, and all lands will be taken upon successful victory, or whose resources are surrendered, depending on the server config.

Land management is made easy with the Land Claim Tool, a one-stop-shop that allows a user to view land in an area, and use a GUI-based system to update or manage their own land.

## **What are the Performance Concerns?**
Using MongoDB, which has really well-optimized read and write speeds, together with the custom land loading and unloading system, allows for a server's resources to be saved. The production cycle is offloaded onto another thread so that even with millions of potential land claims which produce resources, it won't slow down the server.

Lands also employ a minimum and maximum size, and the default land cost-per-block is intended to limit player land spamming, coupled with the admin controls allows a server to control how many lands they will allow, helping performance.