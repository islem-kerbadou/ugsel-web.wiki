# Les technologies utilisées

- **Back-end :** API Symfony avec sa base de données PostgreSQL
- **Front-end :** Interfaçage avec Twig + react native + Bootstrap
- **Test unitaires :** PHPUnit
- **Linter :** PHPStan et CodeSniffer
- **Documentation :** Doxygen


# Détail du choix des technologies

- **Symfony :** Framework de php choisi pour sa scalabilité qui correspond à l'ampleur du projet demandé.
- **PostgreSQL :** Base de donnée s'adaptant au mieux à ce framework symfony qui tout autant adapté à un lourd projet.
- **PHPUnit :** Standard de l'industrie, simple de travailler et possède plein de fork(extensions) permettant à l'avenir d'utiliser des outils plus spécialisés
- **Linter :** Nous avons choisi PHPStan et Codesniffer car ils se complètent plutôt bien, PHPStan s'occupe de vérifier la logique du code et Codesniffer la "beauté" du code. Nous avons hésité à rajouter StyleCi pour protéger les pushs car cet outil agit directement sur le repo distant. Mais la nécessité de créer un compte pour chaque membre d'équipe couplé aux pratiques tarifaires très peu claires nous ont dissuadé à l'utiliser.
- **Doxygen :** Nous avons préféré Doxygen à PHPDoc car il est bien plus simple d'utilisation, le paramètrage est bien plus poussé avec notamment un fichier de config ce qui n'est pas du tout le cas avec PHPDoc et nous avions une bonne expérience avec ce système.
- **Bootstrap :** Framework CSS retenu pour accélérer l'intégration des interfaces web et assurer la compatibilité mobile(responsive) sans alourdir le développement, s'intégrant nativement avec les templates Twig. Nous l'avons choisi à la place de TailWindCSS pour sa rapidité d'utilisation mais ce choix pourra être reconsidéré pendant le projet.