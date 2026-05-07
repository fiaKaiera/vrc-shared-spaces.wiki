The `vrchat://` protocol is responsible for launching VRChat to a specified instance.

While you're in VRChat, using this protocol will show up the specified instance in VRChat's expanded menu.

> **Example:**
> <br>`vrchat://launch?ref=vrchat.com&id=wrld_********-****-****-****-************:#####~group(grp_********-****-****-****-************)~groupAccessType(plus)~region(jp)&shortName=******&attach=1`

# Parameters

The protocol follow similar parameters that of `http://` and `https://` where the first parameter starts with `?` and subsequent parameters are followed with `&`

- `vrchat://launch` - the command to launch VRChat, without paramters it will just say "this instance is closed" and sends you back to your home world

- `&ref=vrchat.com` - (Optional) a reference to what is launching VRChat, in this case the website [vrchat.com](https://vrchat.com/home)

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

   - `~****(****)` - the instance type and relating ID. Ommited if the instance is Public.
      - `(****)` - user ID (starts with `usr_`) or group ID (starts with `grp_`)
          - Example: [fiaKaiera](https://vrchat.com/home/user/usr_e561008e-c8c5-4408-808f-20d88f424c27)'s user ID is `usr_e561008e-c8c5-4408-808f-20d88f424c27`
      - `~private()` - Invite instance
      - `~private()~canRequestInvite` - Invite+ instance
      - `~friends()` - Friends instance
      - `~hidden()` - Friends+ instance
      - `~group()` - Group instance
      - `~groupAccessType(members)` - attached, upgrades the instance to Members Only. Roles are determined through non-URL means.
      - `~groupAccessType(plus)` - attached, upgrades the instance to Group+
      - `~ageGate` - attached, requires age confirmation

   - `~region()` - instance region. Uses `use`, `usw`, `eu`, or `jp` depending on region

- `&shortName=***` - instance short name. Automatically generated and cannot be changed. Can be omitted.
   - the value is based on the instance and world created, (`&id=`) and if it's locked or unlocked
   - the value of this determines if the link used is a locked or unlocked link

- `&attach=1` - tells VRChat to open the instance info within the VRChat expanded menu if not already running