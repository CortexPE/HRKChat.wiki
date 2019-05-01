## Placeholder registration via external plugins:
1. Import / use the following classes:
```php
use CortexPE\Hierarchy\member\BaseMember;
use CortexPE\HRKChat\HRKChat;
use CortexPE\HRKChat\placeholder\Placeholder;
```
2. Get HRKChat's PlaceholderManager
```php
$phMgr = HRKChat::getPlaceholderManager();
```
3. Construct new placeholder following [naming standards](https://github.com/CortexPE/HRKChat/wiki/Placeholder-naming-standard) and the [callback standards](https://github.com/CortexPE/HRKChat/wiki/Placeholder-callback-standard) and register it:
```php
// A sample placeholder that shows player latency
$phMgr->registerPlaceholder(
	new Placeholder(
		"myPlugin.player.latency",
		function (BaseMember $member): string {
			// typecast to string, Player->getPing() returns an integer
			return (string)$member->getPlayer()->getPing();
			// Callbacks are powerful, this can be extended to return a specific color when in a range.
		}
	)
);
```
4. The user(s) should now be able to use it on the HRKChat configuration file (`config.yml`) as `{{myPlugin.player.latency}}` or with the prefix & suffix pair that they have set.
```yml
nameTagFormat:
# roleID: Format
  1: "[{{myPlugin.player.latency}}ms] {{hrk.displayName}}"
```

## Note(s):
 - The callback's return values are cached, which means they would NOT update instantly.
   - By default, the cache expiration time is 10 seconds, The callback will only be called again if the cache has expired.