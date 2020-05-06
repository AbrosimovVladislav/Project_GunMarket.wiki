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

---
Useful resources:
* https://www.freedesktop.org/software/systemd/man/systemd.service.html
* https://docs.spring.io/spring-boot/docs/current/reference/html/deployment.html#deployment-script-customization
* https://www.auroria.io/blog/spring-boot-as-systemd-service
* https://www.baeldung.com/spring-boot-app-as-a-service