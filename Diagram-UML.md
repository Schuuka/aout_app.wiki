![image](https://github.com/user-attachments/assets/c0598108-4aed-4c23-9a82-84e3713916b0)

1. Association entre Monitor et les fichiers surveillés
* Type d'association : Association (1 à 0..*)
* Description : La classe Monitor surveille un répertoire contenant plusieurs fichiers. Cette association indique que chaque instance de Monitor peut surveiller un nombre variable de fichiers (0 ou plus) dans un répertoire spécifique.
2. Association entre Monitor et scan_dir
* Type d'association : Association d'utilisation (1 à 1)
* Description : La classe Monitor utilise la fonction scan_dir pour scanner le répertoire surveillé et récupérer les métadonnées des fichiers. Cette relation est de 1 à 1 car chaque Monitor fait un appel unique à scan_dir pour chaque mise à jour.
3. Association entre Monitor et write_csv
* Type d'association : Association d'utilisation (1 à 1)
* Description : Après avoir scanné le répertoire, Monitor utilise la fonction write_csv pour écrire les métadonnées des fichiers dans un fichier CSV. Cette association est de 1 à 1, correspondant à un appel de write_csv pour chaque mise à jour des données.
4. Association entre Shell et le répertoire surveillé
* Type d'association : Association (1 à 1)
* Description : La classe Shell est associée à un répertoire spécifique qu'elle manipule pour créer ou supprimer des fichiers. Chaque instance de Shell est liée à un seul répertoire à la fois.
5. Association entre FileWriter et les fichiers
* Type d'association : Association d'utilisation (1 à 0..*)
* Description : FileWriter, une sous-classe de Shell, crée et écrit du contenu dans plusieurs fichiers au sein du répertoire surveillé. Cette relation est de 1 à 0..* car un FileWriter peut manipuler plusieurs fichiers.

## Schéma d'architecture

|        Main Script          |
|-----------------------------|
| - argparse                  |
| - Initial scan & CSV write  |
| - Observer setup & start    |
| - Shell cmdloop             |
                |
                v
|         Functions           |
|-----------------------------|
| - get_metadata(file_path)   |
| - scan_dir(directory)       |
| - write_csv(metadata, csv_path) |
| - log_event(message)        |
                |
                v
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
                |
                v

|        Watchdog Observer    |
|-----------------------------|
| - Monitors directory        |
| - Triggers Monitor events   |