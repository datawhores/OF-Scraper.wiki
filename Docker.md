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
docker run  -it --rm --name=ofscraper -v /path/onhost/:/root/ofscraper/.config/ ghcr.io/datawhores/ofscraper:main {args}
```
entrypoint is ofscraper so you can append arguments at the end


