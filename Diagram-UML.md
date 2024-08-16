![image](https://github.com/user-attachments/assets/c0598108-4aed-4c23-9a82-84e3713916b0)

## Schéma d'architecture

+-----------------------------+
|        Main Script          |
|-----------------------------|
| - argparse                  |
| - Initial scan & CSV write  |
| - Observer setup & start    |
| - Shell cmdloop             |
+-----------------------------+
                |
                v
+-----------------------------+
|         Functions           |
|-----------------------------|
| - get_metadata(file_path)   |
| - scan_dir(directory)       |
| - write_csv(metadata, csv_path) |
| - log_event(message)        |
+-----------------------------+
                |
                v
+-----------------------------+
|          Classes            |
|-----------------------------|
| Monitor (FileSystemEventHandler) |
| - on_modified(event)        |
| - on_created(event)         |
| - on_deleted(event)         |
| - update_metadata()         |
| - log_event_type(file_path, event_type) |
|-----------------------------|
| Shell (cmd.Cmd)             |
| - do_create(arg)            |
| - do_delete(arg)            |
| - do_exit(arg)              |
|-----------------------------|
| FileWriter (Shell)          |
| - do_create(arg)            |
+-----------------------------+
                |
                v
+-----------------------------+
|        Watchdog Observer    |
|-----------------------------|
| - Monitors directory        |
| - Triggers Monitor events   |
+-----------------------------+