# Player Object API #

**Initialize**
```let player = new Player(playerResponseObject);```

_Node: ```playerResponseObject``` is returned from the Steam API. Player objects are created automatically when other aspects of the code are called._


## API ##

### steamId ###
```player.steamId();```
Returns 64 bit steam ID

### communityVisibilityState ###
```player.communityVisibilityState();```

### profileState ###
```player.profileState()```

### personaName ###
```player.personaName();```

### name ###
Alias for ```#personaName```

### lastLogoff ###
```player.lastLogoff();```

### profileURL ###
```player.profileURL()```

### avatar ###
```player.avatar():```

### avatarMedium ###
```player.avatarMedium();```

### avatarFull ###
```player.avatarFull();```

### personaState ###
```player.personaState();```

### realName ###
```player.realName();```

### primaryClanId ###
```player.primaryClanId();```

### timeCreated ###
```player.timeCreated();```

### createdAt ###
Alias for ```#timeCreated```

### personaStateFlags ###
```player.personaStateFlags();```

### countryCode ###
```player.countryCode();```