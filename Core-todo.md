TODO Core
* **Configuration**: A class containing the migration configuration. One with the TFS (from the selector) and one with strings
    * StringConfiguration (Base)
    * InstanceConfiguration (inherits from StringConfiguration)
* **ServiceLocator**: DI for the core
* **MigrationManager**: Code which starts a thread with the migration and manages the migration
* **ChangeTypeHandlers**:  Classes which do action for a certain TFS ChangeType and ItemType (Add, Folder)
* **IProgressIndicator**: Does a certain action when the progress is changing (event based)
* **TFSUtilities**: Path parsers for the project (see https://github.com/muziekklas/TfsMigrationUtility.Prototype/blob/master/TFSMigrationTool/Utils/DirectoryUtils.cs)
* **Directory Utilities**:" see https://github.com/muziekklas/TfsMigrationUtility.Prototype/blob/master/TFSMigrationTool/Utils/DirectoryUtils.cs