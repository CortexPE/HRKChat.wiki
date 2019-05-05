## Placeholder handling via external plugins' listener(s):
1. Import / use this class on your event `Listener`:
```php
use CortexPE\HRKChat\event\PlaceholderResolveEvent;
```
2. Handle a placeholder resolve event following [naming standards](https://github.com/CortexPE/HRKChat/wiki/Placeholder-naming-standard) and and set its value:
```php
/**
 * @param PlaceholderResolveEvent $ev
 *
 * @priority LOWEST
 */
public function onPlaceholderResolve(PlaceholderResolveEvent $ev): void {
	// Sample placeholders that show player latency and health
	if($ev->getPlaceholderName() === "myPlugin.player.latency") {
		$ev->setValue((string)$ev->getMember()->getPlayer()->getPing());
	} elseif($ev->getPlaceholderName() === "myPlugin.player.health") {
		$ev->setValue((string)round($ev->getMember()->getPlayer()->getHealth(), 2));
	}
}
```
3. The user(s) should now be able to use it on the HRKChat configuration file (`config.yml`) as `{{myPlugin.player.latency}}` and `{{myPlugin.player.health}}` or with the prefix & suffix pair that they have set.
```yml
nameTagFormat:
# roleID: Format
  1: "&7[&6{{myPlugin.player.latency}}ms&7] &r{{hrk.displayName}}&r &e{{myPlugin.player.health}} &c♥"
```