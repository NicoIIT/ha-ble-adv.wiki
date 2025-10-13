When adding a new major fix / feature / Phone App / Remote, it is often needed to be able to have the requestor being able to test it while not impacting the other users.

In order to do so the maintainer will deliver a `pre-release`, it can be recognized with the flag in the [release page](https://github.com/NicoIIT/ha-ble-adv/releases):

<img width="94" height="34" alt="image" src="https://github.com/user-attachments/assets/b5b6ea22-0a6f-49ba-b2a8-333d77290ea0" />

Such releases are temporary (they will be deleted once the final release will be available).

In order to use it, you will need to [manually download the version from HACS](https://www.hacs.xyz/docs/use/repositories/dashboard/#downloading-a-specific-version-of-a-repository) as HACS will not propose it automatically.


> [!CAUTION]
> Once done, HACS _may_ propose you immediately to re install the `latest` version, as it is is job to always propose the last stable version, but you must not do it as it would override what you just installed.

A restart of HA is needed anyway, as always when installing a new version.

> [!NOTE]
> Please be aware the version shown in the BLE ADV integration page of your HA may still be the base version as very often the maintainer does not take the time to update it :smile: 
