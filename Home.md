```
git clone https://github.com/AbrosimovVladislav/Project_GunMarket.git
cd Project_GunMarket
git checkout develop
cd ..
yes | source Project_GunMarket/src/main/resources/digitalocean/create.sh
```

1. create gunmarket.service
2. `mkdir /var/gunmarket`
3. `mv Project_GunMarket/target/*.jar /var/gunmarket/gunmarket.jar`
4. `mv gunmarket.service /etc/systemd/system`
5. `systemctl start gunmarket.service`
