# Adding Avatar Part Items

### Overview

Avatar parts are a bit different than normal items types, since they may have meshes which must be attached to avatars in the game.

Objects which are visible in the world must be "curved", while those which are visible in the UI must not. Thus, the meshes associated with an avatar part must provide materials for curved and un-curved render modes, for use in the world and avatar UI respectively.

Parts of an avatar item must also define the mode by which they are attached to the avatar. Currently there are two modes of attachment, "skinned" and "attached". Skinned avatar parts are expected to contain a SkinnedMeshRenderer, which will be bone-mapped to the avatar (for things like clothing). Attached avatar parts must provide the name of a bone in the avatar's animated skeleton, which will parent the part.

### Example

For example, a modder may want to add a complex water-breathing suit item which has multiple parts. In this example, when the player equips the 'WaterSuit' item, their avatar will display 7 new attachments, listed under the Avatar object. Note that the object which contains all the avatar parts must be called "Avatar".

[[/images/avatar-item.png|Mod kit scene for adding a water-suit item]]