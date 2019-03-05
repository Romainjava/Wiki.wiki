``` MYSQL
UPDATE
    jeux_video
JOIN consoles ON jeux_video.console = consoles.nom
JOIN jeux ON jeux.id = jeux_video.ID
SET
    jeux.id_console = consoles.id
```