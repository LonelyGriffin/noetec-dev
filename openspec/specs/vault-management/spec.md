# vault-management Specification

## Purpose
Describes all user-facing scenarios for working with vaults in Noetec: creating, opening (directly and from the recent list), closing, renaming, deleting, metadata display, single-session behavior, and persistence across restarts.

Status: ACCEPTED.

## Requirements

### Requirement: Create a vault
The system SHALL let a user create a vault by selecting a parent directory and providing a vault name, creating a new subdirectory with that name inside the parent, writing `.noetec\vault.json` with the name and a unique vault ID, adding the vault to the recent vaults list, and navigating to the Editor screen.

#### Scenario: User creates a vault with a name in a parent directory
- **GIVEN** the application is running with no vault open
- **AND** the directory `C:\projects` exists
- **AND** `C:\projects\my-vault` does NOT exist
- **WHEN** the user taps "Create Vault"
- **AND** the user selects `C:\projects` as the parent directory
- **AND** the user enters `my-vault` as the vault name
- **THEN** the directory `C:\projects\my-vault` is created
- **AND** a new vault is created with a unique ID
- **AND** `.noetec\vault.json` is written with the name `my-vault`
- **AND** the vault is added to the recent vaults list
- **AND** the application navigates to the Editor screen

### Requirement: Reject vault creation when the directory name is taken
The system SHALL display an error indicating that a directory with that name exists, SHALL NOT create a vault, and SHALL remain on the Welcome screen when the chosen vault name matches an existing directory in the parent directory.

#### Scenario: User creates a vault but the directory name is already taken
- **GIVEN** the directory `C:\projects` exists
- **AND** `C:\projects\work` already exists
- **WHEN** the user taps "Create Vault"
- **AND** the user selects `C:\projects` as the parent directory
- **AND** the user enters `work` as the vault name
- **THEN** an error is displayed to the user
- **AND** the error message indicates a directory with that name exists
- **AND** no new vault is created
- **AND** the application remains on the Welcome screen

### Requirement: Reject vault creation with an empty name
The system SHALL keep the creation dialog open and SHALL NOT create a vault when the user submits an empty vault name.

#### Scenario: User creates a vault with an empty name
- **GIVEN** the application is running with no vault open
- **WHEN** the user taps "Create Vault"
- **AND** the user selects `C:\projects` as the parent directory
- **AND** the user submits an empty vault name
- **THEN** the dialog does not close
- **AND** no new vault is created

### Requirement: Open an existing vault
The system SHALL let a user open an existing vault by selecting its directory, loading it from `.noetec\vault.json`, showing the vault name in the Editor header, moving the vault to the top of the recent vaults list, and navigating to the Editor screen.

#### Scenario: User opens an existing vault
- **GIVEN** the application is running with no vault open
- **AND** a vault exists at `C:\projects\my-vault`
- **WHEN** the user taps "Open Vault"
- **AND** the user selects `C:\projects\my-vault`
- **THEN** the vault is loaded from `.noetec\vault.json`
- **AND** the vault name is displayed in the Editor header
- **AND** the vault is moved to the top of the recent vaults list
- **AND** the application navigates to the Editor screen

### Requirement: Reject opening a directory that is not a vault
The system SHALL display an error indicating that the directory is not a valid vault, SHALL NOT open any vault, and SHALL remain on the Welcome screen when the selected directory does not contain `.noetec\vault.json`.

#### Scenario: User attempts to open a directory that is not a vault
- **GIVEN** the directory `C:\projects\not-a-vault` exists
- **AND** the directory does NOT contain `.noetec\vault.json`
- **WHEN** the user taps "Open Vault"
- **AND** the user selects `C:\projects\not-a-vault`
- **THEN** an error is displayed to the user
- **AND** the error message indicates the directory is not a valid vault
- **AND** no vault is opened
- **AND** the application remains on the Welcome screen

### Requirement: Open a vault from the recent list
The system SHALL show a list of recently opened vaults on the Welcome screen and, when the user taps an entry, load that vault, move it to the top of the recent list, and navigate to the Editor screen.

#### Scenario: User opens a vault from the recent list
- **GIVEN** the application is running with no vault open
- **AND** the recent vaults list contains `Work` and `Personal`
- **WHEN** the user taps on `Work` in the recent list
- **THEN** the `Work` vault is loaded
- **AND** the vault is moved to the top of the recent list
- **AND** the application navigates to the Editor screen

### Requirement: Reject opening a recent vault whose directory is missing
The system SHALL display an error and SHALL remain on the Welcome screen when the user taps a recent-list entry whose vault directory no longer exists.

#### Scenario: User opens a recent vault whose directory no longer exists
- **GIVEN** the recent vaults list contains `Deleted-Vault`
- **AND** the directory for `Deleted-Vault` has been removed
- **WHEN** the user taps `Deleted-Vault` in the recent list
- **THEN** an error is displayed to the user
- **AND** the application remains on the Welcome screen

