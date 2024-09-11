1. Clonez ce dépôt sur votre machine locale :
```bash
git clone https://github.com/votre-utilisateur/ludotheque.git
cd ludotheque
```
2. Configurez la base de données dans le fichier application.properties situé dans le répertoire src/main/resources/. Voici un exemple de configuration pour H2 :
```properties
spring.datasource.url=jdbc:h2:file:~/data/ludotheque;DB_CLOSE_ON_EXIT=FALSE
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```
3. Compilez le projet et démarrez l'application :
```bash
mvn clean install
mvn spring-boot:run
```
4. Accédez à l'application via votre navigateur à l'adresse suivante :
```arduino
http://localhost:8080
```