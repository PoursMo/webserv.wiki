
#### Construire l'image et lancer tout les tests dans un container
```bash
./test_container.sh
```

#### Construire l'image manuellement
```bash
docker build -t webserv .
```

#### Entrer dans le container en mode interactif
```bash
docker run --rm -itv .:/app webserv
```

#### Entrer dans un container deja existant en mode interactif
```bash
docker exec -it [container ID] zsh
```

#### Lancer tous les tests en supposant qu'on est dans le bon environment
```bash
./test.sh
```

#### Parsing json

Parse tous les fichiers `./tests/json/*.json` avec le programme `./tests/json.cpp` et compare le status de sortie avec la commande `jq`.

```bash
./tests/json.sh
```

#### Parsing de configuration

Parse tous les fichiers `./tests/bad-conf/*.json` et `./conf/*.json` avec le programme `./tests/conf.cpp` et verifie l'absence de leaks.
```bash
./tests/conf.sh
```

#### Requêtes HTTP

Pour chaque fichiers de configurations webserv `./conf/*.json` qui à un clone nginx dans `./conf/nginx/*.conf`, toutes les requêtes HTTP `./tests/http/*.http` sont envoyées à chacun des serveurs virtuels de la config. Une fois pour `nginx`, et une fois pour `webserv`. Les réponses `./logs/http/*.log` sont ensuite comparées.
```bash
./tests/server.sh
```