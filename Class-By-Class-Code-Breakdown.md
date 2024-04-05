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
