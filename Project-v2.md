# Project Summary for CPS 353

This is a take two on a project problem domain and solution description.  Due to the fact that active directory was my original API of choice, which requires authentication for much of what I needed from it, and we have not covered authentication yet, This new problem domain will be the one I will use for my final class project.

## Project Description

### Problem Statement

Any campus police office keeps a central campus lost and found for the campus community and visitors.  There are many items of various types that need to be tracked, tagged, checked-in, and checked out.  Also the community and visitors can alert the office that an item is missing.  Community and visitors need to be able to inquire as to whether a lost item of theirs is in lost and found as well as ask to be contacted if an item matching the description of what they lost is submitted to the lost and found.  

Items in the lost and found have data tracked associated with it, including: an unique item tag number, where an item was found, what type of item it is, a description of the item, who found it and their contact number, the date it was found, and the dispatcher who received it.

Items reported as lost have data tracked associated with it, including: where an item was lost, what type of item it is, a description of the item, and the owners' contact information.

items that are picked up/disposed of have data tracked associated with it, including: the tag number of the item, who is picking up the item, their contact information, the date it is picked up, a form of identification checked, and a description of the item.

Lost and found has limited space and must periodically purge it's contents to make room for more currently found items.  Police staff need to be able to mark items as removed so that they no longer show up in inventory or in searches.

Currently staff log items checked-in on a paper log and attach a numbered tag to the item, log items out on a paper check-out log, and log items reported missing on a paper log, which get hand entered into a searchable database.  This is time consuming and error prone.  This office would like to have an online portal into their lost and found system.  Additionally, they would like to be able to control at least one descriptive element that would be kept as a verification question to someone wishing to claim the item (such as a description of the lock screen picture on a cell phone, total amount of money for cash, words on a sticker on a water bottle, etc) for confirmation of ownership in the final item reunification process.

###  Proposed Solution

A website application that is open to public viewing but requires authentication of higher users and administrators could solve the problem, including photographs of similar items from the web to allow clarity in descriptions of items.

Community members and visitors would be able to register an item as lost from the web app without having to log in.  Community members would be able to register and log in to the application to view basic descriptions of items that are currently being held which would reduce the amount of probing phone calls and visits in the office.  Dispatchers and other advanced users of the system, would be able to see additional "private" data about items such as who found an item, and an identified secret descriptor that would not be displayed to the public.  New items being checked in, would be checked against a list of possible matches in items that were reported missing.  Both when logging items in as well as reporting items as lost, the app would interface with the Bing image search api to optionally attach an image of a similar item to the listing.  When items are logged out, they would automatically be removed from the database and no longer show up in public searches, but will still show up in searches for administrators for tracking purposes.  Administrators would be able to purge items, as well as add police level user permissions for a community member working for the office.

Ultimately authentication of community members will be through active directory authentication, but that will possibly be a later phase.  Once authentication is handled by active-directory, there will be no need for registration.

## Domain objects

### Human Users

Public - will be able to register or log an item as lost.

Community - will be able to login, register an item as lost, and search the existing database of items currently held for basic item types/descriptions.  Items can be browsed by category of item, location found, or a date after which it was found.

Police - will be able to perform all community activities plus search for an item by tag number, see "secret" information about items, and check items out to owners.  They will also be able to enter reports of an item lost on behalf of someone else. user id will be attached to any item created (found, lost, claimed)

Administrators - all of the above, plus add Police users, and purge items without attaching owner information to it. user id will be attached to purged items.

### Domain Objects

Public Users - object is created at the time of a lost item report, or found item report and will have basic contact information as well as a system assigned id.  Can have one to many lost items, can have zero to many claimed items. Can have one to many found items.

Registered Users - will have an id number, username and password, contact information.  Can have zero to many lost items, can have zero to many claimed items. Can have zero to many found items.

item - identified by tag number and description.  Can have zero to one user (owner).  Can have one to three reports (only one of each type (lost report, found report, claimed report)

Lost Report - has basic information about a lost item.  Has one to many items, zero to one owner, exactly one creator.

Found Report - has basic information about a found item.  Has one to many items, zero to one owner, exactly one creator.

Claimed Report - has basic information about a claimed or purged item along with a boolean switch as to whether was claimed or purged.  has one to many items, zero to one owner, exactly one creator.

