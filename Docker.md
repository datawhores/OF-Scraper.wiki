# Volumes
Note: Binaries are no longer stored in github
you will have use one of these mounts to store the binary files
autodownloader puts files in /root/.config/ofscraper/bin

| host | docker|use | required |
| ------------- | ------------- | ------------- | ------------- |
| anypath  | /root/.config/ofscraper | store config | True |
| anypath   | anypath | binary storage  | False |


Docker Run
```
docker run  -it --rm --name=ofscraper -v anypath:/root/ofscraper/.config/ ghcr.io/datawhores/ofscraper:main {args}
```

Images
https://hub.docker.com/repository/docker/datawhores/
https://github.com/datawhores/OF-Scraper/pkgs/container/of-scraper/
 