### Requirement: Close the current vault
The system SHALL let a user close the open vault from the Editor screen, after which the vault is no longer open, the application shows the Welcome screen, and the vault remains in the recent vaults list.

#### Scenario: User closes the current vault
- **GIVEN** the `My Vault` vault is open
- **AND** the application is on the Editor screen
- **WHEN** the user taps the "Close Vault" button
- **THEN** the vault is no longer open
- **AND** the application navigates to the Welcome screen
- **AND** `My Vault` remains in the recent vaults list

### Requirement: Rename a vault
The system SHALL let a user rename an open vault to change its display name, updating the display name, `vault.json`, and the recent vaults list while keeping the vault ID unchanged.

#### Scenario: User renames an open vault
- **GIVEN** the vault `Old Name` is open
- **WHEN** the user initiates a rename operation
- **AND** the user enters `New Name`
- **THEN** the vault display name is updated to `New Name`
- **AND** `vault.json` is updated with the new name
- **AND** the recent vaults list reflects the new name
- **AND** the vault ID remains unchanged

### Requirement: Reject renaming a vault to an empty name
The system SHALL display an error and SHALL NOT change the vault name when the user submits an empty name in a rename operation.

#### Scenario: User attempts to rename a vault to an empty name
- **GIVEN** the vault `Current` is open
- **WHEN** the user initiates a rename operation
- **AND** the user submits an empty name
- **THEN** an error is displayed to the user
- **AND** the vault name is NOT changed

### Requirement: Delete a vault
The system SHALL let a user permanently delete a vault and all its data after explicit confirmation, removing it from the recent vaults list and navigating to the Welcome screen.

#### Scenario: User deletes a vault
- **GIVEN** the vault `Old Vault` is open
- **WHEN** the user initiates a delete operation
- **AND** the user confirms the deletion
- **THEN** the vault directory and all contents are deleted
- **AND** the vault is removed from the recent vaults list
- **AND** the application navigates to the Welcome screen

### Requirement: Vault deletion requires confirmation
The system SHALL NOT delete a vault, and SHALL keep it open, when the user cancels the deletion confirmation dialog.

#### Scenario: User attempts to delete a vault without confirming
- **GIVEN** the vault `Important` is open
- **WHEN** the user initiates a delete operation
- **AND** the user cancels the confirmation dialog
- **THEN** the vault is NOT deleted
- **AND** the vault remains open

### Requirement: Remove a vault from the recent list without deleting data
The system SHALL let a user remove a vault from the recent vaults list while no vault is open, without deleting the vault data on disk.

#### Scenario: User removes a vault from the recent list without deleting data
- **GIVEN** the recent vaults list contains `Stale Vault`
- **AND** no vault is currently open
- **WHEN** the user initiates a remove action on `Stale Vault`
- **THEN** `Stale Vault` is removed from the recent list
- **AND** the vault data on disk is NOT deleted

### Requirement: Display the vault name in the Editor
The system SHALL display the current vault name in the Editor header.

#### Scenario: Editor displays the current vault name
- **GIVEN** the vault `My Project` is open
- **AND** the application is on the Editor screen
- **THEN** the header displays `My Project`

### Requirement: Display recent vault information
The system SHALL display, for each entry in the recent vaults list on the Welcome screen, the vault name, vault path, and last-accessed information.

#### Scenario: Recent vaults show their name, path, and last-accessed information
- **GIVEN** the recent vaults list contains vaults
- **WHEN** the user views the Welcome screen
- **THEN** each entry displays the vault name
- **AND** each entry displays the vault path
- **AND** each entry displays the last-accessed information

### Requirement: Only one vault is open at a time
The system SHALL support only one open vault at a time; opening a second vault SHALL close the first, make the second the active vault, keep both in the recent vaults list, and place the second at the top.

#### Scenario: User opens a second vault while one is already open
- **GIVEN** the vault `Vault A` is open
- **WHEN** the user navigates to Welcome and opens `Vault B`
- **THEN** `Vault B` is now the active vault
- **AND** `Vault A` is no longer open
- **AND** both vaults appear in the recent vaults list
- **AND** `Vault B` is at the top of the recent list

### Requirement: Recent vaults persist across restart
The system SHALL restore the recent vaults list, with its order preserved, after the application is closed and reopened.

#### Scenario: Recent vaults are restored after application restart
- **GIVEN** `Vault A` and `Vault B` are in the recent vaults list
- **WHEN** the application is closed and reopened
- **THEN** the recent vaults list contains `Vault A` and `Vault B`
- **AND** the order is preserved

### Requirement: Auto-open the last vault on restart
The system SHALL automatically open the last open vault and navigate to the Editor screen when the application is reopened.

#### Scenario: The last open vault is restored on restart
- **GIVEN** the vault `My Vault` is open
- **WHEN** the application is closed and reopened
- **THEN** `My Vault` is automatically opened
- **AND** the application navigates to the Editor screen
