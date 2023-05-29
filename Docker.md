Note: Binaries are no longer stored in github
you will have mount using volumes or store in config

# Volumes
| host          | docker                 |use           |required|
| ------------- | -------------  --------|--------------|--------|       
| anypath       | /root/.config/ofscraper|store config  |True|
| anypath       | anypath                |binary storage|False|


| host | docker|use | required |
| ------------- | ------------- | ------------- | ------------- |
| anypath  | /root/.config/ofscraper | store config | True |
| anypath   | anypath | binary storage  | False |


Docker Run
```
docker run  -it --rm --name=ofscraper -v /path/onhost/:/root/ofscraper/.config/ ghcr.io/datawhores/ofscraper:main {args}
```
entrypoint is ofscraper so you can append arguments at the end


