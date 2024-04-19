# HeartData Class

The `HeartData` class contains various static properties and fields used throughout the mod. Some notable members include:

- `HeartNetworkId`: The ID used for network communication.
- `IsLoaded`, `IsSuspended`, `IsPaused`: Flags indicating the current state of the mod.
- `Net`: An instance of the `HeartNetwork` class for network communication.
- `Log`: An instance of the `HeartLog` class for logging.
- `SyncRange`, `SyncRangeSq`: The synchronization range and its square value.
- `Random`: An instance of the `Random` class for random number generation.
- `SteamId`: The Steam ID of the current player.
- `Players`: A list of `IMyPlayer` objects representing the connected players.
- `DegradedMode`: A flag indicating if the mod is in degraded mode.
- `OnGridAdd`, `OnGridRemove`: Actions invoked when a grid is added or removed.

# HeartLoad Class

The `HeartLoad` class is responsible for loading and unloading the mod. It inherits from `MySessionComponentBase` and is marked with the `MySessionComponentDescriptor` attribute. Some key methods and properties include:

- `LoadData()`: Loads the mod and initializes various components such as `HeartData`, `HeartNetwork`, `WeaponDefinitionManager`, `ProjectileDefinitionManager`, `DefinitionReciever`, `ApiSender`, and `CommandHandler`.
- `UpdateAfterSimulation()`: Updates the mod after each simulation step. It handles loading, entity addition/removal, network updates, and degraded mode.
- `UpdatingStopped()`: Called when the mod update is stopped.
- `UnloadData()`: Unloads the mod and cleans up resources.

# HeartUtils Class

The `HeartUtils` class provides utility methods for various purposes. Some notable methods include:

- `GetRelationsBetweenPlayers()`: Determines the relationship between two players based on their factions.
- `GetGridOwner()`: Retrieves the owner of a grid.
- `GetPlayerFromSteamId()`: Retrieves the player with a specific Steam ID.
- `MapPlayerRelationsToBlock()`: Maps player relations to block relations.
- `GetRelationsBetweeenGrids()`: Determines the relationship between two grids based on their owners.
- `GetRelationsBetweenGridAndPlayer()`: Determines the relationship between a grid and a player.
- `Clamp()`, `ClampAbs()`, `MinAbs()`, `MaxAbs()`: Various clamping and absolute value utility methods.
- `LimitRotationSpeed()`: Limits the rotation speed between two angles.
- `NormalizeAngle()`: Normalizes an angle to a specific range.

# DebugDraw Class

The `DebugDraw` class is used for drawing debug information in the game world. It is marked with the `MySessionComponentDescriptor` attribute. Some key methods include:

- `AddPoint()`, `AddGridPoint()`: Adds a debug point at a specific position.
- `AddGPS()`, `AddGridGPS()`: Adds a GPS marker at a specific position.
- `AddLine()`: Adds a debug line between two positions.
- `Draw()`: Draws the queued debug points, grid points, and lines.

# DefinitionReciever Class

The `DefinitionReciever` class is responsible for receiving and handling definitions. It listens for a specific message ID and handles the received definitions. Some key methods include:

- `LoadData()`: Registers the message handler and sends a request for definitions.
- `RecieveDefinitions()`: Receives and processes the definitions.
- `UnloadData()`: Unregisters the message handler.


 # ApiSender Class

The `ApiSender` class is responsible for sending and receiving API methods between the mod and other scripts or mods. Some key methods include:

- `LoadData()`: Sends the available API methods to other scripts or mods and registers a message handler to receive API method requests.
- `UnloadData()`: Unregisters the message handler.
- `RecieveApiMethods()`: Handles the received API method requests and sends the available API methods if requested.

# HeartApiMethods Class

The `HeartApiMethods` class contains the implementation of various API methods provided by the mod. These methods are categorized into different regions:

## Projectile Methods
- `AddOnSpawn()`, `AddOnImpact()`, `AddOnEndOfLife()`: Adds event handlers to a specific projectile definition.
- `GetProjectileDefinitionId()`, `GetProjectileDefinition()`: Retrieves the ID or serialized definition of a projectile definition.
- `RegisterProjectileDefinition()`, `UpdateProjectileDefinition()`, `RemoveProjectileDefinition()`: Registers, updates, or removes a projectile definition.
- `SpawnProjectile()`: Spawns a projectile with the specified parameters.
- `GetProjectileInfo()`: Retrieves information about a specific projectile.

## Weapon Methods
- `HasWeapon()`: Checks if a block has a weapon attached to it.
- `SubtypeHasDefinition()`: Checks if a subtype has a weapon definition.
- `GetWeaponDefinitions()`, `GetWeaponDefinition()`: Retrieves all weapon definitions or a specific weapon definition.
- `RegisterWeaponDefinition()`, `UpdateWeaponDefinition()`, `RemoveWeaponDefinition()`: Registers, updates, or removes a weapon definition.

