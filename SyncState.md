The SyncState maps all relevant changes that should be taken into account by synchronization clients.

SyncState is neither a history nor a log!

## How it works

In theory, any combination of type and action can occur.
However, a user, for example, cannot be moved.

The SyncState works more or less self-optimizing.
Lower-order operations are automatically removed from the SyncState if they are rendered obsolete by a higher-order operation.

If a client reconnects and the fetched SyncState doesn't match the local version, it's recommended going step by step back to the last matching entry on the servers SyncState. If the entry matches a forward processing of the changes can be done.

**Example**:
1. The Sync Client is connected.
2. A "Test" directory is created and 5 files are uploaded.

    -> 6 new syncstates: 1x type: Directory, action: create; 5x Type: File, Action: create

3. The Sync Client syncs everything and is exited by the user.
4. 3 files in the "Test" directory are renamed, 1 new one is uploaded.

    -> 4 new SyncState entries: 3x type: File, action: rename, 1x type: File, action: create

5. Directory "Test" is deleted.

    -> all 10 SyncState entries regarding directories and contained files are deleted.

    -> 1 new SyncState entry: Type: Directory, Action: delete

6. The Sync Client will reconnect and only sync the folder deletion.

### Supported SyncState types
- Directory
- File
- User

### Supported SyncState actions
- create
- rename
- move
- delete

