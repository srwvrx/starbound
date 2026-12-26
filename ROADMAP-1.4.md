# Starbound 1.4 roadmap

The 1.3 update publishes the existing experimental preview by request. Its new features were tested with sample data, not with a real cloud account or across real devices. Export a backup on each device before updating or reconnecting. Profile switching does not make chats private.

## Data safety and sync

- Investigate the save-failure path that may mark cloud changes dirty before an in-memory rollback; verify that a failed save cannot cause unintended cloud writes.
- Test backup and restore, compatibility with existing data, PluralKit import, migration, offline/reconnect, concurrent edits and conflict handling using disposable data and real test accounts on phone and PC.
- Integrate and test cross-device unread markers and mark-unread behavior. The current implementation is device-only, is not in backups, and treats existing history as unread on a new device.

## Chat and server

- Implement message media and file uploads and populate the channel Media and Files tabs; verify links and pinned messages within each channel.
- Finish and test DM creation, group creation and editing, category selection and management, photo handling, and Include everyone for existing and future profiles throughout the app.
- Complete and test the intended Discord-inspired chat and server layouts, sidebar gestures and server settings. The current server Settings menu opens the rename form only.
- Integrate and test message search across the server and individual channels, with sent-by, channel, mention and date filters; verify message actions and reactions.

## Settings and appearance

- Finish integrating system information, member sorting and the requested appearance controls, including theme, custom colors, fonts, text size and member banners.
- Decide whether most/least-fronting sorting is wanted despite the earlier preference not to track fronting in Starbound; do not add fronting tracking without that decision.

## Quality and accessibility

- Check the original design references, touch and keyboard interactions, screen readers, browser compatibility, performance for large systems, and security. Test on physical devices.
- Verify photo size and storage quotas, save-failure recovery, and group membership behavior during edits and concurrent changes.
