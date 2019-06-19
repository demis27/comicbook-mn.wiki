How I create this project backend with micronaut:

1. Install [sdkman](https://sdkman.io) to install JDK and micronaut

2. Install Postman

`sudo snap install postman`
`sudo snap switch --channel=candidate postman`

3. Use sdk to install jdk and micronaut

`sdk install java 11.0.3-zulu`
`sdk install micronaut 1.1.3`

4. Install docker/docker-compose

Post installation

`$sudo addgroup --system docker $sudo adduser $USER docker $newgrp docker`

5. Create backend project

`mn create-federation -b=maven -l=java -s=org.demis27.comicbook.api.api,org.demis27.comicbook.data.data,org.demis27.comicbook.paging.paging,org.demis27.comicbook.business.business,org.demis27.comicbook.import-export.import-export -x backend`

6. Create mongodb and user

`use comics`
`db.createUser({user:"comics",pwd:"comics",roles: [ "readWrite", "dbAdmin" ]})`

