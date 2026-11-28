# Проверяем версии
docker --version && docker buildx version

# Собираем модули

docker build \
  --build-arg ENABLED_MODULES="ndk lua" \
  --target builder \
  -t nginx-builder .

# Забираем готовые пакеты

docker create --name btmp nginx-builder
docker cp btmp:/tmp/packages ./final/packages
docker rm btmp
find final/packages -name '*.deb'

# Собираем финальный образ
docker build -t my-nginx-with-lua ./final

# Запускаем контейнер
docker run -d -p 8080:80 --name my-nginx-test my-nginx-with-lua

# Проверяем
docker ps                      # статус должен быть Up
curl http://localhost:8080/    # ожидаем: Hello Linux Factory!
















# Скачиваем официальный dockerfile
curl -o my-nginx/Dockerfile \
  https://raw.githubusercontent.com/nginx/docker-nginx/master/modules/Dockerfile

# собираем образ с модулями
docker build --build-arg ENABLED_MODULES="ndk lua" -t my-nginx-with-lua .

# поверх собранного образа собираем свой
docker build -t my-app-nginx .

# запускаем контейнер
docker run -d --name my-nginx -p 80:80 my-app-nginx