## Debug Methods
- `LogWriteLine()`: Writes a line to the log.
- `GetNetworkLoad()`: Retrieves the current network load.
- `AddChatCommand()`: Adds a chat command.

# DefinitionContainer Class

The `DefinitionContainer` class is a serializable class used to store and transfer weapon and ammo definitions. It contains arrays of serialized weapon and ammo definitions.

# Enums

The code defines two enums:
- `IFF_Enum`: Represents the identification friend or foe (IFF) options for targeting.
- `TargetType_Enum`: Represents the types of entities that can be targeted.

# CriticalHandle Class

The `CriticalHandle` class handles critical exceptions and initiates a shutdown of the mod if a critical exception occurs. Some key methods include:

- `LoadData()`, `UnloadData()`: Loads and unloads the critical handle.
- `Update()`: Updates the critical handle and initiates the shutdown if a critical exception has occurred.
- `ThrowCriticalException()`: Throws a critical exception and initiates the shutdown process.

# HeartLog Class

The `HeartLog` class provides logging functionality for the mod. It allows writing log messages and exceptions to a file. Some key methods include:

- `Log()`: Writes a log message.
- `LogException()`: Logs an exception.
- `Close()`: Closes the log file.

# n_SerializableError Class

The `n_SerializableError` class is a serializable class used to transfer error information over the network. It contains the exception message, stack trace, and a flag indicating if it is a critical error.

# SoftHandle Class

The `SoftHandle` class handles non-critical exceptions and raises them as soft exceptions. It provides methods to raise exceptions with different parameters and sends the exceptions to clients if the server raises them.

# HeartNetwork Class

The `HeartNetwork` class handles network communication for the mod. It provides methods for sending and receiving packets, updating time offsets, and managing network load. Some key methods include:

- `LoadData()`, `UnloadData()`: Loads and unloads the network component.
- `Update()`: Updates the network component and calculates network load.
- `SendToPlayer()`, `SendToEveryone()`, `SendToEveryoneInSync()`, `SendToServer()`: Sends packets to specific players, all players, players within sync range, or the server.
- `HighestNetworkLoad()`: Retrieves the type with the highest network load.

# n_TimeSyncPacket Class

The `n_TimeSyncPacket` class is a packet used for synchronizing time between the server and clients. It contains timestamps for outgoing and incoming packets and calculates the time offset between the server and client.

# Projectile Class

The `Projectile` class represents a projectile in the game. It contains properties and methods for managing the projectile's state, behavior, and appearance. Some key properties and methods include:

- `Definition`: The projectile's definition.
- `Position`, `Direction`, `Velocity`: The projectile's position, direction, and velocity.
- `Firer`: The entity that fired the projectile.
- `Guidance`: The projectile's guidance system.
- `TickUpdate()`: Updates the projectile's state and behavior.
- `CheckHits()`: Checks for collisions and applies damage.
- `AsSerializable()`: Converts the projectile to a serializable format for network transmission.
- `InitEffects()`, `DrawUpdate()`, `UpdateAudio()`: Initializes and updates the projectile's visual and audio effects.

# ProjectileDefinitionManager Class

The `ProjectileDefinitionManager` class manages the projectile definitions used by the mod. It provides methods for registering, retrieving, replacing, and removing projectile definitions. Some key methods include:

- `GetDefinition()`, `GetSerializedDefinition()`: Retrieves a projectile definition or its serialized form.
- `GetId()`: Retrieves the ID of a projectile definition.
- `HasDefinition()`: Checks if a projectile definition exists.
- `RegisterDefinition()`, `ReplaceDefinition()`, `RemoveDefinition()`: Registers, replaces, or removes a projectile definition.
- `ClearDefinitions()`: Clears all projectile definitions.

# DamageHandler Class

The `DamageHandler` class handles damage events for projectiles. It processes damage events for different entity types and applies damage and impulses accordingly. Some key methods include:

- `QueueEvent()`: Queues a damage event for processing.
- `Update()`: Processes the queued damage events.
- `GetCollider()`: Retrieves the block that collides with a raycast.

# DamageEvent Class

The `DamageEvent` class represents a damage event caused by a projectile. It contains information about the entities involved, hit positions, and the projectile that caused the damage.

# ProjectileGuidance Class

The `ProjectileGuidance` class represents the guidance system for a projectile. It manages the targeting and steering of the projectile based on the guidance stages defined in the projectile's definition. Some key methods include:

- `RunGuidance()`: Runs the guidance logic for the current stage.
- `NextStage()`: Transitions to the next guidance stage.
- `StepDirection()`: Calculates the new direction for the projectile based on the target and guidance parameters.
- `CheckRaycast()`, `PreformRaycast()`: Performs raycasts to find potential targets.
- `IsTargetAllowed()`: Checks if a target is allowed based on the IFF settings.

# ProjectileManager Class

The `ProjectileManager` class manages the active projectiles in the game. It updates and synchronizes the projectiles across the network. Some key methods include:

- `LoadData()`, `UnloadData()`: Loads and unloads the projectile manager.
- `UpdateAfterSimulation()`, `UpdatingStopped()`, `Draw()`: Updates and draws the projectiles.
- `AddProjectile()`: Adds a new projectile to the manager.
- `GetProjectile()`: Retrieves a projectile by its ID.
- `GetProjectilesInSphere()`: Retrieves projectiles within a specified sphere.

# ProjectileDefinitionManager Class

The `ProjectileDefinitionManager` class manages the projectile definitions used by the mod. It provides methods for registering, retrieving, replacing, and removing projectile definitions. Some key methods include:

- `GetDefinition()`, `GetSerializedDefinition()`: Retrieves a projectile definition or its serialized form.
- `GetId()`: Retrieves the ID of a projectile definition.
- `HasDefinition()`: Checks if a projectile definition exists.
- `RegisterDefinition()`, `ReplaceDefinition()`, `RemoveDefinition()`: Registers, replaces, or removes a projectile definition.
- `ClearDefinitions()`: Clears all projectile definitions.

# ProjectileNetwork Class

The `ProjectileNetwork` class handles the network synchronization of projectiles. It manages the synchronization streams for different players and provides methods for queueing and receiving projectile updates. Some key methods include:

- `QueueSync_PP()`, `QueueSync_FireEvent()`: Queues projectile updates for synchronization.
- `Recieve_PP()`, `Recieve_FireEvent()`: Receives and processes projectile updates from the network.

# Class: n_SerializableProjectileInfos

## Description:
This class handles the serialization and deserialization of projectile information for networking purposes within the space engineers mod weapon framework.

## Methods:

### Constructor:
- `public n_SerializableProjectileInfos(uint[] uniqueProjectileId, Vector3[] positionRelativeToPlayer, Vector3[] direction, int[] definitionId, long[] firerEntityId = null, long?[] targetEntityId = null, uint[] projectileAge = null)`
  - Initializes a new instance of the `n_SerializableProjectileInfos` class.
  - Parameters:
    - `uniqueProjectileId`: Array of unique projectile IDs.
    - `positionRelativeToPlayer`: Array of positions relative to the player.
    - `direction`: Array of projectile directions.
    - `definitionId`: Array of projectile definition IDs.
    - `firerEntityId`: Optional array of firer entity IDs.
    - `targetEntityId`: Optional array of target entity IDs.
    - `projectileAge`: Optional array of projectile ages.

### PlayerRelativePosition Method:
- `public Vector3[] PlayerRelativePosition()`
  - Returns an array of player-relative positions.

- `public Vector3 PlayerRelativePosition(int index)`
  - Returns the player-relative position at the specified index.

### Direction Method:
- `public Vector3[] Direction()`
  - Returns an array of projectile directions.

- `public Vector3 Direction(int index)`
  - Returns the projectile direction at the specified index.

### ToProjectile Method:
- `public Projectile ToProjectile(int index)`
  - Converts serialized data to a `Projectile` object.
  - Parameters:
    - `index`: Index of the projectile.
  - Returns:
    - A `Projectile` object.

### Received Method:
- `public override void Received(ulong SenderSteamId)`
  - Handles the reception of serialized projectile information.

## Properties:

- `public uint[] UniqueProjectileId`: Gets or sets the unique projectile IDs.
- `public int[] DefinitionId`: Gets or sets the projectile definition IDs.
- `public int MillisecondsFromMidnight`: Gets or sets the milliseconds from midnight.
- `public long[] FirerEntityId`: Gets or sets the firer entity IDs.
- `public long?[] TargetEntityId`: Gets or sets the target entity IDs.
- `public uint[] ProjectileAge`: Gets or sets the projectile ages.

---

# Class: n_SerializableFireEvents

## Description:
This class handles the serialization and deserialization of fire events for projectiles within the space engineers mod weapon framework.

## Methods:

### Constructor:
- `public n_SerializableFireEvents(List<Projectile> projectiles)`
  - Initializes a new instance of the `n_SerializableFireEvents` class.
  - Parameters:
    - `projectiles`: List of projectiles.

### Direction Method:
- `public Vector3[] Direction()`
  - Returns an array of projectile directions.

- `public Vector3 Direction(int index)`
  - Returns the projectile direction at the specified index.

### ToProjectile Method:
- `public Projectile ToProjectile(int index)`
  - Converts serialized data to a `Projectile` object.
  - Parameters:
    - `index`: Index of the projectile.
  - Returns:
    - A `Projectile` object.

### Received Method:
- `public override void Received(ulong SenderSteamId)`
  - Handles the reception of serialized fire events.

## Properties:

- `public long[] FirerEntityId`: Gets or sets the firer entity IDs.
- `public uint[] UniqueProjectileId`: Gets or sets the unique projectile IDs.
- `public int MillisecondsFromMidnight`: Gets or sets the milliseconds from midnight.
