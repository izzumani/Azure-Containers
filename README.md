docker run -p 80:80 -d httpd

dotnet publish -c Release -o ./bin/Publish

docker build -t learningapp .

docker ps

docker stop [containerid]

docker run -d -p 80:8080 learningapp

docker images

docker login <registry>.azurecr.io

docker tag learningapp:latest appregistry20020.azurecr.io/learningapp:latest

docker push appregistry20020.azurecr.io/learningapp:latest
