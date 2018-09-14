## 1. Get the source code
```
git clone https://github.com/CodeforHandai/mikke_client.git
cd mikke_client
```
## 2. vagrant
```
vagrant up
vagrant ssh
```
## 3. docker-compose
```
cd /vagrant
docker-compose up -d
curl http://localhost:3000
```
## 4. develop
```
docker-compose exec rails hogepiyo
```
## ex. fin
```
docker-compose down
exit
vagrant halt
```
