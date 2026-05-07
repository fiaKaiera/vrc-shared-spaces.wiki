At least one of your group needs to be the host.

They will be responsible for the following:
- Creating an instance
  - Being the instance owner
  - Being the instance moderator (if not a group instance)
  - Create a link to the instance
- "Refreshing" the instance, as instances can expire
- Create a group (you don't have to be the one making it, but make sure it's tied to the group)
- Giving everyone access to the instance

# Instance Types
Similar to VRChat by default, instances created for sharing a home world dictate who the owner can invite.

- **Invite** - Will not work unless it's an unlocked link. This is due to the host needing to send invites personally via their friend list rather than using the link.
  - **Invite+** works the same way as well, being unable to send a link.
  - **Unlocked links** ignore instance rules and allow anyone to join using the link. Should the link be shared by someone that is not you, they can join in too. VRChat does not recommend using unlocked links.

- **Friends** - Anyone in your friend list can join. If you plan to have this only be accessible to a select few, then consider making a group instead.
  - **Friends+** can invite their friends as well when they are in the instance.

- **Group** - Members of the same group are allowed to join, depending on what roles you allow.
  - This requires [VRC+](https://hello.vrchat.com/vrchatplus) to create, but is free to maintain after.
  - **Group+** works the similar to Friends+ but with group members instead.
  - **Group Public** is more similar to Public, allowing random people to come in. This has the unfortunate effect of prolonging the visibility of the instance if all group members leave, and you may be forced to close the instance and have to send members a new link to the instance.

- **Public** - Treats your instance as Public. Anyone can join. If you want your instance to be Public, remember to be careful for those who join with malicious intent.

## Instance Expiry
All instances created will end up "out of date". This can lead to situations where some people cannot join due to the instance and their version of VRChat being different, or in situations where the world author changes specific parts of their world.

The following are reasons to update your instance:
- VRChat instance updates
<br>**Example:** "The instance you are trying to join is on an older version." is an error that open-beta or non-PC users face when VRChat changes underlying functions to instances.
- Specific world author changes
<br>**Example:** The instance capacity (a.k.a. the amount of users an instance can hold) is changed. Your current instance will maintain the old amount, no matter how many times the world gets updated. However, changes inside the world file itself should be fine without updating the instance link (geometry, in-world scripts, lighting, etc.)

Should any of these apply, remember to **close** the instance, as those using the older link may not know that a new link has been created.
<br>**Note:** You do not have to re-make the instance link often, as these updates are done far in-between. An ideal time to refresh the link should be at least 1-2 times a year.

# Hosting an Instance
Simply create an instance of your choosing like usual.
There are plenty of ways of creating an instance:
### [VRChat Home](https://vrchat.com/home)
1. Select a world from the world list
2. Press the <img src="https://api.iconify.design/material-symbols:keyboard-arrow-up-rounded.svg?color=%23ffffff" style="height:1em;"> icon beside the "Launch" button
3. Select your instance type, region and group settings
4. Create instance
5. This should lead you to a new tab
6. [Share the instance](#sharing-the-instance)

### Within VRChat
1. Select a world from the world list
2. Click on "New Instance"
3. Select your instance type, region and group settings
4. Join the instance
5. Open the VRChat quick menu to the "Here" tab (<img src="https://api.iconify.design/material-symbols:location-on-rounded.svg?color=%23ffffff" style="height:1em;"> on the top-left) and expand it (<img src="https://api.iconify.design/tabler:window-maximize.svg?color=%23ffffff">, or double-tap the <img src="https://api.iconify.design/material-symbols:location-on-rounded.svg?color=%23ffffff" style="height:1em;"> tab)
6. Choose "View in Website"
7. [Share the instance](#sharing-the-instance)

### Current instance while in VRChat
1. Open [VRChat Home](https://vrchat.com/home) in your browser and log in.
2. On the left side, click on the current instance you are currently on, shown at the bottom of your profile
   - If the browser's width is too small, you can access it from the <img src="https://api.iconify.design/charm:menu-hamburger.svg?color=%23ffffff"> menu on the top left
<img width="279" height="302" alt="image" src="https://github.com/user-attachments/assets/154b0e01-dda3-4376-beeb-6623f5fe8091" />

3. This should lead you to a new tab
4. [Share the instance](#sharing-the-instance)

### Third-party tools like [VRCX](https://github.com/vrcx-team/VRCX)
Something like this should give you the locked link for the instance.
<br>Open the link inside your browser and then [share the instance](#sharing-the-instance).

If the instance is created from within VRChat, enter the instance, open the instance menu, expand it and choose "View In Website".

# Sharing the Instance
You should end up with a page similar to this:

<img width="580" height="303" alt="image" src="https://github.com/user-attachments/assets/b5001fbf-dade-4604-8899-1ef8aac3d8b1" /><br>

Give these the following to the members of your shared home, and do not forget to [re-create](#instance-expiry) them now and then.
<br>This link will be utilized in the next section.

### PC Users Only
- For PC users, right-click on the "Launch World" button and copy the link address.
    - You should have a link that starts with `vrchat://` instead of `https://`


### With non-PC users
- If you have non-PC users among your group, copy the page's URL or the locked link as well.

# `vrchat://` Protocol
The `vrchat://` protocol is responsible for launching VRChat to a specified instance.

While you're in VRChat, using this protocol will show up the specified instance in VRChat's expanded menu.

**Example:**
<br>`vrchat://launch?ref=vrchat.com&id=wrld_********-****-****-****-************:#####
~group(grp_********-****-****-****-************)~groupAccessType(plus)~region(jp)&shortName=******&attach=1`

The protocol follow similar parameters that of `http://` and `https://` where the first parameter starts with `?` and subsequent parameters are followed with `&`

- `vrchat://launch` - the command to launch VRChat, without paramters it will just say "this instance is closed"

- `&ref=vrchat.com` - (Optional) a reference to what is launching VRChat, in this case the website vrchat.com

- `&id=****:****` - A combination of `&worldId=` and `&instanceId=`, separated by a colon (`:`)

- `&worldId=wrld_********-****-****-****-************` - the world ID
   - This can be fetched from the [VRChat Home](https://vrchat.com/home)'s URL when checking out a world
   - If you're a world creator, this refers to the Blueprint ID in your scene's Pipeline Manager
   - Example: [Hop Cat Hometown View](https://vrchat.com/home/world/wrld_93be5aca-680d-425f-aca3-4486b624a9ef)'s world ID is `wrld_93be5aca-680d-425f-aca3-4486b624a9ef`

- `&instanceId=#####~****(****)~region(**)` - the instance info
   - `#####` - instance number. This value is displayed when browsing instances in VRChat. Example: `87559`
      - This value can be changed to anything alphanumeric, without spaces, `?` or `&`. (max 32 characters)
      - If you named it as such, you cannot use this instance number again for the same world once it's closed.
         - The only way to get around this is to name it within VRChat, provided you have [VRC+](https://hello.vrchat.com/vrchatplus).

   - `~****(****)` - the instance type and its ID. Ommited if the instance is Public.
      - `(****)` - user ID (starts with `usr_`) or group ID (starts with `grp_`)
          - Example: [fiaKaiera](https://vrchat.com/home/user/usr_e561008e-c8c5-4408-808f-20d88f424c27)'s user ID is `usr_e561008e-c8c5-4408-808f-20d88f424c27`
      - `~private()` - Private instance
      - `~hidden()` - Friends instance
      - `~group()` - Group instance
      - `~canRequestInvite` - attached, upgrades the instance to a "Plus" instance. (Private+, Friends+, Group+)

   - `~region()` - instance region. Uses `use`, `usw`, `eu`, or `jp` depending on region

- `&shortName=***` - instance short name. Automatically generated and cannot be changed.
   - the value of this determines if the link used is a locked or unlocked link

- `&attach=1` - tells VRChat to open the instance info within the VRChat expanded menu if not already running

# Other Use Cases
This kind of system can be used for any situation that calls for people needing to get inside a specific instance without sending an invite or navigating through groups. However, this only works for one instance situations and the instance should never be closed, so instance queues do not work with this system.

Examples:
- Event Café Staff
- Classrooms
- Meeting Rooms
- Movie Night