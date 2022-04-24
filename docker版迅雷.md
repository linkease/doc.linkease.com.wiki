支持arm64和x86_64
```shell
docker run -d \
  --name=xunlei \
  --hostname=xl \
  --add-host=static.xbase.cloud:127.0.0.1 \
  --publish 5050:5050 \
  --volume /mnt/sda1/download:/downloads \
  springhack/thunder
```