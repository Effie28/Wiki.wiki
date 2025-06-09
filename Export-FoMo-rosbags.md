1. Mount NAS on your computer:
```
sudo mount -t nfs 10.68.14.38:/volume1/FoMo /mnt/bigfoot
```
2. install [fomo_sdk](https://github.com/norlab-ulaval/fomo-sdk):
```
git clone git@github.com:norlab-ulaval/fomo-sdk.git
```
3. export FoMo trajectory from Deployment day:
```
python3 fomo_sdk/export_subbag.py -i /mnt/bigfoot/Deployment_2_21nov2024/mcap_magenta -o /media/effie/Effie_SSD/FoMo/D2_magenta_all -c config/TaR_export/effie.yaml
```
