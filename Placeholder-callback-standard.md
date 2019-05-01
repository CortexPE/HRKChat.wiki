## Callback signature / argument(s):
The placeholder's callback should ONLY accept a `\CortexPE\Hierarchy\member\BaseMember` object. The player can be accessed by calling `BaseMember->getPlayer()`, and the server can also be accessed from the `pocketmine\Player` object.

## Callback return type:
It is mandatory for the callback to ONLY return a string. It is not allowed for objects or any other data types to be returned for placeholders.